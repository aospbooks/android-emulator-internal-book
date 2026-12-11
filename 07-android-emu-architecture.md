# Chapter 7: android-emu Architecture

A body of C++ code sits below QEMU's command line and above its virtual hardware. This code is the actual
personality of the Android Emulator. It contains the option parser, the AVD model, the sensor and battery
state, the snapshot machinery, and the gRPC control plane. It also contains the host-side half of every pipe
and goldfish device.

This is `android-emu`. It is deliberately built so that it does not depend on QEMU at all. It talks to the
virtual machine through a small set of plain-C function-pointer tables. A separate glue layer fills those
tables in with QEMU implementations. Swap the glue and the same `android-emu` core could, in principle, drive
a different VMM.

This chapter explains how that decoupling is engineered. We start with the layering of the three foundation
libraries (`aemu/base`, `android-emu-base`, and `android-emu` proper). Then we cover the event-loop
abstraction (`Looper`) and how it maps onto QEMU's main loop. Next comes the `VmLock`, which serializes all
access to virtual device state. After that comes the agents/console interface pattern, which is the seam
between core and VMM. Finally, we show how everything is wired together during process startup.

---

## 7.1 Three Libraries, One Core

The "android-emu core" is not one library. It is a stack of three, each with a clearly bounded job. Confusing
them is the most common source of disorientation when first reading the tree.

The lowest layer is `aemu/base`, which lives in `hardware/google/aemu/base/`. It is a freestanding C++ utility
library with threads, locks, file paths, streams, sockets, and string formatting. Its README describes it as
"an utility library for common functions used in the Android Emulator." Its CMake target is `aemu-base`,
defined in `hardware/google/aemu/base/CMakeLists.txt`, and its headers are exposed under the `aemu/base/`
include prefix (for example `aemu/base/async/Looper.h`). This library is shared with the gfxstream graphics
project, which is why it lives under `hardware/google/aemu/` rather than inside the QEMU fork.

The next layer is `android-emu-base`. Its build rule is in
`external/qemu/android/android-emu-base/CMakeLists.txt`. Its opening comment repeats the same discipline:
"This is a very generic library, and should have no knowledge of the emulator whatsoever." It compiles the
legacy `android::base` sources (under `external/qemu/android/android-emu-base/android/base/` and
`external/qemu/android/android-emu-base/android/utils/`) plus `aemu/base/system/` files. It also links the
`android-emu-base-headers` interface target (privately). That target in turn re-exports `aemu-base.headers`.

In practice `android-emu-base` is the older, emulator-grown utility code. `aemu/base` is the newer,
project-shared utility code. Both expose the `android::base` C++ namespace, and over time functionality has
migrated from the former toward the latter.

On top of those sits `android-emu` itself, in `external/qemu/android/android-emu/`. Its CMake fragment is
`external/qemu/android/android-emu/android-emu.cmake`, and that file's dependency lists show it building on
`android-emu-base`, `android-emu-base-headers`, and `qemu-host-common-headers`. This layer knows what an
Android Virtual Device is: sensors, battery, telephony, snapshots, ADB, and the gRPC services. But it still
does not know what QEMU is.

Sitting beside `android-emu` (not under it) is `hardware/google/aemu/host-common/`. This is the contract
surface. It defines the C structs and abstract C++ classes that `android-emu` calls and that the VMM glue
implements. These include `VmLock`, `vm_operations.h`, `AndroidPipe`, `DeviceContextRunner`, and the
graphics/display agent interfaces (`window_agent.h`, `display_agent.h`, `multi_display_agent.h`,
`record_screen_agent.h`).

The remaining agent interfaces (battery, sensors, telephony, clipboard, and about twenty others) reside in
`external/qemu/android/emu/agents/include/android/emulation/control/`. Its CMake target produces the interface
library `aemu-host-common.headers`. The `qemu-host-common-headers` target that `android-emu` actually links is
the QEMU-side re-export defined in `external/qemu/android/emu/host-common/CMakeLists.txt`.

The foundation libraries and their dependency direction

```mermaid
flowchart TB
    GLUE["android-qemu2-glue<br/>(QEMU implementations)"]
    AE["android-emu<br/>(AVD model, control plane)"]
    HC["host-common<br/>(interfaces: VmLock, agents, pipes)"]
    AEB["android-emu-base<br/>(legacy android::base utils)"]
    AB["aemu/base<br/>(shared base: threads, Looper, locks)"]
    QEMU["QEMU 2<br/>(hw/, accel/, main-loop)"]

    GLUE --> AE
    GLUE --> QEMU
    AE --> HC
    AE --> AEB
    HC --> AB
    AEB --> AB
```

The arrows that matter most: `android-emu` depends downward on `host-common` and the base libraries, never
upward on the glue or on QEMU. The glue depends on both `android-emu` and QEMU, and it is the only layer
allowed to include QEMU headers like `qemu/main-loop.h`. That single rule is what keeps the core portable.

### 7.1.1 Why the include prefixes differ

