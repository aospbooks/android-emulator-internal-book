# Chapter 15: Audio

The guest Android system thinks it is talking to a real sound card. It writes PCM samples into a hardware
buffer, the "card" raises an interrupt when that buffer drains, and the guest refills it. None of that
hardware exists.

On the emulator host, a chain starts at an emulated MMIO or virtio device and flows through QEMU's mixing
engine. The chain ends at a platform backend. That backend hands bytes to PulseAudio, CoreAudio, or winaudio.
When nobody is listening, it hands them to a clock-driven null sink.

The same engine fans the playback stream out to capturers. These capturers feed screen recording, WebRTC
streaming, and the gRPC `streamAudio` endpoint. The engine also accepts injected samples from `injectAudio`. A
test can use them to play a WAV file straight into the guest microphone.

This chapter follows that chain in both directions. We start with the two audio devices the guest can see: the
legacy `goldfish_audio` MMIO card and the modern `virtio-snd` PCI card. Then we descend into QEMU's `AUD_*`
API and the `SWVoice`/`HWVoice` mixing model. Next come the host backend drivers and how one is picked.
Finally we cover the android-emu control plane: the `AudioOutputEngine`/`AudioCaptureEngine` abstraction, the
capture-tap and microphone-forwarder glue, and the gRPC streaming surface.

---

## 15.1 Two Guest-Visible Sound Cards

The emulator can expose one of two sound devices to the guest, chosen at launch time. Which one appears
depends on a feature flag and the guest API level, decided in `buildSoundhwParam()`.

```cpp
// Source: external/qemu/android-qemu2-glue/main.cpp
static std::string buildSoundhwParam(const int apiLevel,
                                     const AndroidHwConfig* hw) {
    std::string param;
    std::string props;

    if (feature_is_enabled(kFeature_VirtioSndCard)) {
        param = "virtio-snd-pci";
    } else if (apiLevel >= 26 || targetIsX86) {
        /* for those system images that don't have the virtio-snd driver yet. */
        param = "hda";
    } else {
        return "";
    }
```

The result is passed to QEMU as a `-soundhw` argument (`args.add2("-soundhw", soundhw.c_str())` in the same
file). When the AVD disables a direction, `hw->hw_audioInput` / `hw->hw_audioOutput` are folded in as
`input=off` / `output=off` properties. The `VirtioSndCard` flag is feature number 89 in the feature-control
table (`external/qemu/android/emu/feature/test/android/featurecontrol/FeatureControl_unittest.cpp`). It is the
one knob that switches the whole guest contract from the goldfish register protocol to a virtio queue
protocol.

On ARM `ranchu`/`virt` boards the goldfish card is wired directly into the machine's device tree rather than
through `-soundhw`. The board reserves an MMIO window and an IRQ for it and instantiates the device with the
right `compatible` strings.

```c
// Source: external/qemu/hw/arm/ranchu.c
create_simple_device(vbi, pic, RANCHU_GOLDFISH_AUDIO, "goldfish_audio",
                     "google,goldfish-audio\0"
                     "generic,goldfish-audio", 2, 0, 0);
```

### 15.1.1 The selection summary

The two cards are not interchangeable from the guest's point of view: one is a custom MMIO register block, the
other a standards-track virtio device. The emulator commits to one at boot.

How the emulator decides which audio device to expose:

```mermaid
flowchart TD
    START["emulator launch"] --> FF{"kFeature_VirtioSndCard enabled?"}
    FF -->|yes| VS["-soundhw virtio-snd-pci"]
    FF -->|no| LVL{"apiLevel >= 26 or x86?"}
    LVL -->|yes| HDA["-soundhw hda fallback"]
    LVL -->|no| NONE["no -soundhw, ARM board wires goldfish_audio"]
    VS --> GUEST["guest sees virtio sound card"]
    HDA --> GUEST2["guest sees Intel HDA"]
    NONE --> GUEST3["guest sees goldfish_audio MMIO"]
```

*Figure 15-1: Audio device selection at emulator launch*

## 15.2 The Goldfish Audio Device

`goldfish_audio` is the original Android Emulator sound card: a single `SysBusDevice` exposing a 0x100-byte
MMIO register window and one IRQ line. It is defined entirely in one file,
`external/qemu/hw/audio/goldfish_audio.c`. The register map is a small enum at the top of that file.

The device exposes these register groups:

- output buffer registers: `AUDIO_SET_WRITE_BUFFER_1/2` point the device at guest physical buffers (plus
  `_HIGH` halves for 64-bit guest addresses). `AUDIO_WRITE_BUFFER_1/2` tell it how many bytes are ready
- input buffer registers: `AUDIO_READ_SUPPORTED`, `AUDIO_SET_READ_BUFFER`, `AUDIO_START_READ`, and
  `AUDIO_READ_BUFFER_AVAILABLE` handle microphone capture
- interrupt registers: `AUDIO_INT_STATUS` and `AUDIO_INT_ENABLE` carry the buffer-empty and buffer-full flags
  that drive the IRQ

The output path uses two ping-pong buffers so the guest can keep one full while the device drains the other.
Each buffer is a `goldfish_audio_buff` that caches the guest physical address, a length, and a host-side
staging `data` pointer. When the guest writes `AUDIO_WRITE_BUFFER_1`, the device copies the guest buffer into
its staging area and marks the output voice active.

```c
// Source: external/qemu/hw/audio/goldfish_audio.c
static void goldfish_audio_write_buffer(struct goldfish_audio_state *s,
        unsigned int buf, uint32_t length)
{
    if (s->current_buffer == -1)
        s->current_buffer = buf;
    goldfish_audio_buff_set_length(&s->out_buffs[buf], length);
    goldfish_audio_buff_read(&s->out_buffs[buf]);
    AUD_set_active_out(s->voice, 1);
}
```

