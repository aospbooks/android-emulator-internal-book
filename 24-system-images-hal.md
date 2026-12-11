# Chapter 24: System Images and the Goldfish HAL

Every Android Emulator session boots an ordinary Android system image — the same AOSP build that runs on a
phone, minus the phone. A small family of *virtual* devices makes it run inside QEMU instead of on real
silicon. The project's old codename, **goldfish**, names these devices. Besides them, there is a
second-generation board called **ranchu**.

The guest kernel sees a framebuffer, an audio chip, a battery, an input event device, and a magic "pipe"
device. None of them are real hardware. Each is a QEMU device model on the host. In the guest, a vendor HAL
module matches each one: `gralloc.ranchu`, the `RanchuHWC` composer, the goldfish sensors HAL, and the
goldfish codecs. That module knows how to talk to its host counterpart.

This chapter walks the guest image from the outside in. First comes the partition layout the emulator
assembles. Next comes the ranchu board that exposes the goldfish MMIO devices. Then come the `qemu_pipe` and
address-space transports that carry HAL traffic to the host. Last come the individual HAL modules (graphics,
sensors, audio, camera, media, power) that ride those transports.

The recurring theme is that the goldfish HAL is *thin*. It does not drive silicon. It serializes a request and
hands it to the host. The real work happens there, in the emulator process: GPU rendering, sensor synthesis,
and camera capture.

---

## 24.1 Goldfish and Ranchu: Two Generations of a Virtual Board

The emulator's virtual hardware comes in two layers of naming that frequently confuse newcomers.

- **goldfish** is the original ARMv5/x86 virtual board and, more durably, the *family* of virtual peripherals:
  `goldfish_fb` (framebuffer), `goldfish_audio`, `goldfish_battery`, `goldfish-events` (input),
  `goldfish_pipe`, and `goldfish_sync`. The peripheral names survived every board revision.
- **ranchu** is the modern board, built on QEMU's `virt`-style machine. It keeps the goldfish peripherals but
  moves everything else (CPU, interrupt controller, virtio transports) onto generic, upstream-friendly
  infrastructure. It describes the board to the guest with a flattened device tree (FDT) instead of hard-coded
  addresses.

The ranchu board lives in `external/qemu/hw/arm/ranchu.c`. Its memory map is an enum of fixed MMIO windows,
one per goldfish device:

```c
// Source: external/qemu/hw/arm/ranchu.c
[RANCHU_GOLDFISH_FB]      = { 0x9010000, 0x100 },
[RANCHU_GOLDFISH_BATTERY] = { 0x9020000, 0x1000 },
[RANCHU_GOLDFISH_AUDIO]   = { 0x9030000, 0x100 },
[RANCHU_GOLDFISH_EVDEV]   = { 0x9040000, 0x1000 },
[RANCHU_GOLDFISH_PIPE]    = { 0xa010000, 0x2000 },
[RANCHU_GOLDFISH_SYNC]    = { 0xa020000, 0x2000 },
```

When the board initializes it creates each device with a `create_simple_device()` call that also writes a
device-tree node so the guest kernel can probe it. The device-tree `compatible` strings are the contract
between the host device model and the guest driver:

```c
// Source: external/qemu/hw/arm/ranchu.c
create_simple_device(vbi, pic, RANCHU_GOLDFISH_FB, "goldfish_fb",
                     "google,goldfish-fb\0"
                     "generic,goldfish-fb", 2, 0, 0);
create_simple_device(vbi, pic, RANCHU_GOLDFISH_PIPE, "goldfish_pipe",
                     "google,android-pipe\0"
                     "generic,android-pipe", 2, 0, 0);
```

The root node itself is tagged `compatible = "ranchu"`. The firmware node carries `hardware = "ranchu"`
(`external/qemu/hw/arm/ranchu.c`). This is how userspace and the kernel know they are on the emulator and not
on real hardware.

### 24.1.1 The board-to-guest contract

A guest HAL module never reads `0x9010000` directly. The guest kernel's goldfish drivers bind to the
`compatible` strings and expose ordinary Linux device nodes (`/dev/fb0`, an input event node,
`/dev/qemu_pipe`). The HAL talks to those nodes. The emulator only has to keep two things stable: the MMIO
register layout of each device and the device-tree `compatible` string. Everything above the driver (the HAL,
the framework, and the apps) is unmodified AOSP.

Goldfish device model and guest binding

```mermaid
flowchart TB
    subgraph HOST["Emulator host process (QEMU)"]
        RANCHU["ranchu.c machine"]
        FB["goldfish_fb"]
        AUD["goldfish_audio"]
        BAT["goldfish_battery"]
        EVT["goldfish-events"]
        PIPE["goldfish_pipe"]
        SYNC["goldfish_sync"]
        DT["device tree<br/>(compatible strings)"]
        RANCHU --> FB
        RANCHU --> AUD
        RANCHU --> BAT
        RANCHU --> EVT
        RANCHU --> PIPE
        RANCHU --> SYNC
        RANCHU --> DT
    end
    subgraph GUEST["Guest Android (system image)"]
        KERN["Goldfish kernel drivers"]
        NODES["/dev nodes"]
        HAL["Vendor HAL modules"]
        KERN --> NODES
        NODES --> HAL
    end
    DT --> KERN
    FB -.MMIO + IRQ.-> KERN
    PIPE -.MMIO + IRQ.-> KERN
```

---

## 24.2 Partition Layout and Image Formats

Before any HAL runs, the emulator has to assemble a disk for the guest. The canonical list of images it knows
about is a macro in `external/qemu/android/emu/avd/include/android/avd/info.h`:

```c
// Source: external/qemu/android/emu/avd/include/android/avd/info.h
#define  AVD_IMAGE_LIST \
    _AVD_IMG(KERNEL,"kernel-qemu","kernel") \
    _AVD_IMG(KERNELRANCHU,"kernel-ranchu","kernel") \
    _AVD_IMG(KERNELRANCHU64,"kernel-ranchu-64","kernel") \
    _AVD_IMG(RAMDISK,"ramdisk.img","ramdisk") \
    _AVD_IMG(USERRAMDISK,"ramdisk-qemu.img","user ramdisk") \
    _AVD_IMG(INITSYSTEM,"system.img","init system") \
    _AVD_IMG(INITVENDOR,"vendor.img","init vendor") \
    _AVD_IMG(INITDATA,"userdata.img","init data") \
    _AVD_IMG(INITZIP,"data","init data zip") \
    _AVD_IMG(USERSYSTEM,"system-qemu.img","user system") \
    _AVD_IMG(USERVENDOR,"vendor-qemu.img","user vendor") \
    _AVD_IMG(USERDATA,"userdata-qemu.img", "user data") \
    _AVD_IMG(CACHE,"cache.img","cache") \
    _AVD_IMG(SDCARD,"sdcard.img","SD Card") \
    _AVD_IMG(ENCRYPTIONKEY,"encryptionkey.img","Encryption Key") \
    _AVD_IMG(SNAPSHOTS,"snapshots.img","snapshots") \
    _AVD_IMG(VERIFIEDBOOTPARAMS, "VerifiedBootParams.textproto","Verified Boot Parameters") \
```

The macro is expanded twice: once to build the `AvdImageType` enum (`AVD_IMAGE_KERNELRANCHU`,
`AVD_IMAGE_INITSYSTEM`, and so on) and once to build the filename table. The header comment (`info.h`, near
the top) explains that each AVD is a directory of "kernel/disk images" plus a config file. It also explains
that an AVD lives under a per-AVD content directory described by a small `.ini` file.

### 24.2.1 The "init" / "user" split

Notice that several partitions appear twice: `system.img` versus `system-qemu.img`, `vendor.img` versus
`vendor-qemu.img`, `userdata.img` versus `userdata-qemu.img`. This is the most important structural idea in
the layout.

The `INIT*` images are the **read-only, pristine** images shipped inside the SDK system-image package. The
`USER*` images are the **per-AVD writable** copies that the emulator creates in the AVD content directory. The
first boot derives the writable user image from the pristine init image; subsequent boots reuse the user image
so the guest keeps its state. `-wipe-data` throws away the user `userdata` image and re-derives it from the
init copy. This indirection is what lets one downloaded system image back many independent AVDs without ever
mutating the shared, signed bits.

The image types fall into four groups:

1. **Boot inputs** — `kernel-ranchu`, `kernel-ranchu-64`, `ramdisk.img`. These feed the QEMU `-kernel` /
   `-initrd` machinery and are never written back.
2. **Pristine OS images** — `system.img`, `vendor.img`, `userdata.img` (the `INIT*` set). Read-only, shared
   across AVDs.
3. **Per-AVD writable images** — `system-qemu.img`, `vendor-qemu.img`, `userdata-qemu.img`, `cache.img`,
   `sdcard.img`. Mutable, AVD-private.
4. **Verified-boot and crypto** — `encryptionkey.img` and `VerifiedBootParams.textproto`, which carry the
   dm-verity / AVB parameters the kernel command line needs to mount `/system` and `/vendor` with verification
   enabled.

The formats are ordinary Android partition formats. The system and vendor partitions are typically ext4 (or,
on recent images, mounted from a `super` dynamic-partition container). `userdata` is ext4 with optional
file-based or metadata encryption. The kernel and ramdisk are raw boot artifacts.

The emulator treats them as opaque block images. It presents them to the guest as virtio-block or
goldfish-block disks. The *contents* are standard AOSP, and the dm-verity hash tree is what
`VerifiedBootParams.textproto` describes.

Partition derivation across boots

```mermaid
flowchart TB
    subgraph SDK["SDK system-image package (read-only)"]
        IS["system.img"]
        IV["vendor.img"]
        ID["userdata.img"]
        KR["kernel-ranchu"]
        RD["ramdisk.img"]
    end
    subgraph AVD["AVD content directory (writable)"]
        US["system-qemu.img"]
        UV["vendor-qemu.img"]
        UD["userdata-qemu.img"]
        CA["cache.img"]
    end
    IS -->|"copy on first boot"| US
    IV -->|"copy on first boot"| UV
    ID -->|"derive, re-derive on wipe-data"| UD
    KR --> BOOT["QEMU boot"]
    RD --> BOOT
    US --> GUEST["Mounted guest filesystem"]
    UV --> GUEST
    UD --> GUEST
    CA --> GUEST
```

### 24.2.2 Minor API levels (`37.2`) and property parsing

The emulator tracks both a major and a minor API level for newer Android releases such as `37.2` (Android 17).
`AvdInfo` reads `build.prop`, `vendor-build.prop`, and `boot.prop` via `_avdInfo_getPropertyFile()` in
`external/qemu/android/emu/avd/src/android/avd/info.c`, plus the root AVD `.ini` `target` field.

In `external/qemu/android/emu/avd/src/android/avd/util.c`, `_propertyFile_parseSdkFull()` reads
`ro.build.version.sdk_full` (falling back to `ro.system.build.version.sdk_full`) and splits dotted strings
such as `"37.2"` into major and minor integers. `propertyFile_getApiLevel()` falls back to that major value
when `ro.build.version.sdk` is absent, while `propertyFile_getApiLevelMinor()` returns the minor component
(`2`).