Reading the source you will see two header styles intermixed: `#include "aemu/base/..."` and
`#include "android/base/..."` and `#include "host-common/..."`. These prefixes map directly to the three
libraries above. `aemu/base/` resolves into `hardware/google/aemu/base/include/`, `host-common/` into
`hardware/google/aemu/host-common/include/`, and `android/` paths into either `android-emu-base` or
`android-emu` depending on the file. The prefix tells you which layer you are in. It also tells you what that
file is allowed to know about. `host-common` and `aemu/base` headers never mention QEMU types.

## 7.2 The Looper: an Event Loop You Can Re-Host

Almost every long-lived activity in `android-emu` is expressed against an abstract event loop called `Looper`.
Examples are socket watches, timers, and work deferred to the main thread. The loop is declared in
`hardware/google/aemu/base/include/aemu/base/async/Looper.h`. The header describes it plainly. "A Looper is an
abstraction for an event loop that can wait for either I/O events on file descriptors, or timers."

`Looper` is a pure interface. It exposes `createTimer()` and `createFdWatch()` factory methods, a
`runWithDeadlineMs()` driver, and a `forceQuit()`. There is a default standalone implementation
(`DefaultLooper`, used by tests and tools that have no VM), created via the static `Looper::create()`:

```cpp
// Source: hardware/google/aemu/base/include/aemu/base/async/Looper.h
class Looper {
public:
    // Create a new generic Looper instance.
    static Looper* create();
    // Run the event loop until forceQuit() ...
    void run();
    virtual int runWithDeadlineMs(Duration deadlineMs) = 0;
    virtual void forceQuit() = 0;
```

The point of the abstraction is that the production build does not use `DefaultLooper`. When `android-emu`
runs inside QEMU, the loop it watches is QEMU's own main loop. The glue provides a `Looper` subclass that
delegates every operation to QEMU primitives instead of running its own `select()`/`poll()`.

### 7.2.1 ThreadLooper and the main-thread rendezvous

There are many host threads (the UI thread, vCPU threads, gRPC worker threads, async I/O threads). So code
frequently needs a way to get "the loop for *this* thread" or to push a closure onto "the main loop." That is
`ThreadLooper`, in `hardware/google/aemu/base/include/aemu/base/async/ThreadLooper.h`:

```cpp
// Source: hardware/google/aemu/base/include/aemu/base/async/ThreadLooper.h
class ThreadLooper {
public:
    static Looper* get();
    static void setLooper(Looper* looper, bool own = false);
    // Run the specified std::function on the main loop.
    static void runOnMainLooper(Closure&& func);
    static void runOnMainLooperAndWaitForCompletion(Closure&& func);
};
```

`ThreadLooper::get()` returns a thread-local `Looper`, lazily created on first use. `runOnMainLooper()` is the
standard mechanism to marshal work back onto the thread that owns the VM. You will see it called from
`external/qemu/android-qemu2-glue/main.cpp` to hand UI- or control-originated actions to the main loop. We
will see in the next section why "the main loop thread" is also "the thread that may touch device state."

## 7.3 Mapping the Looper onto QEMU

The glue implementation of `Looper` is `QemuLooper`, in
`external/qemu/android-qemu2-glue/base/async/Looper.cpp` (declared in
`external/qemu/android-qemu2-glue/base/async/Looper.h`). Its header comment states the central constraint:
there is only one global QEMU event loop. Every instance returned by `createLooper()` shares that state, so
callers must not call it more than once.

`QemuLooper` translates each abstract operation into a QEMU primitive. Timers map to QEMU clocks and QEMU
timers. The clock enum is checked against QEMU's at compile time with a `static_assert`, so the values cannot
drift.

File-descriptor watches are the interesting case. QEMU dispatches read and write readiness through separate
callbacks. So `QemuLooper` collects fired watches into a pending set. It drains them from a *bottom-half*,
which is a callback that QEMU runs after it finishes its I/O dispatch pass:

```cpp
// Source: external/qemu/android-qemu2-glue/base/async/Looper.cpp
QemuLooper() : mQemuBh(qemu_bh_new(handleBottomHalf, this)) {}
...
static void handleBottomHalf(void* opaque) {
    QemuLooper* looper = reinterpret_cast<QemuLooper*>(opaque);
    FdWatchSet& pendingFdWatches = looper->mPendingFdWatches;
    auto i = pendingFdWatches.begin();
    while (i != pendingFdWatches.end()) {
        FdWatch* watch = *i;
        i = pendingFdWatches.erase(i);
        watch->fire();
    }
}
```

Two methods are deliberately not implemented in the QEMU-hosted case. `runWithDeadlineMs()` aborts with "User
cannot call looper_run on a QEMU event loop" — the loop is driven by QEMU's executable, not by `android-emu`.
And `forceQuit()` does not stop a loop `android-emu` owns; instead it asks the VM to shut down:

```cpp
// Source: external/qemu/android-qemu2-glue/base/async/Looper.cpp
virtual void forceQuit() override {
    qemu_system_shutdown_request(QEMU_SHUTDOWN_CAUSE_HOST_SIGNAL);
}
```