`goldfish_audio_buff_read()` is a `cpu_physical_memory_read()` of the guest buffer into the host staging area
— this is the moment guest sample bytes cross into the host. Actual playback happens later, in the
timer-driven callback (§15.4).

### 15.2.1 Fixed output format, 8 kHz mono input

The output voice is opened with a hard-coded format in `goldfish_audio_realize()` (44100 Hz, two channels,
signed 16-bit), gated on `s->output`. The 8000 Hz mono microphone input voice is not opened here; it is opened
lazily in `goldfish_audio_get_voicein()` when the guest first starts a read.

```c
// Source: external/qemu/hw/audio/goldfish_audio.c
as.freq = 44100;
as.nchannels = 2;
as.fmt = AUD_FMT_S16;
as.endianness = AUDIO_HOST_ENDIANNESS;
s->voice = AUD_open_out (
    &s->card, NULL, "goldfish_audio", s,
    goldfish_audio_callback, &as);
```

The MMIO window is mapped before the voices open, by design. `goldfish_audio_realize()` carries a comment that
the MMIO must be set up whether or not voice initialization succeeds. Otherwise `sysbus_mmio_map_common()`
would assert. So even on a host with no working audio backend, the register block still exists and the guest
driver still probes cleanly.

### 15.2.2 The output drain callback

`goldfish_audio_callback()` is the function QEMU invokes when the host backend has room for more samples. Its
`free` argument is the number of bytes the backend can accept. The callback flushes the current buffer first,
then the other, and raises a buffer-empty interrupt for whichever drained.

```c
// Source: external/qemu/hw/audio/goldfish_audio.c
static bool goldfish_audio_flush(struct goldfish_audio_state *s, int buf,
        int *free, uint32_t *new_status)
{
    struct goldfish_audio_buff *b = &s->out_buffs[buf];
    int to_write = audio_MIN(b->length, *free);
    if (!to_write)
        return false;
    int written = AUD_write(s->voice, b->data + b->offset, to_write);
    ...
    if (!goldfish_audio_buff_length(b))
        *new_status |= buf ? AUDIO_INT_WRITE_BUFFER_2_EMPTY :
                AUDIO_INT_WRITE_BUFFER_1_EMPTY;
    return true;
}
```

When both buffers are empty the callback sets `current_buffer = -1` and calls
`AUD_set_active_out(s->voice, 0)` to pause the voice; the guest will reactivate it on the next write. The
buffer-empty bits OR'd into `int_status` get gated by `int_enable` and pushed onto the IRQ line with
`qemu_set_irq()`. The guest reads `AUDIO_INT_STATUS` (which lowers the IRQ) to learn which buffer it may now
refill.

Goldfish output buffer life cycle as the device ping-pongs between two guest buffers:

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Buf0Ready : guest writes AUDIO_WRITE_BUFFER_1
    Buf0Ready --> Buf0Draining : AUD callback, flush buf0
    Buf0Draining --> Buf0Empty : buffer fully written
    Buf0Empty --> IRQ : set WRITE_BUFFER_1_EMPTY
    IRQ --> Idle : guest reads INT_STATUS, refills
    Buf0Ready --> Buf1Ready : guest writes AUDIO_WRITE_BUFFER_2
    Buf1Ready --> Buf0Draining : both buffers queued
```

*Figure 15-2: Goldfish output buffer life cycle*

## 15.3 The virtio-snd Device

`virtio-snd` is the modern path, implemented in `external/qemu/hw/audio/virtio-snd.c`. Instead of a register
block it is a virtio device with four virtqueues, defined as constants at the top of the file.

```c
// Source: external/qemu/hw/audio/virtio-snd.c
#define VIRTIO_SND_QUEUE_CTL    0
#define VIRTIO_SND_QUEUE_EVENT  1
#define VIRTIO_SND_QUEUE_TX     2
#define VIRTIO_SND_QUEUE_RX     3
```

The control queue carries the configuration protocol — query info, set PCM params, prepare/start/stop/release
a stream. The event queue is allocated but its handler is annotated `// not implemented`. The TX queue carries
playback PCM frames from guest to host; the RX queue carries capture frames from host to guest. The queues are
created in `virtio_snd_device_realize()`, which also registers the QEMU sound card and constructs each PCM
stream.

```c
// Source: external/qemu/hw/audio/virtio-snd.c
snd->ctl_vq = virtio_add_queue(vdev, ..., virtio_snd_handle_ctl);
snd->event_vq = virtio_add_queue(vdev, 2, virtio_snd_handle_event);  // not implemented
snd->tx_vq = virtio_add_queue(vdev, ..., virtio_snd_handle_tx);
snd->rx_vq = virtio_add_queue(vdev, ..., virtio_snd_handle_rx);
```

The device advertises its topology through the virtio config space: a count of jacks, PCM streams, and channel
maps. There are two jacks (a microphone jack and a speaker jack, defined in `jack_infos[]`) and a fixed set of
PCM streams. The supported format is signed 16-bit (`VIRTIO_SND_PCM_FORMAT S16`). It works at any of seven
sample rates from 8000 Hz to 48000 Hz. The format is packed into a 16-bit descriptor by
`VIRTIO_SND_PACK_FORMAT16`.

### 15.3.1 Opening a host voice on demand

Goldfish opens its output voice at realize time with a fixed format. virtio-snd is different. It opens a host
voice only when the guest prepares a stream, and it uses the format the guest actually requested.
`virtio_snd_voice_open()` unpacks the guest's 16-bit format word into a QEMU `audsettings`. Then it tries to
open the voice. If the host rejects the request, it falls back to fewer channels.

