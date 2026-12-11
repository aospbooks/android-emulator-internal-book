# Chapter 28: Debugging, Tracing, and Crash Reporting

When an emulator session misbehaves, the engineer needs to know what the host process was doing the instant it
went wrong. The engineer needs to know which subsystem was logging and what the graphics stack was feeding the
GPU. The engineer also needs to know where the wall-clock time went. If the process died, the engineer needs
to see what the call stacks looked like.

The emulator ships an entire diagnostics layer for exactly this. It is a layered stack. The first layer is a
verbose-logging facility gated by a 64-bit tag mask. The second is a Crashpad out-of-process crash handler
that writes minidumps with attached annotations. The third is a Breakpad-based minidump processor that
symbolizes those dumps offline.

The fourth is a Perfetto in-process tracing backend that the graphics pipeline writes into. The last is a set
of environment switches that turn on Vulkan validation and gfxstream verbosity.

This chapter walks the diagnostic surfaces from the cheapest to the most invasive. The cheapest is a log line
you flip on with a flag. The most invasive is a fatal crash that snapshots the whole process. Each surface is
grounded in the source that implements it. This way, when you read "set `GFXSTREAM_LOG_LEVEL=verbose`", you
can also see the `getenv` call that consumes it.

---

## 28.1 The Verbose Logging Facility

The emulator's logging core lives in the shared `aemu` base library, not in QEMU proper. Six severities are
defined as a plain C enum so both C and C++ translation units can use them. The enum runs negative-to-positive
so that a single integer comparison decides whether a message is emitted.

```c
// Source: hardware/google/aemu/base/include/aemu/base/logging/LogSeverity.h
typedef enum LogSeverity {
    EMULATOR_LOG_VERBOSE = -2,
    EMULATOR_LOG_DEBUG = -1,
    EMULATOR_LOG_INFO = 0,
    EMULATOR_LOG_WARNING = 1,
    EMULATOR_LOG_ERROR = 2,
    EMULATOR_LOG_FATAL = 3,
    EMULATOR_LOG_NUM_SEVERITIES,
} LogSeverity;
```

The familiar `dprint`, `dinfo`, `dwarning`, and `derror` macros are thin wrappers that compare the message
severity against the process-wide minimum before formatting anything. The comparison short-circuits before the
variadic arguments are evaluated, so a disabled `dprint` costs one integer compare. `dfatal` is the exception:
it expands unconditionally to `EMULOG(EMULATOR_LOG_FATAL, ...)` with no guard, because a fatal message must
never be suppressed:

```c
// Source: hardware/google/aemu/base/include/aemu/base/logging/CLog.h
#define dprint(fmt, ...)                               \
    if (EMULATOR_LOG_DEBUG >= getMinLogLevel()) {      \
        EMULOG(EMULATOR_LOG_DEBUG, fmt, ##__VA_ARGS__) \
    }
```

`EMULOG` expands to `__emu_log_print`, which carries the source `__FILE__` and `__LINE__` so the detailed
formatter can print where a line came from. The C++ side adds stream-style `LOG()` and `VLOG()` macros in
`Log.h`, but they funnel into the same severity gate.

### 28.1.1 Severity versus the minimum level

There are two independent knobs, each backed by its own global in a separate translation unit.
`getMinLogLevel()` / `setMinLogLevel()` set the floor: anything below the floor is dropped. They read and
write `gMinLogLevel`, defined alongside them in `Log.cpp`. `severity()` / `setSeverity()` track the current
default, which lives in the separate `android_log_severity` global in `LogConfiguration.cpp`. The two are
distinct: `base_enable_verbose_logs()` has to update both `setMinLogLevel(...)` and `android_log_severity`
independently.

```cpp
// Source: external/qemu/android/emu/base/logging/src/android/base/logging/LogConfiguration.cpp
uint64_t android_verbose = 0;
LogSeverity android_log_severity = EMULATOR_LOG_INFO;
```

The default floor is `EMULATOR_LOG_INFO`, which is why an unconfigured emulator prints info, warning, error,
and fatal lines but suppresses debug and verbose. Turning on verbose mode lowers the floor to
`EMULATOR_LOG_DEBUG` and, on the absl side, lowers absl's own minimum to `-2`:

```cpp
// Source: external/qemu/android/emu/base/logging/src/android/base/logging/LogConfiguration.cpp
void base_enable_verbose_logs() {
    setMinLogLevel(EMULATOR_LOG_DEBUG);
    android_log_severity = EMULATOR_LOG_DEBUG;
    absl::SetMinLogLevel(static_cast<absl::LogSeverityAtLeast>(-2));
}
```

### 28.1.2 Log formatters

How a line looks on screen is decoupled from whether it is emitted. `LogFormatter.h` declares four formatters
with increasing detail.

The formatters available are these four:

- `SimpleLogFormatter`, which prints only the level and message
- `SimpleLogWithTimeFormatter`, which prefixes a timestamp
- `VerboseLogFormatter`, which adds thread id and `File:Line` location
- `GoogleLogFormatter`, which uses Google's standard logging prefix so external tools can parse it

There is also a `NoDuplicateLinesFormatter` wrapper that collapses repeated lines into an occurrence count.
The launcher picks a formatter through a flags bitmask, described in section 28.2.2.

### 28.1.3 The severity gate

How a single `dwarning` decides whether to render.

```mermaid
flowchart TD
    CALL["dwarning(fmt, ...)"] --> CMP{"WARNING >= getMinLogLevel?"}
    CMP -->|no| DROP["discard, no formatting"]
    CMP -->|yes| EMULOG["EMULOG: __emu_log_print, file + line"]
    EMULOG --> ABSL["absl LogMessage dispatch"]
    ABSL --> SINKS["registered absl LogSinks"]
    SINKS --> STDOUT["ColorLogSink to stdout"]
    SINKS --> CRASH["CrashpadLogSink"]
```

---

## 28.2 Log Categories and the Verbose Tag Mask

Severity answers "how important", but the emulator also answers "which subsystem" through a tag system. Every
category is one entry in a single macro list. This `VERBOSE_TAG_LIST` is the canonical inventory of debuggable
subsystems.

```c
// Source: external/qemu/android/android-emu-base/android/utils/debug.h
#define VERBOSE_TAG_LIST                                                       \
    _VERBOSE_TAG(init, "emulator initialization")                              \
    _VERBOSE_TAG(console, "control console")                                   \
    _VERBOSE_TAG(modem, "emulated GSM modem")                                  \
    ...                                                                        \
    _VERBOSE_TAG(gles, "hardware OpenGLES emulation")                          \
    _VERBOSE_TAG(snapshot, "Snapshots")                                        \
    _VERBOSE_TAG(grpc, "Log grpc calls.")
```

