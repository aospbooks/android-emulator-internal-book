# Chapter 8: Console and gRPC Control Plane

A running emulator is not a closed box. From the moment it boots, it exposes two out-of-band control surfaces.
Other processes use them to inspect and steer the emulator without going through the guest at all. One is a
line-oriented telnet **console** on TCP port 5554. The other is a modern **gRPC** service that speaks a
protobuf-defined API.

The console is the old, human-typeable interface that has existed since the earliest SDK emulators. You telnet
in, type `help`, and issue commands like `geo fix`, `power capacity`, or `redir add`. Android Studio's
embedded emulator, the `adb` discovery path, and modern automation tooling actually use the gRPC plane. It is
a strongly typed, streaming, authenticated RPC surface backed by the same in-process agents the console
reaches.

This chapter walks both surfaces from the wire down to the agents that ultimately mutate emulator state. Both
are implemented inside the `android-emu` host process; both are wired to the guest through the same
`AndroidConsoleAgents` table. Understanding them shows how anything outside the guest (Studio, a test harness,
`adb`, or a Python script) drives the device.

---

## 8.1 Two Control Surfaces, One Agent Layer

The console and the gRPC service are independent network servers, but they are not independent
implementations. Both reach into the emulator through a single shared structure: the `AndroidConsoleAgents`
table. That table is a struct of pointers, one per subsystem, declared by a list macro in
`external/qemu/android/emu/agents/include/android/console.h`:

```c
// Source: external/qemu/android/emu/agents/include/android/console.h
#define ANDROID_CONSOLE_AGENTS_LIST(X)          \
    X(QAndroidAutomationAgent, automation)      \
    X(QAndroidBatteryAgent, battery)            \
    X(QAndroidClipboardAgent, clipboard)        \
    X(QAndroidCellularAgent, cellular)          \
    X(QAndroidDisplayAgent, display)            \
    ...                                          \
    X(QAndroidVmOperations, vm)                 \
    X(QGrpcAgent, grpc)                         \
    X(QAndroidGlobalVarsAgent, settings)        \
    X(QAndroidSurfaceAgent, surface)
```

The macro expands twice: once to declare the `AndroidConsoleAgents` struct fields, and once inside
`android_console_start` to copy each agent pointer into the console's global state. The gRPC
`EmulatorControllerImpl` is constructed with the very same `const AndroidConsoleAgents*`. So when a console
client types `power capacity 50` and when a gRPC client calls `setBattery`, both ultimately call into
`agents->battery` — the same `QAndroidBatteryAgent` vtable. The control surfaces differ only in transport,
encoding, and authentication; the business logic lives one layer below them.

### 8.1.1 Where the ports come from

The console port is allocated during `android_ports_setup` in
`external/qemu/android/android-emu/android/qemu-setup.cpp`. The default base port is
`ANDROID_CONSOLE_BASEPORT`, defined as `5554` in
`hardware/google/aemu/host-common/include/host-common/constants.h`. The setup loop tries successive even ports
— 5554, 5556, 5558, ... — until it can bind, with the ADB port always at `base_port + 1`:

```cpp
// Source: external/qemu/android/android-emu/android/qemu-setup.cpp
for (; tries > 0; tries--, base_port += 2) {
    /* setup first redirection for ADB, the Android Debug Bridge */
    adb_port = base_port + 1;
    if (!setup_console_and_adb_ports(base_port, adb_port, legacy_adb, agents)) {
        continue;
    }
    ...
}
```

That is why the first emulator answers on console port 5554 and ADB 5555, and the second on 5556/5557, and so
on. It is also why the AVD shows up to `adb` as `emulator-5554`. The gRPC port is computed separately in
`qemu_setup_grpc` (`external/qemu/android-qemu2-glue/qemu-setup.cpp`) as `android_serial_number_port + 3000`,
scanning a 1000-port range until one binds. None of these ports is fixed; clients discover the actual numbers
from a registration file, covered in section 8.8.

### 8.1.2 The two planes at a glance

The diagram below shows the two control surfaces and how they converge on the agent layer that talks to QEMU
and the guest.

```mermaid
flowchart TB
    subgraph CLIENTS["External clients"]
        TELNET["telnet / nc<br/>(human or script)"]
        STUDIO["Android Studio<br/>(embedded emulator)"]
        PY["gRPC client<br/>(Python/Go/Java)"]
    end

    subgraph HOST["android-emu host process"]
        CONSOLE["Telnet console server<br/>console.cpp : port 5554"]
        GRPC["gRPC server<br/>EmulatorController : port ~8554"]
        AGENTS["AndroidConsoleAgents table<br/>(battery, vm, sensors, ...)"]
    end

    subgraph LOWER["QEMU + guest"]
        QEMU["QEMU device model"]
        GUEST["Android guest"]
    end

    TELNET -->|"line commands"| CONSOLE
    STUDIO -->|"protobuf RPC"| GRPC
    PY -->|"protobuf RPC"| GRPC
    CONSOLE --> AGENTS
    GRPC --> AGENTS
    AGENTS --> QEMU
    QEMU --> GUEST
```

*Figure 8-1: Console and gRPC converging on the shared agent layer*

---

## 8.2 The Telnet Console: Server and Read Loop

The console is a plain TCP server bound to the loopback interface only. `android_console_start` in
`external/qemu/android/android-emu/android/console.cpp` opens both an IPv4 and an IPv6 loopback listener and
registers each with the emulator's `LoopIo` event loop:

```cpp
// Source: external/qemu/android/android-emu/android/console.cpp
Socket fd4 = socket_loopback4_server(control_port, SOCKET_STREAM);
Socket fd6 = socket_loopback6_server(control_port, SOCKET_STREAM);
if (fd4 < 0 && fd6 < 0) {
    perror("bind");
    return -1;
}
global->looper = looper_getForThread();
```

Binding to `socket_loopback4_server` / `socket_loopback6_server` rather than a wildcard address is the
console's first line of defense. A remote machine cannot reach port 5554 at all. Only processes on the same
host can. Each accepted connection becomes a `ControlClientRec` — a small struct holding the socket, a
4096-byte line buffer, and a pointer into the current command table:

```cpp
// Source: external/qemu/android/android-emu/android/console.cpp
typedef struct ControlClientRec_ {
    struct ControlClientRec_* next; /* next client in list           */
    Socket sock;                    /* socket used for communication */
    LoopIo* loopIo;
    ControlGlobal global;
    char finished;
    char buff[4096];
    int buff_len;
    CommandDef commands;
} ControlClientRec;
```

