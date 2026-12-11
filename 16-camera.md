# Chapter 16: Camera

A guest app that opens `Camera2` or `CameraX` expects real pixels. It expects a preview surface, a YUV capture
stream, and a view that tilts as the phone tilts. There is no physical sensor behind the emulator, so the host
has to manufacture those frames.

It does this in one of two ways. It can render a 3D *virtual scene*. The same physical model that powers the
accelerometer and gyroscope drives the viewpoint of this scene. Or it can forward frames from a real webcam
plugged into the host.

In both cases the host produces the frames. It converts them to a pixel format that suits the guest. Then it
sends them across a qemud pipe channel to the goldfish camera HAL inside the guest.

This chapter follows a frame through the whole pipeline, from the moment the AVD configuration is read. The
frame goes through the host-side camera service that registers the `camera` qemud service. Next it goes into
the per-camera capture backends (virtual scene and V4L2 webcam) and through the libyuv-based format
conversion. Last, it goes over one of three wire protocols. These protocols decide how the converted pixels
reach guest memory. The whole pipeline lives in `external/qemu/android/android-emu/android/camera/`, with the
scene renderer rooted in `external/qemu/android/android-emu/android/virtualscene/` and a gRPC control surface
in `external/qemu/android/android-grpc/`.

---

## 16.1 Source Selection at AVD Boot

The camera subsystem comes up once, during machine setup. In `external/qemu/vl.c` the emulator calls
`android_camera_service_init()`, defined in
`external/qemu/android/android-emu/android/camera/camera-service.cpp`. That function constructs a single
static `CameraService` object, and "all the interesting things happen in the ctor."

```cpp
// Source: external/qemu/android/android-emu/android/camera/camera-service.cpp
void android_camera_service_init(void) {
    // All the interesting things happen in the ctor.
    static CameraService s_cameraService;
}
```

The constructor reads `hw_camera_back` and `hw_camera_front` from the AVD hardware config
(`camera-service.cpp`) and maps each one to a frame source. These strings come from the `-camera-back` and
`-camera-front` command-line options, documented in `external/qemu/android/emu/cmdline/src/android/help.c`:
`emulated`, `webcam<N>`, `environment`, `imagefile:<file>`, `videofile:<file>`, `image360:<file>`, or `none`.

### 16.1.1 The Seven Camera Source Types

Every frame producer is classified by a `CameraSourceType` enum in
`external/qemu/android/android-emu/android/camera/camera-common.h`. There are seven of them: `kWebcam` (a real
host camera), `kVirtualScene` (the 3D scene), `kVideoPlayback`, `kVideofile`, `kImagefile`, `kImage360`, and
`kEnvironment`. This last source is the environment scene defined in `environment.ini`. The constructor's
`if`/`else` ladder in `camera-service.cpp` decides which one applies for each direction. Then it calls either
`virtualscenecameraSetup` or `webcamSetup` to register a `CameraInfo` record.

```c
// Source: external/qemu/android/android-emu/android/camera/camera-common.h
typedef enum CameraSourceType {
    kWebcam,         /* A webcam camera device enumerated on the host. */
    kVirtualScene,   /* Renders a virtual environment on the host. */
    kVideoPlayback,
    kVideofile,      /* Feeds in frames from a video file. */
    kImagefile,      /* Feeds in a static image. */
    kImage360,       /* A panoramic image playback camera. */
    kEnvironment,    /* Feeds content from environment.ini. */
} CameraSourceType;
```

All of the file-backed and scene sources (everything except `kWebcam`) share one backend: the virtual scene
renderer. The constructor routes them all through `virtualscenecameraSetup`. Only the device name string
changes ("environment", "videoplayback", "videofile", "imagefile", "image360", optionally suffixed with a
filename). Only `kWebcam` uses the host capture path.

### 16.1.2 Telling the Guest Which Cameras Are Fake

The constructor registers its qemud service. It also publishes a boot property, so that the guest's legacy
SurfaceFlinger fake-camera logic knows which cameras are software-emulated. The string `qemu.sf.fake_camera`
is set to `both`, `back`, `front`, or `none` depending on which directions use the `emulated` software camera
(`camera-service.cpp`). The property setter lives in
`external/qemu/android/emu/hardware/src/android/boot-properties.c`.

```c
// Source: external/qemu/android/emu/hardware/src/android/boot-properties.c
void boot_property_add_qemu_sf_fake_camera(const char* value) {
    boot_property_add("qemu.sf.fake_camera", value);
}
```

Camera source resolution at boot

```mermaid
flowchart TD
    HW["hw_camera_back / hw_camera_front"] --> CTOR["CameraService ctor"]
    CTOR --> Q{"value prefix?"}
    Q -->|"virtualscene / environment / videoplayback<br/>videofile / imagefile / image360"| VS["virtualscenecameraSetup"]
    Q -->|"webcam{N}"| WC["webcamSetup"]
    Q -->|"emulated"| SKIP["no CameraInfo"]
    Q -->|"none"| SKIP
    VS --> CI["CameraInfo + virtualscene vtbl"]
    WC --> ENUM["camera_enumerate_devices"]
    ENUM --> CI2["CameraInfo + capture vtbl"]
    CI --> REG["qemud_service_register('camera')"]
    CI2 --> REG
```

*Figure 16-1: Camera source resolution at boot*

## 16.2 The CameraInfo Vtable Abstraction

Each registered camera is a `CameraInfo` struct (`camera-common.h`). It carries a name, a direction
(`front`/`back`), a sensor orientation, and an array of supported `frame_sizes`. It also has a preferred
`pixel_format` and (most important) a pointer to a `CameraInfoVtbl`. The vtable is the polymorphism boundary
between the generic service and the per-source capture code.

```c
// Source: external/qemu/android/android-emu/android/camera/camera-common.h
typedef struct CameraInfoVtbl {
    CameraDevice* (*open)(const char* name, int inp_channel);
    int (*start_capturing)(CameraDevice* cd, uint32_t pixel_format,
                           int frame_width, int frame_height);
    int (*read_frame)(CameraDevice* cd, ClientFrame* frame,
                      float r_scale, float g_scale, float b_scale,
                      float exp_comp, const char* direction,
                      int sensor_orientation);
    int (*stop_capturing)(CameraDevice* cd);
    void (*close)(CameraDevice* cd);
    CameraSourceType camera_source;
} CameraInfoVtbl;
```

There are two vtable instances. The virtual-scene vtable in `camera-service.cpp` binds
`camera_virtualscene_open`, `..._start_capturing`, `..._read_frame`, `..._stop_capturing`, and `..._close`.
The webcam vtable in `camera-service.cpp` binds the corresponding `camera_device_*` functions from
`camera-capture.h`, which are implemented per-OS. The service never branches on source type when capturing a
frame; it calls `mCameraInfo.vtbl->read_frame(...)` and lets the function pointer do the dispatch.

### 16.2.1 Frame Dimensions and Preferred Format