The same list is re-expanded twice through token-pasting tricks. In `LogTags.h` it becomes an enum where each
tag is a bit index:

```c
// Source: hardware/google/aemu/base/include/aemu/base/logging/LogTags.h
#define _VERBOSE_TAG(x, y) VERBOSE_##x,
typedef enum {
    VERBOSE_TAG_LIST VERBOSE_MAX /* do not remove */
} VerboseTag;
```

The mask itself is the `android_verbose` global from the previous section. Enabling and checking a tag are
pure bit operations:

```cpp
// Source: external/qemu/android/emu/base/logging/src/android/base/logging/LogConfiguration.cpp
extern "C" bool verbose_check(uint64_t tag) {
    return (android_verbose & (1ULL << tag)) != 0;
}

extern "C" void verbose_enable(uint64_t tag) {
    android_verbose |= (1ULL << tag);
}
```

Because the mask is a single `uint64_t`, there can be at most 64 tags, and `VERBOSE_MAX` is the count guard.
The `VERBOSE_PRINT(tag, ...)` macro combines the tag check with `dprint`. A tagged log line prints only when
both the severity floor and the specific tag bit are enabled.

### 28.2.1 Parsing the command line into the mask

The same `VERBOSE_TAG_LIST` is expanded a third time to build a name-to-flag table the command-line parser
walks:

```cpp
// Source: external/qemu/android/emu/cmdline/src/android/cmdline-option.cpp
#define  _VERBOSE_TAG(x,y)   { #x, VERBOSE_##x, y },
static const struct { const char*  name; int  flag; const char*  text; }
debug_tags[] = {
    VERBOSE_TAG_LIST
    { 0, 0, 0 }
};
```

When you pass `-debug snapshot,gles`, the parser splits on commas, looks each token up in `debug_tags`, and
ORs the corresponding bit into the mask. The special token `all` is handled before the table lookup and flips
every bit at once. A leading `-` or `no-` prefix clears bits and does not set them:

```cpp
// Source: external/qemu/android/emu/cmdline/src/android/cmdline-option.cpp
if (is_tag_equal(x, y, "all")) {
    result = true;
    if (remove) {
        base_disable_verbose_logs();
        set_verbosity_mask(0);
    } else {
        base_enable_verbose_logs();
        set_verbosity_mask(~0);
    }
}
```

The same parser is reachable from the environment. `parse_env_debug_tags()` reads `ANDROID_DEBUG` and feeds it
through the identical code path, so `ANDROID_DEBUG=snapshot` behaves like `-debug snapshot`:

```cpp
// Source: external/qemu/android/emu/cmdline/src/android/cmdline-option.cpp
#define  ENV_DEBUG   "ANDROID_DEBUG"
...
void parse_env_debug_tags( void ) {
    const char*  env = getenv( ENV_DEBUG );
    android_parse_debug_tags_option(env, /*parse_as_suffix*/false);
}
```

### 28.2.2 Launcher flags versus emulator flags

There is a subtlety worth knowing: the `emulator` binary you invoke is a launcher that re-execs the real
`qemu-system-*` engine. The launcher parses a handful of options itself before handing the rest over. In
`main-emulator.cpp` the launcher treats `-verbose`, `-debug-all`, and `-debug-init` as synonyms that enable
verbose logs. It also recognizes `-debug all`/`-debug init`. It maps `-log-detailed`, `-debug-time`, and
`-log-nofilter` onto logging flags:

```cpp
// Source: external/qemu/android/emulator/main-emulator.cpp
if (!strcmp(opt, "-log-detailed") || !strcmp(opt, "-debug-log")) {
    logFlags = static_cast<LoggingFlags>(logFlags | kLogEnableVerbose);
}

if (!strcmp(opt, "-debug-time")) {
    logFlags = static_cast<LoggingFlags>(logFlags | kLogEnableTime);
}
```

After the loop, the launcher calls `base_configure_logs(logFlags)` once. That function reads
`kLogEnableVerbose`, which `-log-detailed` or `-debug-log` sets. It uses the flag to enable the verbose
formatter on `ColorLogSink`. This formatter adds a timestamp, thread id, and file:line prefix to every line.
`kLogEnableTime` (set by `-debug-time`) is defined in the `LoggingFlags` enum. However, `base_configure_logs`
does not currently handle it, so `-debug-time` has no effect on the output format.

### 28.2.3 From tag string to enabled bit

How a `-debug` argument turns into a live log line.

```mermaid
flowchart TD
    ARG["-debug snapshot,gles"] --> SPLIT["android_parse_debug_tags_option: split on comma"]
    ENV["ANDROID_DEBUG env"] --> SPLIT
    SPLIT --> LOOKUP["lookup in debug_tags table"]
    LOOKUP --> MASK["set_verbosity_mask: OR in 1 shifted by flag"]
    MASK --> GLOBAL["android_verbose uint64_t"]
    GLOBAL --> CHECK["VERBOSE_CHECK(tag) at log site"]
    CHECK -->|bit set| PRINT["dprint emits the line"]
    CHECK -->|bit clear| SKIP["line suppressed"]
```

---

## 28.3 The Crash Reporting Architecture

When the emulator dies unexpectedly, the goal is to capture a minidump of the failing process. The goal also
includes a bundle of context (command line, environment, recent errors). The goal is also to ship it to a
collection server, with the user's consent. The implementation lives under
`external/qemu/android/emu/crashreport/` and is built on Crashpad, with Breakpad retained only for offline
minidump processing.

The design is deliberately out-of-process. A separate `crashpad_handler` executable is launched at startup and
monitors the emulator. If the emulator faults, the healthy handler process writes the minidump. This survives
situations where the crashing process's own address space is too corrupted to run dump code.

### 28.3.1 Starting the handler

`CrashSystem::initialize()` finds the bundled `crashpad_handler` binary, decides where the crash database
lives, and starts the handler with a fixed annotation set and the collection URL.

```cpp
// Source: external/qemu/android/emu/crashreport/src/android/crashreport/CrashSytemInit.cpp
auto annotations = std::map<std::string, std::string>{
        {"prod", "AndroidEmulator"},
        {"ver", EMULATOR_FULL_VERSION_STRING}};

std::vector<std::string> args = {"--no-rate-limit"};
#ifdef __APPLE__
args.emplace_back(
        absl::StrCat("--monitor-pid=", System::get()->getCurrentProcessId()));
#endif
bool active = mClient->StartHandler(
        handler_path, mDatabasePath, metrics_path, CrashURL, annotations,
       std::move(args) , true, false);
```

Two details matter here. First, `NDEBUG` selects between the production collection endpoint for release builds
and a staging endpoint for debug builds. Second, uploads are explicitly disabled right after initialization
with `SetUploadsEnabled(false)`; nothing leaves the machine until consent is granted later.