The console is fully event-driven and single-threaded. There is no per-client thread; instead,
`control_client_read` is registered as a `LoopIo` read callback. Bytes arrive, are fed one at a time into
`control_client_read_byte`, and when a newline is seen the accumulated line is dispatched by
`control_client_do_command`. That dispatcher runs on the same main looper as the rest of the emulator. This is
why console commands that must touch QEMU state are safe to call agent methods directly.

### 8.2.1 The OK / KO protocol

The console wire protocol is deliberately trivial and human-friendly. Every command either succeeds or fails.
On success, the handler returns 0 and the dispatcher writes `OK`, possibly after the command's own output. On
failure, the console writes a line that begins with `KO:` and a reason. The relevant dispatch logic:

```cpp
// Source: external/qemu/android/android-emu/android/console.cpp
if (cmd->handler) {
    ...
    if (!cmd->handler(client, args)) {
        control_write(client, "OK\r\n");
    }
    break;
}
```

A `KO:` prefix is the universal failure signal a script can grep for. Before a command is even looked up, the
dispatcher runs two cheap security checks. It rejects anything that looks like an HTTP request line. It also
rejects anything that is not valid UTF-8. In both cases it closes the connection. This stops a browser or a
port scanner that stumbles onto port 5554 from being parsed as console input:

```cpp
// Source: external/qemu/android/android-emu/android/console.cpp
if (android_http_is_request_line(line, line_len)) {
    control_write(client, "KO: Forbidden HTTP request. Aborting\r\n");
    do_quit(client, NULL);
    return;
} else if (!android_utf8_is_valid(line, line_len)) {
    control_write(client, "KO: Forbidden binary request. Aborting\r\n");
    do_quit(client, NULL);
    return;
}
```

---

## 8.3 Console Command Tables

Commands are not parsed ad hoc; they are described by static tables of `CommandDefRec`. Each entry pairs a
pipe-separated set of names, a one-line abstract, and an optional long description. It also holds either a
handler function or a pointer to a sub-command table:

```cpp
// Source: external/qemu/android/android-emu/android/console.cpp
typedef struct CommandDefRec_ {
    const char* names;
    const char* abstract;
    const char* description;
    void (*descriptor)(ControlClient client);
    int (*handler)(ControlClient client, char* args);
    CommandDef subcommands; /* if handler is NULL */
} CommandDefRec;
```

`find_command` walks a table, splitting each `names` field on `|` so that `help|h|?` matches `help`, `h`, or
`?`. When a matched entry has no handler but does have a `subcommands` table, the dispatcher consumes the next
token and recurses. This is how `geo fix`, `power capacity`, `redir add tcp:...`, and `sms send` are
structured as nested tables. The top-level `main_commands` table aggregates per-subsystem tables such as
`network_commands`, `redir_commands`, `power_commands`, `geo_commands`, `sensor_commands`,
`snapshot_commands`, and `event_commands`, each defined next to its handlers.

A representative leaf handler reads or writes through an agent and writes a reply. For example
`do_avd_grpc_port` reaches the gRPC agent to report the live gRPC port — the bridge between the two control
planes:

```cpp
// Source: external/qemu/android/android-emu/android/console.cpp
do_avd_grpc_port(ControlClient client, char* args) {
    int active = client->global->grpc_agent->active_port();
    if (active < 0) {
        control_write(client, "KO: No active gRPC service\n");
        return -1;
    }
    control_write(client, "%d\n", active);
    return 0;
}
```

The `kill` command (`do_kill`) is the bluntest: it stops any active screen recording, prints a farewell, and
tears the process down. On headless ARM hosts that support snapshot save, it sends `SIGINT` to itself
(`kill(getpid(), SIGINT)`), so a graceful quickboot save can run first. Otherwise it routes through the
UI/libui agent's `requestExit`. (On Windows the snapshot-save path uses `requestExit` instead of `SIGINT`.)

### 8.3.1 Command dispatch flow

The diagram traces a single line of console input from socket bytes to an agent call.

```mermaid
flowchart TB
    READ["control_client_read<br/>(LoopIo callback)"]
    BYTE["control_client_read_byte<br/>accumulate until newline"]
    DO["control_client_do_command"]
    SEC{"HTTP or non-UTF8?"}
    KOSEC["write KO, close"]
    FIND["find_command<br/>split names on pipe"]
    HASH{"handler set?"}
    SUB["descend into<br/>subcommands table"]
    CALL["call handler -> agent"]
    OK["write OK or KO"]

    READ --> BYTE --> DO --> SEC
    SEC -->|yes| KOSEC
    SEC -->|no| FIND --> HASH
    HASH -->|no| SUB --> FIND
    HASH -->|yes| CALL --> OK
```

*Figure 8-2: Console line dispatch and sub-command recursion*

---

## 8.4 Console Authentication and the Auth Token

By default the console requires authentication. When a client connects, `control_global_accept` checks
`android_console_auth_get_status()` and branches on three states: disabled, required, or error. In the common
"required" case it sends a banner and arms the client with the **pre-auth** command table:

```cpp
// Source: external/qemu/android/android-emu/android/console.cpp
case CONSOLE_AUTH_STATUS_REQUIRED:
    control_write(client, "Android Console: Authentication required\r\n");
    control_write(client, "Android Console: type 'auth <auth_token>' to "
                          "authenticate\r\n");
    control_write(client, "Android Console: you can find your <auth_token> "
                          "in \r\n'");
    control_write(client, emulator_console_auth_token_path);
    control_write(client, "'\r\nOK\r\n");
    break;
```

The pre-auth table, `main_commands_preauth`, intentionally exposes almost nothing. It holds `help`,
`help-verbose`, `ping`, `quit`, the `auth` command itself, and a tiny `avd` sub-table with only `name` and
`grpc`. Those two read-only `avd` queries are special-cased so that older Android Studio versions can read the
AVD name and gRPC port before authenticating:

```cpp
// Source: external/qemu/android/android-emu/android/console.cpp
extern const CommandDefRec main_commands_preauth[] = {
        HELP_BASIC_COMMAND,
        HELP_VERBOSE_COMMAND,
        PING_COMMAND,
        AVD_COMMAND(vm_commands_preauth),
        {"auth", "user authentication for the emulator console",
         "use 'auth <auth_token>' to get extended console functionality\r\n",
         NULL, do_auth, NULL},
        QUIT_COMMAND,
        {NULL, NULL, NULL, NULL, NULL, NULL}};
```