`virtualscenecameraSetup` advertises a fixed list of resolutions to the guest (`camera-service.cpp`):
`640x480`, `352x288`, `320x240`, `1280x720`, and `1280x960`. The comment explains a notable omission.
`176x144` is disabled because the RGB-to-YUV converter "produces a broken image" and "writes outside of the
image memory range" at that size. The scene camera's preferred capture format is `V4L2_PIX_FMT_RGB32`
(`camera-virtualscene.cpp`), because the scene is rendered into an RGBA8 framebuffer and converted from there.

For webcams, the supported resolutions come from the device itself. `webcamSetup` copies a `CameraInfo` that
`camera_enumerate_devices` produced. That function probed the real V4L2 device for its frame sizes.

The vtable dispatch for a single captured frame:

```mermaid
sequenceDiagram
    participant C as Camera client (per-channel)
    participant S as BaseCameraClient
    participant V as CameraInfoVtbl
    participant B as Capture backend
    C->>S: capture query
    S->>V: read_frame(cd, frame, wb, expcomp, dir, orient)
    V->>B: virtualscene OR camera_device read_frame
    B->>B: render or dequeue raw pixels
    B->>B: convert_frame to target format
    B-->>S: 0 on success
    S-->>C: ok + pixels (or buffer written)
```

*Figure 16-2: Vtable dispatch for a single captured frame*

## 16.3 The qemud "camera" Service and Its Clients

The host communicates with the guest camera HAL over a qemud pipe channel named `camera`, registered in
`camera-service.cpp`:

```cpp
// Source: external/qemu/android/android-emu/android/camera/camera-service.cpp
static constexpr char kServiceCamera[] = "camera";
QemudService* serv = qemud_service_register(kServiceCamera, 0,
        this, &connectStatic, nullptr, nullptr);
```

A qemud service can host many simultaneous client channels. The camera service tells two kinds of connection
apart. It inspects the connection parameters in `CameraService::connect` (`camera-service.cpp`). A connection
with *no* parameters is a *factory* client. It only answers the `list` query and returns the catalog of
registered cameras. A connection *with* parameters (which must include `name=<device>`) is a *per-camera*
client that opens one `CameraDevice` and streams frames.

### 16.3.1 The Frame Wire Format

Replies are length-prefixed. `sendPayloadSize` writes an 8-character lowercase hex byte count
(`camera-service.cpp`), then the payload follows. A reply payload begins with a three-byte prefix. The prefix
is `ok` or `ko` for success or failure, followed by a NUL or a `:`. The last byte shows whether data follows
(`camera-service.cpp`).

```cpp
// Source: external/qemu/android/android-emu/android/camera/camera-service.cpp
constexpr size_t kReplyPrefixSize = 3;
constexpr uint8_t kOkReplyData[kReplyPrefixSize] = {'o', 'k', ':'};
```

Incoming queries are NUL-separated. `QueryParser` (`camera-service.cpp`) parses them. It splits a query into a
verb and a parameter string. The verb is `connect`, `start`, `frame`, `stop`, `disconnect`, or for the newer
protocols `configure` or `capture`. The parameter string has `key=value` tokens separated by spaces.
`getTokenValueStr` (`camera-service.cpp`) pulls individual values like `dim=640x480` or `pix=...` out of that
string.

### 16.3.2 The Factory `list` Query

The factory client's `list` reply is built by `cameraInfoToString` (`camera-service.cpp`), one line per
camera:

```cpp
// Source: external/qemu/android/android-emu/android/camera/camera-service.cpp
int len = ::snprintf(buf, sizeof(buf), "name=%s channel=%u pix=%u "
                     "dir=%s sensor_orientation=%u framedims=%ux%u", ...);
```

The guest HAL parses these lines to discover how many cameras exist. It also learns their facing, sensor
orientation, native pixel format, and supported resolutions. Then it opens a per-camera channel for each
camera it wants to use.

qemud channel topology for the camera service

```mermaid
flowchart LR
    subgraph GUEST["Guest"]
        HAL["goldfish camera HAL"]
    end
    subgraph HOST["Host emulator process"]
        SVC["camera qemud service"]
        FAC["Factory client (list)"]
        C0["Per-camera client back"]
        C1["Per-camera client front"]
    end
    HAL -->|"connect (no params)"| FAC
    HAL -->|"connect name=back"| C0
    HAL -->|"connect name=front"| C1
    FAC --> SVC
    C0 --> SVC
    C1 --> SVC
```

*Figure 16-3: qemud channel topology for the camera service*

## 16.4 Three Transport Protocols for Pixels

The most consequential design decision in the camera service is *how* converted pixels travel from host to
guest. There are three protocols, chosen at connect time by `getCameraClientProtocol` (`camera-service.cpp`):

```cpp
// Source: external/qemu/android/android-emu/android/camera/camera-service.cpp
enum class CameraClientProtocol : int {
    SERIAL,   // Pixels are sent over the channel.
    GAS,      // goldfish_address_space offset; pixels written to memory directly.
    MINIGBM,  // A virtio-gpu buffer handle; pixels written to virtio-gpu directly.
};
```

The selection is policy-driven, not negotiated. If the `Minigbm` feature flag is on, the client is `MINIGBM`.
Otherwise, if the AVD API level is above 29, it is `GAS`. API 30 and above is Android 11. Android 10 is API 29
and uses SERIAL. In all other cases it falls back to `SERIAL` (`camera-service.cpp`).

Each protocol gets its own client class. `CameraService::cameraClientCreate` (`camera-service.cpp`) creates
all of them, after it resolves the camera by name and calls its vtable `open`.

### 16.4.1 SERIAL — Copy Pixels Through the Pipe

`SerialCameraClient` (`camera-service.cpp`) is the original protocol. The guest sends `start dim=WxH pix=F`.
The client allocates an internal video buffer and a separate RGBA32 preview buffer (`start3`,
`camera-service.cpp`). Each `frame` query specifies how many `video=` and `preview=` bytes it wants. The
captured frame is converted into those host buffers, then the *entire payload is copied byte-for-byte down the
pipe* (`camera-service.cpp`). Simple, but every frame crosses the virtio-serial boundary as a full memcpy.

Note that the start path validates that a conversion path exists *before* it captures. `start3` rejects with
`CLIENT_START_RESULT_NO_PIXEL_CONVERSION` unless `has_converter` confirms a path from the camera's native
format to both the requested format and `V4L2_PIX_FMT_RGB32` (`camera-service.cpp`).

### 16.4.2 GAS — Write Into Shared Guest Memory

`GasCameraClient` (`camera-service.cpp`) eliminates the copy. "GAS" is the goldfish address space: a region of
memory shared between guest and host. The guest's `frame` query carries an `offset=` into that region. The
host translates it to a host pointer and uses it directly as the conversion target framebuffer.

```cpp
// Source: external/qemu/android/android-emu/android/camera/camera-service.cpp
void* getGasBufferAddress(const uint64_t offset) const {
    return mGasGetHostPtr(mGasPhysAddrStart + offset);
}
```