`createLooper()` simply returns a fresh `QemuLooper`. The thin wrapper `qemu_looper_setForThread()` in
`external/qemu/android-qemu2-glue/looper-qemu.cpp` installs one for the current thread via the legacy C
`looper_setForThreadToOwn()`.

How an FdWatch fires through the QEMU bottom-half

```mermaid
sequenceDiagram
    participant Core as android-emu code
    participant QL as QemuLooper
    participant QEMU as QEMU main loop
    participant CB as Watch callback

    Core->>QL: createFdWatch(fd, cb)
    QL->>QEMU: register fd handlers
    QEMU->>QL: fd readable (read callback)
    QL->>QL: add watch to pending set
    QL->>QEMU: qemu_bh_schedule(bh)
    QEMU->>QL: handleBottomHalf after I/O dispatch
    QL->>CB: watch.fire()
```

## 7.4 VmLock: One Mutex to Serialize Device State

QEMU runs each virtual CPU on its own host thread, and the device model is not thread-safe across them. QEMU
protects it with a single global mutex — the "iothread" lock. Any `android-emu` code on any other thread must
hold that lock before it pokes a virtual device. Examples are to set the battery level, to inject a sensor
reading, and to write to a pipe. `VmLock`, declared in
`hardware/google/aemu/host-common/include/host-common/VmLock.h`, is the abstraction that lets `android-emu`
express "take the VM lock" without including a single QEMU header.

The header spells out the design: "Glue code should call `VmLock::set()` to inject their own implementation
into the process. The default implementation doesn't do anything." So `VmLock` is yet another injected
interface — `android-emu` calls `VmLock::get()`, the glue provides the real one. The base class methods are
no-ops:

```cpp
// Source: hardware/google/aemu/host-common/include/host-common/VmLock.h
class VmLock {
public:
    virtual void lock() {}
    virtual void unlock() {}
    virtual bool isLockedBySelf() const { return true; }
    static VmLock* get();
    static bool hasInstance();
    static VmLock* set(VmLock* vmLock);
};
```

The singleton plumbing (`get()`, `set()`, `hasInstance()`) is implemented in
`external/qemu/android/emu/hardware/src/android/emulation/VmLock.cpp`. The QEMU implementation in
`external/qemu/android-qemu2-glue/emulation/VmLock.cpp` makes the mapping explicit:

```cpp
// Source: external/qemu/android-qemu2-glue/emulation/VmLock.cpp
void VmLock::lock() {
    qemu_mutex_lock_iothread();
}
void VmLock::unlock() {
    qemu_mutex_unlock_iothread();
}
bool VmLock::isLockedBySelf() const {
    return qemu_mutex_iothread_locked();
}
```

So `android::VmLock` *is* QEMU's iothread mutex, viewed through an interface that knows nothing about QEMU.

### 7.4.1 Scoped lock helpers

Raw `lock()`/`unlock()` calls are rare in the codebase. `VmLock.h` ships a family of RAII helpers, and the
right one to reach for depends on whether you might already hold the lock. There are four scoped helpers worth
knowing.

- `ScopedVmLock` locks on construction and unlocks on destruction, unconditionally.
- `RecursiveScopedVmLock` checks `isLockedBySelf()` first and only locks if the current thread does not
  already hold it — safe to nest.
- `RecursiveScopedVmLockIfInstance` does the same, but it does nothing at all if no `VmLock` has been
  installed yet. This is useful for code that may run before the glue wires things up, or in unit tests.
- `ScopedVmUnlock` is the inverse. If the calling thread holds the lock, it temporarily releases it for the
  scope and re-takes it after. It is used when a section must *not* hold the VM lock.

The `RecursiveScopedVmLockIfInstance` variant is the one you see throughout the agent implementations. The
reason is that agents can be called from contexts where the lock state is unknown.

How VmLock decouples android-emu from the QEMU iothread mutex

```mermaid
flowchart TD
    AGENT["battery agent impl call<br/>(android-qemu2-glue)"]
    subgraph CORE["host-common / android-emu core"]
        SC["RecursiveScopedVmLockIfInstance"]
        IF["android::VmLock interface"]
    end
    IMPL["qemu2::VmLock<br/>(android-qemu2-glue)"]
    subgraph QEMUSIDE["QEMU"]
        IO["qemu_mutex_lock_iothread"]
        DEV["goldfish device state"]
    end

    AGENT --> SC
    SC --> IF
    IF --> IMPL
    IMPL --> IO
    IO --> DEV
```

## 7.5 DeviceContextRunner: Deferring Work to the VM Thread

Holding the lock is not always enough. Some operations should run *on the main loop thread*, not merely under
the lock. Two example reasons are that they touch QEMU timers or that the device's callback model assumes that
thread. `DeviceContextRunner<T>`, a template in
`hardware/google/aemu/host-common/include/host-common/DeviceContextRunner.h`, encodes this policy. Its header
comment states the rule directly. Operations that change global VM state "should happen in a thread that holds
the global VM lock".

The runner ensures that "if the current thread already owns the lock, the operation is performed as-is;
otherwise, it is queued and will be run in the main-loop thread as soon as possible."