```c
// Source: external/qemu/hw/audio/virtio-snd.c
struct audsettings as = virtio_snd_unpack_format(kernel_format16);
if (is_output_stream(stream)) {
    if (stream->snd->enable_output_prop) {
        for (as.nchannels = MIN(as.nchannels, VIRTIO_SND_PCM_AUD_NUM_MAX_CHANNELS);
             as.nchannels > 0; --as.nchannels) {
            stream->voice.out = AUD_open_out(&stream->snd->card, NULL,
                                             g_stream_name[stream->id],
                                             stream, &stream_out_cb, &as);
            if (stream->voice.out) {
                AUD_set_active_out(stream->voice.out, 1);
                ...
```

### 15.3.2 PCM frames, ring buffers, and silence

When the host backend asks for output, `stream_out_cb_locked()` drains the stream's host-PCM ring buffer into
the voice with `AUD_write()`. If the guest falls behind and the ring is empty, the device does not stall the
backend. It synthesizes silence so the host clock keeps advancing.

```c
// Source: external/qemu/hw/audio/virtio-snd.c
if (min_write_sz > 0) {
    int16_t scratch[AUD_SCRATCH_SIZE];
    // Insert `min_write_sz` bytes of silence.
    fill_silence(scratch, MIN(sizeof(scratch), min_write_sz));
    ...
}
```

`fill_silence()` is deliberately not zero-fill; it writes a small `+2, -2` meander so the gap is visible in a
captured waveform during debugging. On the capture side, `stream_in_cb_locked()` does the reverse. It reads
from the voice with `AUD_read()` into the ring buffer. The RX queue drains that buffer toward the guest.

There is one platform quirk worth knowing. On Linux, the device opens the microphone voice eagerly at realize
time as a workaround (`linux_mic_workaround`). Otherwise the voice produces no audio when the device opens it
lazily on the guest's request. On every other platform the input voice opens on demand. The comment cites bug
b/292115117 and expects the workaround to disappear after a QEMU upgrade.

virtio-snd data flow across the four virtqueues:

```mermaid
flowchart TD
    subgraph GUEST["Guest kernel virtio-snd driver"]
        CTL["control: prepare/start/stop"]
        TXG["TX: playback PCM"]
        RXG["RX: capture PCM"]
    end
    subgraph DEV["virtio-snd device on host"]
        H1["virtio_snd_handle_ctl"]
        H2["virtio_snd_handle_tx"]
        H3["virtio_snd_handle_rx"]
        RING_TX["TX hpcm_buf<br/>(per TX stream)"]
        RING_RX["RX hpcm_buf<br/>(per RX stream)"]
    end
    VOICE["AUD_open_out / AUD_open_in"]
    CTL --> H1
    H1 -->|"opens voice"| VOICE
    TXG --> H2 --> RING_TX
    RING_TX -->|"AUD_write in stream_out_cb"| VOICE
    VOICE -->|"AUD_read in stream_in_cb"| RING_RX
    RXG -->|"empty RX descs"| H3
    RING_RX -->|"hpcm_to_gpcm via timer"| RXG
```

*Figure 15-3: virtio-snd data flow across the four virtqueues*

## 15.4 The AUD_* API and the Voice Model

Both devices speak the same downstream API: the `AUD_*` functions declared in `external/qemu/audio/audio.h`.
This is the seam between "emulated sound card" and "host audio." The model is documented at length in
`external/qemu/android/docs/AUDIO.TXT`, and the vocabulary it establishes is worth internalizing.

The four object types in the voice model:

- `QEMUSoundCard` models one emulated sound card; a device registers it with `AUD_register_card()`
- `SWVoiceOut` / `SWVoiceIn` model an emulated output or input on that card — created with `AUD_open_out()` /
  `AUD_open_in()`, each tied to a device callback
- `HWVoiceOut` / `HWVoiceIn` model the host backend's actual output or input
- `CaptureVoiceOut` is a tap that copies a `HWVoiceOut`'s stereo stream to listeners, created with
  `AUD_add_capture()`

Each `SWVoiceOut` is bound to one `HWVoiceOut`, but several software voices can share a hardware voice; the
engine mixes them. Per `AUDIO.TXT`, the `HWVoiceOut` owns a fixed-size circular buffer of stereo samples and a
`clip()` function that converts that buffer into the backend's native format. Each `SWVoiceOut` owns a
`conv()` function and a `ratio` value (target-over-source frequency, scaled by `1 << 32`). It resamples as it
mixes into the shared stereo buffer.

### 15.4.1 The audio timer as the system clock

The whole subsystem is pulsed by one periodic timer. `audio_init()` creates it on the virtual clock:

```c
// Source: external/qemu/audio/audio.c
s->ts = timer_new_ns(QEMU_CLOCK_VIRTUAL, audio_timer, s);
```

The default period is 100 Hz (`conf.period.hertz = 100`). On every tick, the engine does these steps for each
`HWVoiceOut`. First it computes how many samples are "live" (the minimum across active software voices of
`total_hw_samples_mixed`). Then it calls the hardware voice's `run_out` to push those samples to the backend.
Then it calls each software voice's device callback with a `free` count, so the device refills the stereo
buffer. `AUDIO.TXT` reduces it to pseudo-code:

```c
// Source: external/qemu/android/docs/AUDIO.TXT
every sound timer ticks:
  for hw in list_HWVoiceOut:
     live = MIN([sw.total_hw_samples_mixed for sw in hw.list_SWVoiceOut ])
     if live > 0:
        played = hw.run_out(live)
        ...
    for sw in hw.list_SWVoiceOut:
        free = hw.samples - sw.total_hw_samples_mixed
        if free > 0:
            sw.callback(sw, free)
```