The host obtains `mGasGetHostPtr` and `mGasPhysAddrStart` from `get_address_space_device_control_ops()` and
`get_address_space_device_hw_funcs()` in the constructor (`camera-service.cpp`). `convert_frame` then writes
converted pixels straight into the guest-visible buffer; the pipe reply carries only a status (and optionally
the frame timestamp), not the pixels.

### 16.4.3 MINIGBM — Write Into virtio-gpu Buffers

`MinigbmCameraClient` (`camera-service.cpp`) is the modern path used when gfxstream/minigbm is enabled. It
splits configuration from capture. A `configure streams=id:WxH@F,...` query (`camera-service.cpp`) registers
one or more guest streams and allocates a host staging buffer per stream. It also maps the Android format to a
V4L2 format: `RGBA_8888` becomes `V4L2_PIX_FMT_RGB32`, and `YCBCR_420_888` becomes `V4L2_PIX_FMT_NV12`
(`camera-service.cpp`). A later `capture bufs=id:handle,...` query (`camera-service.cpp`) names a virtio-gpu
resource handle per stream. After conversion into the host staging buffer, the pixels are pushed into the
guest's virtio-gpu resource via gfxstream's `stream_renderer_transfer_write_iov` (`camera-service.cpp`).

```cpp
// Source: external/qemu/android/android-emu/android/camera/camera-service.cpp
stream_renderer_transfer_write_iov(bi.second, 0, 0, 0, 0,
                                   &box, 0, &framebuffer, 1);
```

The camera frame lands in the same graphics buffer that the guest GPU stack manages, so the preview can be
composited without an extra copy.

How each protocol delivers pixels:

```mermaid
flowchart TD
    RF["read_frame + convert_frame"] --> P{"protocol"}
    P -->|SERIAL| SER["copy bytes into pipe reply"]
    P -->|GAS| GASW["write into goldfish address space at offset"]
    P -->|MINIGBM| MGW["stream_renderer_transfer_write_iov into virtio-gpu handle"]
    SER --> GMEM["guest reads from pipe"]
    GASW --> GMEM2["guest reads shared memory"]
    MGW --> GMEM3["guest GPU resource"]
```

*Figure 16-4: Pixel delivery across SERIAL, GAS, and MINIGBM*

## 16.5 The Virtual Scene Camera

When the camera source is not a webcam, frames come from a rendered 3D scene. The vtable functions in
`camera-virtualscene.cpp` are thin shims over `RenderedCameraDevice` (in `camera-virtualscene-utils.cpp`).
This class in turn drives the virtual environment renderer (`ver/virtual_environment_renderer.h`) and a
`VirtualSceneManager` that owns the OpenGL scene.

### 16.5.1 Owned vs. Environment Scenes

`RenderedCameraDevice::startCapturing` (`camera-virtualscene-utils.cpp`) parses the device name to decide
which scene to use. The separator character is `|` (`camera-virtualscene.cpp`), so a name like
`environment|back` splits into a mode (`environment`) and an argument (`back`). If the mode is `environment`,
the device joins the *global* environment scene shared across cameras via
`VirtualSceneManager::addSceneUser()`. Otherwise it *creates and owns* a scene with `ver_create_scene`. If
creation fails, it falls back to a solid magenta error color (`#FF00FF`). This way the guest at least gets
visibly-wrong pixels rather than a crash (`camera-virtualscene-utils.cpp`).

```cpp
// Source: external/qemu/android/android-emu/android/camera/camera-virtualscene-utils.cpp
mUsingEnvironmentScene = (sceneModeStr == "environment");
if (mUsingEnvironmentScene) {
    mOwnedScene = VER_INVALID_HANDLE;
    sceneMode = VirtualSceneManager::getSceneMode();
    VirtualSceneManager::setSceneControlsParameters(true);
    VirtualSceneManager::addSceneUser();
} else {
    VerSceneConfig::Mode mode = VerSceneConfig::modeFromString(sceneModeStr);
    ...
    mOwnedScene = ver_create_scene(sceneConfig);
```

### 16.5.2 Rendering a Frame

`RenderedCameraDevice::readFrame` (`camera-virtualscene-utils.cpp`) updates the scene camera pose, sets the
view-projection matrix on the active render view, then renders. The render is asynchronous-with-callback:
`ver_render_view` (or `VirtualSceneManager::renderView` for the shared scene) invokes an `onRenderComplete`
lambda once the GPU has produced the framebuffer. Inside that lambda, the code fetches the rendered RGBA8
framebuffer with `ver_render_view_get_framebuffer`, then hands it to `convert_frame` to produce the guest's
requested format.

```cpp
// Source: external/qemu/android/android-emu/android/camera/camera-virtualscene-utils.cpp
ver_render_view_get_framebuffer(mActiveView, &viewFbDataPtr, &viewFbDataSize);
...
conversionResult = convert_frame(
        viewFbDataPtr, pixelFormat, viewFbDataSize,
        viewWidth, viewHeight,
        resultFrame, rScale, gScale, bScale, expComp, convertDirection,
        convertOrientation);
```

The render also returns a `frameTime`, which is stored back into `resultFrame->frame_time`
(`camera-virtualscene-utils.cpp`) so the guest's capture timestamps track the renderer's clock rather than
wall-clock.

### 16.5.3 The Scene Camera Tracks the Physical Model

What makes the virtual scene feel alive is that its viewpoint is driven by the *same physical model* that
produces accelerometer and gyroscope readings. `SceneCamera::update`
(`external/qemu/android/android-emu/android/virtualscene/SceneCamera.cpp`) calls
`physicalModel_getTransform(android_physical_model_instance(), ...)` to fetch the current device position and
rotation, then composes that with a fixed camera-from-sensors transform.

```cpp
// Source: external/qemu/android/android-emu/android/virtualscene/SceneCamera.cpp
physicalModel_getTransform(android_physical_model_instance(), &position.x,
                           &position.y, &position.z,
                           &rotationEulerDegrees.x, &rotationEulerDegrees.y,
                           &rotationEulerDegrees.z, &timestamp);
```

Tilt the emulated device (via the extended controls or the sensor automation). The scene visibly rotates,
because the gyroscope and the camera read the same pose. The projection matrix is built from idealized camera
intrinsics in `projectionMatrixForCameraIntrinsics` (`SceneCamera.cpp`).

Virtual scene frame rotation combines two angles before rendering. `camera_virtualscene_read_frame()` passes
raw `sensor_orientation` in degrees straight into `RenderedCameraDevice::readFrame()` instead of
pre-converting it with `get_coarse_orientation()`. Inside `readFrame()`, the camera fetches `baseRotation`
from `VirtualSceneManager::getSceneBaseRotation()` for the shared environment scene. For an owned scene, it
calls `ver_scene_get_scene_rotation(mOwnedScene)` (for example, video rotation metadata from
`RawVideoFileSource`). It sets `extraRotationEulerDegrees.y = 180.0f` for front cameras and
`extraRotationEulerDegrees.z = static_cast<float>(baseRotation - sensorOrientation)` on `mSceneCamera`.