You subclass `DeviceContextRunner<OP>` for some copyable operation type `OP`, implement
`performDeviceOperation(const OP&)`, call `init()` with a `VmLock` at setup time, and thereafter call
`queueDeviceOperation(op)` from anywhere. Because dispatch may be deferred, `queueDeviceOperation` returns
`void` — it is fire-and-forget.

The clearest real use is the Android pipe subsystem. `AndroidPipe::initThreading()` in
`hardware/google/aemu/host-common/AndroidPipe.cpp` wires the pipe "waker" through a `DeviceContextRunner`. The
waker is the mechanism that signals a guest pipe is ready. So wake commands raised on a worker thread are
replayed safely on the VM thread:

```cpp
// Source: hardware/google/aemu/host-common/AndroidPipe.cpp
void AndroidPipe::initThreading(VmLock* vmLock) {
    sGlobals()->pipeWaker.init(vmLock, {
        // installFunc / uninstallFunc / startWithTimeoutFunc ...
    });
}
```

This is the bridge between the two foundations of Sections 7.3 and 7.4. `VmLock` decides *whether* it is safe
to act now. The `Looper` (through `runOnMainLooper`-style deferral) decides *where* the deferred action runs.

### 7.5.1 UI thread vs. VmLock lock ordering

`DeviceContextRunner<T>` assumes the caller might already hold `VmLock` and want synchronous execution when it
does. Callers running on the Qt UI thread face the opposite constraint: they must **never** acquire `VmLock`
directly while the VM is running.

The QEMU main loop and virtual-device paths frequently hold `VmLock` while blocking on the Qt UI thread. They
call `skin_winsys_run_ui_update()`
(`external/qemu/android/android-ui/modules/aemu-ui-qt/src/android/skin/qt/winsys-qt.cpp`), which dispatches
work via `EmulatorQtWindow::runOnUiThread()` and waits on a `QSemaphore`. That establishes a strict lock
order: **`VmLock` -> Qt UI thread**. If a Qt UI handler calls an agent or QEMUD routine that takes
`RecursiveScopedVmLockIfInstance` directly on the UI thread, it acquires `Qt UI thread -> VmLock`. Whenever
the QEMU main loop is simultaneously waiting on a synchronous UI call, the two threads deadlock.

To preserve lock ordering, UI-thread callers read or snapshot any needed state on the calling thread first.
They then dispatch the VM-touching call asynchronously onto the QEMU main looper with
`android::base::ThreadLooper::runOnMainLooper()`:

```cpp
// Source: external/qemu/android/android-ui/modules/aemu-ext-pages/location/src/android/skin/qt/extended-pages/location-page.cpp
const auto* agent = sLocationAgent;
android::base::ThreadLooper::runOnMainLooper(
        [agent, latitude, longitude, altitude, velocity, heading,
         timeVal]() {
            agent->gpsSendLoc(latitude, longitude, altitude, velocity,
                              heading, 4, &timeVal);
        });
```

Two other sites follow the same pattern. `CarClusterConnector::~CarClusterConnector()` in
`external/qemu/android/android-ui/modules/aemu-ext-pages/car/src/android/skin/qt/extended-pages/car-cluster-connector/car-cluster-connector.cpp`
marshals `PIPE_STOP` onto `ThreadLooper::runOnMainLooper()`. Likewise, `register_car_callback()` in
`external/qemu/android/android-emu/android/car.h` documents both halves of the rule. Qt UI callers must
marshal onto the main looper with `ThreadLooper::runOnMainLooper()`. Callbacks invoked while `VmLock` is held
must not block or touch Qt widgets directly.

## 7.6 The Agents Pattern: the Seam Between Core and VMM

The single most important structural idea in `android-emu` is the *agent*. An agent is a plain-C struct of
function pointers describing one capability of the virtual machine — battery, sensors, telephony, display, VM
lifecycle, and so on. The core calls through the struct; the glue fills the struct with QEMU-backed functions.
Because the struct is plain C function pointers, the core never links against the implementation.

A representative interface is `QAndroidBatteryAgent`, in
`external/qemu/android/emu/agents/include/android/emulation/control/battery_agent.h`:

```c
// Source: external/qemu/android/emu/agents/include/android/emulation/control/battery_agent.h
typedef struct QAndroidBatteryAgent {
    void (*setHasBattery)(bool hasBattery);
    bool (*hasBattery)();
    // ...
    void (*setIsCharging)(bool isCharging);
    // ...
    void (*setChargeLevel)(int percentFull);
    int  (*chargeLevel)();
    void (*setHealth)(enum BatteryHealth health);
    // ... more entries ...
} QAndroidBatteryAgent;
```

The matching QEMU implementation, `external/qemu/android-qemu2-glue/qemu-battery-agent-impl.cpp`, is where the
interface meets the real goldfish battery device. Each function takes the VM lock (note
`RecursiveScopedVmLockIfInstance`) and then calls into QEMU's `goldfish_battery_*` hardware functions:

```cpp
// Source: external/qemu/android-qemu2-glue/qemu-battery-agent-impl.cpp
static void battery_setChargeLevel(int percentFull) {
    android::RecursiveScopedVmLockIfInstance lock;
    goldfish_battery_set_prop(0, POWER_SUPPLY_PROP_CAPACITY, percentFull);
}
// ... then the table is assembled and exported:
static const QAndroidBatteryAgent sQAndroidBatteryAgent = {
    .setChargeLevel = battery_setChargeLevel,
    // ...
};
extern "C" const QAndroidBatteryAgent* const gQAndroidBatteryAgent =
    &sQAndroidBatteryAgent;
```

This one file demonstrates the whole pattern. The interface is defined in the agents headers and is visible to
the core. The implementation is in the glue and is visible to QEMU. It also takes a `VmLock` for safety.
Finally, it exports a global pointer that the factory will collect.

The control flow when a UI control changes the battery level

```mermaid
sequenceDiagram
    participant UI as Extended controls / gRPC
    participant Core as getConsoleAgents battery field
    participant Impl as qemu-battery-agent-impl
    participant Lock as RecursiveScopedVmLockIfInstance
    participant HW as goldfish_battery device

    UI->>Core: setChargeLevel(80)
    Core->>Impl: battery_setChargeLevel(80)
    Impl->>Lock: acquire VM lock if needed
    Impl->>HW: goldfish_battery_set_prop(CAPACITY, 80)
    Note right of HW: Guest Android OS independently reads new level via sysfs
```

## 7.7 Collecting the Agents: the Console Factory

Individual agent structs are useless until something gathers them into one table the rest of the program can
reach. That table is `AndroidConsoleAgents`, and the list of its members is generated by a single X-macro in
`external/qemu/android/emu/agents/include/android/console.h`:

```c
// Source: external/qemu/android/emu/agents/include/android/console.h
#define ANDROID_CONSOLE_AGENTS_LIST(X)          \
    X(QAndroidAutomationAgent, automation)      \
    X(QAndroidBatteryAgent, battery)            \
    X(QAndroidSensorsAgent, sensors)            \
    X(QAndroidVmOperations, vm)                 \
    X(QAndroidGlobalVarsAgent, settings)        \
    /* ... 25 entries total ... */
```

The same macro, expanded with different "X" definitions, generates the struct of pointers, the factory getter
declarations, and the factory setters. So an agent needs an edit to one list rather than four parallel ones.
`AndroidConsoleAgents` itself is built by expanding the list into `const type* name;` fields:

```c
// Source: external/qemu/android/emu/agents/include/android/console.h
#define ANDROID_CONSOLE_DEFINE_POINTER(type, name)  const type* name;
typedef struct AndroidConsoleAgents {
    ANDROID_CONSOLE_AGENTS_LIST(ANDROID_CONSOLE_DEFINE_POINTER)
} AndroidConsoleAgents;
CONSOLE_API const AndroidConsoleAgents* getConsoleAgents();
```

The injection machinery lives in
`external/qemu/android/emu/agents/src/android/emulation/control/AndroidAgentFactory.cpp`. A process calls
`injectConsoleAgents(factory)` at least once. Repeated calls are permitted and issue a non-fatal warning
rather than aborting, and the debug path exploits this to layer a second factory. The factory's
`android_get_*` methods are invoked for each agent to fill a static `AndroidConsoleAgents`. Then a flag flips
to mark the agents available. A read of the agents before any injection is a fatal error:

```cpp
// Source: external/qemu/android/emu/agents/src/android/emulation/control/AndroidAgentFactory.cpp
const AndroidConsoleAgents* getConsoleAgents() {
    if (!isInitialized) {
        dfatal("Accessing console agents before injecting them.");
        exit(-1);
    }
    return &sConsoleAgents;
}
void android::emulation::injectConsoleAgents(const AndroidConsoleFactory& factory) {
    ANDROID_CONSOLE_AGENTS_LIST(ANDROID_CONSOLE_AGENT_SETTER);
    isInitialized = true;
}
```

### 7.7.1 The QEMU factory subclass

`AndroidConsoleFactory` is abstract; the QEMU build provides `QemuAndroidConsoleAgentFactory` in
`external/qemu/android-qemu2-glue/qemu-console-factory.cpp`. It overrides each `android_get_*` method to
return the corresponding global pointer (`gQAndroidBatteryAgent`, etc.) that each `*-agent-impl` file
exported. Again an X-macro generates the overrides, so the glue list and the core list stay in lockstep:

```cpp
// Source: external/qemu/android-qemu2-glue/qemu-console-factory.cpp
#define ANDROID_DEFINE_CONSOLE_GETTER_IMPL(typ) \
    const typ* android_get_##typ() const override { return g##typ; };

class QemuAndroidConsoleAgentFactory
    : public android::emulation::AndroidConsoleFactory {
    ANDROID_AGENTS_LIST(ANDROID_DEFINE_CONSOLE_GETTER_IMPL)
    // window and libui agents come from shared memory modules,
    // so they are fetched through accessor functions instead.
};

void injectQemuConsoleAgents(const char* factory) {
    injectConsoleAgents(QemuAndroidConsoleAgentFactory());
    if (strcmp("debug", factory) == 0) {
        injectConsoleAgents(AndroidLoggingConsoleFactory());
    }
}
```