In `info.c`, `_avdInfo_getApiLevel()` and `_avdInfo_getApiLevelMinor()` also parse dotted `target` strings
such as `android-37.2` or `android-37.2-beta1` when initializing an AVD. Callers read those fields through
`avdInfo_getApiLevel()`, `avdInfo_getApiLevelMinor()`, `avdInfo_getApiLevelStr()`, and
`avdInfo_getFullApiNameFromAvd()`, which formats API `37` entries under `"17 (C) - API 37.2"`.

---

## 24.3 The qemu_pipe Transport

Most goldfish HALs do not have a dedicated MMIO device. They share one: the **goldfish pipe**, a fast
bidirectional channel between guest userspace and host code. Its QEMU model is
`external/qemu/hw/misc/goldfish_pipe.c`, whose header comment states its purpose plainly:

```c
// Source: external/qemu/hw/misc/goldfish_pipe.c
** This device provides a virtual pipe device (originally called
** goldfish_pipe and latterly qemu_pipe). This allows the android
** running under the emulator to open a fast connection to the host
** for various purposes including the adb debug bridge and
** (eventually) the opengles pass-through.
```

From the guest's point of view the protocol is: open `/dev/qemu_pipe`, write a NUL-terminated service name,
then read and write that channel. The service name selects which host-side handler gets the bytes. The ADB
pipe documents the exact handshake (`external/qemu/android/android-emu/android/emulation/AdbGuestPipe.h`):

```c
// Source: external/qemu/android/android-emu/android/emulation/AdbGuestPipe.h
//   adbd <--> /dev/qemu_pipe <--> AdbGuestPipe <--> AdbHostListener <--> ADB Server
//
//   1) Guest opens /dev/qemu_pipe and writes 'pipe:qemud:adb:<port>\0' to
//      connect to the ADB pipe service ...
```

The `pipe:` prefix selects a pipe service; `qemud:` selects the qemud multiplexer (see below); the remainder
names a specific qemud service. New pipe service handlers register at emulation-startup time and are
dispatched by the bytes the guest writes after opening the device. The codec path and the large DMA buffer
transfers behind gralloc use the address-space device instead (Section 24.7.3). Sensors, camera, and several
smaller services all ride the pipe through qemud. The graphics render-control channel itself also rides the
pipe (Section 24.4).

### 24.3.1 The qemud multiplexer

`goldfish_pipe` carries raw bytes; it does not know about "services". The **qemud** layer adds that.
`external/qemu/android/emu/hardware/include/android/emulation/android_qemud.h` describes it as "support for
the qemud-based 'services' in the emulator" and exposes a single multiplexer plus a service-registration API:

```c
// Source: external/qemu/android/emu/hardware/include/android/emulation/android_qemud.h
extern QemudMultiplexer* const qemud_multiplexer;

extern QemudService* qemud_service_register(const char* serviceName,
                                            ...
                                            QemudServiceConnect serv_connect,
                                            QemudServiceSave serv_save,
                                            QemudServiceLoad serv_load);
```

A host module calls `qemud_service_register("sensors", ...)`. From then on, any guest that opens
`pipe:qemud:sensors` is routed to that module's connect callback. That callback creates a `QemudClient` to
handle the conversation. The multiplexer lets many independent HAL channels (`sensors`, `camera`,
`boot-properties`, and so on) share the single physical pipe device, each demultiplexed by its service name.

qemud multiplexing over a single pipe

```mermaid
flowchart LR
    subgraph G["Guest"]
        SHAL["Sensors HAL"]
        CHAL["Camera HAL"]
        QP["/dev/qemu_pipe"]
        SHAL -->|"qemud:sensors"| QP
        CHAL -->|"qemud:camera"| QP
    end
    QP -->|"goldfish_pipe MMIO"| MUX["qemud_multiplexer"]
    subgraph H["Emulator host"]
        MUX --> SS["sensors service"]
        MUX --> CS["camera service"]
        SS --> HWS["hw-sensors.cpp"]
        CS --> CAMSVC["camera-service.cpp"]
    end
```

---

## 24.4 Graphics HAL: Gralloc and the RanchuHWC Composer

Graphics is where the goldfish HAL is most elaborate. This is because every pixel buffer the framework
allocates has to be mirrored as a *color buffer* on the host GPU. Two vendor modules cooperate: the gralloc
allocator and the HWComposer.

### 24.4.1 Gralloc over the render-control encoder

The legacy allocator is `device/generic/goldfish-opengl/system/gralloc/gralloc_old.cpp`, built into two HAL
`.so` files by `Android.bp`:

```
// Source: device/generic/goldfish-opengl/system/gralloc/Android.bp
cc_library_shared {
    name: "gralloc.ranchu",
    vendor: true,
    relative_install_path: "hw",
    static_libs: [
        "mesa_goldfish_address_space",
        "libqemupipe.ranchu",
    ],
    ...
}
```

The `relative_install_path: "hw"` and the `gralloc.ranchu` name are what make this a discoverable gralloc HAL:
the framework's HAL loader resolves `gralloc.<ro.hardware.gralloc>` to `/vendor/lib*/hw/gralloc.ranchu.so`.
The two `static_libs` are the transports — `libqemupipe.ranchu` (the guest pipe library) and
`mesa_goldfish_address_space` (the shared-memory device).

When the framework calls `gralloc_alloc`, the module does not allocate GPU memory locally. It opens a
connection to the host renderer and asks it to create a host color buffer:

```cpp
// Source: device/generic/goldfish-opengl/system/gralloc/gralloc_old.cpp
#define DEFINE_HOST_CONNECTION \
    HostConnection *hostCon = createOrGetHostConnection(); \
    ExtendedRCEncoderContext *rcEnc = (hostCon ? hostCon->rcEncoder() : NULL);
```

```cpp
// Source: device/generic/goldfish-opengl/system/gralloc/gralloc_old.cpp
cb->hostHandle = rcEnc->rcCreateColorBuffer(rcEnc, w, h, allocFormat);
```