In `onRenderComplete`, `VerSceneConfig::modeSupportsViewRotations(sceneMode)` decides whether `convert_frame`
rotates the output buffer. For 3D modes (`Mesh3D`, `Image360`, `StreetView`, and `Video360`), the view matrix
already applied the rotation, so `convert_frame` receives `"front"` and coarse orientation `1`. For 2D overlay
modes (`ImageFile`, `VideoFile`, `Color`, and `Webcam`), `convertOrientation` starts at
`get_coarse_orientation(sensorOrientation)` and adds `rotation / 90` modulo `4`.

```mermaid
flowchart TD
    RF["camera_virtualscene_read_frame<br/>(raw sensor_orientation)"] --> BR["baseRotation - sensorOrientation<br/>on Z axis"]
    BR --> SC["SceneCamera update"]
    SC --> PM["physicalModel_getTransform"]
    PM --> VP["view-projection matrix"]
    VP --> RV["ver_render_view"]
    RV --> CB["onRenderComplete"]
    CB --> FB["ver_render_view_get_framebuffer (RGBA8)"]
    FB --> VR{"modeSupportsViewRotations?"}
    VR -->|yes| CV1["convert_frame (front, orient=1)"]
    VR -->|no| CV2["convert_frame (coarse + baseRotation/90)"]
    CV1 --> OUT["ClientFrame framebuffers"]
    CV2 --> OUT
```

*Figure 16-5: Virtual scene frame pipeline*

### 16.5.4 Driving the Scene from gRPC

The scene viewpoint can also be steered programmatically.
`external/qemu/android/android-grpc/services/emulator-controller/server/src/android/emulation/control/camera/VirtualSceneCamera.cpp`
registers a status-change callback for `kVirtualScene` (`VirtualSceneCamera.cpp`) and exposes `rotate` and
`setVelocity` that feed a WASD-style motion model. When the scene camera connects or disconnects,
`mModel.onEnable()`/`onDisable()` toggle the ambient-motion model so the preview gently drifts even when the
client is idle.

## 16.6 Host Webcam Passthrough (V4L2)

When the source is a `webcam<N>`, frames come from a real device. The capture code is per-OS:
`camera-capture-linux.c` (V4L2), `camera-capture-mac.m` (AVFoundation), and `camera-capture-windows.cpp`
(vfw32). The Linux path is the most instructive.

### 16.6.1 Enumeration

`camera_enumerate_devices` (`camera-capture-linux.c`) walks `/dev/video0` through `/dev/video{N}` and opens
each device. It issues `VIDIOC_QUERYCAP` to confirm that the device is a capture device. It uses
`VIDIOC_ENUM_FMT` and `VIDIOC_ENUM_FRAMESIZES` to discover supported formats and resolutions. The comment in
`camera-capture.h` says that the guest framework ultimately wants YV12. So the host prefers a native format
that the device already exposes, to "spare some CPU cycles on the conversion." This enumeration is also what
`-webcam-list` prints, via `android_camera_list_webcams` (`camera-list.cpp`).

### 16.6.2 Three I/O Methods

A V4L2 device can deliver frames in three ways. The `CameraIoType` enum (`camera-capture-linux.c`) lists them.
`CAMERA_IO_MEMMAP` uses memory-mapped buffers queued/dequeued with `VIDIOC_QBUF`/`VIDIOC_DQBUF`.
`CAMERA_IO_USERPTR` has the driver write into user-supplied buffers. `CAMERA_IO_DIRECT` uses plain `read()`
from the device fd.

`camera_device_start_capturing` (`camera-capture-linux.c`) sets the format with `VIDIOC_S_FMT`. Then it tries
to set up mmap framebuffers via `VIDIOC_REQBUFS` (`camera-capture-linux.c`). If the device cannot mmap, it
falls back to other I/O types. Finally it starts the stream with `VIDIOC_STREAMON`.

### 16.6.3 Reading a Frame

`camera_device_read_frame` (`camera-capture-linux.c`) dequeues the next buffer with `VIDIOC_DQBUF`, converts
it into the caller's `ClientFrame`, then requeues the buffer with `VIDIOC_QBUF`. A subtlety surfaces here: if
`VIDIOC_DQBUF` returns `EAGAIN`, the function returns `1` rather than an error, telling the caller to retry.

```c
// Source: external/qemu/android/android-emu/android/camera/camera-capture-linux.c
const int res = _xioctl(cd->handle, VIDIOC_DQBUF, &buf);
if (res >= 0) {
    break;
} else if (errno == EAGAIN) {
    return 1;   // Tells the caller to repeat.
}
```

That retry contract is honored in the service layer by `readFrameImpl` (`camera-service.cpp`), which polls for
up to two seconds (`cameraSleep(10)` between attempts) before giving up. The `CAMERA_IO_DIRECT` branch instead
loops on `read()` until it has accumulated `sizeimage` bytes (`camera-capture-linux.c`).

```mermaid
stateDiagram-v2
    [*] --> Opened : camera_device_open
    Opened --> Configured : VIDIOC_S_FMT
    Configured --> Mapped : VIDIOC_REQBUFS mmap
    Mapped --> Streaming : VIDIOC_STREAMON
    Streaming --> Streaming : DQBUF convert QBUF
    Streaming --> Retry : EAGAIN
    Retry --> Streaming : poll again
    Streaming --> Stopped : VIDIOC_STREAMOFF
    Stopped --> [*] : camera_device_close
```

*Figure 16-6: V4L2 capture state on Linux*

### 16.6.4 MJPEG and JPEG Webcam Capture in VER

When webcams feed the virtual environment renderer
(`external/qemu/android/android-emu/android/ver/src/raw_image_sources/webcam/`),
`WebcamSource::GetPreferredFormatIndex()` (`webcam_source.cc`) ranks supported pixel formats. It places
`V4L2_PIX_FMT_MJPEG` and `V4L2_PIX_FMT_JPEG` (defined in `camera-common.h` and `camera-win.h`) behind planar
`YUV420`/`YVU420` and `NV12`/`NV21`. It places them ahead of packed YUV (`YUYV`, `UYVY`, `YUY2`, `YUNV`,
`V422`) and RGB. Preferring MJPEG enables higher resolutions and frame rates over constrained USB bandwidth on
Linux and Windows; macOS continues translating to an uncompressed format.

`ConvertBufferToRGB32()` in
`external/qemu/android/android-emu/android/ver/src/raw_image_sources/fourcc_utils.cc` handles
`V4L2_PIX_FMT_MJPEG` and `V4L2_PIX_FMT_JPEG`. It calls `JpegUtils::DecompressFromMemory()`
(`external/qemu/android/android-emu/android/ver/src/JpegUtils.cpp`) with `JCS_RGBA_8888`, then updates width,
height, byte size, and `pixel_format` to `V4L2_PIX_FMT_RGB32`. In `webcam_source_linux.cc`, if
`ConvertBufferToRGB32()` fails, the capture loop requeues the V4L2 buffer via `VIDIOC_QBUF` before returning
an error. That prevents repeated decode errors from starving the driver queue.

## 16.7 Pixel Format Conversion