Note the second, optional injection: passing `-debug-events` layers in `AndroidLoggingConsoleFactory`, which
wraps the user-event agents with logging. That is the whole reason the factory is overridable — you can
subclass it to substitute or decorate agents without touching the core.

The X-macro that keeps four expansions in sync

```mermaid
flowchart TB
    LIST["ANDROID_CONSOLE_AGENTS_LIST(X)<br/>single source of truth"]
    STRUCT["AndroidConsoleAgents struct fields"]
    GETTER["AndroidConsoleFactory getters"]
    SETTER["injectConsoleAgents setters"]
    ALIST["ANDROID_AGENTS_LIST (glue-side parallel list)"]
    GLUE["QemuAndroidConsoleAgentFactory overrides"]

    LIST -->|"ANDROID_CONSOLE_DEFINE_POINTER"| STRUCT
    LIST -->|"ANDROID_DEFINE_CONSOLE_GETTER"| GETTER
    LIST -->|"ANDROID_CONSOLE_AGENT_SETTER"| SETTER
    ALIST -->|"ANDROID_DEFINE_CONSOLE_GETTER_IMPL"| GLUE
```

### 7.7.2 A parallel pattern: the graphics agents

The same idiom is reused for graphics.
`hardware/google/aemu/host-common/include/host-common/GraphicsAgentFactory.h` defines `GRAPHICS_AGENTS_LIST`
and a `GraphicsAgentFactory` with `injectGraphicsAgents()`, carrying a smaller set
(`QAndroidEmulatorWindowAgent`, `QAndroidDisplayAgent`, `QAndroidRecordScreenAgent`,
`QAndroidMultiDisplayAgent`, `QAndroidVmOperations`). It exists so the gfxstream renderer can reach the host
window and display agents without a dependency on the full console-agent set in `android-emu`. The renderer
lives in `host-common` and below. Recognizing one X-macro factory teaches you both.

## 7.8 VM Lifecycle Through the vm Agent

Most agents control one device. One agent controls the machine itself: `QAndroidVmOperations` (field name
`vm`), declared in `hardware/google/aemu/host-common/include/host-common/vm_operations.h`. It is how
`android-emu` starts, stops, pauses, resets, and snapshots the VM without calling QEMU directly:

```c
// Source: hardware/google/aemu/host-common/include/host-common/vm_operations.h
typedef struct QAndroidVmOperations {
    bool (*vmStop)(void);
    bool (*vmStart)(void);
    void (*vmReset)(void);
    void (*vmShutdown)(void);
    bool (*vmPause)(void);
    bool (*vmResume)(void);
    bool (*vmIsRunning)(void);
    bool (*snapshotSave)(const char* name, void* opaque,
                         LineConsumerCallback errConsumer);
    bool (*snapshotLoad)(const char* name, void* opaque,
                         LineConsumerCallback errConsumer);
    void (*setSnapshotCallbacks)(void* opaque,
                                 const SnapshotCallbacks* callbacks);
    // ... and more (mapUserBackedRam, getVmConfiguration, ...) ...
} QAndroidVmOperations;
```

The QEMU implementation is `external/qemu/android-qemu2-glue/qemu-vm-operations-impl.cpp`. During setup the
glue hands this same `vm` agent to the parts of the system that need to drive the machine.
`external/qemu/android-qemu2-glue/qemu-setup.cpp` retrieves `getConsoleAgents()->vm` and passes it to
`goldfish_address_space_set_vm_operations` and to `androidSnapshot_initialize`. The snapshot subsystem
(covered in its own chapter) reaches QEMU's save/load entirely through this one function table.

The header also documents the shutdown causes (`QemuShutdownCause`). It uses `static_assert` macros to verify
that they match QEMU's own enum values. This is the same defensive technique as for the clock enum in the
Looper. The interface and the implementation are kept honest at compile time.

## 7.9 Process Lifecycle and Initialization Order

Putting the pieces together, the emulator's startup is an ordering problem: each interface must be installed
before anyone uses it. The first steps run in `external/qemu/android-qemu2-glue/main.cpp`; the VMM-side wiring
is triggered from `external/qemu/vl.c` (inside `run_qemu_main`) and then runs in
`external/qemu/android-qemu2-glue/qemu-setup.cpp`.

The very first call is `process_early_setup(argc, argv)`, declared in
`external/qemu/android/android-emu/android/process_setup.h` and implemented in the corresponding `.cpp`. Its
comment notes it is "the first thing emulator calls," which is why it also handles `-wait-for-debugger`. It
initializes sockets, file locks, and libcurl, and sets up logging — all before any threads are launched:

```cpp
// Source: external/qemu/android/android-emu/android/process_setup.cpp
void process_early_setup(int argc, char** argv) {
    // ... handle -wait-for-debugger ...
    android_socket_init();
    filelock_init();
    // libcurl initialization is thread-unsafe, call it first
    curl_init(caBundleFile.c_str());
    android::protobuf::initProtobufLogger();
}
```