`HostConnection` is the per-process channel to the host renderer. `rcEnc` is the *render-control encoder*, an
auto-generated stub (see `device/generic/goldfish-opengl/README` on `emugen`). It serializes calls like
`rcCreateColorBuffer` and `rcCloseColorBuffer` and ships them to the host GPU emulation.

Each allocated buffer therefore has two halves. One is a small guest-side `cb_handle_old_t` (an ashmem region
plus metadata, defined in `gralloc_old.cpp`). The other is a host-side color buffer referenced by
`cb->hostHandle`. Freeing the buffer calls `rcEnc->rcCloseColorBuffer(rcEnc, cb->hostHandle)`.

### 24.4.2 RanchuHWC: the HWComposer 3 HAL

Composition is handled by the AIDL HWComposer3 service in `device/generic/goldfish-opengl/system/hwc3/`. Its
`main()` registers a binder service rather than exporting a HAL symbol:

```cpp
// Source: device/generic/goldfish-opengl/system/hwc3/Main.cpp
ALOGI("RanchuHWC (HWComposer3/HWC3) starting up...");
...
auto composer = ndk::SharedRefBase::make<Composer>();
const std::string instance = std::string() + Composer::descriptor + "/default";
binder_status_t status =
    AServiceManager_addService(composer->asBinder().get(), instance.c_str());
```

The service is launched by init from `hwc3.rc` as
`vendor.hwcomposer-3 /vendor/bin/hw/android.hardware.graphics.composer3-service.ranchu`, with
`onrestart restart surfaceflinger`, and advertised in `hwc3.xml` as the AIDL
`android.hardware.graphics.composer3` interface. The composer can take two paths, modeled by interchangeable
`FrameComposer` implementations:

- **HostFrameComposer** offloads composition to the host GPU. `HostFrameComposer.cpp` builds a `ComposeDevice`
  that describes the layers. It calls render-control entry points such as `rcCreateDisplayById`,
  `rcSetDisplayPoseDpi`, and the compose calls on `rcEnc`. This is exactly the same `HostConnection`/`rcEnc`
  channel that gralloc uses.
- **GuestFrameComposer** and **ClientFrameComposer** fall back to CPU composition inside the guest when host
  composition is unavailable.

Display detection and modes go through DRM (`DrmClient`, `DrmConnector`, `DrmCrtc`, `DrmMode` in the same
directory). The DrmClient opens a separate virtio-gpu DRM device via `OpenVirtioGpuDrmFd()` rather than the
legacy goldfish_fb MMIO device. The composer's vsync is driven by a `VsyncThread`. Presentation fences are
coordinated through the goldfish sync device (Section 24.6).

Graphics HAL color-buffer flow

```mermaid
sequenceDiagram
    participant App as App / SurfaceFlinger
    participant GR as gralloc.ranchu
    participant HWC as RanchuHWC (HWC3)
    participant HC as HostConnection / rcEnc
    participant REN as Host renderer
    App->>GR: gralloc_alloc(w, h, format)
    GR->>HC: rcCreateColorBuffer(w, h, format)
    HC->>REN: encoded render-control call
    REN-->>GR: hostHandle
    App->>HWC: present(layers)
    HWC->>HC: rcCompose(ComposeDevice)
    HC->>REN: compose color buffers
    REN-->>HWC: present fence
```

---

## 24.5 Sensors HAL: A Line Protocol Over qemud

The sensors HAL is the cleanest example of a goldfish HAL that is "just" a serializer. The host side lives in
`external/qemu/android/android-emu/android/hw-sensors.cpp`, which registers a qemud service named `sensors`:

```cpp
// Source: external/qemu/android/android-emu/android/hw-sensors.cpp
h->service = qemud_service_register("sensors", 0, h, _hwSensors_connect, ...);
```

The wire format is a human-readable, newline-framed text protocol, documented inline in `hw-sensors.cpp`:

```c
// Source: external/qemu/android/android-emu/android/hw-sensors.cpp
 * - when the qemu-specific sensors HAL module starts, it sends
 *   "list-sensors"
 * - this code replies with a string containing an integer ... bitmap
 * - the HAL module sends "set:<sensor>:<flag>" to enable or disable ...
 * - the HAL module sends "set-delay:<delay>" ...
 * - each timer tick, this code sends sensor reports ...
 *      acceleration:<x>:<y>:<z>
 *      magnetic-field:<x>:<y>:<z>
 *      orientation:<azimuth>:<pitch>:<roll>
```

The conversation is symmetric and trivial for the guest HAL:

1. On startup the HAL sends `list-sensors` and gets back a bitmap of this AVD's sensors (`hw-sensors.cpp`
   handles the 12-byte `list-sensors` message).
2. The HAL enables sensors it wants with `set:accelerometer:1`, and sets the polling interval with
   `set-delay:<ms>`.
3. The host then pushes `acceleration:x:y:z` and friends on a timer (default 800ms), so the HAL just reads
   lines and forwards them to the framework.

There is one piece of cleverness: a `wake` command. The HAL sends `wake` to the host whenever it needs to
unblock its own blocking read thread; the host immediately echoes `wake` back. This ping-pong lets the HAL
stay a simple read-loop without condition variables. The connect callback marks the client as framed
(`qemud_client_set_framing(client, 1)`), so the multiplexer prepends a length to each message and the HAL
reads whole lines atomically.

The values the host streams come from the UI's virtual sensor controls, the accelerometer model, recorded
sensor sessions (`android/sensor_replay/`), or mock providers. The HAL neither knows nor cares where they
originated.

---

## 24.6 Input, Audio, Battery, and Sync: Direct MMIO Devices