No matter the source, frames arrive in some host format (RGBA8 from the scene, or whatever the webcam
negotiated). They must reach the guest in the format it asked for. This is typically YV12/NV12 for the capture
stream and RGB32 for preview. The conversion machinery is in `camera-format-converters.c`, fronted by
`convert_frame` (`camera-format-converters.c`).

### 16.7.1 Fast Path and Slow Path

`convert_frame` has two implementations behind it. The *fast path*, `convert_frame_fast`
(`camera-format-converters.c`), uses Google's libyuv. It converts the source into I420 as an intermediate,
then rotates and crops to match the requested aspect ratio. It optionally rescales with `I420Scale` and
applies exposure compensation by scaling Y values. Finally it emits the destination format with
`ConvertFromI420` (or a manual U/V swap for YV12 via `I420Copy`). The fast path is only taken when white
balance is a no-op (all scales equal `1.0`) and the format pair is libyuv-supported
(`camera-format-converters.c`).

```c
// Source: external/qemu/android/android-emu/android/camera/camera-format-converters.c
if (r_scale == 1.0f && g_scale == 1.0f && b_scale == 1.0f &&
    libyuv_supported(src_desc, result_frame)) {
    if (convert_frame_fast(src_frame, pixel_format, framebuffer_size, width,
                           height, result_frame, exp_comp, rotation) == 0) {
        return 0;
    }
}
```

If the fast path is skipped or fails, `convert_frame` falls back to `convert_frame_slow`
(`camera-format-converters.c`), a per-pixel loop driven by a table of format descriptors. That table
(`camera-format-converters.c`) carries RGB descriptors (`_ARGB32`, `_RGB32`) and YUV descriptors (`_YV12`,
`_NV12`, `_NV21`, and others). The descriptors come with load/save callbacks and an `RGB32ToYUV`/`YUVToRGB32`
color math core (`camera-format-converters.c`). The slow path supports a much wider format list but, per its
inline note in `camera-format-converters.c`, does not rotate frames correctly.

### 16.7.2 White Balance and Exposure

The per-frame scalars `r_scale`/`g_scale`/`b_scale` (white balance) and `exp_comp` (exposure) flow from the
guest query through `readFrameImpl` into the converter. White balance is applied as a multiply on each RGB
channel in the slow path. Exposure is applied in the fast path by scaling the luminance plane
(`camera-format-converters.c`). Because non-unity white balance forces the slow path, the common steady-state
case (neutral white balance) stays on libyuv.

### 16.7.3 A Staging Buffer Per Client

Both paths need scratch space: the I420 intermediate, the rotated copy, and the rescaled copy. Instead of
allocating per frame, each client owns a persistent `mStagingFramebuffer` whose pointer and size are passed
into `convert_frame` via the `ClientFrame` struct (`camera-common.h`). `resize_staging` grows it only when a
larger frame appears, so steady-state capture does no heap allocation in the hot path.

```mermaid
flowchart TD
    CF["convert_frame"] --> WB{"white balance == 1.0 and libyuv-supported?"}
    WB -->|yes| FAST["convert_frame_fast (libyuv via I420)"]
    WB -->|no| SLOW["convert_frame_slow (per-pixel table)"]
    FAST --> OK{"returned 0?"}
    OK -->|yes| DONE["done"]
    OK -->|no| SLOW
    SLOW --> DONE
```

*Figure 16-7: convert_frame fast and slow path selection*

## 16.8 Orientation and the Sensor Coupling

A camera frame must rotate with the device. The service ties camera orientation to the device's coarse
orientation through a function pointer set at construction. `set_coarse_orientation_getter`
(`camera-common.h`) is wired to `android_camera_sensors_get_coarse_orientation` (`camera-service.cpp`), which
combines the camera's mounting angle with the live device orientation reported by the sensors subsystem.

```cpp
// Source: external/qemu/android/android-emu/android/camera/camera-service.cpp
int android_camera_sensors_get_coarse_orientation(int orientation) {
    int coarse_base_orientation = orientation/90 - 1;
    return (static_cast<int>(android_sensors_get_coarse_orientation())
            + coarse_base_orientation) % 4;
}
```

The webcam capture backends pass each frame's `sensor_orientation` through `get_coarse_orientation` before
calling `convert_frame` (`camera-capture-linux.c`). By contrast, the virtual-scene path combines raw
`sensor_orientation` with the scene base rotation inside `RenderedCameraDevice::readFrame()`. Inside
`convert_frame`, the final rotation is computed differently for front and back cameras
(`camera-format-converters.c`). Both produce an upright image regardless of how the emulated device is held.
Frame timestamps are adjusted by `android_sensors_get_time_offset()` before they are sent
(`camera-service.cpp`). That keeps camera timestamps on the same timeline as sensor events.

## 16.9 Snapshots and Metrics

As a qemud client, the camera service takes part in snapshots. Each client class implements `save`/`load`
(e.g. `SerialCameraClient::save` and `MinigbmCameraClient::save` in `camera-service.cpp`). These methods
persist whether capture was started and the active dimensions/format or stream list. On load, the client
re-issues `startCapturingImpl` with the saved parameters, so a restored snapshot resumes streaming. The
minigbm client also rebuilds the stream table and restarts capture at the max resolution
(`camera-service.cpp`).

The service also reports usage metrics. `camera-metrics.cpp` records a session start with source type,
direction, and resolution in `startCapturingImpl` (`camera-service.cpp`). It also records a start result code
and a frame count at session stop (`camera-service.cpp`). The `ClientStartResult` codes in `camera-common.h`
are success, parameter mismatch, unknown pixel format, no conversion, and out of memory. These codes match
what the service reports and what the guest sees as the `ko:` reason string.

## 16.10 Inside the Virtual Environment Renderer

Section 16.5 treated `ver_create_scene` and `ver_render_view` as opaque calls. They are the public surface of
`android/ver`, the virtual environment renderer that sits under non-webcam camera sources and under the
emulator's environment scene. It builds as its own CMake target, `virtual_environment_renderer`
(`external/qemu/android/android-emu/android-emu.cmake`). It publishes one include directory
(`android/ver/include`). It keeps the scene graph, the renderer backends, and the raw image sources private
under `android/ver/src`.

Everything inside is in `namespace android::ver`. The exported API is a flat set of `ver_*` free functions
that operate on opaque handles. That lets the camera's C-flavored code drive a C++ renderer.

The boundary is not fully C yet. The header still passes `std::vector`, `std::function`, and
`std::filesystem::path`. Only the webcam-enumeration block is wrapped in `ANDROID_BEGIN_HEADER` for C callers.
A standing `TODO(virtualscene-library)` comment in `virtual_environment_renderer_types.h` marks the remaining
namespace and C++ usages for removal.

### 16.10.1 Initialization and the ScenesManager

`ver_initialize` is called once, from `emulator_window_load_environment`
(`external/qemu/android/android-ui/modules/aemu-ui-window/src/android/emulator-environment.cpp`). Its three
inputs are the resource search paths, the EGL/GLESv2 dispatch tables, and a Vulkan base path:

```cpp
// Source: external/qemu/android/android-ui/modules/aemu-ui-window/src/android/emulator-environment.cpp
const char* avdBasePath = avdInfo_getContentPath(avdInfo);
if (avdBasePath) {
    resourceBasePaths.push_back(std::filesystem::path(avdBasePath));
}
std::filesystem::path resourcesBasePath = launcherDir / "resources";
resourceBasePaths.push_back(resourcesBasePath);
vulkanBasePath = launcherDir / "lib64" / "vulkan";
```

Scene files are therefore resolved first against the AVD's own content directory and then against the
emulator's `resources` folder, in that order. `ver_initialize` itself hands those values to `ScenesManager`
(`external/qemu/android/android-emu/android/ver/src/virtual_environment_renderer.cpp`). It is a class of
statics that owns every `Scene` and every `RendererView` in the process (`ver/src/ScenesManager.h`). The
handles the camera code carries around are those objects' pointers, `reinterpret_cast` to opaque struct types
at the API edge (`virtual_environment_renderer.cpp`).

### 16.10.2 Scene Modes Decide How Much Renderer You Get

A scene is described by a `SceneConfig`: a mode and a string argument
(`ver/include/ver/virtual_environment_renderer_types.h`). There are nine modes. `modeFromString` maps the
camera and environment device-name strings onto them. For example, `virtualscene` and `mesh3d` both become
`Mesh3D` (`virtual_environment_renderer_types.h`).

```cpp
// Source: external/qemu/android/android-emu/android/ver/include/ver/virtual_environment_renderer_types.h
enum class Mode {
    Unknown = 0,
    Mesh3D,     ///< Full 3D environment with posters
    VideoFile,  ///< Single video file rendered as a plane
    ImageFile,  ///< Single image file rendered as a plane
    Color,      ///< Uniform background color
    Image360,   ///< 360-degree panoramic image
    StreetView, ///< 360-degree street view panoramic image
    Webcam,     ///< Single webcam feed rendered as a plane
    Video360,   ///< 360-degree video panoramic image
};
```

A set of static predicates on `SceneConfig` turns the mode into behavior. Both the renderer and the UI consult
them:

- `modeRequiresRenderer()` and `modeSupportsSceneControls()` return true for `Mesh3D`, `Image360`,
  `StreetView`, and `Video360`.
- `modeSupportsViewRotations()` matches that same four-mode set.
- `modeSupportsCameraTranslation()` is true for `Mesh3D` alone.
- `modeHasDynamicContents()` is true for `StreetView` alone.

`ScenesManager::renderView` (`virtual_environment_renderer.cpp`) branches on `mode`. The four 3D modes
(`Mesh3D`, `Image360`, `StreetView`, and `Video360`) ask the `Scene` for a renderable list and call
`Renderer::render`. `ImageFile`, `VideoFile`, `Color`, and `Webcam` never touch a graphics context at all.
They scale the scene's current RGBA overlay straight into the view's framebuffer with libyuv through
`ImageScaler` (`virtual_environment_renderer.cpp`). They use `AspectFitZoom`, except for the 1x1 solid-color
case, which uses `ScaleToFill`. That is why `-camera-back imagefile:picture.png` costs no GPU resources.

`Video360` defaults to `default360.mp4` (`kDefaultVideo360File`) and is gated on
`ANDROID_EMU_ENABLE_VIDEO360=1` in `Scene::initialize()` (`Scene.cpp`). The Qt environment menu
(`external/qemu/android/android-ui/modules/aemu-ui-qt/src/android/skin/qt/tool-window.cpp`) checks the same
variable and adds a `Custom 360 Video` action that sets `scene.mode = video360:<file>`. Like `Image360`,
`Scene` builds a 64-segment UV sphere via `MeshSceneObject::createSphere()` and skips the CPU vertical row
flip used for flat overlays. Whenever `mRawImageSourceToken` advances, `Scene::updateVideo360Texture()`
uploads the new texture onto the sphere.

Before any rendering work, `renderView` consults the view's cache. If the scene's version hash and frame time
both match what the view last rendered, it invokes the finish callback and returns
(`virtual_environment_renderer.cpp`). The hash is `mObjectsVersion` XORed with the scene's address
(`ver/src/Scene.cpp`). Every structural change bumps `mObjectsVersion`: a poster load, a scale change, or a
resource release.

### 16.10.3 Two Renderer Backends, Vulkan First

`Renderer::create` (`ver/src/Renderer.cpp`) is the whole backend policy. There is no feature flag and no AVD
setting. Vulkan is tried first and GLES is the fallback. An environment variable can force either one.

```cpp
// Source: external/qemu/android/android-emu/android/ver/src/Renderer.cpp
std::string backend = System::get()->envGet("VER_RENDERER_BACKEND");
...
dprint("VER: Attempting to create Vulkan renderer.");
auto vulkanRenderer = RendererVulkan::create(vulkanBasePath);
if (vulkanRenderer) {
    dprint("VER: Successfully created Vulkan renderer.");
    return vulkanRenderer;
}
dprint("VER: Could not create Vulkan renderer, falling back to GLES renderer.");
```

`RendererVulkan` asks for API 1.3 (`ver/src/RendererVulkan.cpp`) and renders offscreen into a 1024x1024 color
image. It uses dynamic rendering rather than a swapchain. At the end of `render` it transitions that image to
`TRANSFER_SRC`. Then it copies the image into a host-visible staging buffer with `vkCmdCopyImageToBuffer`
(`RendererVulkan.cpp`). It maps the buffer and scales the pixels into the `RendererView`'s RGBA8 cache
(`RendererVulkan.cpp`). This cache is the buffer that `ver_render_view_get_framebuffer` hands to
`convert_frame` in 16.5.2.

Neither backend links against a Vulkan loader. The headers are vendored under `ver/src/third_party/vulkan`,
included with `VK_NO_PROTOTYPES` (`ver/src/VulkanDispatch.h`), and every entry point is resolved at runtime
through `VulkanDispatchTable::initDriver` (`VulkanDispatch.h`). Driver discovery tries the emulator's own
`lib64/vulkan` folder before the system search path, and prefers the bundled lavapipe software rasterizer over
whatever the host installed:

```cpp
// Source: external/qemu/android/android-emu/android/ver/src/VulkanDispatch.h
const std::vector<std::string> libNames = {
    "libvulkan_lvp.so",
    "libvulkan.so",
    "libvulkan.so.1",
};
...
if (!driverFolder.empty()) {
    for (const auto& name : libNames) {
        std::filesystem::path fullPath = driverFolder / name;
        if (tryLoad(fullPath.string())) { break; }
    }
}
```

`tryLoad` accepts either `vkGetInstanceProcAddr` or the ICD-level `vk_icdGetInstanceProcAddr`, so a bare ICD
with no loader in front of it still works. `initInstance` and `initDevice` then fill the rest of the table.
`vkCmdBeginRendering` falls back to its `KHR` alias when the driver only exposes the extension form.