This is why `goldfish_audio_callback` and `stream_out_cb` both receive a `free`/`avail` byte count and respond
with `AUD_write()`: they are the `sw.callback` in this loop. Recording is the mirror image — the `HWVoiceIn`
acquires samples into its buffer and the software input voices consume them via `AUD_read()`.

The mixing model from emulated card down to a host backend:

```mermaid
flowchart TD
    DEV["Emulated card<br/>(goldfish or virtio-snd)"] -->|"AUD_write()"| SW["SWVoiceOut<br/>conv + resample"]
    SW -->|"mix into"| HW["HWVoiceOut<br/>stereo circular buffer"]
    HW -->|"clip()"| BE["Backend buffer<br/>(pulse / coreaudio / winaudio)"]
    HW -.->|"AUD_add_capture tap"| CAP["CaptureVoiceOut<br/>listeners"]
    TIMER["audio_timer @ 100 Hz"] -.->|"pulse"| HW
    TIMER -.->|"callback(free)"| DEV
```

*Figure 15-4: QEMU audio mixing model and capture tap*

## 15.5 Host Backends and Driver Selection

The bottom of the stack is a set of platform backend drivers, each a `struct audio_driver` registered into a
global list. The drivers present in this tree, found by their `.name` fields, cover every host platform plus
several special-purpose sinks.

The registered backend drivers and their purposes:

- `alsa`, `oss`, `pa` (PulseAudio): Linux backends
- `coreaudio`: macOS backend
- `dsound` and a Windows native `winaudio`: Windows backends
- `sdl`: a portable SDL backend
- `spice`: routes audio to a SPICE client
- `wav`: writes playback to a `.wav` file instead of a speaker
- `none`: the null sink — timer-driven, produces and consumes nothing
- `fwd`: the microphone-forwarder pseudo-driver (§15.6)

Selection is priority-ordered. `audio.c` builds a priority list whose first entry wins by default. Then
`audio_init()` honors an explicit `QEMU_AUDIO_DRV` request first. After that it falls back through the list,
and finally to `none`.

```c
// Source: external/qemu/audio/audio.c
if (drvname) {
    driver = audio_driver_lookup(drvname);
    if (driver) {
        done = !audio_driver_init(s, driver);
    } ...
}
if (!done) {
    for (i = 0; !done && i < ARRAY_SIZE(audio_prio_list); i++) {
        driver = audio_driver_lookup(audio_prio_list[i]);
        if (driver && driver->can_be_default) {
            done = !audio_driver_init(s, driver);
        }
    }
}
if (!done) {
    driver = audio_driver_lookup("none");
    ...
    dolog("warning: Using timer based audio emulation\n");
}
```

### 15.5.1 set_audio_drv: how the emulator overrides QEMU_AUDIO_DRV

QEMU normally reads `QEMU_AUDIO_DRV` from the environment. The Android fork adds an in-process override so the
emulator can choose the driver programmatically. `set_audio_drv()` stashes a name, and `audio_get_conf_str()`
returns it whenever the key is `QEMU_AUDIO_DRV`.

```c
// Source: external/qemu/audio/audio.c
void set_audio_drv(const char* name) {
    s_audio_drv_name = name;
}
static const char *audio_get_conf_str (const char *key, ...) {
    if (s_audio_drv_name && !strcmp(key, "QEMU_AUDIO_DRV")) {
        val = s_audio_drv_name;
    } else {
        val = getenv(key);
    }
    ...
```

`vl.c` calls `set_audio_drv()` during startup, defaulting to `"none"` in headless or test situations and
otherwise propagating `QEMU_AUDIO_DRV`. The `none` driver is not a failure mode — it is a fully supported
sink. With no host backend, the audio timer still runs. The guest still sees buffers drain on schedule, and
the capture taps still see the mixed stream. That is exactly what a headless CI box or a WebRTC-only
deployment wants: correct timing and a tappable stream without ever opening a speaker.

### 15.5.2 The QEMU 11 CoreAudio Backend and Deadlock Fix

On macOS, `external/qemu/audio/coreaudio.c` uses the rewritten CoreAudio driver backported from QEMU 11. Each
voice is a `CoreaudioVoice` (`struct coreaudioVoice`) with an internal ring buffer (`buf_emul`). `BUFFER_SIZE`
defaults to 512 frames and `BUFFER_COUNT` defaults to 4 periods. Each voice also holds a
`pthread_mutex_t buf_mutex` locked via `ca_voice_lock()` and `ca_voice_unlock()`. A four-state `running_state`
field tracks `CA_VOICE_STOPPED`, `CA_VOICE_RUNNING`, `CA_VOICE_STARTING`, and `CA_VOICE_STOPPING`.

During initialization, `ca_init_voice_locked()` queries the default OS device via `ca_get_os_device()`,
rejects aggregate devices (`cs_is_aggregate_device()`), and registers property listeners for device and format
changes (`ca_handle_voice_change()`). If the host sample rate or PCM format differs from QEMU's settings
(`ca_is_converter_required()`), it allocates an `AudioConverterRef`. It then selects the converter-backed
IOProc (`ca_out_device_wconv_ioproc` or `ca_in_device_wconv_ioproc`) instead of the direct copy IOProc
(`ca_out_device_ioproc` or `ca_in_device_ioproc`).

The state machine also resolves a macOS mutex deadlock. On macOS 11.3.1 and later, CoreAudio's IOThread
acquires an internal `HALB_Guard` lock (`HALB_Mutex::Lock()` inside `HALC_ProxyIOContext::IOWorkLoop()`)
before invoking the registered IOProc, which acquires `ca_voice_lock()`. Meanwhile, `AudioDeviceStart()`,
`AudioDeviceStop()`, `AudioObjectGetPropertyData()`, and `AudioObjectRemovePropertyListener()` also acquire
`HALB_Guard`. Calling `AudioDeviceStart()` or `AudioDeviceStop()` while holding `ca_voice_lock()` causes an
AB-BA deadlock between the QEMU main loop and the CoreAudio IOThread.