### 8.4.1 The auth token file

The token itself lives in `~/.emulator_console_auth_token`. The logic in
`external/qemu/android/emu/telnet/auth/src/android/console_auth.cpp` creates it on first use, generating 96
bits of random data and base64-encoding it. The file is created with mode `0600`, which is readable and
writable only by the owning user. The creation is atomic with `O_CREAT | O_EXCL`, so a concurrent emulator
cannot race it:

```cpp
// Source: external/qemu/android/emu/telnet/auth/src/android/console_auth.cpp
const mode_t user_read_only = 0600;
ScopedFd fd(HANDLE_EINTR(android_open(
        path.c_str(), O_CREAT | O_EXCL | O_WRONLY | O_TRUNC | O_BINARY,
        user_read_only)));
```

If the file already exists, it is read back and trimmed; the contents become the expected token. Three status
values flow out of this. A file that cannot be created *and* cannot be read yields `CONSOLE_AUTH_STATUS_ERROR`
(the console is disabled entirely). An example is a permission error on the containing directory.

On a normal system a missing file is simply created fresh with a random token on first use, yielding
`CONSOLE_AUTH_STATUS_REQUIRED`. An empty token string yields `CONSOLE_AUTH_STATUS_DISABLED` (no auth
required), and any non-empty token yields `CONSOLE_AUTH_STATUS_REQUIRED`. Emptying the file is the supported
way to turn console auth off.

### 8.4.2 Constant-time comparison

The `do_auth` handler compares the supplied token against the file's token, then swaps the client onto the
full `main_commands` table on success. The comparison is deliberately constant-time to blunt timing attacks.
`const_time_strcmp` always inspects every byte rather than returning early on the first mismatch. So an
attacker cannot learn how many leading characters were correct:

```cpp
// Source: external/qemu/android/android-emu/android/console.cpp
size_t token = strlen(auth_token) + 1;
size_t args_len = strlen(args) + 1;
char* auth = (char*)calloc(token, 1);
memcpy(auth, args, token <= args_len ? token : args_len);
if (0 != const_time_strcmp(auth_token, auth, token)) {
    ...
    control_write(client, "KO: authentication token does not match "
                          "~/.emulator_console_auth_token\r\n");
    return -1;
}
...
client->commands = main_commands;
```

The diagram below shows the state of a console client across the authentication boundary.

```mermaid
stateDiagram-v2
    [*] --> Connected
    Connected --> PreAuth : auth required
    Connected --> FullAccess : auth disabled, empty token
    Connected --> [*] : auth error, token unreadable
    PreAuth --> PreAuth : help, ping, avd name, avd grpc
    PreAuth --> FullAccess : auth token matches
    PreAuth --> PreAuth : auth token mismatch, write KO
    FullAccess --> [*] : quit or kill
```

*Figure 8-3: Console authentication state machine*

---

## 8.5 The gRPC Plane: the EmulatorController Service

The modern control surface is a gRPC service defined in
`hardware/google/aemu/protos/services/emulator-controller/emulator_controller.proto`. The `EmulatorController`
service is the workhorse — roughly fifty RPCs covering sensors, battery, GPS, clipboard, input injection,
screenshots, audio, logcat, VM state, and display configuration. Its naming follows a documented convention
encoded in the proto's own comments:

```proto
// Source: hardware/google/aemu/protos/services/emulator-controller/emulator_controller.proto
// streamXXX --> streams values XXX (usually for emulator lifetime).
// getXXX    --> gets a single value XXX
// setXXX    --> sets a single value XXX, does not returning state ...
// sendXXX   --> send a single event XXX, possibly returning state information.
service EmulatorController {
    rpc setBattery(BatteryState) returns (google.protobuf.Empty) {}
    rpc getBattery(google.protobuf.Empty) returns (BatteryState) {}
    rpc getStatus(google.protobuf.Empty) returns (EmulatorStatus) {}
    rpc getScreenshot(ImageFormat) returns (Image) {}
    rpc streamScreenshot(ImageFormat) returns (stream Image) {}
    rpc setVmState(VmRunState) returns (google.protobuf.Empty) {}
    rpc streamInputEvent(stream InputEvent) returns (google.protobuf.Empty) {}
    ...
}
```

The four RPC shapes map directly to gRPC streaming modes. The `get`/`set`/`send` RPCs are unary. A `stream*`
RPC that returns a `stream` is server-streaming (the emulator pushes values as they change). Input injection
RPCs such as `streamInputEvent` and `injectWheel` take a `stream` parameter for client-streaming.

A header comment also warns maintainers about two rules. Adding or removing an RPC requires an update to the
metrics SQL via `external/qemu/android/scripts/gen-grpc-sql.py`. Deleted methods must be logged with a removal
date. The API is versioned by social contract, because the proto itself is `proto3` with no explicit version
field.

### 8.5.1 The server implementation maps RPCs to agents

The C++ side is `EmulatorControllerImpl` in
`external/qemu/android/android-grpc/services/emulator-controller/server/src/android/emulation/control/EmulatorService.cpp`.
It subclasses the generated `EmulatorController::Service`, layering in callback-based reactors for the
streaming RPCs through gRPC's `WithCallbackMethod_*` mixins. The constructor takes the shared agent table and
a clutch of input-event senders:

```cpp
// Source: .../emulator-controller/server/src/android/emulation/control/EmulatorService.cpp
class EmulatorControllerImpl final
    : public EmulatorController::WithCallbackMethod_streamLogcat<
              EmulatorController::WithCallbackMethod_streamClipboard<
                      ...
                      EmulatorController::Service>> {
public:
    EmulatorControllerImpl(const AndroidConsoleAgents* agents)
        : mAgents(agents), mKeyEventSender(agents), ... {}
```

Each unary RPC is a thin translation. It deserializes the protobuf, hops to the main looper if it must touch
QEMU state, calls the agent, and fills the reply. `setBattery` is typical. Note the `runOnMainLooper` thread
hop. It is needed because gRPC handlers run on gRPC's own thread pool, not the emulator main thread:

```cpp
// Source: .../emulator-controller/server/src/android/emulation/control/EmulatorService.cpp
Status setBattery(ServerContext* context, const BatteryState* requestPtr,
                  ::google::protobuf::Empty* reply) override {
    auto agent = mAgents->battery;
    BatteryState request = *requestPtr;  // copy out of the request
    android::base::ThreadLooper::runOnMainLooper([agent, request]() {
        agent->setHasBattery(request.hasbattery());
        agent->setIsCharging(request.status() == BatteryState::CHARGING);
        agent->setChargeLevel(request.chargelevel());
        ...
    });
    return Status::OK;
}
```

This is the same `agents->battery` the console's `power` commands use; the gRPC layer just supplies a typed,
structured front door. RPCs that must read state synchronously use `runOnMainLooperAndWaitForCompletion`
instead so the reply is fully populated before the handler returns.

Because gRPC worker threads and the Qt UI thread run concurrently with the QEMU main loop, lock ordering
requires care. The QEMU main loop holds `VmLock` (the Big QEMU Lock) and can block on synchronous UI
dispatches. If the Qt UI thread or a gRPC worker acquires `VmLock` directly while the main loop waits on that
thread, the emulator deadlocks.

Two rules prevent that inversion. First, `EmulatorService` and UI pages (`LocationPage`, `CarDataPage`,
`CarRotaryPage`, and `CarClusterConnector` teardown) marshal calls onto the QEMU main looper. They use
`ThreadLooper::runOnMainLooper` or `runOnMainLooperAndWaitForCompletion` for telephony, physical-model, GPS,
and Car updates.

Second, shared C subsystems called from non-main threads (`gps.cpp`, `car.cpp`, `car-cluster.cpp`,
`android_qemud_client.cpp`, and `android_qemud_service.cpp`) acquire `RecursiveScopedVmLockIfInstance` before
internal locks or QEMUD writes. That helper skips locking before QEMU registers `VmLock` during startup. For
audio state, `is_real_audio_allowed()` and `allow_real_audio()` use atomics so the UI never takes `VmLock`.
Likewise, `AudioProducer` and `VideoProducer` avoid waiting under `VmLock` across worker thread startup and
teardown.

### 8.5.2 getStatus assembles a snapshot of the device

`getStatus` is a good window into how much the gRPC plane exposes. It reads the VM configuration through
`agents->vm->getVmConfiguration`. It asks the boot tracker whether the guest finished booting. It pulls the
guest heartbeat counter, the process uptime, the build version string, and the QEMU hardware config map. Then
it folds in a `BugreportInfo` for Android version and hypervisor details:

```cpp
// Source: .../emulator-controller/server/src/android/emulation/control/EmulatorService.cpp
Status getStatus(ServerContext* context, const Empty* request,
                 EmulatorStatus* reply) override {
    ::VmConfiguration config;
    mAgents->vm->getVmConfiguration(&config);
    reply->mutable_vmconfig()->set_numberofcpucores(config.numberOfCpuCores);
    reply->mutable_vmconfig()->set_ramsizebytes(config.ramSizeBytes);
    reply->set_booted(bootCompleted());
    reply->set_heartbeat(get_guest_heart_beat_count());
    reply->set_uptime(System::get()->getProcessTimes().wallClockMs);
    ...
    return Status::OK;
}
```

The `EmulatorStatus` message carries `booted`, `uptime`, a `heartbeat` counter, the `VmConfiguration`, and
`guestConfig`/`platformConfig` string maps. It also defines `EmulatorVariant` (`QEMU2 = 0`, `QEMU = 1`) on
`variant`. Android Studio uses that field to distinguish classic QEMU2 builds from modern upstream QEMU
builds. Studio polls `getStatus` to decide when an embedded device is ready and to display device metadata.

For clients that query structured capabilities instead of raw config maps,
`hardware/google/aemu/protos/services_v2/capabilities_service.proto` defines `DeviceCapabilities`. Its
optional `XrCapabilities` sub-message (`xr`) advertises spatial input, viewport navigation, passthrough,
virtual environments, stepped `dimming_levels`, and hand gestures via `XrFeature`. Non-XR devices omit it.

```mermaid
sequenceDiagram
    participant C as gRPC client
    participant S as gRPC server thread
    participant I as EmulatorControllerImpl
    participant L as Emulator main looper
    participant A as QAndroidBatteryAgent
    C->>S: getBattery(Empty)
    S->>I: getBattery handler
    I->>L: runOnMainLooperAndWaitForCompletion(lambda)
    L->>A: hasBattery, chargeLevel, status, ...
    A-->>L: fills reply fields
    L-->>I: completed
    I-->>S: Status::OK
    S-->>C: BatteryState reply
```

*Figure 8-4: A unary gRPC call from client to agent and back*

### 8.5.3 Virtual scene animation, GPS signal, and display power mode

`EmulatorController` exposes several controls and event streams beyond basic input and device metadata.

- **Virtual scene animation state:** `setAnimationState(SetAnimationStateRequest)`,
  `getAnimationState(AnimationStateTarget)`, and `streamAnimationState(AnimationStateTarget)` control and
  observe virtual scene playback. `AnimationState` carries `state` (`STATE_UNKNOWN`, `STATE_PAUSED`,
  `STATE_PLAYING`), `playback_speed`, `playback_position_ms`, and an output-only `duration_ms`.
  `AnimationStateStream`
  (`external/qemu/android/android-grpc/services/emulator-controller/server/src/android/emulation/control/camera/AnimationStateStream.h`)
  bridges these RPCs to `QAndroidVirtualSceneAgent`. It uses sequence-ordered `subscribeAnimationInfo()` and
  `unsubscribeAnimationInfo()` callbacks so streams deliver initial state atomically and emit updates in
  order.
- **GPS signal toggle:** `GpsState` includes `optional bool signal_enabled = 8`. When `signal_enabled` is
  present, `EmulatorControllerImpl::setGps` calls `agent->gpsSetGpsSignal` before sending the location fix,
  and `getGps` reads `agent->gpsGetGpsSignal` back into the reply when supported.
- **Display power mode notifications:** `Notification` includes
  `DisplayPowerModeNotification displayPowerMode`, carrying `display` and `power_mode` (`OFF`, `DOZE`, `ON`,
  `DOZE_SUSPEND`, `ON_SUSPEND`). `NotificationStream`
  (`external/qemu/android/android-grpc/services/emulator-controller/server/src/android/emulation/control/notifications/NotificationStream.cpp`)
  reads initial per-display modes at stream open and subscribes to
  `mAgents->multi_display->getDisplayPowerModeEventListener()` to push `DisplayPowerModeChangeEvent` updates.

---

## 8.6 Bootstrapping and Registering gRPC Services