```mermaid
flowchart TD
    CAM["RenderedCameraDevice<br/>(camera-virtualscene-utils)"] --> API["ver_* API<br/>create scene, render view"]
    VSM["VirtualSceneManager<br/>(environment scene)"] --> API
    API --> SM["ScenesManager statics<br/>owns Scenes and RendererViews"]
    SM --> SC["Scene + SceneConfig::Mode"]
    SC --> OBJ["SceneObject list<br/>Mesh / Poster"]
    SC --> Q{"modeRequiresRenderer?"}
    Q -->|yes| RB["Renderer::create<br/>Vulkan, else GLES"]
    Q -->|no| SCL["ImageScaler on RGBA overlay"]
    RB --> FB["RendererView RGBA8 cache"]
    SCL --> FB
    FB --> CONV["ver_render_view_get_framebuffer<br/>to convert_frame"]
```

*Figure 16-8: How the camera and the environment scene share one renderer library*

### 16.10.4 Scene Objects, glTF, and Posters

A `Scene` holds a list of `SceneObject`s (`ver/src/SceneObject.h`). Each object has a model transform, a list
of `Renderable`s, a bounding box, and a virtual `setAnimationTime`. Two subclasses exist. `PosterSceneObject`
is a unit quad clamped between a 20 cm minimum (`virtual_environment_renderer_types.h`) and the per-location
maximum size (`ver/src/PosterSceneObject.h`). `MeshSceneObject` loads geometry from `.obj`, `.gltf`, or `.glb`
(`ver/src/MeshSceneObject.cpp`), and synthesizes the 64-segment UV sphere used by the panoramic modes
(`MeshSceneObject.cpp`).

glTF 2.0 support is compiled in from a vendored tinygltf. `MeshSceneObject.cpp` is the single translation unit
that defines `TINYGLTF_IMPLEMENTATION` (`MeshSceneObject.cpp`). The build exposes tinygltf as an interface
target that links the emulator's shared nlohmann JSON library rather than tinygltf's bundled copy
(`external/qemu/android/third_party/CMakeLists.txt`). `loadGltf` (`MeshSceneObject.cpp`) reads the node
hierarchy, skins with their inverse bind matrices, animation channels, and the `JOINTS_0`/`WEIGHTS_0`
attributes of each skinned primitive.

`setAnimationTime` (`MeshSceneObject.cpp`) plays animation 0 and loops it with `fmod` over the clip duration.
It skins the base vertices on the CPU and pushes the result back with `Renderer::updateMesh`. `Scene::update`
(`Scene.cpp`) advances `mFrameTimeUs` incrementally rather than subtracting a fixed start time. It multiplies
the elapsed microseconds since the last update by `mPlaybackSpeed` (default `1.0f`) to compute a signed
`deltaUs`. One code path handles positive, zero, and negative playback speeds.

For scenes with a finite animation duration (`ver_scene_get_animation_length_us() > 0`), both forward and
reverse steps wrap `mFrameTimeUs` modulo the duration. Unbounded scenes saturate at `0` when rewinding so
`mFrameTimeUs` never underflows. `ver_scene_get_playback_speed()` and `ver_scene_set_playback_speed()`
(`virtual_environment_renderer.h`) expose this speed multiplier. `VirtualSceneManager` wires it to gRPC
`getAnimationState`, `setAnimationState`, and `streamAnimationState` in
`external/qemu/android/android-grpc/services/emulator-controller/server/src/android/emulation/control/camera/AnimationStateStream.cpp`.
That stream rejects non-finite speeds and normalizes `-0.0f` to `0.0f`. If animations are paused from the UI,
mesh animation and video playback freeze together.

Posters are a `Mesh3D`-only feature (`Scene::createPosterLocation` rejects other modes in `Scene.cpp`), so
`-virtualscene-poster` has no effect on an `imagefile`, `image360`, or `video360` camera.

### 16.10.5 Street View Scenes

`Mode::StreetView` renders a live 360-degree panorama on the same sphere mesh as `Image360`. It is off unless
`ANDROID_EMU_ENABLE_STREETVIEW` is `1` (`Scene.cpp`). It is the one mode whose argument is not a file, so
`configArgumentFileExists` returns true unconditionally for it (`Scene.cpp`). At scene creation the code reads
the current emulated GPS position. It resolves a Maps key from `android::location::MapsKey` (preferring the
user key over the Android Studio key in `Scene.cpp`).

Then it works through three options in order. First it stitches tiles fetched through the Map Tiles API with
`fetch360Panorama`. Next, it falls back to a single static Street View image with `downloadStaticImage`.
Finally it falls back to the bundled `default360.jpg` (`Scene.cpp`).

The endpoints are collected as constants in `ver/src/StreetViewUtils.cpp`. They cover session creation, tile
and Maps metadata, tiles, and static imagery. Responses are parsed with `nlohmann/json`
(`StreetViewUtils.cpp`), the same shared library that the tinygltf target links. Error logs run URLs through
`redactApiKey` first, so a failed download never prints the caller's Maps key. Because
`modeHasDynamicContents` is true for this mode alone, `VirtualSceneManager::onLocationChanged` re-creates the
whole scene when the emulated location moves
(`external/qemu/android/android-emu/android/virtualscene/VirtualSceneManager.cpp`).

### 16.10.6 What VirtualSceneManager Still Owns

With rendering moved into `ver`, `VirtualSceneManager` is left as the policy layer for the single
*environment* scene. It reads `environment.ini` through `avdInfo_getEnvironmentIni` and refuses any `version`
other than 1. It parses `scene.mode` as `mode:argument` split on the first colon (`VirtualSceneManager.cpp`).
The values `background.blurAmount` and `background.enabled` control the transparent-display background view.
If `ver_create_scene` fails for the configured mode, it retries with a hardcoded fallback of `Mode::ImageFile`
plus `default.jpg` before it gives up (`VirtualSceneManager.cpp`).

It also reference-counts scene users. `addSceneUser` (`VirtualSceneManager.cpp`) is what the `kEnvironment`
camera path from 16.5.1 calls. On the first user it loads renderer resources, replays the stored poster
locations and poster settings into the scene. It also starts the 30 Hz scene update thread
(`kUpdatePerSecond`, `VirtualSceneManager.cpp`). On the last `removeSceneUser` it unloads them again.

Each transition also pushes `modeSupportsSceneControls(ver_scene_get_mode(...))` to the UI
(`VirtualSceneManager.cpp`). This tells the extended controls whether to offer scene navigation at all.
`modeSupportsCameraTranslation` further decides whether that navigation includes WASD translation or only
rotation. Finally, `getEnvironment` (`VirtualSceneManager.cpp`) reflects the resolved configuration back out
as `version`, `scene.mode`, `background.blurAmount`, and `background.enabled` key/value pairs. Callers can use
these pairs to read the environment without owning it.

## 16.11 Try It

Inspect and exercise the camera pipeline against a running AVD.

- List the host webcams the emulator can forward, without booting an AVD:

```bash
emulator -webcam-list
```

- Boot with the virtual scene on the back camera and a webcam on the front:

```bash
emulator -avd <name> -camera-back virtualscene -camera-front webcam0
```

- Boot with a static image as the back camera (useful for deterministic CTS-style tests):

```bash
emulator -avd <name> -camera-back imagefile:/path/to/picture.png
```