```c
// Source: external/qemu/audio/coreaudio.c
if (enable) {
    core->running_state  = CA_VOICE_STARTING;
    ca_voice_unlock(core);
    status = AudioDeviceStart(core->device_id, core->ioprocid);
    ca_voice_lock(core);
    core->running_state = (status == kAudioHardwareNoError)
            ? CA_VOICE_RUNNING : CA_VOICE_STOPPED;
} else {
    core->running_state = CA_VOICE_STOPPING;
    ca_voice_unlock(core);
    status = AudioDeviceStop(core->device_id, core->ioprocid);
    ca_voice_lock(core);
    core->running_state = CA_VOICE_STOPPED;
}
```

`ca_update_voice_running_state_locked()` sets the transitional `CA_VOICE_STARTING` or `CA_VOICE_STOPPING`
state, releases `ca_voice_lock()` around the CoreAudio start/stop call, and re-acquires it to commit the final
state. Concurrent callers in `ca_update_voice_running_state_locked()` or `ca_handle_voice_change()` call
`ca_busywait_while_state_changing_locked()` to yield the lock and sleep until any transitional state finishes.

### 15.5.3 Displayless AI Glasses Audio Profiles

Audio-only AI Glasses AVDs have no guest screen and report a dedicated device identifier to metrics. In
`external/qemu/android/emu/metrics/protos/studio_stats.proto`, `EmulatorAvdInfo` defines
`AI_GLASSES_AUDIO_DEVICE = 63` alongside `AI_GLASSES_DEVICE = 60`. `getDeviceName()` in
`external/qemu/android/android-emu/android/metrics/DependentMetrics.cpp` maps the AVD device ID
`"ai_glasses_displayless"` to `AI_GLASSES_AUDIO_DEVICE`, separating audio-only glasses telemetry from glasses
with displays (`"ai_glasses_device"`).

## 15.6 The android-emu Audio Control Plane

QEMU's `AUD_*` API is C and lives deep in the device layer. The android-emu codebase needs to play and capture
audio from C++ subsystems (screen recording, WebRTC, and gRPC) without each of them reaching into QEMU
internals. The abstraction is a pair of engine interfaces in
`external/qemu/android/android-emu/android/emulation/`.

The control-plane interfaces and their backers:

- `AudioOutputEngine` (`AudioOutputEngine.h`): an interface to open a host output, `write()` PCM into it, and
  `close()`. A single instance is registered with `AudioOutputEngine::set()` and fetched with
  `AudioOutputEngine::get()`
- `AudioCapturer` (`AudioCapture.h`): a subclass overrides `onSample(buf, size)` to receive the mixed audio
  byte stream
- `AudioCaptureEngine` (`AudioCaptureEngine.h`): holds an output-tap instance and an input instance, selected
  by an `AudioMode` enum, and starts/stops capturers

The concrete implementations live in the glue layer and wrap the `AUD_*` API. `qemu-setup.cpp` wires them up
at emulation start:

```cpp
// Source: external/qemu/android-qemu2-glue/qemu-setup.cpp
android::emulation::AudioCaptureEngine::set(
        new android::qemu::QemuAudioCaptureEngine());
android::emulation::AudioCaptureEngine::set(
        new android::qemu::QemuAudioInputEngine(),
        android::emulation::AudioCaptureEngine::AudioMode::AUDIO_INPUT);
android::emulation::AudioOutputEngine::set(
        new android::qemu::QemuAudioOutputEngine());
```

`QemuAudioOutputEngine::open()` is a thin shim: validate the channel count, register a `QEMUSoundCard`,
translate the `AudioFormat` enum to QEMU's `audfmt_e` with a `convert()` switch, then `AUD_open_out()`. Its
`write()` is a direct `AUD_write()`. The media player and the recording subsystem use this path to push a
decoded audio track into the mixing engine that the guest also uses.

### 15.6.1 The output capture tap

`QemuAudioCaptureEngine` is the output side. It installs an `AUD_add_capture()` tap on the mixed output
stream, so listeners receive a copy of everything the guest plays. The capture op set hands each chunk to the
registered `AudioCapturer`.

```cpp
// Source: external/qemu/android-qemu2-glue/audio-capturer.cpp
static void my_capture(void* opaque, void* buf, int size)
{
    AudioState* state = (AudioState*)opaque;
    state->bytes += size;
    if (state->capturer != nullptr) {
        state->capturer->onSample(buf, size);
    }
}
```

`start()` builds `audsettings` from the capturer's requested rate/bits/channels, fills an `audio_capture_ops`
with `my_capture`, and calls `AUD_add_capture()`. Multiple capturers can be active at once, because they are
keyed in an `unordered_map`. So the recorder, a WebRTC stream, and a gRPC `streamAudio` client can each
receive the same mixed output independently.

The recording subsystem's `AudioProducer` is one such consumer; it wraps an `AudioCapturer` whose `onSample`
feeds the video encoder
(`external/qemu/android/android-ui/modules/aemu-recording/src/android/recording/audio/AudioProducer.cpp`). The
WebRTC `InprocessAudioSource` is another; it opens a `QemuAudioOutputStream` at 44100 Hz stereo S16 and
forwards each frame to libwebrtc's `OnData`
(`external/qemu/android/android-webrtc/android-webrtc/emulator/webrtc/capture/InprocessAudioSource.cpp`).

### 15.6.2 The microphone forwarder

Microphone injection cannot use the capture-tap mechanism — a tap reads the output stream; injection must
write the input stream. `QemuAudioInputEngine` instead drives the `audio_forwarder`, a small subsystem in
`external/qemu/audio/audio_forwarder.c` that temporarily swaps the active input driver so injected samples
become the guest's microphone feed.