The database path can be overridden by the `ANDROID_EMU_CRASH_REPORTING_DATABASE` environment variable;
otherwise it defaults to a version-stamped directory under the temp dir, named `emu-crash-<version>.db`:

```cpp
// Source: external/qemu/android/emu/crashreport/src/android/crashreport/CrashReporter.cpp
const constexpr char kCrashpadDatabase[] =
        "emu-crash-" EMULATOR_VERSION_STRING_SHORT ".db";
```

Crash reporting can be turned off entirely. `crashhandler_init` honors `-crash-report-mode disabled` on the
command line and the equivalent environment switch read by `getEnableCrashReporting()`, returning early before
any handler is launched.

### 28.3.2 The crash reporting pipeline

The full lifecycle from launch to a symbolized stack.

```mermaid
flowchart TD
    subgraph EMU["Emulator process"]
        INIT["crashhandler_init"] --> START["CrashpadClient StartHandler"]
        ANNOT["attachData: command_line, environment_vars"]
        FAULT["SIGSEGV or GenerateDumpAndDie"]
    end
    START --> HANDLER["crashpad_handler process"]
    ANNOT -.minidump annotations.-> HANDLER
    FAULT -.signal.-> HANDLER
    HANDLER --> DB["crash database: emu-crash-{ver}.db"]
    DB --> CONSENT{"CrashConsent: ask / always / never"}
    CONSENT -->|upload| SERVER["clients2.google.com cr report"]
    CONSENT -->|never| DELETE["DeleteReport"]
    DB --> TOOL["crash uploader: -d minidump symbols"]
    TOOL --> STACK["symbolized stacks + annotation JSON"]
```

### 28.3.3 What gets attached

`crashhandler_init` runs early in startup and bundles context into the report. It deliberately skips the first
command-line argument. This argument is the path to the qemu binary, which would leak a local path. It only
attaches environment variables whose names start with an allow-listed prefix:

```cpp
// Source: external/qemu/android/emu/crashreport/src/android/crashreport/CrashSytemInit.cpp
const std::vector<std::string_view> envPrefixes = {
    "ANDROID_EMU", // covers both ANDROID_EMU_ and ANDROID_EMULATOR_
    "GFXSTREAM_",
};
const std::vector<std::string_view> envExcludes = {
    "ANDROID_EMULATOR_WRAPPER_PID",
    "ANDROID_EMULATOR_LAUNCHER_DIR",
    "ANDROID_EMULATOR_PREBUILTS_DIR",
    "ANDROID_EMULATOR_DISCOVERY_DIR",
};
```

The exclude list strips the variables that hold local filesystem paths. This is the privacy boundary: graphics
and emulator-feature variables go into the report, path-bearing ones do not.

---

## 28.4 Annotations: Carrying Context Into the Dump

A minidump alone is a register and memory snapshot. The emulator enriches it with named string annotations
through a C API exported from `CrashReporter.cpp`. The header `crash-handler.h` is the public surface; most
code uses one of three entry points.

The three crash-annotation primitives are these:

- `crashhandler_add_string(name, string)`, which attaches a named string that appears in the minidump as
  `name : string`
- `crashhandler_append_message(message)`, which appends to a rolling internal message buffer without crashing
- `crashhandler_copy_attachment(destination, source)`, which reads a file and attaches its contents under a
  name

The interesting part is how the storage is bucketed. Crashpad annotations are fixed-size at compile time, so
`attachData` rounds the data length up to the next power of two. Then it picks a `SimpleStringAnnotation<N>`
template instantiation accordingly. The cap is 16 KiB:

```cpp
// Source: external/qemu/android/emu/crashreport/src/android/crashreport/CrashReporter.cpp
int shift = floor(log2(data.size()));
...
if (shift >= 13) {
    annotation = std::make_unique<SimpleStringAnnotation<2<<13>>(name, data);
    if (data.size() > 2<<13)
        dwarning(
                "Crash annotation is very large (%d), only 16384 bytes "
                "will be recorded, %d bytes are lost.",
                data.size(), data.size() - (2<<13));
}
```

`SimpleStringAnnotation<MaxSize>` is a Crashpad `Annotation` subclass that reserves the buffer inline and
`memcpy`s the truncated data in. The name is what shows up in the dump:

```cpp
// Source: external/qemu/android/emu/crashreport/include/android/crashreport/SimpleStringAnnotation.h
SimpleStringAnnotation(std::string name, std::string msg)
    : Annotation(Type::kString, mName, mBuffer), mBuffer() {
    memcpy(mName, name.c_str(),
           std::min<size_t>(name.size(), kNameMaxLength));
    auto dataSize = std::min<size_t>(msg.size(), MaxSize);
    memcpy(mBuffer, msg.c_str(), dataSize);
    SetSize(dataSize);
}
```

### 28.4.1 Capturing error logs into the dump

There is a bridge between logging and crash reporting. `CrashpadLogSink` is registered as an absl log sink at
crash-system init time. It ignores info and warning lines, but error and fatal lines are streamed into an
annotation buffer named `ERRLOG`:

```cpp
// Source: external/qemu/android/emu/crashreport/src/android/crashreport/CrashpadLogSink.cpp
switch (entry.log_severity()) {
    case absl::LogSeverity::kInfo:
    case absl::LogSeverity::kWarning:
        return;
    case absl::LogSeverity::kError:
    case absl::LogSeverity::kFatal:
    default:
        mOutputStream << msg;
        mOutputStream.flush();
}
```

The last error messages the emulator logged before it died are automatically present in the minidump. Each
`derror` call site needs no extra wiring. The sink is registered exactly once, guarded by an atomic exchange.

### 28.4.2 Provoking a crash on purpose

When the code detects an unrecoverable internal error, it calls `crashhandler_die`. This is not a polite
shutdown — the goal is to produce a minidump at the exact fault point. `GenerateDumpAndDie` first unblocks the
fatal signals (otherwise the handler never sees them), attaches the final message, then deliberately
dereferences a null pointer:

```cpp
// Source: external/qemu/android/emu/crashreport/src/android/crashreport/CrashReporter.cpp
void CrashReporter::GenerateDumpAndDie(const char* message) {
    enableSignalTermination();
    passDumpMessage(message);
    // this is the most cross-platform way of crashing
    volatile int* volatile ptr = nullptr;
    *ptr = 1313;  // die
#ifndef _WIN32
    raise(SIGABRT);
#endif
    abort();  // make compiler believe it doesn't return
}
```