Next, `main.cpp` injects the agents — `injectQemuConsoleAgents(factory)` — *before* parsing the command line,
because option parsing already reads through `getConsoleAgents()->settings`. Only after agents exist does it
call `getConsoleAgents()->settings->...` and `emulator_parseCommonCommandLineOptions`.

```cpp
// Source: external/qemu/android-qemu2-glue/main.cpp
process_early_setup(argc, argv);
// ...
injectQemuConsoleAgents(factory);
// settings agent is now usable:
getConsoleAgents()->settings->set_host_emulator_is_headless(false);
```

The VMM-side wiring happens later inside `qemu_android_emulation_early_setup()` in
`external/qemu/android-qemu2-glue/qemu-setup.cpp`, which installs the `Looper`, `VmLock`, pipes, and sync
service in strict order:

```cpp
// Source: external/qemu/android-qemu2-glue/qemu-setup.cpp
qemu_looper_setForThread();
qemu_thread_register_setup_callback(qemu_looper_setForThread);
// ...
VmLock* vmLock = new qemu2::VmLock();
VmLock* prevVmLock = VmLock::set(vmLock);
CHECK(prevVmLock == nullptr) << "Another VmLock was already installed!";
// ...
qemu_android_pipe_init(vmLock);   // pipes need the lock to defer work
qemu_android_sync_init(vmLock);
auto vm = getConsoleAgents()->vm; // the vm-operations agent
androidSnapshot_initialize(vm, getConsoleAgents()->emu);
```

The order shows the dependency chain. First, install a `Looper` for the main thread and register it as the
per-thread setup callback for any future QEMU thread. Second, install the `VmLock` and assert that none
existed before. Then initialize the pipe and sync services. These services need that `VmLock` so their
`DeviceContextRunner`s can defer work. Finally, fetch the `vm` agent and hand it to the snapshot machinery.

Startup ordering of the core interfaces

```mermaid
sequenceDiagram
    participant Main as main.cpp
    participant VL as vl.c / run_qemu_main
    participant Setup as qemu_android_emulation_early_setup
    participant TLoop as Looper / ThreadLooper
    participant Lock as VmLock
    participant Pipe as AndroidPipe / sync
    participant Snap as Snapshot subsystem

    Main->>Main: process_early_setup
    Main->>Main: injectQemuConsoleAgents
    Main->>VL: enter_qemu_main_loop
    VL->>Setup: qemu_android_emulation_early_setup
    Setup->>TLoop: qemu_looper_setForThread
    Setup->>Lock: VmLock::set(new qemu2::VmLock)
    Setup->>Pipe: qemu_android_pipe_init(vmLock)
    Setup->>Snap: androidSnapshot_initialize(vm agent)
```

At teardown, `process_late_teardown()` runs the symmetric cleanup (`curl_cleanup()` and friends). The symmetry
of early-setup / late-teardown bookends the whole process.

## 7.10 Try It

These exercises use a checked-out emulator superproject. Run them from the repository root.

Find every agent interface the console exposes, then the single list that defines them.

```bash
# All agent interface headers
ls external/qemu/android/emu/agents/include/android/emulation/control/*_agent.h

# The one X-macro list that names every console agent
grep -n "ANDROID_CONSOLE_AGENTS_LIST(X)" \
  external/qemu/android/emu/agents/include/android/console.h
sed -n '/define ANDROID_CONSOLE_AGENTS_LIST/,/QAndroidSurfaceAgent/p' \
  external/qemu/android/emu/agents/include/android/console.h
```

Trace the VmLock from interface to QEMU mutex.

```bash
# The injected interface (no-op base class)
grep -n "virtual void lock" \
  hardware/google/aemu/host-common/include/host-common/VmLock.h

# The QEMU implementation: it is the iothread mutex
grep -n "qemu_mutex_lock_iothread\|qemu_mutex_iothread_locked" \
  external/qemu/android-qemu2-glue/emulation/VmLock.cpp
```

See how one agent is implemented end-to-end. Compare the interface struct with the QEMU implementation and
count how many functions take the VM lock.

```bash
# Interface
sed -n '/typedef struct QAndroidBatteryAgent/,/QAndroidBatteryAgent;/p' \
  external/qemu/android/emu/agents/include/android/emulation/control/battery_agent.h

# Implementation + lock usage
grep -c "RecursiveScopedVmLockIfInstance" \
  external/qemu/android-qemu2-glue/qemu-battery-agent-impl.cpp
```

Inspect the startup ordering that installs the Looper, VmLock, and agents.

```bash
grep -n "process_early_setup\|injectQemuConsoleAgents" \
  external/qemu/android-qemu2-glue/main.cpp
grep -n "qemu_looper_setForThread\|VmLock::set\|qemu_android_pipe_init" \
  external/qemu/android-qemu2-glue/qemu-setup.cpp
```

## Summary

- `android-emu` is layered over foundation libraries: `aemu/base` (shared, project-wide utilities under
  `hardware/google/aemu/base/`), `android-emu-base` (legacy `android::base` utilities under
  `external/qemu/android/android-emu-base/`), and `host-common` (the interface contract under
  `hardware/google/aemu/host-common/`). The core deliberately never includes a QEMU header.