```cpp
// Source: external/qemu/android-qemu2-glue/audio-capturer.cpp
int QemuAudioInputEngine::start(android::emulation::AudioCapturer* capturer)
{
    ...
    audio_capture_ops ops;
    ops.notify = my_notify;
    ops.capture = my_microphone;
    ops.destroy = my_destroy;
    return audio_forwarder_enable(&as, &ops, my_microphone_avail, capturer);
}
```

The forwarder is the `fwd` pseudo-driver. A comment in `audio_forwarder.c` is blunt about the technique. It
modifies the global audio state to "interject a new active driver." It saves the previous input voice and
configuration, so they can be restored on `audio_forwarder_disable()`.

A virtio-snd device registers its input voice with the forwarder via `audio_forwarder_register_card()` during
realize, and unregisters it during unrealize. Only one forwarder can be active at a time. For this reason
`QemuAudioInputEngine` guards entry with an atomic `compare_exchange_strong`, and the gRPC layer rejects a
second concurrent microphone.

The two capture mechanisms — output tap versus input forwarder:

```mermaid
flowchart TD
    subgraph OUT["Output capture path"]
        MIX["HWVoiceOut mixed stream"] -->|"AUD_add_capture"| TAP["CaptureVoiceOut"]
        TAP --> CB["my_capture -> onSample"]
        CB --> REC["recorder / WebRTC / gRPC"]
    end
    subgraph IN["Input forwarder path"]
        INJ["injected PCM"] --> FWD["audio_forwarder fwd driver"]
        FWD -->|"swaps active input voice"| INVOICE["SWVoiceIn"]
        INVOICE --> GUESTMIC["guest microphone"]
    end
```

*Figure 15-5: Output capture tap versus input microphone forwarder*

### 15.6.3 VmLock Synchronization, allow_real_audio, and Looper Marshaling

gRPC worker threads start and stop `QemuAudioCaptureEngine` and `QemuAudioInputEngine` asynchronously from the
QEMU main loop where `audio_timer` runs. Without synchronization, worker threads could mutate `mCapturerMap`
while `audio_timer` reads it. Concurrent `start()` and `stop()` calls could also race and overwrite the saved
`g_prev_sw` and `g_prev_hw` voice state inside `external/qemu/audio/audio_forwarder.c`.

To serialize these transitions, `QemuAudioCaptureEngine::start()`, `QemuAudioCaptureEngine::stop()`,
`QemuAudioInputEngine::start()`, and `QemuAudioInputEngine::stop()` in
`external/qemu/android-qemu2-glue/audio-capturer.cpp` all acquire `android::RecursiveScopedVmLock` (QEMU's Big
Lock / BQL). The required lock order is:

1. `VmLock` via `android::RecursiveScopedVmLock`.
2. `g_deactivation_mutex` inside `external/qemu/audio/audio_forwarder.c`.
3. `RingStreambuf` internal mutex inside `capturer->onSample()` or `available()`.

Inside `audio_forwarder.c`, `audio_forwarder_enable()` and `audio_forwarder_disable()` null-check `g_prev_sw`,
`g_prev_hw`, and `g_active_sw` before calling `AUD_set_active_in()`, and `audio_forwarder_disable()` exits
early if `g_deactivation_mutex` was never initialized. In
`external/qemu/android/android-grpc/services/emulator-controller/server/src/android/emulation/control/audio/AudioStream.cpp`,
`AudioStreamCapturer` initializes `mRunning = false` and calls `engine->stop(this)` in its destructor only
when `start(this)` succeeded.

Host microphone privacy uses a separate lock-free rule. `AUD_read()` in `external/qemu/audio/audio.c` checks
`allow_real_audio` after reading from the backend. When false, `mute_microphone()` overwrites the buffer with
a deterministic test waveform. Real audio is enabled only via `-allow-host-audio` in `external/qemu/vl.c`,
`audio_forwarder_enable()`, or the Qt UI toggle.

```cpp
// Source: external/qemu/android-qemu2-glue/qemu-vm-operations-impl.cpp
static bool is_real_audio_allowed() {
    std::lock_guard<std::mutex> lock(sRealAudioLock);
    return qemu_is_real_audio_allowed();
}

static void allow_real_audio(bool allow) {
    bool changed = false;
    {
        std::lock_guard<std::mutex> lock(sRealAudioLock);
        changed = qemu_is_real_audio_allowed() != allow;
        qemu_allow_real_audio(allow);
    }

    if (changed) {
        sRealAudioEventSupport.notifyListeners(allow);
    }
}
```

Acquiring `VmLock` inside `is_real_audio_allowed()` and `allow_real_audio()` previously deadlocked the
emulator. The Qt UI thread calls both functions directly while constructing `ExtendedWindow` and
`MicrophonePage`. That inverted lock order whenever the QEMU main loop held `VmLock` and waited on a
synchronous `runOnUiThread` call (such as `skin_winsys_get_device_pixel_ratio`). Instead,
`qemu_allow_real_audio()`, `qemu_is_real_audio_allowed()`, and `AUD_read()` in `external/qemu/audio/audio.c`
access `allow_real_audio` with `atomic_set()` and `atomic_read()`. `qemu-vm-operations-impl.cpp` synchronizes
listener checks solely with `sRealAudioLock`.

Other gRPC and UI paths invoke C agents that mutate QEMU main-loop timers or QEMUD charpipes. Examples include
physical-model targets and telephony SMS or phone-number updates in `EmulatorService.cpp`. Those paths avoid
`VmLock` on worker threads and dispatch work onto the QEMU main loop via
`android::base::ThreadLooper::runOnMainLooperAndWaitForCompletion()`.