The comment in the source explains the reasoning. Breakpad does not catch `abort()` on Windows (the comment
predates the migration to Crashpad). An explicit store can be optimized out. A request for a dump followed by
a later exit leaves a window where a real crash could land in the middle. The double-`volatile` store defeats
the optimizer. `enableSignalTermination()` itself unblocks `SIGSEGV`, `SIGABRT`, `SIGFPE`, and the rest so the
handler can observe the fault.

---

## 28.5 Hang Detection

A frozen emulator that never crashes is worse than one that does — there is no dump. The `HangDetector`
converts a hang into a crash so the diagnostics layer can capture it. It watches a set of message loops
(`Looper`s) and, separately, a set of boolean predicates.

```cpp
// Source: external/qemu/android/emu/crashreport/include/android/crashreport/HangDetector.h
HangDetector(HangCallback&& hangCallback, Timing timing = defaultTiming());

void addWatchedLooper(
        base::Looper* looper,
        std::chrono::milliseconds taskTimeout = std::chrono::seconds(15));
```

The mechanism: for each watched looper, the detector posts a trivial task. A dedicated worker thread wakes
every few seconds and checks whether the posted task has completed. The thread is separate so it cannot itself
hang on whatever froze the loopers. The default timing wakes the loop every 5 seconds and treats a task as
hung after 15:

```cpp
// Source: external/qemu/android/emu/crashreport/include/android/crashreport/HangDetector.h
static constexpr Timing defaultTiming() {
    return {.hangLoopIterationTimeout = std::chrono::seconds(5),
            .hangCheckTimeout = std::chrono::seconds(15)};
}
```

A looper is only declared hung after the check fails twice in a row; `LooperWatcher::kMaxHangCount` is 2 in
the implementation. When the `CrashReporter` builds its detector, the callback is wired straight to the fatal
path, so a confirmed hang becomes a minidump:

```cpp
// Source: external/qemu/android/emu/crashreport/src/android/crashreport/CrashReporter.cpp
mHangDetector = std::make_unique<HangDetector>([](auto message) {
    CrashReporter::get()->GenerateDumpAndDie(c_str(message));
});
```

The detector is paused during early startup (`hangDetector().pause(true)` in `crashhandler_init`) so that
loopers which have not started yet are not flagged as hung.

### 28.5.1 Timeout monitors

A lighter-weight cousin lives in `detectors/TimeoutMonitor.h`. `TimeoutMonitor` runs a callback if a scope is
not exited within a deadline; `CrashOnTimeout` specializes that callback to `crashhandler_die`. It guards
individual operations that must complete promptly:

```cpp
// Source: external/qemu/android/emu/crashreport/include/android/crashreport/detectors/TimeoutMonitor.h
CrashOnTimeout(std::chrono::milliseconds timeout, std::string message)
    : TimeoutMonitor(timeout, [msg = message, t = timeout]() {
          auto timeout_msg = "Task timeout after " +
                             std::to_string(t.count()) + " ms. :" + msg;
          crashhandler_die(timeout_msg.c_str());
      }) {}
```

### 28.5.2 Hang to dump

How a stuck looper becomes a crash report.

```mermaid
sequenceDiagram
    participant W as HangDetector worker thread
    participant L as Watched Looper
    participant CR as CrashReporter
    participant H as crashpad_handler
    W->>L: post trivial task
    Note over W: sleep 5s, then check
    W->>L: task completed?
    L-->>W: not yet, count 1
    W->>L: task completed?
    L-->>W: still hung, count 2
    W->>CR: hangCallback(message)
    CR->>CR: GenerateDumpAndDie
    CR->>H: null deref triggers signal
    H->>H: write minidump with message
```

---

## 28.6 Consent and Upload

The crash database accumulates minidumps locally. Whether any of them is uploaded is decided by a
`CrashConsent` provider. The interface defines three consent states and three per-report actions:

```cpp
// Source: external/qemu/android/emu/crashreport/include/android/crashreport/CrashConsent.h
enum class Consent { ASK = 0, ALWAYS = 1, NEVER = 2 };
enum class ReportAction {
    UNDECIDED_KEEP = 0,
    UPLOAD_REMOVE = 1,
    REMOVE = 2
};
```

Different builds link different providers — there is a `CrashConsentAlways`, a `CrashConsentNever`, a
`CrashConsentNoUi`, and a Qt-dialog `CrashConsentUi`. The build chooses which one via the `consentProvider()`
factory. The `-crash-report-mode` command-line option (`disabled`, `never`, `always`, `ask`) overrides the
default at runtime.

`uploadEntries()` is the driver. It enumerates completed and pending reports, asks the consent provider about
each one, and dispatches based on the returned action — upload-and-remove, remove, or keep-for-later:

```cpp
// Source: external/qemu/android/emu/crashreport/src/android/crashreport/CrashSytemInit.cpp
auto status = mConsentProvider->requestConsent(report);
switch (status) {
    case CrashConsent::ReportAction::UPLOAD_REMOVE: {
        std::thread upload(
                [this, report]() { processReport(report); });
        upload.detach();
        break;
    }
    case CrashConsent::ReportAction::REMOVE:
        dinfo("No consent for crashreport %s, deleting.",
              report.uuid.ToString().c_str());
        toRemove.push_back(report.uuid);
        break;
    case CrashConsent::ReportAction::UNDECIDED_KEEP:
        dinfo("Failed to get consent, keeping %s for now.",
              report.id.c_str());
        break;
}
```

The actual upload uses an exponential backoff. `processReport` walks a fixed backoff schedule of 0, 2, 4, 8,
... up to 256 seconds, retrying while the result is `kRetry`, so a transient network failure does not lose the
report:

```cpp
// Source: external/qemu/android/emu/crashreport/src/android/crashreport/CrashSytemInit.cpp
std::vector<std::chrono::seconds> backoff{0s,  2s,  4s,   8s,  16s,
                                          32s, 64s, 128s, 256s};
```

---

## 28.7 Offline Minidump Processing

Crashpad writes the minidump and uploads it, while reading a minidump locally requires a symbolizer. For
offline symbolization, `external/google-breakpad/` provides the minidump processor and the `dump_syms` tools
that produce symbol files from binaries. The emulator wraps both into a single command-line tool,
`CrashUploadTool.cpp`, which links Crashpad's database and Breakpad's processor.

The tool's options are deliberately minimal:

```cpp
// Source: external/qemu/android/emu/crashreport/src/android/crashreport/CrashUploadTool.cpp
"  -l                                      List local crash reports\n"
"  -u                                      Upload local crash report(s)...\n"
"  -e                                      Erase local crash report(s)\n"
"  -d  <minidump-file> [symbol-path ...]   Process the given minidump file\n"
"  -m (implies -d)                         Output in machine-readable format\n"
"  -s (implies -d)                         Output stack contents\n"
```