- Watch the camera service negotiate protocols and convert frames. Verbose camera logging is gated by the
  `camera` verbose tag used throughout (e.g. `VERBOSE_PRINT(camera, ...)` in `camera-virtualscene.cpp`):

```bash
emulator -avd <name> -verbose -show-kernel 2>&1 | grep -i camera
```

- Load a poster into the virtual scene to confirm that the scene path is live. Then open the camera app and
  tilt the device with the extended controls. The rendered view should track the gyroscope:

```bash
emulator -avd <name> -camera-back virtualscene -virtualscene-poster wall=/path/to/poster.png
```

## Summary

- The camera subsystem comes up once at boot. `android_camera_service_init` (called from `external/qemu/vl.c`)
  constructs a `CameraService`. This object reads `hw_camera_back`/`hw_camera_front` and registers a `camera`
  qemud service.
- Every frame source is a `CameraInfo` with a `CameraInfoVtbl`. There are two vtables: virtual scene and
  webcam capture. There are also seven `CameraSourceType` values. Six of them (all but `kWebcam`) flow through
  the virtual scene renderer.
- The guest talks to the host over the `camera` qemud channel. The channel uses a length-prefixed `ok:`/`ko:`
  protocol. A parameterless connection is a factory client that answers `list`. A `name=`-bearing connection
  streams one camera.
- Pixels reach the guest by one of three protocols. A feature flag and the API level decide which one. SERIAL
  copies bytes through the pipe. GAS writes into the goldfish address space at a guest-supplied offset.
  MINIGBM transfers into a virtio-gpu resource handle via gfxstream.
- The virtual scene camera renders a 3D scene whose viewpoint is driven by `physicalModel_getTransform`,
  combined with `baseRotation - sensorOrientation` on the Z axis. The preview therefore moves with the
  emulated accelerometer and gyroscope. Failed scenes fall back to solid magenta.
- Host webcam passthrough on Linux uses V4L2 with mmap/userptr/direct I/O. It enumerates `/dev/video*` and
  prefers a native format close to the guest's YV12 need. In VER's `WebcamSource`, `V4L2_PIX_FMT_MJPEG` and
  `V4L2_PIX_FMT_JPEG` are prioritized over packed YUV and decoded with `JpegUtils::DecompressFromMemory()`.
- `convert_frame` takes a libyuv fast path (I420 intermediate) when white balance is neutral and the format
  pair is supported. Otherwise it takes a per-pixel slow path. A persistent staging buffer keeps the steady
  state allocation-free.
- Orientation and timestamps are coupled to the sensors subsystem. This keeps frames upright and on the same
  clock as sensor events. Each client class implements save/load, so capture survives snapshots.
- Scene rendering lives in the `android/ver` library (`namespace android::ver`). It is reached through opaque
  `ver_*` handles. `ScenesManager` owns every `Scene` and `RendererView`. `SceneConfig::Mode` (including
  `Video360` gated by `ANDROID_EMU_ENABLE_VIDEO360=1`) decides whether a mode needs a GPU at all.
  `Renderer::create` picks Vulkan first and falls back to GLES. `VER_RENDERER_BACKEND` can force either one.
- `ver` vendors its own Vulkan headers. It resolves entry points through a runtime dispatch table that
  searches the emulator's `lib64/vulkan` folder first. It loads glTF 2.0 meshes and skinned animation via a
  vendored tinygltf, with variable and reverse playback speed (`ver_scene_set_playback_speed`) exposed over
  gRPC `AnimationStateStream`. It also fetches Street View panoramas over the Maps APIs. `VirtualSceneManager`
  is the policy layer: it reads `environment.ini`, reference-counts users of the shared environment scene, and
  tells the UI which scene controls apply.

### Key Source Files

| File | Purpose |
|------|---------|
| `external/qemu/android/android-emu/android/camera/camera-service.cpp` | Registers the `camera` qemud service; factory and per-camera clients; SERIAL/GAS/MINIGBM transports |
| `external/qemu/android/android-emu/android/camera/camera-common.h` | `CameraInfo`, `CameraInfoVtbl`, `CameraSourceType`, `ClientFrame`, result codes |
| `external/qemu/android/android-emu/android/camera/camera-virtualscene.cpp` | Virtual scene vtable shims over `RenderedCameraDevice` |
| `external/qemu/android/android-emu/android/camera/camera-virtualscene-utils.cpp` | Scene creation, base rotation + sensor orientation, per-frame render, RGBA8 framebuffer to `convert_frame` |
| `external/qemu/android/android-emu/android/virtualscene/SceneCamera.cpp` | Scene viewpoint driven by the physical model / sensors |
| `external/qemu/android/android-emu/android/virtualscene/VirtualSceneManager.cpp` | `environment.ini` parsing, shared environment scene, scene-user refcounting, animation playback info |
| `external/qemu/android/android-emu/android/ver/include/ver/virtual_environment_renderer.h` | Public `ver_*` API over opaque scene and render-view handles, playback speed and rotation getters |
| `external/qemu/android/android-emu/android/ver/src/virtual_environment_renderer.cpp` | `ScenesManager` statics, handle marshalling, per-mode render dispatch and view caching |
| `external/qemu/android/android-emu/android/ver/src/Scene.cpp` | Scene setup (`Video360` sphere texture updates), incremental variable/reverse animation stepping |
| `external/qemu/android/android-emu/android/ver/src/Renderer.cpp` | Backend selection (Vulkan then GLES), `RendererView` framebuffer cache, libyuv `ImageScaler` |
| `external/qemu/android/android-emu/android/ver/src/VulkanDispatch.h` | Runtime Vulkan dispatch table and driver discovery against the Vulkan base path |
| `external/qemu/android/android-emu/android/ver/src/MeshSceneObject.cpp` | `.obj` and glTF 2.0 mesh loading, skinning, and animation playback |
| `external/qemu/android/android-emu/android/ver/src/StreetViewUtils.cpp` | Street View metadata, tile fetch and stitching, API-key redaction |
| `external/qemu/android/android-emu/android/ver/src/raw_image_sources/webcam/webcam_source.cc` | VER webcam format selection prioritizing MJPEG/JPEG over packed YUV |
| `external/qemu/android/android-emu/android/ver/src/raw_image_sources/fourcc_utils.cc` | MJPEG/JPEG decompression via `JpegUtils` and FourCC-to-RGB32 conversion |
| `external/qemu/android/android-emu/android/camera/camera-capture-linux.c` | V4L2 host webcam enumeration and capture |
| `external/qemu/android/android-emu/android/camera/camera-format-converters.c` | `convert_frame` fast (libyuv) and slow (table) paths |
| `external/qemu/android/android-grpc/services/emulator-controller/server/src/android/emulation/control/camera/VirtualSceneCamera.cpp` | gRPC control of the virtual scene camera pose |
| `external/qemu/android/android-grpc/services/emulator-controller/server/src/android/emulation/control/camera/AnimationStateStream.cpp` | gRPC `getAnimationState`, `setAnimationState`, and `streamAnimationState` handlers |