## 15.7 Streaming Audio over gRPC

The control-plane engines surface to clients through two RPCs on the emulator controller service, declared in
`emulator_controller.proto`.

```proto
// Source: external/qemu/android/android-grpc/python/aemu-grpc/src/aemu/proto/emulator_controller.proto
rpc streamAudio(AudioFormat) returns (stream AudioPacket) {}
rpc injectAudio(stream AudioPacket) returns (google.protobuf.Empty) {}
```

`streamAudio` is server-streaming: the client sends one `AudioFormat`, and the server emits an `AudioPacket`
roughly every 20–30 ms while the device produces audio. `injectAudio` is client-streaming: the client pushes
`AudioPacket`s into the guest microphone. The `AudioFormat` message is small. It contains a sampling rate,
mono/stereo, and a `SampleFormat` of either `AUD_FMT_U8` or `AUD_FMT_S16`. It also contains a `DeliveryMode`
that lets injection run blocking or real-time.

### 15.7.1 QemuAudioOutputStream and QemuAudioInputStream

The handlers bridge gRPC to the capture engines through two adapter classes in `AudioStream.cpp`.
`QemuAudioOutputStream` owns an `AudioStreamCapturer` that registers as an output capturer. Each `onSample()`
callback pushes bytes into a blocking ring buffer. `read()` pulls a frame out for the next packet.

```cpp
// Source: external/qemu/android/android-grpc/services/emulator-controller/server/src/android/emulation/control/audio/AudioStream.cpp
int QemuAudioOutputStream::onSample(void* buf, int n) {
    return mAudioBuffer.sputn(reinterpret_cast<char*>(buf), n);
}
```

`AudioStreamCapturer` chooses output or input mode in its constructor by calling
`AudioCaptureEngine::get(mAudioMode)->start(this)`. In output mode it taps the mixed stream; in input mode it
drives the microphone forwarder. `QemuAudioInputStream::onSample()` is the inverse. The forwarder calls it to
*pull* samples (`sgetn`) when the guest wants microphone data. The gRPC handler fills the buffer with
`write()`.

### 15.7.2 The injectAudio handler

`injectAudio` in `EmulatorService.cpp` shows the full life cycle. It enforces a single active microphone. It
reads the first packet to learn the format. It constructs a `QemuAudioInputStream`. Then it loops: it reads
packets and writes them into the input ring until the client disconnects.

```cpp
// Source: external/qemu/android/android-grpc/services/emulator-controller/server/src/android/emulation/control/EmulatorService.cpp
if (!mInjectAudioCount.compare_exchange_strong(expectActive, 1)) {
    return Status(::grpc::StatusCode::FAILED_PRECONDITION,
                  "There can be only one microphone active", "");
}
...
QemuAudioInputStream aos(pkt.format(), 100ms, audioQueueTime);
if (!aos.good()) {
    return Status(::grpc::StatusCode::FAILED_PRECONDITION,
                  "Unable to register microphone.", "");
}
```

When the client closes the stream, the handler does not drop the tail of the buffer. It writes silence for up
to `audioQueueTime` (300 ms). This flushes the queued samples into the guest before the handler tears down the
input path.

The sampling rate is capped at 48 kHz, matching Android's practical ceiling. The mirror handler,
`streamAudio`, uses a 30 ms frame window (at 44100 Hz this yields 1320 samples per channel) and a 30 ms read
timeout. It defaults an unset rate to 44100 Hz before it constructs the output stream. The constant
`kSrcNumSamples = 512` appears in the handler as a documentary note about QEMU's internal audio block size.
The handler does not use it to compute the gRPC frame.

End-to-end gRPC audio out and in:

```mermaid
sequenceDiagram
    participant Client as gRPC client
    participant Svc as EmulatorService
    participant Stream as QemuAudio Stream
    participant AUD as QEMU AUD layer
    participant Eng as AudioCaptureEngine
    Client->>Svc: streamAudio(AudioFormat)
    Svc->>Stream: new QemuAudioOutputStream
    Stream->>Eng: start output capturer
    Eng->>AUD: AUD_add_capture
    AUD-->>Stream: onSample(buf) per tick
    Stream-->>Svc: read() one frame
    Svc-->>Client: AudioPacket
    Client->>Svc: injectAudio(AudioPacket stream)
    Svc->>Stream: new QemuAudioInputStream
    Stream->>Eng: start input forwarder
    Client->>Svc: AudioPacket
    Svc->>Stream: write(buf)
    AUD-->>Stream: onSample pulls samples
    Stream-->>AUD: guest microphone fed
```

*Figure 15-6: End-to-end gRPC audio streaming and microphone injection*

## 15.8 Snapshots and State Versioning

Both devices participate in snapshots, but with very different surfaces. The goldfish device carries an
explicit save version constant, `AUDIO_STATE_SAVE_VERSION 3` in `goldfish_audio.c`, with a comment to bump it
whenever the `goldfish_audio_state` struct changes. The buffer addresses, lengths, interrupt status, and the
`current_buffer` ping-pong index are all serializable scalars, so the device restores cleanly. On resume, the
guest's next register access simply continues the protocol.

virtio-snd defines `VIRTIO_SND_SNAPSHOT_VERSION 1` and registers a `vmstate` description named `"virtio-snd"`.
The host voices are reopened lazily through the `prepare`/`start` control sequence. So a restored stream that
was mid-playback re-establishes its voice when the guest re-issues control commands. The audio subsystem
itself registers `vmstate_audio` in `audio_init()`. It also installs a VM-change-state handler, so the audio
timer quiesces when the VM pauses. Without the handler, the warning in `audio_init()` notes that "Audio can
continue looping even after stopping the VM."

## 15.9 Try It

Run these against a built emulator from the SDK or this tree.