Not everything goes through the pipe. Four goldfish peripherals are plain MMIO register files that the guest
kernel drives directly, with the HAL sitting above the resulting Linux device node.

### 24.6.1 Input events

`external/qemu/hw/input/goldfish_events.c` (device-tree `compatible = "google,goldfish-events-keypad"`)
presents an evdev-style register interface. The host injects key, touch, and rotary events through QEMU's
`ui/input` layer. The guest kernel surfaces them as a standard `/dev/input/eventN` node, so the upstream
Android input stack works unmodified. The device handles multitouch with a configurable axis range
(`MTS_TOUCH_AXIS_RANGE_MAX`).

### 24.6.2 Audio

`external/qemu/hw/audio/goldfish_audio.c` is a minimal codec with a tiny register set: write-buffer addresses
and lengths for playback, a read buffer for capture, and an interrupt-status register. The guest audio HAL
writes PCM into guest memory, and programs the buffer registers. Then the device copies the samples into
QEMU's `audio/audio.h` backend (the host's PulseAudio/CoreAudio/WASAPI output):

```c
// Source: external/qemu/hw/audio/goldfish_audio.c
AUDIO_SET_WRITE_BUFFER_1 = 0x08,
AUDIO_SET_WRITE_BUFFER_2 = 0x0C,
AUDIO_WRITE_BUFFER_1     = 0x10,
AUDIO_READ_SUPPORTED     = 0x18,
AUDIO_SET_READ_BUFFER    = 0x1C,
```

### 24.6.3 Battery and power

The power/battery HAL is backed by `external/qemu/hw/misc/goldfish_battery.c`, whose register file mirrors the
Linux power-supply class almost field-for-field:

```c
// Source: external/qemu/hw/misc/goldfish_battery.c
BATTERY_AC_ONLINE   = 0x08,
BATTERY_STATUS      = 0x0C,
BATTERY_HEALTH      = 0x10,
BATTERY_PRESENT     = 0x14,
BATTERY_CAPACITY    = 0x18,
BATTERY_VOLTAGE     = 0x1C,
BATTERY_TEMP        = 0x20,
```

When you change the charge level or AC state in the extended-controls UI (or via the console `power`
commands), the host writes these registers. It also raises an interrupt with `BATTERY_STATUS_CHANGED` /
`AC_STATUS_CHANGED` set. The guest's goldfish power-supply driver reports the new values up to the framework's
battery service, which is what drives the status-bar battery icon. There is no separate "power HAL pipe" — the
data path is the register file plus an IRQ.

### 24.6.4 Sync and fences

`external/qemu/hw/misc/goldfish_sync.c` provides host-backed sync timelines so the guest can create real fence
file descriptors for buffers that the *host* is still rendering. The HWC and gralloc paths use it to express
"this color buffer is done compositing" without busy-waiting. The guest gets a fence fd immediately. The host
signals the corresponding timeline (via `goldfish_sync_timeline_inc` over the host->guest
`SYNC_REG_BATCH_COMMAND` path) when the GPU work completes. (The opposite-direction guest->host command
`SYNC_GUEST_CMD_TRIGGER_HOST_WAIT` is the guest asking the host to wait on host GPU/CPU work, not a timeline
signal.) This is the glue that lets the host-composited graphics path participate in Android's normal
fence-based buffer lifecycle.

Direct-MMIO HAL data paths

```mermaid
flowchart TB
    subgraph HOST["Emulator host"]
        UIIN["ui/input layer"]
        GEV["goldfish_events"]
        GAU["goldfish_audio"]
        AUOUT["host audio backend"]
        BATUI["battery / power UI"]
        GBA["goldfish_battery"]
        GPU["host GPU fences"]
        GSY["goldfish_sync"]
        UIIN --> GEV
        GAU --> AUOUT
        BATUI --> GBA
        GPU --> GSY
    end
    IDRV["evdev driver (guest)"]
    ADRV["audio driver (guest)"]
    BDRV["power-supply driver (guest)"]
    SDRV["sync driver (guest)"]
    GEV -->|"MMIO + IRQ"| IDRV
    ADRV -->|"MMIO buffers"| GAU
    GBA -->|"MMIO + IRQ"| BDRV
    GSY -->|"signal timeline"| SDRV
```

---

## 24.7 Camera and Media HALs

Two HALs carry bulk pixel data and therefore need more than a text channel: the camera and the video codecs.

### 24.7.1 Camera over qemud

The camera HAL talks to `external/qemu/android/android-emu/android/camera/camera-service.cpp`, which registers
a qemud service literally named `camera`:

```cpp
// Source: external/qemu/android/android-emu/android/camera/camera-service.cpp
static constexpr char kServiceCamera[] = "camera";
QemudService* serv = qemud_service_register(kServiceCamera, 0,
        this, &connectStatic, nullptr, nullptr);
```

The protocol is a small set of text queries (`list`, `connect`, `start`, `frame`, `stop`, `disconnect`)
declared as string-view constants in the same file. `list` enumerates the cameras the host exposes (real
webcams found by `camera_enumerate_devices`, plus the synthetic fake/emulated camera). `connect` opens one.
`start` configures the pixel format and frame size. Each `frame` query pulls a captured frame. The host does
pixel-format conversion when the guest requests a format the webcam cannot produce natively, replying with
explicit error strings such as `"No conversion exist for the requested pixel format"`.

### 24.7.2 Goldfish codecs over shared memory

Hardware video decode is emulated by the goldfish codecs in `device/generic/goldfish-opengl/system/codecs/`.
There are two generations: a legacy OpenMAX (`omx/`) plugin and the current Codec2 (`c2/`) service. init
starts the Codec2 service as `android.hardware.media.c2@1.0-service-goldfish`. It creates a
`GoldfishComponentStore` that hands out AVC (H.264), HEVC, VP8, and VP9 decoders (`c2/decoders/avcdec`,
`hevcdec`, `vpxdec`).