For the `-d` path the tool builds a Breakpad `MinidumpProcessor` over a `SimpleSymbolSupplier` rooted at the
given symbol directories. It reads the dump and processes it into a `ProcessState` of symbolized call stacks:

```cpp
// Source: external/qemu/android/emu/crashreport/src/android/crashreport/CrashUploadTool.cpp
BasicSourceLineResolver resolver;
MinidumpProcessor minidump_processor(symbol_supplier.get(), &resolver);
...
Minidump dump(options.minidump_file);
if (!dump.Read()) { ... }
ProcessState process_state;
if (minidump_processor.Process(&dump, &process_state) !=
    google_breakpad::PROCESS_OK) { ... }
```

If no symbol path is given, the tool falls back to the developer default `objs/build/symbols`. It prints the
stacks. Then it re-opens the file as a Crashpad `ProcessSnapshotMinidump` and dumps every module's annotations
as JSON. These annotations are the `command_line`, `environment_vars`, `ERRLOG`, and the rest from sections
28.3 and 28.4. So one tool gives you both the symbolized stack and the context bundle.

### 28.7.1 The two crash libraries, divided by job

Crashpad and Breakpad coexist; each owns a different half.

```mermaid
flowchart LR
    subgraph CP["Crashpad (runtime)"]
        CLIENT["CrashpadClient: start handler"]
        HANDLER["crashpad_handler: write minidump"]
        CPDB["CrashReportDatabase: store + upload"]
    end
    subgraph BP["Breakpad (offline)"]
        DUMPSYMS["dump_syms: binary to .sym"]
        PROC["MinidumpProcessor: symbolize"]
    end
    CLIENT --> HANDLER
    HANDLER --> CPDB
    CPDB --> MINIDUMP["minidump file"]
    MINIDUMP --> PROC
    DUMPSYMS --> SYMS["symbol files"]
    SYMS --> PROC
    PROC --> STACKS["readable call stacks"]
```

---

## 28.8 Perfetto Tracing

For performance debugging the emulator integrates Perfetto, Google's tracing framework. The host side does not
link the entire Perfetto SDK everywhere. Instead it goes through a thin "tracing-only" shim,
`external/qemu/android/third_party/perfetto-tracing-only/`, that exposes a tiny C++ surface. The base
library's `Tracing.cpp` forwards to it only when `USE_PERFETTO_TRACING` is defined.

The public API is four calls plus a scoped helper:

```cpp
// Source: hardware/google/aemu/base/include/aemu/base/Tracing.h
TRACING_API void enableTracing();
TRACING_API void disableTracing();
TRACING_API void beginTrace(const char* name);
TRACING_API void endTrace();

#define AEMU_SCOPED_TRACE(tag) ... android::base::ScopedTrace ...(tag)
#define AEMU_SCOPED_TRACE_CALL() AEMU_SCOPED_TRACE(__func__)
```

The hot path is optimized for the common case where Perfetto has not been compiled in or initialized.
`beginTrace` and `ScopedTrace` first test a cached `tracingDisabledPtr` and return immediately when that
pointer is null (i.e., `initializeTracing()` was never called). An uninitialized trace point is therefore a
single branch. Once `initializeTracing()` is called, `tracingDisabledPtr` is set to a non-null address and the
null check no longer fires. The fast path for "initialized but no active session" is then Perfetto's own
internal category-enable check inside `TRACE_EVENT_BEGIN`:

```cpp
// Source: hardware/google/aemu/base/Tracing.cpp
__attribute__((always_inline)) void beginTrace(const char* name) {
    if (CC_LIKELY(!tracingDisabledPtr)) return;
#ifdef USE_PERFETTO_TRACING
    virtualdeviceperfetto::beginTrace(name);
#endif
}
```

### 28.8.1 The in-process backend and the trace categories

The SDK-backed implementation registers Perfetto with an in-process backend and a single `gfx` category for
graphics events. Trace data is buffered in-process and written to a file:

```cpp
// Source: external/qemu/android/third_party/perfetto-tracing-only/perfetto-sdk-tracing-only.cpp
PERFETTO_DEFINE_CATEGORIES(
    ::perfetto::Category("gfx")
        .SetDescription("Events from the graphics subsystem"));
PERFETTO_TRACK_EVENT_STATIC_STORAGE();
```

`initialize` sets up the in-process backend once:

```cpp
// Source: external/qemu/android/third_party/perfetto-tracing-only/perfetto-sdk-tracing-only.cpp
::perfetto::TracingInitArgs args;
args.backends |= ::perfetto::kInProcessBackend;
::perfetto::Tracing::Initialize(args);
::perfetto::TrackEvent::Register();
```

### 28.8.2 Output files and the host/guest merge

`enableTracing` reads three environment variables to choose output filenames, defaulting the host trace to
`vmm.trace`:

```cpp
// Source: external/qemu/android/third_party/perfetto-tracing-only/perfetto-sdk-tracing-only.cpp
const char* hostFilenameByEnv = std::getenv("VPERFETTO_HOST_FILE");
const char* guestFilenameByEnv = std::getenv("VPERFETTO_GUEST_FILE");
const char* combinedFilenameByEnv = std::getenv("VPERFETTO_COMBINED_FILE");
```

The host trace is given a process track named `VirtualMachineMonitorProcess` and a 100 MiB buffer. The clever
part is the merge. The guest also produces a Perfetto trace, so the shim can concatenate the guest and host
trace files into one combined trace. The shim first waits for the guest file size to stabilize, so it does not
merge a half-written file:

```cpp
// Source: external/qemu/android/third_party/perfetto-tracing-only/perfetto-sdk-tracing-only.cpp
combinedFile << guestFile.rdbuf() << hostFile.rdbuf();
```

`setGuestTime` exists precisely so the two timelines can be aligned. The host applies the guest's time offset,
so events from both sides line up when opened in the Perfetto UI.

### 28.8.3 Where trace points live

The graphics stack (gfxstream) is the heaviest user of these trace points. It has its own parallel
`gfxstream::base` tracing surface with the same `beginTrace`/`endTrace`/`ScopedTrace` shape, and higher-level
`GFXSTREAM_TRACE_EVENT` macros sprinkled through the renderer. For example, `virtio_gpu_frontend.cpp` wraps
virtio-gpu command handling in trace events under a stream-renderer category, and `sync_thread.cpp` and
`frame_buffer.cpp` add their own.

When tracing is enabled, these emit events into the host trace. The events use gfxstream's own Perfetto
categories (`gfxstream.stream_renderer`, `gfxstream.default`, etc.). They show exactly how long each renderer
operation took. (The single `gfx` category from 28.8.1 belongs to the gfxstream::base/`AEMU_SCOPED_TRACE` shim
path, not to these `GFXSTREAM_TRACE_EVENT` macros.)

### 28.8.4 The trace data path