Inspect the audio device the guest actually has. Boot an AVD, then from the guest shell over adb look for the
card:

```bash
adb shell cat /proc/asound/cards
adb shell dmesg | grep -i -E "goldfish_audio|virtio_snd|virtio-snd"
```

Force QEMU to a specific host backend or to the null sink, and watch the selection log:

```bash
QEMU_AUDIO_DRV=none emulator -avd <name> -verbose 2>&1 | grep -i "audio"
QEMU_AUDIO_DRV=wav  emulator -avd <name>   # writes playback to a wav file
```

Use the bundled Python sample to inject a WAV file into the guest microphone over gRPC. The sample reads the
file and calls `injectAudio`:

```bash
# The emulator prints its gRPC port to stdout; pass it to the sample client.
python3 external/qemu/android/android-grpc/python/samples/src/audio/inject_audio.py --help
```

Confirm the single-microphone rule. Open two `injectAudio` streams at once. Observe that the second returns
`FAILED_PRECONDITION` with "There can be only one microphone active". This is the guard in
`EmulatorService::injectAudio`.

Read the model itself. `external/qemu/android/docs/AUDIO.TXT` is the canonical description of the
`SWVoice`/`HWVoice` mixing loop and is short enough to read end to end.

## Summary

- The guest sees one of two sound cards, chosen at launch by `buildSoundhwParam()` in
  `android-qemu2-glue/main.cpp`: the legacy `goldfish_audio` MMIO device or the modern `virtio-snd-pci`
  device. The `VirtioSndCard` feature flag gates the choice.
- `goldfish_audio` is a single MMIO register block with two ping-pong output buffers and buffer-empty/full
  interrupts. It opens its host voice at a fixed 44.1 kHz stereo S16 and an 8 kHz mono microphone.
- `virtio-snd` uses four virtqueues (control, event, TX, RX). It opens host voices on demand at the
  guest-requested format. When the guest under-runs, it inserts a `+2,-2` silence meander and does not stall
  the host clock.
- Both devices talk to QEMU's `AUD_*` API. The API models emulated `SWVoice` objects that mix into shared
  `HWVoice` stereo buffers. A 100 Hz `audio_timer` on the virtual clock pulses all of it.
- Host backends (`alsa`, `oss`, `pa`, `coreaudio`, `dsound`, `winaudio`, `sdl`, `spice`, `wav`, `none`, `fwd`)
  are priority-ordered. `set_audio_drv()` lets the emulator override `QEMU_AUDIO_DRV` in-process. `none` is a
  fully supported timer-driven sink. On macOS, the QEMU 11 `coreaudio` driver manages transitional
  `CA_VOICE_STARTING`/`CA_VOICE_STOPPING` states outside `buf_mutex` to prevent a `HALB_Guard` AB-BA deadlock.
- Displayless AI Glasses AVDs (`"ai_glasses_displayless"`) map to `AI_GLASSES_AUDIO_DEVICE` in metrics to
  distinguish audio-only glasses from display-equipped glasses.
- The android-emu control plane exposes `AudioOutputEngine` for playback. It also exposes an
  `AudioCapturer`/`AudioCaptureEngine` output tap via `AUD_add_capture`. A microphone forwarder (the `fwd`
  driver) swaps the active input voice for injection.
- `QemuAudioCaptureEngine` and `QemuAudioInputEngine` hold `VmLock` (BQL) before `g_deactivation_mutex` to
  serialize gRPC worker threads against `audio_timer`. Meanwhile, `allow_real_audio` uses `atomic_read()` and
  `atomic_set()` in `audio.c` so Qt UI queries never acquire `VmLock` and invert lock order.
- Two gRPC RPCs surface this to clients. `streamAudio` server-streams mixed output frames. `injectAudio`
  client-streams PCM into the single guest microphone and flushes with silence on close.

### Key Source Files

| File | Purpose |
|------|---------|
| external/qemu/hw/audio/goldfish_audio.c | Legacy MMIO sound card: registers, ping-pong buffers, IRQs |
| external/qemu/hw/audio/virtio-snd.c | virtio sound card: control/TX/RX queues, PCM streams, silence fill |
| external/qemu/audio/audio.c | Voice model, mixing loop, audio timer, driver selection, `set_audio_drv`, atomic `allow_real_audio` |
| external/qemu/audio/audio.h | The `AUD_*` API: cards, voices, captures |
| external/qemu/audio/coreaudio.c | QEMU 11 macOS CoreAudio driver with `AudioConverterRef` support and deadlock-safe state transitions |
| external/qemu/android/docs/AUDIO.TXT | Canonical description of the SWVoice/HWVoice model |
| external/qemu/audio/audio_forwarder.c | `fwd` pseudo-driver that swaps the active input voice for mic injection |
| external/qemu/android-qemu2-glue/audio-output.cpp | `QemuAudioOutputEngine` wrapping `AUD_open_out`/`AUD_write` |
| external/qemu/android-qemu2-glue/audio-capturer.cpp | `VmLock`-synchronized output capture tap and microphone-forwarder engines |
| external/qemu/android-qemu2-glue/qemu-vm-operations-impl.cpp | Lock-order-safe `allow_real_audio` / `is_real_audio_allowed` VM operations |
| external/qemu/android/android-emu/android/emulation/AudioOutputEngine.h | Generic playback engine interface |
| external/qemu/android-qemu2-glue/main.cpp | `buildSoundhwParam` device selection |
| external/qemu/android/android-emu/android/metrics/DependentMetrics.cpp | Maps `"ai_glasses_displayless"` to `AI_GLASSES_AUDIO_DEVICE` |
| external/qemu/android/android-grpc/services/emulator-controller/server/src/android/emulation/control/audio/AudioStream.cpp | gRPC output/input stream adapters |