The decoders do not decode on the guest CPU. They forward compressed bitstreams to the host through the
**address-space** transport, abstracted by `GoldfishMediaTransport` in
`device/generic/goldfish-opengl/system/codecs/c2/decoders/base/include/goldfish_media_utils.h`. The interface
is deliberately tiny — pick a codec and an operation, then ping the host:

```cpp
// Source: device/generic/goldfish-opengl/system/codecs/c2/decoders/base/include/goldfish_media_utils.h
enum class MediaCodecType : __u8 { VP8Codec, VP9Codec, H264Codec, HevcCodec, Max };
enum class MediaOperation : __u8 {
    InitContext, DestroyContext, DecodeImage, GetImage, Flush, Reset, SendMetadata, Max
};
```

The implementation opens the goldfish address-space device, allocates a shared region, maps it into the guest,
and uses an address-space *ping* to signal the host. The ping carries metadata that encodes which codec and
which operation to run:

```cpp
// Source: device/generic/goldfish-opengl/system/codecs/c2/decoders/base/goldfish_media_utils.cpp
struct address_space_ping pingInfo;
pingInfo.metadata = makeMetadata(type, op, offSetToStartAddr);
pingInfo.offset = mOffset;
if (goldfish_address_space_ping(mHandle, &pingInfo) == false) {
    ALOGE("failed to ping host");
    ...
}
```

Because the region is shared host/guest memory, the guest never copies frame data across a pipe. It writes the
compressed input into the mapped region and pings `DecodeImage`. After `GetImage`, it reads decoded YUV (or a
host color-buffer handle) back from the same region.

The implementation (`goldfish_media_utils.cpp`) subdivides the ~32 MB shared region into 32 base lots of 1 MB
each. `getMemorySlot` / `returnMemorySlot` hand out these lots so multiple decoder instances can share the
region. A single decoder can grab a larger contiguous span (the slot search assigns 32M, 16M, 8M, 4M, 2M, or
1M depending on concurrency).

### 24.7.3 The address-space device

The transport underneath both the codecs and the DMA-capable gralloc path is
`external/qemu/hw/pci/goldfish_address_space.c`. It is a PCI device that hands out host-physical memory the
guest can map directly. `GoldfishAddressSpaceOps` carries only snapshot load/save hooks: the `load` and `save`
callbacks that `goldfish_address_space_set_service_ops` installs. Subdevice-type multiplexing for Graphics,
Media, and other zero-copy consumers happens at the host-common address-space layer. There, the `ping`
metadata field selects which context handles each connection:

```c
// Source: external/qemu/hw/pci/goldfish_address_space.c
void goldfish_address_space_set_service_ops(const GoldfishAddressSpaceOps *ops) {
    s_goldfish_address_space_ops = ops ? ops : &goldfish_address_space_null_ops;
}
```

Media decode over the address-space transport

```mermaid
sequenceDiagram
    participant C2 as C2GoldfishAvcDec
    participant T as GoldfishMediaTransport
    participant AS as goldfish_address_space (PCI)
    participant MED as Host media decoder
    C2->>T: getMemorySlot()
    C2->>T: writeParam(input ptr, len)
    T->>AS: ping(metadata = H264, DecodeImage)
    AS->>MED: dispatch by subdevice Media
    MED-->>AS: decoded frame in shared region
    C2->>T: ping(metadata = H264, GetImage)
    T-->>C2: read YUV from mapped region
```

---

## 24.8 How a HAL Module Is Selected at Boot

Two mechanisms decide which goldfish HAL actually loads, and they differ by HAL generation.

- **Legacy `hw_module_t` HALs** (the old gralloc) are resolved by suffix. The framework's `hw_get_module()`
  reads a build property such as `ro.hardware.gralloc` and `dlopen`s `gralloc.<value>.so` from
  `/vendor/lib*/hw/`. The emulator's product config sets that property to `ranchu` (or `goldfish`), which is
  why `Android.bp` builds both `gralloc.ranchu` and `gralloc.goldfish` from the same `gralloc_old.cpp`.
- **AIDL/HIDL HALs** (HWC3, Codec2, and increasingly everything else) are registered as services. An `init`
  `.rc` file launches the binary. The binary calls `AServiceManager_addService`. A vendor interface manifest
  (`hwc3.xml`, the codec service `.xml`) tells the framework which implementation backs a given interface.
  There is no filename-suffix magic; the manifest is the binding.

In both cases these modules live in the *vendor* partition (`vendor: true` in every `Android.bp` shown above).
This is exactly why the partition split in Section 24.2 keeps a separate `vendor.img`. The goldfish HAL is
vendor code layered on top of a generic system image.

HAL selection by generation

```mermaid
flowchart TB
    subgraph LEGACY["Legacy HAL"]
        PROP["ro.hardware.gralloc = ranchu"]
        LOADER["hw_get_module()"]
        SO["/vendor/.../hw/gralloc.ranchu.so"]
        PROP --> LOADER
        LOADER --> SO
    end
    subgraph SVC["AIDL / HIDL HAL"]
        RC["init .rc service"]
        BIN["/vendor/bin/hw/...-service.ranchu"]
        SM["servicemanager"]
        XML["vendor manifest .xml"]
        RC --> BIN
        BIN -->|"addService"| SM
        XML -.declares.-> SM
    end
```

### 24.8.1 UWB `virtserialport` cutover on Android 37.2 images