How a scoped trace point ends up in a combined trace.

```mermaid
flowchart TD
    SCOPE["AEMU_SCOPED_TRACE_CALL in renderer"] --> GATE{"tracingDisabledPtr null?"}
    GATE -->|yes, disabled| NOOP["return, single branch"]
    GATE -->|no, enabled| BEGIN["virtualdeviceperfetto::beginTrace"]
    BEGIN --> SDK["Perfetto in-process backend"]
    SDK --> HOSTBUF["100 MiB host buffer"]
    HOSTBUF --> HOSTFILE["host trace: vmm.trace"]
    GUEST["guest perfetto trace"] --> GUESTFILE["VPERFETTO_GUEST_FILE"]
    HOSTFILE --> MERGE["asyncTraceSaveFunc concat"]
    GUESTFILE --> MERGE
    MERGE --> COMBINED["VPERFETTO_COMBINED_FILE"]
```

---

## 28.9 GPU and Graphics Debugging

Graphics bugs are some of the hardest to diagnose because the work crosses the guest/host boundary into a host
GPU driver. The emulator provides three layers of graphics diagnostics: gfxstream's own log levels, Vulkan
validation layers, and the `vkdebugenv.sh` helper that wires the layers up.

### 28.9.1 The gfxstream host logger

gfxstream has a self-contained logger separate from the `aemu` one, with six levels mirroring the standard
set. The level is a simple integer compare in `GfxstreamLog`:

```cpp
// Source: hardware/google/gfxstream/common/logging/logging.cpp
void GfxstreamLog(LogLevel level, const char* file, int line, const char* function,
                  const char* format, ...) {
    if (level > sLogLevel) {
        return;
    }
    ...
    if (level == LogLevel::kFatal) {
        abort();
    }
}
```

Two behaviors are worth noting. First, a `GFXSTREAM_FATAL` log line calls `abort()` after it logs. The
Crashpad handler then catches the abort, so a fatal graphics error becomes a minidump just like any other
crash. Second, the default formatted line is `[file(line)] message`, giving you the source location of every
graphics log.

The level is set from the environment by the render library at startup. `GFXSTREAM_LOG_VERBOSE=1` forces the
verbose level; otherwise `GFXSTREAM_LOG_LEVEL` accepts a named level:

```cpp
// Source: hardware/google/gfxstream/host/render_lib_impl.cpp
if (gfxstream::base::getEnvironmentVariable("GFXSTREAM_LOG_VERBOSE") == "1") {
    logLevel = GFXSTREAM_LOGGING_LEVEL_VERBOSE;
} else {
    const char* ENVVAR_GFXSTREAM_LOG_LEVEL = "GFXSTREAM_LOG_LEVEL";
    const std::string logLevelStr =
        gfxstream::base::getEnvironmentVariable(ENVVAR_GFXSTREAM_LOG_LEVEL);
    ...
    } else if (logLevelStr == "verbose") {
        logLevel = GFXSTREAM_LOGGING_LEVEL_VERBOSE;
    }
}
```

The valid names are `error`, `warning`, `info`, `debug`, and `verbose`. There is also a coarser
`ANDROID_EMUGL_VERBOSE` variable that the virtio-gpu renderer sets internally when `ANDROID_GFXSTREAM_EGL=1`
(EGL-on-EGL rendering mode is enabled).

### 28.9.2 Vulkan validation via vkdebugenv

When gfxstream renders through Vulkan on the host, bugs in the command stream often surface only as undefined
behavior in the driver. The cure is the Khronos validation layer. The emulator ships a one-line helper that
points the Vulkan loader at the bundled layers:

```bash
# Source: external/qemu/android/vkdebugenv.sh
BINDIR=objs
LAYERDIR=$BINDIR/testlib64/layers
export LD_LIBRARY_PATH=$LAYERDIR
export VK_LAYER_PATH=$LAYERDIR
export VK_INSTANCE_LAYERS=\
VK_LAYER_KHRONOS_validation:\
VK_LAYER_LUNARG_api_dump
```

Two layers are enabled. `VK_LAYER_KHRONOS_validation` checks every Vulkan call against the spec and prints
diagnostics when the renderer misuses the API. `VK_LAYER_LUNARG_api_dump` logs every Vulkan call with its
arguments. This is the closest thing to a Vulkan-level strace. The bundled layer directory
(`testlib64/layers`) also contains a monitor and a screenshot layer. Sourcing this script before launching the
emulator turns on full Vulkan validation for the host renderer.

### 28.9.3 Three graphics diagnostic layers

The graphics debugging surfaces, from cheapest to most detailed.

```mermaid
flowchart LR
    subgraph L1["Layer 1: gfxstream logs"]
        ENV1["GFXSTREAM_LOG_LEVEL=verbose"] --> GLOG["GfxstreamLog level gate"]
    end
    subgraph L2["Layer 2: Perfetto trace"]
        ENV2["VPERFETTO_HOST_FILE"] --> TRACE["gfx track events"]
    end
    subgraph L3["Layer 3: Vulkan validation"]
        ENV3["vkdebugenv.sh"] --> VK["KHRONOS_validation + api_dump"]
    end
    GLOG --> OUT["host stdout / stderr"]
    TRACE --> TFILE["combined trace file"]
    VK --> OUT
```

---

## 28.10 Inspecting the Running Machine

Beyond logs and dumps, several switches let you observe a live emulator without crashing it.

The available live-inspection switches include these:

- `-show-kernel`, which surfaces the guest kernel's `dmesg` output on the host console, useful when the guest
  never reaches userspace
- `-logcat <tags>`, which pipes the guest logcat (filtered by tag) to the host console so you do not need a
  separate `adb logcat`
- `-wait-for-debugger`, which pauses the emulator at launch until a native debugger attaches to the host
  process
- `-shell`, which opens a root shell on the current terminal into the guest

The `-wait-for-debugger` flag is the entry point for debugging the host process itself. The launcher also
checks the `ANDROID_EMULATOR_DEBUG` environment variable early, before option parsing. If the variable is set,
the launcher enables verbose launcher logs. This is how you debug the launcher's own re-exec logic:

```cpp
// Source: external/qemu/android/emulator/main-emulator.cpp
const char* debug = getenv("ANDROID_EMULATOR_DEBUG");
if (debug != NULL && *debug && *debug != '0') {
    base_enable_verbose_logs();
}
```

To inspect state interactively, the emulator exposes a telnet control console (the `console` verbose tag) and
a gRPC control plane (the `grpc` tag). Both are covered in their own chapters. Here it is enough to know one
thing. If you turn on `-debug console` or `-debug grpc`, the emulator logs every command the running machine
receives. This is the fastest way to see what an automation client is doing to a live VM.