The whole gRPC stack is stood up in `qemu_setup_grpc` (`external/qemu/android-qemu2-glue/qemu-setup.cpp`).
That function gathers service factories and hands them to a fluent `EmulatorControllerService::Builder`. The
list holds the emulator controller, waterfall (ADB-over-gRPC), snapshot, UI controller, stats, modem, car,
sensor, bluetooth, virtual scene, and AVD services. When built with `ANDROID_WEBRTC`, it also adds WebRTC
services:

```cpp
// Source: external/qemu/android-qemu2-glue/qemu-setup.cpp
auto emulator = android::emulation::control::getEmulatorController(getConsoleAgents());
...
auto builder = EmulatorControllerService::Builder()
        .withConsoleAgents(getConsoleAgents())
        .withPortRange(grpc_start, grpc_end)
        .withCertAndKey(... grpc_tls_cer, ... grpc_tls_key, ... grpc_tls_ca)
        .withAllowList(... grpc_allowlist)
        .withAddress(address)
        .withService(emulator)
        .withService(h2o)
        .withService(snapshot)
        .withSecureService(adb)
        .withService(bluetooth);
```

Note the distinction between `withService` and `withSecureService`. The service registered with
`withSecureService` is the separate `adb` service, not waterfall. It is `getAdbService`, the `Adb::Service`
that hands out the ADB private key. The `Builder::build` step only registers it when TLS with
client-certificate validation is active. The waterfall transport (`h2o = getWaterfallService(...)`) is
registered with the ordinary `withService` and is not gated on TLS; everything else likewise registers
unconditionally.

The incubating `ScreenRecording` gRPC server is no longer hosted here. Its `StartRecording` RPC passed a
client-supplied file path straight to `avio_open()`. Any client on an unprotected `-grpc <port>` endpoint
could therefore create or truncate arbitrary host files. Callers record through the console `screenrecord`
command instead, though `SimpleScreenRecordingClient` and `screen_recording_service.proto` remain in tree for
existing client code and tests.

`Builder::build` in
`external/qemu/android/android-grpc/services-stack/src/android/emulation/control/GrpcServices.cpp` is where
the gRPC `ServerBuilder` is finally assembled. It picks credentials, attaches an auth metadata processor when
a token or JWT path was configured, registers every service, installs interceptors, and calls `BuildAndStart`:

```cpp
// Source: .../services-stack/src/android/emulation/control/GrpcServices.cpp
ServerBuilder builder;
builder.AddListeningPort(server_address, mCredentials);
for (auto service : mServices) {
    builder.RegisterService(service.get());
}
if (mSecurity == Security::Tls && mCaCerts) {
    for (auto service : mSecureServices) {
        builder.RegisterService(service.get());
    }
}
builder.experimental().SetInterceptorCreators(std::move(creators));
auto service = builder.BuildAndStart();
```

### 8.6.1 Interceptors

The interceptor creators installed here cross-cut every RPC. There are four, all under
`external/qemu/android/android-grpc/interceptors/`:

- **LoggingInterceptor** (`StdOutLoggingInterceptorFactory`), enabled with verbose gRPC logging, prints each
  call.
- **BreadcrumbInterceptor** records call breadcrumbs for crash reports.
- **MetricsInterceptor** feeds the metrics pipeline (the same one `gen-grpc-sql.py` generates schema for,
  alongside `studio_stats.proto` and `external/qemu/android/emu/metrics/protos/model_registry.proto` for
  telemetry model enums).
- **IdleInterceptor**, installed only when `-idle-grpc-timeout` is set, terminates the emulator when no gRPC
  activity occurs within the timeout — useful for ephemeral CI devices.

These run for every method on every registered service, so logging, metrics, and idle-shutdown are uniform
across the API.

```mermaid
flowchart TB
    SVC["Service factories<br/>(emulator, snapshot, adb, ...)"]
    BLD["EmulatorControllerService::Builder"]
    CRED{"credentials?"}
    LOCAL["LocalServerCredentials<br/>(localhost only)"]
    TLS["SslServerCredentials<br/>(TLS + client cert)"]
    AUTH["SetAuthMetadataProcessor<br/>(AnyTokenAuth)"]
    REG["RegisterService for each<br/>+ secure services if TLS"]
    INT["SetInterceptorCreators<br/>(logging, metrics, breadcrumb, idle)"]
    START["BuildAndStart -> live server"]

    SVC --> BLD --> CRED
    CRED -->|"token/jwt, no tls"| LOCAL
    CRED -->|"tls cert+key"| TLS
    CRED -->|"no token or jwt"| REG
    LOCAL --> AUTH
    TLS --> AUTH
    AUTH --> REG --> INT --> START
```

*Figure 8-5: GRPC server assembly in Builder::build*

### 8.6.2 CarService, QEMUD ready hooks, and multiple listeners

The incubating `CarService`
(`external/qemu/android/android-grpc/services/incubating/car/server/src/android/emulation/control/incubating/CarService.cpp`)
bridges gRPC `sendCarEvent` / `sendCarEvents` / `receiveCarEvents` streams to the guest Vehicle HAL over the
`qemud:car` channel using messages defined in
`hardware/google/aemu/protos/services/incubating/car/VehicleHalProto.proto`.

Previously, `HwCar` (`external/qemu/android/android-emu/android/car.h` and `car.cpp`) held only one
`car_callback_t` pointer. When the Qt UI (`CarDataPage`) registered its callback, it overwrote `CarService`'s
callback and cut off gRPC listeners. `HwCar` now maintains a vector of listeners via `register_car_callback`
and `unregister_car_callback` on `QCarDataAgent`
(`external/qemu/android/emu/agents/include/android/emulation/control/car_data_agent.h`), so both UI pages and
gRPC subscribers receive guest VHAL updates.

Two lifecycle additions support clean VHAL handshakes:

- **QEMUD ready callback:** `qemud_client_set_ready_callback`
  (`external/qemu/android/emu/hardware/include/android/emulation/android_qemud.h`) defers `_hwCarClient_ready`
  until the pipe or serial transport (and any snapshot state load) is fully bound. `car.cpp` also exposes
  `register_car_connection_callback` / `unregister_car_connection_callback` and `register_car_send_callback` /
  `unregister_car_send_callback` on `QCarDataAgent`.