Some virtual devices attach differently depending on the guest system image's build properties. In
`external/qemu/android-qemu2-glue/main.cpp`, the launcher enables UWB when the `Uwb` feature is on or
`ro.vendor.uwb.dev` is set, adding `-chardev netsim,id=uwb`. `android::qemu2::UseUwbVirtserialport()` in
`external/qemu/android-qemu2-glue/utils/uwb_device.h` then decides between
`-device virtserialport,chardev=uwb,name=uwb` and `-device virtconsole,chardev=uwb,name=uwb`:

```cpp
// Source: external/qemu/android-qemu2-glue/utils/uwb_device.h
constexpr bool UseUwbVirtserialport(std::string_view vendor_uwb_dev,
                                    std::string_view sdk_full,
                                    std::string_view build_id) {
    if (!vendor_uwb_dev.empty()) {
        return vendor_uwb_dev == "/dev/uwb0";
    }
    if (sdk_full != "37.2") {
        return false;
    }
    ...
    return yymmdd < 260804 || yymmdd >= 260821;
}
```

When `ro.vendor.uwb.dev` is present in `vendor-build.prop`, the host attaches `virtserialport` only when
`ro.vendor.uwb.dev == "/dev/uwb0"`. Any other value (such as `/dev/hvc2`) attaches `virtconsole`.

Android `37.2` SDK zips omit `vendor-build.prop`, so `ro.vendor.uwb.dev` is missing. For non-`37.2` images
with an empty property, `UseUwbVirtserialport()` returns `false` (`virtconsole`). For `37.2` images
(`ro.build.version.sdk_full` or `ro.system.build.version.sdk_full` equal to `"37.2"`), it parses the six-digit
`YYMMDD` date from `ro.build.id`. Pre-cutover `37.2` builds in `[260804, 260821)` (such as
`CP41.260814.003.B1`) still expect `virtconsole` (`/dev/hvc2`), whereas `260821+` builds switched to
`/dev/uwb0` (`virtserialport`). Dates before `260804` or unparseable build IDs also fall through to
`virtserialport`.

### 24.8.2 Generic foldable AVDs

Generic foldable AVDs require host-supplied configuration because system images ship no device-specific assets
or overlays for them. `avdInfo_isGenericFoldable()` in `external/qemu/android/emu/avd/src/android/avd/info.c`
(declared in `external/qemu/android/emu/avd/include/android/avd/info.h`) matches the two generic SDK profiles:
`"foldable_4_3"` ("Foldable (4:3 inner display)") and `"foldable_1_1"` ("Foldable (1:1 inner display)").

When `android_foldable_is_pixel_fold()` is active, two host hooks compensate for the missing system-image
assets:

- At launch, `prepareSkinConfig()` in `external/qemu/android-qemu2-glue/main.cpp` maps generic foldable
  profiles to the `"pixel_fold"` directory. It copies `device_state_configuration.xml`,
  `display_layout_configuration.xml`, `display_settings.xml`, and `extra_feature.xml` from
  `/data/misc/pixel_fold/` into `/data/system/`.
- After boot, `bootCompleteFunction()` in
  `external/qemu/android/android-emu/android/emulation/QemuMiscPipe.cpp` calls `publishHingeDisplayFeature()`.
  Because two-display generic foldables lack a device overlay, that helper writes the AVD's hinge bounds to
  `settings put global display_features` over adb.

`external/qemu/android/android-emu/android/metrics/DependentMetrics.cpp` also maps `"foldable_4_3"` and
`"foldable_1_1"` to dedicated device-name enums (`FOLDABLE_4_3` and `FOLDABLE_1_1`).

---

## 24.9 Putting It Together: Boot to First Frame

Tracing a single cold boot ties the layers together. The emulator assembles the partitions. The ranchu board
exposes the goldfish devices. The kernel binds drivers by device-tree `compatible` strings. init starts the
vendor HAL services. Then the framework starts to talk to the host.

1. The emulator resolves the AVD's images from `AVD_IMAGE_LIST`, derives the writable `*-qemu.img` copies if
   needed, and boots `kernel-ranchu` with `ramdisk.img`.
2. `ranchu.c` builds the device tree; the guest kernel probes `goldfish_fb`, `goldfish_pipe`, `goldfish_sync`,
   and the rest by `compatible` string.
3. init mounts `/system` and `/vendor` (with AVB parameters from `VerifiedBootParams.textproto`). Then it
   starts vendor services: `vendor.hwcomposer-3` (RanchuHWC), the Codec2 goldfish service, and the sensor and
   camera HALs.
4. SurfaceFlinger loads `gralloc.ranchu`, which opens a `HostConnection` and starts creating host color
   buffers via `rcCreateColorBuffer`.
5. RanchuHWC composes those color buffers on the host (`HostFrameComposer` to `rcCompose`). It uses goldfish
   sync fences to stay inside Android's normal buffer protocol. Then the first frame appears in the emulator
   window.

End-to-end boot data flow

```mermaid
flowchart LR
    IMG["AVD images"] --> BOOT["kernel-ranchu boot"]
    BOOT --> DT["ranchu device tree"]
    DT --> DRV["Goldfish kernel drivers"]
    DRV --> INIT["init starts vendor HALs"]
    INIT --> GRALLOC["gralloc.ranchu"]
    INIT --> HWC["RanchuHWC"]
    GRALLOC -->|"rcCreateColorBuffer"| REN["Host renderer"]
    HWC -->|"rcCompose"| REN
    REN --> FRAME["First frame on screen"]
```

---

## 24.10 Try It

These commands assume a built emulator and an installed system image. Replace `<avd>` with one of your AVD
names from `emulator -list-avds`.

- List the disk images the emulator knows how to assemble. Confirm the init/user split by looking inside an
  AVD content directory:

```bash
emulator -list-avds
# Then look inside the AVD content directory for userdata-qemu.img, cache.img,
# and the config.ini that points at the read-only system.img / vendor.img.
```