The append-only message store ties this back to crash reporting. `crashhandler_append_message` lets any
subsystem leave a breadcrumb in the crash buffer during normal operation. So even a live inspection session
records context that would be attached if the process later dies. The `Breadcrumb` enum reuses the very same
`VERBOSE_TAG_LIST`, so each subsystem has a dedicated breadcrumb stream named after its log tag.

---

## 28.11 Crash Triage with emu-dev-cli

Everything so far produces artifacts: a minidump in the local database, a report on the collection server, an
`ERRLOG` annotation buried inside it. Acting on one of those means the same manual sequence every time. You
symbolize the dump, check whether the crash is already filed, then rebuild the session that produced it.

`emu-dev-cli crash`, a subcommand group of the developer CLI covered in section 27.10, automates that
sequence. Seven subcommands are registered in
`hardware/google/aemu/tools/emu-dev-cli/src/commands/crash/parser.py`: `list-crashes`, `link-bug`, `find-bug`,
`file-bug`, `autofix`, `reproduce`, and `analyze`. Every analysis subcommand takes a *crash ID* rather than a
Buganizer bug number. `parse_crash_id` in `src/commands/crash/utils.py` accepts either the bare id or a
crash-server URL. It keeps only the last path component.

### 28.11.1 Symbolizing and deduplicating

`find-bug` does the symbolication first and the search second. It downloads the crash metadata. If
`crashreport.txt` is not already present in the per-crash sandbox, it invokes `CrashAdvisorRunner` to process
the minidump. This is the same offline symbolization job that section 28.7 describes for `crashreport -d`.
Here a tool does the job instead of a person.

CrashAdvisor lives outside the emulator superproject in a separate `emu-main-next` (`@goldfish`) checkout, not
under `external/qemu/android/emu/crashreport/`. In
`hardware/google/aemu/tools/emu-dev-cli/src/commands/crash/advisor.py`, `resolve_advisor_launch` prefers an
already-built `advisor` binary. If there is none, it falls back to `bazel run` on the
`@goldfish//emulator/crashreport/tool/advisor` target (`ADVISOR_RUN_TARGET`).

The search that follows is multi-tiered, and the tiers carry different confidence. After checking linked
issues (`EXACT (Linked in go/crash)`), a match on the dump's primary signature is reported as
`HIGH (Signature Match)`. For a match on just the faulting function name, `extract_top_fault_frame` extracts
the name from the symbolized text. The next tier reports this match as `MEDIUM (Top Stack Frame Function)`. It
adds the match only when it names an issue the earlier tiers did not already find
(`src/commands/crash/find_bug.py`).

That distinction matters because the second tier is a substring query against open issues in the emulator
component. It is useful to find a related bug, but not trustworthy enough to auto-file against.

### 28.11.2 Reproducing a crash locally under LLDB

The most interesting subcommand is `reproduce`. It reconstructs a crashing session from the annotations that
sections 28.3 and 28.4 attached to the dump.

`extract_reproduce_plan` reads `metadata.json` and pulls out the build id from the product version string. It
also pulls out the build target from the reported OS and CPU architecture. The part that makes the
reproduction faithful is the original command line, from the `commandline` breadcrumb in `productdata`. This
is the same `command_line` annotation that `crashhandler_init` attached at startup. The GPU mode, feature
flags, and AVD switches the crashing session ran with therefore come back automatically.

It also has to work out *which process* to debug when `--lldb` is passed. The `emulator` binary you launch is
a launcher that re-execs the real engine (section 28.2.2), so it is useless to attach to it. The crash
happened inside `qemu-system-<arch>`. The plan resolves that name from the crash's architecture and OS and
builds the debugger command around it:

```python
# Source: hardware/google/aemu/tools/emu-dev-cli/src/commands/crash/reproduce.py
if "arm64" in arch or "aarch64" in arch:
    return f"qemu-system-aarch64{suffix}"
...
lldb_cmd = ["lldb", "-n", qemu_engine, "--wait-for"] if debugger == "lldb" else None
```

`--wait-for` is what makes this work without a race. LLDB waits for a *future* process with that name. So the
tool can start the launcher first and let the debugger catch the engine at the moment the launcher spawns it.
The launch side puts the emulator in its own process group. This is so that teardown after the debugger exits
kills the whole tree and does not orphan the engine:

```python
# Source: hardware/google/aemu/tools/emu-dev-cli/src/commands/crash/reproduce.py
emu_proc = subprocess.Popen(launch_cmd, **popen_kwargs)
try:
    ctx.process_runner.run(
        plan["lldb_command"],
        check=False,
        timeout_sec=reproduce_timeout_sec,
    )
finally:
    if emu_proc.poll() is None:
        ...
        pgid = os.getpgid(emu_proc.pid)
        os.killpg(pgid, signal.SIGTERM)
```

With `--dry-run` or `--json` the command stops after it builds the plan and prints it. This is the fast way to
see the exact build id, engine binary, and flag list that a given crash implies, without a launch.

### 28.11.3 From root cause to a patch

`autofix` runs CrashAdvisor in `--auto-run` mode to produce an `rca_summary.md`. Then it parses a structured
`actionability:` YAML block out of that markdown. It refuses to proceed unless the analysis marked the crash
fixable:

```python
# Source: hardware/google/aemu/tools/emu-dev-cli/src/commands/crash/autofix.py
is_fixable = action_data.get("fixable", "false").lower() == "true"
target_file = action_data.get("target_file", "unknown")
target_func = action_data.get("target_function", "unknown")
remediation = action_data.get("remediation_summary", "Refer to rca_summary.md")
```

The reported `target_file` is a tree-relative path, so it is resolved against the workspace registered through
`emu-dev-cli source-directory` before anything is dispatched. `analyze` is the umbrella command. With no flags
it runs `find-bug` for quick deduplication feedback and then starts an interactive root-cause session. It
forwards to `file-bug` or `autofix` when those flags are given.

One detail there is worth borrowing regardless of the tool. Before it executes the generated
`investigation_cmd.sh`, it checks `is_path_secure_user_owned` on both the sandbox directory and the script. It
refuses to run anything that is group- or world-writable (`src/commands/crash/analyze.py`). A script assembled
from crash-server data is untrusted input.

---

## 28.12 Try It

These commands assume an emulator build with the `emulator` launcher on your `PATH`. They also assume at least
one configured AVD.

Enable verbose logging for two specific subsystems and watch the boot:

```bash
emulator -avd <your_avd> -debug snapshot,gles -show-kernel
```

Enable detailed log lines (timestamp, thread id, file:line) for every message:

```bash
emulator -avd <your_avd> -debug-time -log-detailed
```

Drive verbose mode from the environment instead of the command line:

```bash
ANDROID_DEBUG=init,console emulator -avd <your_avd>
```