- **Initial VHAL state on subscribe:** `CarService` delegates stream management to `CarVhalEventBridge`
  (`CarVhalEventBridge.h`). When a subscriber opens `receiveCarEvents` (or once the guest VHAL connects), the
  bridge requests `GET_CONFIG_ALL_CMD` and `GET_PROPERTY_ALL_CMD`. It orders `GET_CONFIG_ALL_RESP` and
  `GET_PROPERTY_ALL_RESP` ahead of incremental updates on that stream without re-emitting snapshots to
  existing subscribers.

---

## 8.7 gRPC Authentication: Tokens, JWTs, and the Allow List

The gRPC plane has a richer security model than the console. Three layers stack: transport credentials, a
token check, and a per-method allow list.

By default, when the user does not pass an explicit `-grpc <port>` flag, `qemu_setup_grpc` enables both a
random bearer token and JWT authentication. The token is 64 bytes from `generateToken`, recorded in the
discovery file under `grpc.token`:

```cpp
// Source: external/qemu/android-qemu2-glue/qemu-setup.cpp
bool useToken = !has_grpc_flag ||
        getConsoleAgents()->settings->android_cmdLineOptions()->grpc_use_token;
if (useToken) {
    auto token = generateToken(of64Bytes);
    builder.withAuthToken(token);
    props["grpc.token"] = token;
}
```

If a token or JWK path is requested but TLS is *not* configured, `Builder::build` refuses to open the port to
the network. It silently rebinds to `[::1]` with `LocalServerCredentials`, so an unencrypted bearer token is
never exposed off the loopback interface:

```cpp
// Source: .../services-stack/src/android/emulation/control/GrpcServices.cpp
if (mSecurity == Security::Insecure) {
    mBindAddress = "[::1]";
    mCredentials = LocalServerCredentials(LOCAL_TCP);
    mSecurity = Security::Local;
    LOG(WARNING) << "Token/JWT auth requested without tls, restricting "
                    "access to localhost.";
}
```

### 8.7.1 The AnyTokenAuth processor

When auth is active, the builder constructs an `AnyTokenAuth` and installs it via `SetAuthMetadataProcessor`.
It is a composite that succeeds if *any* of its child validators accepts the credential. For a static token it
adds a `StaticTokenAuth` issued as `android-studio`; for JWTs it adds a `JwtTokenAuth` watching a key
directory:

```cpp
// Source: .../services-stack/src/android/emulation/control/GrpcServices.cpp
auto anyauth = std::vector<std::unique_ptr<BasicTokenAuth>>();
if (!mAuthToken.empty()) {
    anyauth.emplace_back(std::make_unique<StaticTokenAuth>(
            mAuthToken, "android-studio", allowList.get()));
}
if (!mJwkPath.empty()) {
    anyauth.emplace_back(std::make_unique<JwtTokenAuth>(
            mJwkPath, mJwkLoadedPath, allowList.get()));
}
mCredentials->SetAuthMetadataProcessor(std::make_shared<AnyTokenAuth>(
        std::move(anyauth), allowList.get()));
```

Every validator derives from `BasicTokenAuth`
(`external/qemu/android/android-grpc/security/include/android/emulation/control/secure/BasicTokenAuth.h`). Its
`Process` method reads the gRPC `:path` pseudo-header to learn which method is being invoked. It asks the
allow list whether that path even requires authentication. Only then does it extract and check the
`authorization: Bearer <token>` header:

```cpp
// Source: .../security/src/android/emulation/control/secure/BasicTokenAuth.cpp
std::string_view uri(path->second.data(), path->second.length());
// First lets see if we even need to validate this uri.
if (!allowList()->requiresAuthentication(uri)) {
    return grpc::Status::OK;
}
auto header = auth_metadata.find(mHeader);
if (header == auth_metadata.end()) {
    return ConvertAbseilStatusToGrpcStatus(
            AuthErrorFactory::authErrorMissingHeader(mHeader));
}
```

`StaticTokenAuth::canHandleToken` compares the presented token against `"Bearer " + token`. `isTokenValid`
then also consults `allowList()->isRed(issuer, path)`. So even a valid token cannot reach a method the allow
list forbids for that issuer.

### 8.7.2 The allow list

The allow list
(`external/qemu/android/android-grpc/security/src/android/emulation/control/secure/emulator_access.json`) is
JSON describing three categories: `unprotected` regexes that need no token at all, and per-issuer `allowed`
and `protected` method lists. Its own header comment spells out the contract. Methods not on either list are
*always* rejected. `protected` methods are reachable only when the JWT's `aud` claim names that method. The
default ships `android-studio` with broad access to `EmulatorController` and `UiController` and warns that
removing that entry breaks the embedded emulator. A custom file can be supplied with `-grpc-allowlist`.

### 8.7.3 JWT discovery directory

For JWT auth the emulator does not hold a shared secret. Instead `qemu_setup_grpc` creates a private
per-process directory under the discovery root and tells the builder to watch it:

```cpp
// Source: external/qemu/android-qemu2-glue/qemu-setup.cpp
auto jwkDir = android::base::pj(
        {android::ConfigDirs::getDiscoveryDirectory(),
         std::to_string(System::get()->getCurrentProcessId()),
         "jwks", android::base::Uuid::generate().toString()});
auto jwkLoadedFile = android::base::pj(jwkDir, "active.jwk");
path_mkdir_if_needed(jwkDir.c_str(), 0700);
builder.withJwtAuthDiscoveryDir(jwkDir, jwkLoadedFile);
```

`JwtTokenAuth` (backed by Tink and a `JwkDirectoryObserver`) loads any `.jwk` public key dropped into that
directory. A client that wants access generates a keypair and drops the public JWK in the directory. Then it
signs short-lived JWTs whose `iss` is on the allow list and whose `exp` is unexpired. A trusted local process
can therefore mint its own credentials without the emulator ever handing out a long-lived secret.

```mermaid
flowchart TB
    REQ["Incoming RPC with :path"]
    NEEDAUTH{"path requires<br/>authentication?"}
    OKFREE["allow, Status OK"]
    HDR{"authorization<br/>header present?"}
    KOHDR["reject, missing header"]
    HANDLE{"any validator<br/>can handle token?"}
    KOTOK["reject, no validator"]
    VALID{"token valid and<br/>not red on allow list?"}
    KORED["reject, not allowed"]
    OKAUTH["allow, dispatch RPC"]

    REQ --> NEEDAUTH
    NEEDAUTH -->|no| OKFREE
    NEEDAUTH -->|yes| HDR
    HDR -->|no| KOHDR
    HDR -->|yes| HANDLE
    HANDLE -->|no| KOTOK
    HANDLE -->|yes| VALID
    VALID -->|no| KORED
    VALID -->|yes| OKAUTH
```