- Start an emulator with verbose init logging and watch the goldfish HAL services come up:

```bash
emulator -avd <avd> -verbose -show-kernel 2>&1 | grep -iE "ranchu|goldfish|hwcomposer|gralloc"
```

- From an adb shell, confirm which gralloc and composer the running guest selected:

```bash
adb shell getprop ro.hardware.gralloc
adb shell dumpsys SurfaceFlinger | grep -i composer
adb shell lshal | grep -iE "composer3|media.c2"
```

- Watch the sensors framework state after changing the virtual accelerometer in extended controls:

```bash
adb shell dumpsys sensorservice | head -40
```

- Inspect the device tree the ranchu board handed the guest, including the goldfish `compatible` strings:

```bash
adb shell 'ls /proc/device-tree/ && cat /proc/device-tree/firmware/android/hardware 2>/dev/null'
```

- Verify the goldfish pipe device exists in the guest:

```bash
adb shell 'ls -l /dev/qemu_pipe; ls -l /dev/goldfish_* 2>/dev/null'
```

---

## Summary

- The emulator's virtual hardware is the **goldfish** peripheral family on the **ranchu** board
  (`external/qemu/hw/arm/ranchu.c`). The board exposes `goldfish_fb`, `goldfish_audio`, `goldfish_battery`,
  `goldfish-events`, `goldfish_pipe`, and `goldfish_sync`. It describes them to the guest with device-tree
  `compatible` strings.
- A guest **system image** is assembled from the partition set in `AVD_IMAGE_LIST` (`info.h`). The set has
  read-only `INIT*` images shared across AVDs, per-AVD writable `*-qemu.img` copies, boot artifacts, and
  verified-boot parameters.
- Most HALs share one transport, the **goldfish pipe** (`/dev/qemu_pipe`). **qemud**
  (`qemud_service_register`) multiplexes it into named services. Bulk data uses the **goldfish address-space**
  PCI device for zero-copy shared memory.
- The **graphics** HAL is the richest. `gralloc.ranchu` mirrors every buffer as a host color buffer via
  `rcCreateColorBuffer`. `RanchuHWC` (AIDL HWComposer3) composes them on the host through the same
  `HostConnection`/`rcEnc` render-control channel.
- The **sensors** HAL is a newline-framed text protocol (`list-sensors`, `set:...`, `acceleration:x:y:z`) over
  `qemud:sensors`. The **camera** HAL uses a similar `connect`/`start`/`frame` protocol. The **codecs** ping
  compressed bitstreams to the host through shared address-space memory slots.
- **Input, audio, battery/power, and sync** are direct MMIO register files plus interrupts, with the HAL
  sitting above ordinary Linux device nodes.
- HAL selection differs by generation. Legacy HALs load by `ro.hardware.*` filename suffix from
  `/vendor/.../hw/`. AIDL/HIDL HALs are launched by init `.rc` files and bound through vendor interface
  manifests. All of it is vendor code on top of a generic system image.
- The AVD layer parses dotted minor API levels such as `37.2` (`util.c`, `info.c`). For UWB, `uwb_device.h`
  selects `virtserialport` vs `virtconsole` from `ro.vendor.uwb.dev == "/dev/uwb0"` or the `37.2` `260821+`
  build-date cutover. For generic foldable AVDs (`foldable_4_3`, `foldable_1_1`), the host supplies
  `pixel_fold` configs and hinge display features.

### Key Source Files

| File | Purpose |
|------|---------|
| `external/qemu/hw/arm/ranchu.c` | Ranchu board: memory map, goldfish devices, device tree |
| `external/qemu/android/emu/avd/include/android/avd/info.h` | `AVD_IMAGE_LIST` partition definitions, minor API level, and `avdInfo_isGenericFoldable` |
| `external/qemu/android/emu/avd/src/android/avd/info.c` | AVD property loading, minor API level parsing, generic foldable profile check |
| `external/qemu/android/emu/avd/src/android/avd/util.c` | `ro.build.version.sdk_full` major/minor API level parser |
| `external/qemu/android-qemu2-glue/utils/uwb_device.h` | `UseUwbVirtserialport` cutover logic for `ro.vendor.uwb.dev` and `37.2` builds |
| `external/qemu/android-qemu2-glue/main.cpp` | UWB chardev/device wiring and `prepareSkinConfig` generic foldable asset copy |
| `external/qemu/android/android-emu/android/emulation/QemuMiscPipe.cpp` | Post-boot `publishHingeDisplayFeature` adb configuration for generic foldables |
| `external/qemu/hw/misc/goldfish_pipe.c` | Goldfish pipe device model (`/dev/qemu_pipe` transport) |
| `external/qemu/android/emu/hardware/include/android/emulation/android_qemud.h` | qemud multiplexer and service registration API |
| `device/generic/goldfish-opengl/system/gralloc/gralloc_old.cpp` | `gralloc.ranchu`/`gralloc.goldfish` allocator over render-control |
| `device/generic/goldfish-opengl/system/hwc3/Main.cpp` | RanchuHWC HWComposer3 (HWC3) AIDL service entry point |
| `device/generic/goldfish-opengl/system/hwc3/HostFrameComposer.cpp` | Host-GPU composition path for HWC3 |
| `external/qemu/android/android-emu/android/hw-sensors.cpp` | Host sensors qemud service and line protocol |
| `external/qemu/android/android-emu/android/camera/camera-service.cpp` | Host camera qemud service |
| `device/generic/goldfish-opengl/system/codecs/c2/decoders/base/include/goldfish_media_utils.h` | Goldfish media transport interface |
| `external/qemu/hw/pci/goldfish_address_space.c` | Address-space PCI device for zero-copy shared memory |
| `external/qemu/hw/misc/goldfish_battery.c` | Battery/power register model |