- The `Looper` interface in `aemu/base/async/Looper.h` abstracts the event loop. In production it is not the
  standalone `DefaultLooper` but `QemuLooper` (`android-qemu2-glue/base/async/Looper.cpp`). It maps timers to
  QEMU clocks and drains fd-watches from a QEMU bottom-half. `runWithDeadlineMs()` is forbidden, and
  `forceQuit()` becomes a VM shutdown request.
- `ThreadLooper` gives per-thread loopers and `runOnMainLooper()` for marshalling work back to the VM thread.
- `VmLock` (`host-common/VmLock.h`) is an injected interface backed by `qemu_mutex_lock_iothread()`. Four RAII
  helpers (`ScopedVmLock`, `RecursiveScopedVmLock`, `RecursiveScopedVmLockIfInstance`, and `ScopedVmUnlock`)
  serialize access to virtual device state.
- `DeviceContextRunner<T>` builds on `VmLock` to either run an operation immediately (if the lock is held) or
  defer it to the main loop thread. The Android pipe waker uses it via `AndroidPipe::initThreading(vmLock)`.
- The QEMU main loop can block synchronously on the Qt UI thread while holding `VmLock` (`VmLock` -> Qt UI
  thread). Because of that order, Qt UI callers must never acquire `VmLock` directly. Instead, they capture
  state on the UI thread and marshal VM-touching work asynchronously with `ThreadLooper::runOnMainLooper()`
  (as in `location-page.cpp`, `car-cluster-connector.cpp`, and `car.h`).
- Agents are plain-C function-pointer structs (one per capability, e.g. `QAndroidBatteryAgent`,
  `QAndroidVmOperations`) defined in the agents headers and implemented in
  `android-qemu2-glue/qemu-*-agent-impl`. They are the seam that decouples the core from the VMM.
- A single X-macro, `ANDROID_CONSOLE_AGENTS_LIST`, generates the `AndroidConsoleAgents` struct, the factory
  getters, and the injection setters. `injectConsoleAgents()` may be called more than once (repeated calls
  issue a non-fatal warning); `getConsoleAgents()` is fatal before the first injection. The graphics path
  reuses the identical pattern via `GRAPHICS_AGENTS_LIST`.
- Startup ordering is strict. First comes `process_early_setup`. Then comes `injectQemuConsoleAgents` (before
  option parsing). Then comes `qemu_android_emulation_early_setup`. It installs the `Looper`, then the
  `VmLock`, then pipe/sync services, and then hands the `vm` agent to the snapshot subsystem.

### Key Source Files

| File | Purpose |
|------|---------|
| `hardware/google/aemu/base/include/aemu/base/async/Looper.h` | Abstract event-loop interface used throughout the core |
| `external/qemu/android-qemu2-glue/base/async/Looper.cpp` | `QemuLooper` mapping the Looper onto QEMU timers and bottom-halves |
| `hardware/google/aemu/base/include/aemu/base/async/ThreadLooper.h` | Per-thread looper and `runOnMainLooper` rendezvous |
| `hardware/google/aemu/host-common/include/host-common/VmLock.h` | `VmLock` interface and scoped lock helpers |
| `external/qemu/android-qemu2-glue/emulation/VmLock.cpp` | QEMU `VmLock` mapped to the iothread mutex |
| `hardware/google/aemu/host-common/include/host-common/DeviceContextRunner.h` | Defers device operations to the VM-locked main thread |
| `external/qemu/android/emu/agents/include/android/console.h` | `ANDROID_CONSOLE_AGENTS_LIST` X-macro and `getConsoleAgents()` |
| `external/qemu/android/emu/agents/src/android/emulation/control/AndroidAgentFactory.cpp` | `injectConsoleAgents` / `getConsoleAgents` implementation |
| `external/qemu/android-qemu2-glue/qemu-console-factory.cpp` | `QemuAndroidConsoleAgentFactory` filling agents with QEMU impls |
| `external/qemu/android-qemu2-glue/qemu-battery-agent-impl.cpp` | Representative agent implementation with VmLock usage |
| `hardware/google/aemu/host-common/include/host-common/vm_operations.h` | `QAndroidVmOperations` lifecycle/snapshot agent |
| `external/qemu/android-qemu2-glue/qemu-setup.cpp` | Installs Looper, VmLock, pipes, and the vm agent at startup |
| `external/qemu/android/android-emu/android/process_setup.cpp` | `process_early_setup` / `process_late_teardown` process lifecycle |
| `external/qemu/android/android-ui/modules/aemu-ui-qt/src/android/skin/qt/winsys-qt.cpp` | `skin_winsys_run_ui_update` synchronous UI thread dispatch |
| `external/qemu/android/android-ui/modules/aemu-ext-pages/location/src/android/skin/qt/extended-pages/location-page.cpp` | Marshals `gpsSendLoc` onto `ThreadLooper::runOnMainLooper` |
| `external/qemu/android/android-emu/android/car.h` | Documents `VmLock` vs. Qt UI thread marshaling convention |