*Figure 8-6: GRPC request authorization decision*

---

## 8.8 Discovery: How Clients Find a Running Emulator

Neither the console port (5554, 5556, ...) nor the gRPC port (in a 1000-wide range) is fixed, so clients
cannot hardcode them. The emulator advertises itself by writing a per-process `.ini` file into a well-known
discovery directory. `EmulatorAdvertisement`
(`external/qemu/android/emu/studio-config/src/android/emulation/control/EmulatorAdvertisement.cpp`) writes one
key/value line per property:

```cpp
// Source: .../studio-config/src/android/emulation/control/EmulatorAdvertisement.cpp
static const char* location_format = "pid_%d.ini";
...
auto shareFile = std::ofstream(PathUtils::asUnicodePath(pidFile.data()).c_str());
for (const auto& elem : mStudioConfig) {
    shareFile << elem.first << "=" << elem.second << "\n";
}
```

The properties written by `qemu_setup_grpc` include `port.serial`, `port.adb`, `avd.name`, `avd.id`,
`grpc.port`, `grpc.token`, `grpc.allowlist`, and any TLS certificate paths. The file is named `pid_<pid>.ini`.
On POSIX it is chmod'd to set the sticky bit (`S_ISVTX`) plus owner read/write only. So it survives
temp-directory garbage collection but stays private to the user.

The discovery directory resolves under the user's local config root via `ConfigDirs::getDiscoveryDirectory`
(`external/qemu/android/emu/files/src/android/emulation/ConfigDirs.cpp`), which lands at `.../avd/running` and
is created with mode `0700`. A client (Studio, `adb`, or a script) lists that directory, parses each
`pid_*.ini`, and reads the ports and token it needs. The same `EmulatorAdvertisement::garbageCollect` path
uses a `PidChecker` to delete stale files left by emulators that crashed.

This is the missing link between the two control planes. A console client that has authenticated can run
`avd grpc` to print the live gRPC port. Any client can instead read `grpc.port` and `grpc.token` straight from
the discovery file. That is exactly how Android Studio attaches to an embedded emulator. It reads the file,
dials the gRPC port, and presents the bearer token.

```mermaid
flowchart LR
    subgraph EMU["Emulator process"]
        SETUP["qemu_setup_grpc<br/>collects props"]
        ADV["EmulatorAdvertisement.write"]
    end
    FILE["Discovery dir<br/>avd/running/pid_{pid}.ini<br/>(grpc.port, grpc.token, ports)"]
    subgraph CL["Clients"]
        STUDIO["Android Studio"]
        SCRIPT["gRPC script / adb"]
    end

    SETUP --> ADV --> FILE
    FILE --> STUDIO
    FILE --> SCRIPT
    STUDIO -->|"dial grpc.port + token"| EMU
    SCRIPT -->|"dial grpc.port + token"| EMU
```

*Figure 8-7: Discovery file as the rendezvous between emulator and clients*

---

## 8.9 Driving the VM: setVmState and the Lifecycle Verbs

One area where the gRPC API is noticeably richer than the console is whole-VM lifecycle control. The
`VmRunState` message defines a `RunState` enum with explicit transition semantics documented per value. The
values are `RUNNING`, `PAUSED`, `RESTORE_VM`, `SAVE_VM`, `SHUTDOWN`, `TERMINATE`, `RESET`, `RESTART`, `START`,
and `STOP`, plus the unobservable `UNKNOWN` and `INTERNAL_ERROR`. The proto comments distinguish states you
can transition *to* from states the emulator only reports.

`setVmState` translates each verb to a `QAndroidVmOperations` call, again on the main looper because these
transitions take the QEMU I/O lock:

```cpp
// Source: .../emulator-controller/server/src/android/emulation/control/EmulatorService.cpp
switch (state) {
    case VmRunState::RESET:     vm->vmReset();   break;
    case VmRunState::SHUTDOWN:  skin_winsys_quit_request(); break;
    case VmRunState::TERMINATE: System::get()->killProcess(...); break;
    case VmRunState::PAUSED:    vm->vmPause();   break;
    case VmRunState::RUNNING:   vm->vmResume();  break;
    case VmRunState::RESTART:   ui->requestRestart(0, "External gRPC request"); break;
    case VmRunState::START:     vm->vmStart();   break;
    case VmRunState::STOP:      vm->vmStop();    break;
    default: break;
}
```

The mirror RPC, `getVmState`, reads `vm->getRunState()` and maps QEMU's internal run state back into the same
enum. So a client can poll the VM, pause it for a debugger, resume it, or terminate it. These are the gRPC
equivalents of the console's `kill`.

`SHUTDOWN` versus `TERMINATE` is the meaningful split. `SHUTDOWN` requests a graceful close (so quickboot can
save). `TERMINATE` kills the process immediately with no cleanup, risking snapshot corruption. Choosing the
right verb matters for CI pipelines that recycle devices.

---

## 8.10 Try It

The following exercises assume one emulator running locally. Replace `5554` with your console port if you
started more than one instance.

Connect to the console and authenticate. The token lives in `~/.emulator_console_auth_token`:

```bash
# Read the token, then telnet in
TOKEN=$(cat ~/.emulator_console_auth_token)
# Use nc so you can script it; type interactively with telnet localhost 5554
{ echo "auth $TOKEN"; echo "help"; echo "avd name"; echo "avd grpc"; echo "quit"; } | nc localhost 5554
```

Exercise a few console subsystems (after `auth`):

```bash
# Battery, location, and a hangup-able phone call
{ echo "auth $TOKEN";
  echo "power capacity 42";
  echo "geo fix -122.084 37.422";
  echo "sms send 5551234 hello from the console";
  echo "quit"; } | nc localhost 5554
```

Find the live gRPC port and token from the discovery file:

```bash
# Discovery files live under avd/running inside the user config root.
# On Linux with systemd the root is /run/user/<uid>; on macOS it is
# ~/Library/Caches/TemporaryItems; the $HOME fallback covers ~/.android.
find /run/user/$(id -u) "$HOME" -path '*avd/running/pid_*.ini' 2>/dev/null
# Inspect one to see grpc.port and grpc.token
cat "$(find /run/user/$(id -u) "$HOME" -path '*avd/running/pid_*.ini' 2>/dev/null | head -1)"
```