Turn on the most verbose gfxstream graphics logging:

```bash
GFXSTREAM_LOG_LEVEL=verbose emulator -avd <your_avd> -gpu host
```

First source the bundled helper to run with full Vulkan validation. Run from the emulator build output
directory, so the relative `objs/testlib64/layers` path resolves:

```bash
source external/qemu/android/vkdebugenv.sh
emulator -avd <your_avd> -gpu host
```

Collect a combined host/guest Perfetto trace (open the result in the Perfetto UI):

```bash
VPERFETTO_HOST_FILE=host.trace \
VPERFETTO_GUEST_FILE=guest.trace \
VPERFETTO_COMBINED_FILE=combined.trace \
emulator -avd <your_avd>
```

List and inspect local crash reports with the bundled crash tool. The binary is shipped next to the emulator.
Pass `-l` to list and `-d` to symbolize:

```bash
# List minidumps in the local crash database
crashreport -l

# Symbolize a minidump against a symbol directory
crashreport -d /path/to/minidump.dmp objs/build/symbols
```

Disable crash reporting entirely for a session:

```bash
emulator -avd <your_avd> -crash-report-mode disabled
```

---

## Summary

- Logging has two orthogonal axes: a severity floor (`getMinLogLevel`, default `INFO`) and a 64-bit subsystem
  tag mask (`android_verbose`). A line prints only when both gates open.
- The `VERBOSE_TAG_LIST` macro in `android/utils/debug.h` is the single source of truth for log categories. It
  is re-expanded into an enum, a parse table, and a breadcrumb enum, so a new tag updates all three.
- The `-debug`, `-verbose`, `-debug-time`, and `-log-detailed` flags (and the `ANDROID_DEBUG` env var) are
  parsed in `cmdline-option.cpp` and `main-emulator.cpp` into the mask and a formatter selection.
- Crash reporting is out-of-process. A `crashpad_handler` binary started at launch writes minidumps even when
  the emulator's own address space is corrupt. Uploads stay disabled until consent is granted.
- Context travels with the dump as Crashpad string annotations — `command_line`, allow-listed
  `environment_vars`, and an `ERRLOG` stream that captures error/fatal log lines automatically via
  `CrashpadLogSink`.
- `crashhandler_die` and `GenerateDumpAndDie` force a minidump at the fault point with a deliberate null
  dereference. The `HangDetector` and `CrashOnTimeout` convert freezes and slow operations into the same fatal
  path.
- Breakpad is retained for offline work: `crashreport -d` uses Breakpad's `MinidumpProcessor` and
  `dump_syms`-produced symbols to print symbolized stacks plus the annotation bundle as JSON.
- Perfetto tracing runs through a thin in-process shim with a single-branch fast path when disabled.
  `VPERFETTO_*` env vars name the host, guest, and combined trace files. The shim concatenates host and guest
  traces into one timeline.
- Graphics debugging stacks three layers: gfxstream log levels (`GFXSTREAM_LOG_LEVEL`), Perfetto `gfx` track
  events, and Vulkan validation layers wired up by `vkdebugenv.sh`.
- `emu-dev-cli crash` automates triage from a crash ID. `find-bug` symbolizes through CrashAdvisor and
  searches Buganizer in a high-confidence signature tier plus a lower-confidence faulting-function tier. In
  contrast, `autofix` acts only on an `actionability:` block that marked the crash fixable.
- `emu-dev-cli crash reproduce` rebuilds the crashing session from the dump's own annotations: build id,
  target platform, and the `command_line` breadcrumb. It attaches LLDB with
  `-n qemu-system-<arch> --wait-for`, which targets the re-exec'd engine rather than the launcher.

### Key Source Files

| File | Purpose |
|------|---------|
| `hardware/google/aemu/base/include/aemu/base/logging/LogSeverity.h` | Log severity enum and verbose mask C API |
| `hardware/google/aemu/base/include/aemu/base/logging/CLog.h` | `dprint`/`dinfo`/`derror` severity-gated macros |
| `external/qemu/android/android-emu-base/android/utils/debug.h` | `VERBOSE_TAG_LIST` — canonical log category inventory |
| `hardware/google/aemu/base/include/aemu/base/logging/LogTags.h` | Tag enum and `VERBOSE_CHECK`/`VERBOSE_PRINT` macros |
| `external/qemu/android/emu/base/logging/src/android/base/logging/LogConfiguration.cpp` | `android_verbose` mask, `verbose_enable`, verbose-mode toggle |
| `external/qemu/android/emu/cmdline/src/android/cmdline-option.cpp` | `-debug`/`ANDROID_DEBUG` tag parsing into the mask |
| `external/qemu/android/emulator/main-emulator.cpp` | Launcher flag handling and `base_configure_logs` |
| `external/qemu/android/emu/crashreport/src/android/crashreport/CrashSytemInit.cpp` | Starts `crashpad_handler`, attaches context, drives consent/upload |
| `external/qemu/android/emu/crashreport/src/android/crashreport/CrashReporter.cpp` | Annotation bucketing, `GenerateDumpAndDie`, C crash API |
| `external/qemu/android/emu/crashreport/src/android/crashreport/CrashpadLogSink.cpp` | Captures error/fatal logs into the `ERRLOG` annotation |
| `external/qemu/android/emu/crashreport/include/android/crashreport/HangDetector.h` | Looper hang detection that triggers a dump |
| `external/qemu/android/emu/crashreport/src/android/crashreport/CrashUploadTool.cpp` | Offline minidump symbolization with Breakpad + Crashpad |
| `hardware/google/aemu/base/Tracing.cpp` | Perfetto tracing shim with disabled-fast-path |
| `external/qemu/android/third_party/perfetto-tracing-only/perfetto-sdk-tracing-only.cpp` | In-process Perfetto backend, host/guest trace merge |
| `hardware/google/gfxstream/common/logging/logging.cpp` | gfxstream host logger and fatal-to-abort path |
| `hardware/google/gfxstream/host/render_lib_impl.cpp` | `GFXSTREAM_LOG_LEVEL`/`GFXSTREAM_LOG_VERBOSE` env parsing |
| `external/qemu/android/vkdebugenv.sh` | Enables Vulkan validation and api_dump layers |
| `hardware/google/aemu/tools/emu-dev-cli/src/commands/crash/reproduce.py` | Rebuilds a crashing session from dump annotations and attaches LLDB to the QEMU engine |
| `hardware/google/aemu/tools/emu-dev-cli/src/commands/crash/find_bug.py` | Two-tier Buganizer deduplication from crash signature and faulting frame |
| `hardware/google/aemu/tools/emu-dev-cli/src/commands/crash/advisor.py` | Locates and runs the CrashAdvisor symbolization/RCA tool |