Call the gRPC API with `grpcurl`, presenting the bearer token from the discovery file. `getStatus` returns the
device snapshot assembled in section 8.5.2:

```bash
GRPC_PORT=8554   # replace with grpc.port from the .ini
GRPC_TOKEN=...    # replace with grpc.token from the .ini
grpcurl -plaintext \
  -H "authorization: Bearer ${GRPC_TOKEN}" \
  localhost:${GRPC_PORT} \
  android.emulation.control.EmulatorController/getStatus
```

Start the emulator with an open, unprotected gRPC port (development only — this disables both token and JWT
auth):

```bash
emulator -avd <name> -grpc 8554
# Now grpcurl works without an authorization header, because -grpc opts out of
# the default token+JWT protection. Never do this on a shared machine.
```

---

## Summary

- The emulator exposes two out-of-band control surfaces. One is a telnet **console** (default port 5554). The
  other is a **gRPC** service (a dynamically chosen port near `serial_port + 3000`). Both reach the guest
  through the single shared `AndroidConsoleAgents` table, so a console command and its gRPC equivalent call
  the same agent.
- The console is a single-threaded, loopback-only TCP server driven by `LoopIo`. Commands live in static
  `CommandDefRec` tables that nest into sub-commands, and every command answers with `OK` or a `KO:` failure
  line.
- Console auth is a per-user secret in `~/.emulator_console_auth_token` (mode `0600`, 96 random bits, base64).
  Until a client sends `auth <token>` it sees only the pre-auth table (`help`, `ping`, `quit`, `avd name`,
  `avd grpc`). The token is checked in constant time to resist timing attacks.
- The `EmulatorController` gRPC service defines ~50 RPCs following a `get`/`set`/`send`/`stream` naming
  convention that maps onto unary, server-streaming, and client-streaming gRPC modes. Handlers marshal
  QEMU-touching calls onto the main looper (`ThreadLooper::runOnMainLooper` /
  `runOnMainLooperAndWaitForCompletion`). Meanwhile, shared C subsystems acquire
  `RecursiveScopedVmLockIfInstance` ahead of internal locks to prevent `VmLock` inversions with the UI thread.
- Recent additions span `EmulatorStatus.variant` (`QEMU2` vs `QEMU`), `XrCapabilities` in
  `capabilities_service.proto`, virtual scene `AnimationState` RPCs, `GpsState.signal_enabled`, and
  `DisplayPowerModeNotification`.
- `EmulatorControllerService::Builder` in `GrpcServices.cpp` assembles the gRPC server. It registers active
  services, installs four interceptors (logging, breadcrumb, metrics with `model_registry.proto`,
  idle-timeout), and starts the server. The incubating `ScreenRecording` gRPC server was removed for file-path
  safety, and `adb` still requires TLS.
- `CarService` uses `CarVhalEventBridge` to emit `GET_CONFIG_ALL_RESP` and `GET_PROPERTY_ALL_RESP` on
  `receiveCarEvents` subscribe ahead of incremental updates. QEMUD ready hooks
  (`qemud_client_set_ready_callback`), VHAL connection callbacks, and multi-listener `HwCar` support back that
  bridge.
- gRPC security stacks three layers: transport credentials (Local, TLS, or Insecure), a token/JWT check via
  `AnyTokenAuth`/`StaticTokenAuth`/`JwtTokenAuth`, and a per-method allow list. Requesting token auth without
  TLS silently restricts the port to localhost.
- Clients discover a running emulator through a per-process `pid_<pid>.ini` file written by
  `EmulatorAdvertisement` into the `avd/running` discovery directory. It carries `grpc.port`, `grpc.token`,
  and the console/ADB ports.
- Whole-VM lifecycle control via `setVmState`/`getVmState` is the gRPC verb set the console lacks,
  distinguishing graceful `SHUTDOWN` (allows quickboot save) from immediate `TERMINATE`.

### Key Source Files

| File | Purpose |
|------|---------|
| `external/qemu/android/android-emu/android/console.cpp` | Telnet console server, command tables, dispatch, `do_auth` |
| `external/qemu/android/emu/telnet/auth/src/android/console_auth.cpp` | Console auth-token generation, load, and status |
| `external/qemu/android/emu/agents/include/android/console.h` | `ANDROID_CONSOLE_AGENTS_LIST` macro and `AndroidConsoleAgents` |
| `hardware/google/aemu/protos/services/emulator-controller/emulator_controller.proto` | `EmulatorController` service and message definitions |
| `external/qemu/android/android-grpc/services/emulator-controller/server/src/android/emulation/control/EmulatorService.cpp` | `EmulatorControllerImpl` RPC handlers mapping to agents |
| `external/qemu/android/android-grpc/services-stack/src/android/emulation/control/GrpcServices.cpp` | `Builder::build`: credentials, auth processor, interceptors, server start |
| `external/qemu/android/android-grpc/security/src/android/emulation/control/secure/BasicTokenAuth.cpp` | `Process` auth flow, `StaticTokenAuth`, `AnyTokenAuth` |
| `external/qemu/android/android-grpc/security/src/android/emulation/control/secure/emulator_access.json` | Default per-issuer gRPC method allow list |
| `external/qemu/android-qemu2-glue/qemu-setup.cpp` | `qemu_setup_grpc`: service registration, token/JWT setup, discovery write |
| `external/qemu/android/emu/studio-config/src/android/emulation/control/EmulatorAdvertisement.cpp` | Discovery `pid_<pid>.ini` writer |
| `external/qemu/android/android-grpc/services/emulator-controller/server/src/android/emulation/control/camera/AnimationStateStream.h` | Virtual scene `AnimationState` gRPC bridge |
| `external/qemu/android/android-grpc/services/emulator-controller/server/src/android/emulation/control/notifications/NotificationStream.cpp` | `Notification` stream including `DisplayPowerModeNotification` |
| `external/qemu/android/android-grpc/services/incubating/car/server/src/android/emulation/control/incubating/CarService.cpp` | `CarService` gRPC bridge and `CarVhalEventBridge` wiring |
| `external/qemu/android/android-emu/android/car.h` | Multi-listener `HwCar` data, connection, and send callbacks |
| `hardware/google/aemu/protos/services_v2/capabilities_service.proto` | `DeviceCapabilities` including `XrCapabilities` |
| `external/qemu/android/emu/metrics/protos/model_registry.proto` | Telemetry `Model` enum imported by `studio_stats.proto` |
