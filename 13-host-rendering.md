# Chapter 13: Host Rendering

The guest never touches a real GPU. Its OpenGL ES and Vulkan calls are serialized into a byte stream (Chapter
14). The stream is shipped across the virtio-gpu / goldfish-pipe transport. A renderer replays it on the host.
The emulator links in this renderer as a shared library. It is gfxstream's host backend, historically called
`libOpenglRender` and now built from `hardware/google/gfxstream/host/`.

This chapter is about what happens on the host side once those bytes arrive. It shows how the command stream
is decoded. It shows how GLES calls translate to whatever the host can run (desktop GL, ANGLE, SwiftShader GL,
or Mesa llvmpipe). It shows how Vulkan forwards to a host driver (including KosmicKrisp over Metal on macOS,
or Mesa Lavapipe for software Vulkan). It also shows how rendered pixels in host `ColorBuffer` objects reach a
window, the recorder, or the WebRTC encoder.

The central object is the `FrameBuffer` singleton in `hardware/google/gfxstream/host/frame_buffer.h`, which
despite its name is really the renderer's global display state. Around it sit two emulation backends,
`EmulationGl` and `VkEmulation`. Also around it sit a set of per-context render threads, four command
decoders, and a `PostWorker` that puts finished frames on screen. We follow a frame from the decode loop down
to the host driver and back up to the display.

---

## 13.1 The Host Renderer as a Loadable Library

The host renderer is not part of the QEMU binary. The emulator UI layer loads it as a shared library and talks
to it through a small C++ interface. So the same renderer can serve both the QEMU-based Android Emulator and
the crosvm-based Cuttlefish device (Chapter 26) through the virtio-gpu path.

The public entry points live in `hardware/google/gfxstream/host/include/render-utils/`. `RenderLib.h` and
`render_api.h` expose `initLibrary()` and `initRenderer()`; `Renderer.h` is the abstract interface the rest of
the emulator sees. The concrete implementation is `RendererImpl` in
`hardware/google/gfxstream/host/renderer_impl.h`, which owns the render window, the render channels, and the
render threads:

```cpp
// Source: hardware/google/gfxstream/host/renderer_impl.h
class RendererImpl final : public Renderer {
public:
    bool initialize(int width, int height, const gfxstream::host::FeatureSet& features,
                    bool useSubWindow);
    RenderChannelPtr createRenderChannel(
        gfxstream::Stream* loadStream, uint32_t virtioGpuContextId) final;
    void setPostCallback(OnPostCallback onPost, void* context,
                         bool useBgraReadback, uint32_t displayId) final;
    ...
};
```

`RendererImpl::initialize()` is where the singleton `FrameBuffer` is created. From that point on, every guest
graphics process gets a `RenderChannel` (for the goldfish-pipe transport) or an address-space graphics
consumer (for the ring-buffer transport). Each of these becomes one or more `RenderThread`s on the host.

### 13.1.1 GLES vs. Vulkan as separate concerns

A subtle but important fact: GLES emulation and Vulkan emulation are two independent backends, selected
independently. The build can even compile out GLES entirely. Much of the GL-specific surface in
`frame_buffer.h` is guarded by `#if GFXSTREAM_ENABLE_HOST_GLES`. However, some `GLenum`-typed legacy methods
(the `Deprecated` create/read/update color-buffer variants) remain outside the guard. `FrameBuffer` queries
each backend's presence at runtime:

```cpp
// Source: hardware/google/gfxstream/host/frame_buffer.h
bool hasEmulationGl() const;
bool hasEmulationVk() const;
```

GLES goes through a translator (Section 13.4); Vulkan is forwarded almost verbatim to a host driver (Section
13.7). The two share the `ColorBuffer` abstraction so that a buffer produced by one API can be displayed or
read back through the other.

### 13.1.2 The component map

```mermaid
flowchart TB
  subgraph GUEST["Guest"]
    G["GLES / Vulkan app"]
  end
  subgraph HOST["Host renderer (gfxstream host library)"]
    RT["RenderThread<br/>render_thread.cpp"]
    DEC["Decoders<br/>GLESv1 / GLESv2 / Vulkan / renderControl"]
    FB["FrameBuffer singleton<br/>frame_buffer.cpp"]
    EGLB["EmulationGl<br/>gl/emulation_gl.cpp"]
    VKB["VkEmulation<br/>vulkan/vk_common_operations.cpp"]
    CB["ColorBuffer<br/>color_buffer.cpp"]
    PW["PostWorker<br/>common/post_worker.cpp"]
  end
  subgraph DRV["Host graphics stack"]
    TR["GLES translator<br/>gl/glestranslator"]
    HDRV["Host driver<br/>desktop GL / ANGLE / SwiftShader GL / Lavapipe / Vulkan"]
  end
  G -->|"command stream"| RT
  RT --> DEC
  DEC --> FB
  FB --> EGLB
  FB --> VKB
  EGLB --> TR
  TR --> HDRV
  VKB --> HDRV
  FB --> CB
  FB --> PW
  PW -->|"pixels"| DISP["Window / encoder"]
```

*Figure 13-1: Host renderer top-level components and their files*

## 13.2 Choosing a Rendering Backend

Before any frame is decoded, the emulator must decide which host backend will execute the guest's GLES and
Vulkan. That decision lives in the UI/init layer, not in gfxstream itself:
`external/qemu/android/android-ui/modules/aemu-gl-init/src/android/opengl/emugl_config.cpp`.

The user-facing `-gpu <mode>` flag is mapped to an internal renderer enum by `emuglConfig_get_renderer()`:

```cpp
// Source: external/qemu/android/android-ui/modules/aemu-gl-init/src/android/opengl/emugl_config.cpp
SelectedRenderer emuglConfig_get_renderer(const char* gpu_mode) {
    if (!gpu_mode) {
        return SELECTED_RENDERER_UNKNOWN;
    } else if (!strcmp(gpu_mode, "host") || !strcmp(gpu_mode, "on")) {
        return SELECTED_RENDERER_HOST;
    } else if (!strcmp(gpu_mode, "swiftshader")) {
        return SELECTED_RENDERER_SWIFTSHADER_INDIRECT;
    } else if (!strcmp(gpu_mode, "swangle") || !strcmp(gpu_mode, "angle")) {
        return SELECTED_RENDERER_ANGLE_INDIRECT;
    } else if (!strcmp(gpu_mode, "lavapipe") || !strcmp(gpu_mode, "llvmpipe")) {
        return SELECTED_RENDERER_LAVAPIPE;
    }
    ...
}
```

So there are five named renderer enum categories the emulator distinguishes internally:

1. `host` — translate GLES to native desktop GL (or ANGLE on Vulkan on macOS for GLES 3.1). Vulkan forwards to
   the host Vulkan driver.
2. `swiftshader` — software GLES via Google's SwiftShader GL libraries (`lib64/gles_swiftshader/`); Vulkan
   routes to Mesa Lavapipe (`libvulkan_lvp`).
3. `swangle`/`angle` — `swangle` runs software GLES via ANGLE (`ANGLE_DEFAULT_PLATFORM=swiftshader`) while
   Vulkan routes to Lavapipe; `angle` runs hardware-accelerated ANGLE on host Vulkan
   (`ANGLE_DEFAULT_PLATFORM=vulkan`).
4. `lavapipe`/`llvmpipe` — software Vulkan via Mesa Lavapipe (`libvulkan_lvp`, bundled across Linux, macOS,
   and Windows), with optional `llvmpipe` software GLES on Linux.
5. `error` — selection failed; GPU emulation is disabled.

### 13.2.1 The `auto` decision

The default `-gpu auto` does not appear in the enum above because `emuglConfig_init()` resolves it into
concrete GLES and Vulkan modes. For Vulkan, `DEFAULT_SOFTWARE_VULKAN_MODE` is `"lavapipe"`. When `auto`
selects software Vulkan (`no_window`, non-Metal-4 macOS for non-XR AVDs, or
`!hasSufficientHostVulkanDriver()`), `vulkan_mode_selected` becomes `"lavapipe"`. When `swangle` or
`swiftshader` is requested, `emuglConfig_init()` also maps `vulkan_mode_selected` to `"lavapipe"`, because
SwiftShader Vulkan (`vk_swiftshader`) was removed from packaged Vulkan dependencies
(`external/qemu/android/build/cmake/config/emu-vulkan-config.cmake`). On Intel macOS, `host` Vulkan also falls
back to `"lavapipe"`.

For GLES, `emuglConfig_init()` falls back to software rendering (`swangle`) when the host has no usable GPU,
and otherwise prefers `host`:

```cpp
// Source: external/qemu/android/android-ui/modules/aemu-gl-init/src/android/opengl/emugl_config.cpp
if (no_window || async_query_host_gpu_blacklisted() ||
    !sufficientHostVulkanDriver) {
    switchToSoftwareGles = true;
}
...
if (switchToSoftwareGles) {
    gles_mode_selected = "swangle";
} else {
    gles_mode_selected = "host";
}
```

Platform and API-level constraints then adjust `gles_mode_selected`. On macOS, native desktop OpenGL is
deprecated and supports only up to GLES 3.0 without compute shaders. When the guest requires GLES 3.1
(`api_level >= 35` without `GuestAngle`) and host Vulkan is active (`canUseAngleOnVulkan`),
`emuglConfig_init()` switches `gles_mode_selected` from `"host"` to `"angle"`. This keeps GLES
hardware-accelerated via ANGLE on Vulkan. In `auto` mode, if `needsNativeGLES31` holds but host Vulkan is
unavailable, it falls back to `"swangle"`. On Windows, `swangle` and `llvmpipe` map to `swiftshader`; on
macOS, `swiftshader` and `llvmpipe` map to `swangle`.

### 13.2.2 Wiring the backend into the translator

For everything except `host`, gfxstream's GLES translator must run on top of a host `libEGL` rather than
native windowing GL. `emuglConfig_setupEnv()` sets environment variables for both Vulkan and GLES. Non-host
Vulkan modes set `ANDROID_EMU_VK_ICD=lavapipe` (and `MESA_VK_WSI_DEBUG=noshm` on Linux X11 sessions when
`DISPLAY` is set and `MESA_VK_WSI_DEBUG` is unset). All four non-host GLES backends (`swiftshader`,
`llvmpipe`, `swangle`, and `angle`) trigger EGL-on-EGL mode:

```cpp
// Source: external/qemu/android/android-ui/modules/aemu-gl-init/src/android/opengl/emugl_config.cpp
if (use_swangle) {
    system->envSet("ANGLE_DEFAULT_PLATFORM", "swiftshader");
} else if (use_angle) {
    system->envSet("ANGLE_DEFAULT_PLATFORM", "vulkan");
}

if (!strcmp(config->gles_backend, "swiftshader") ||
    !strcmp(config->gles_backend, "llvmpipe") ||
    !strcmp(config->gles_backend, "swangle") ||
    !strcmp(config->gles_backend, "angle")) {
    system->envSet("ANDROID_EGL_ON_EGL", "1");
}
```

The backend libraries ship under `lib64/gles_swiftshader/` and `lib64/gles_angle/`. Note that both `swangle`
and `angle` load their GLES libraries from `gles_angle/`. `emugl_config.cpp` maps both names to `angle` when
resolving the library search path. `EmuglBackendList`
(`external/qemu/android/android-ui/modules/aemu-gl-init/src/android/opengl/EmuglBackendList.cpp`) scans those
directories and reports available backends.

### 13.2.3 Guest UI Renderer Selection (`-systemui-renderer`)

While `-gpu` chooses the host backend, `-systemui-renderer` controls which Skia renderer HWUI and
SurfaceFlinger's RenderEngine use inside the guest. Declared in
`external/qemu/android/emu/cmdline/include/android/cmdline-options.h`, it feeds guest boot properties in
`external/qemu/android/android-emu/android/userspace-boot-properties.cpp`:

- Passing `skiagl`, `skiavk`, or `skiavkthreaded` sets `androidboot.debug.hwui.renderer` and
  `androidboot.debug.renderengine.backend`. Requesting `skiavk*` requires `VulkanVirtualQueue` or an NVIDIA
  Vulkan GPU so multiple queues are available.
- Passing the experimental `graphite` value on API level 37 or higher sets
  `androidboot.surface_flinger.renderengine_graphite_vulkan=true`, selecting Skia Graphite on Vulkan in
  RenderEngine. On API levels below 37, the emulator logs a warning and falls back to the default renderer.

```mermaid
flowchart TB
  U["-gpu mode"] --> CFG["emuglConfig_init()"]
  CFG --> A{"mode == auto?"}
  A -->|"yes"| B{"host GPU usable?"}
  B -->|"no"| SW["swangle / swiftshader (GLES)<br/>lavapipe (Vulkan)"]
  B -->|"yes"| HOST["host"]
  A -->|"no"| KEEP["use requested mode"]
  SW --> P{"platform and GLES 3.1 fixups"}
  KEEP --> P
  HOST --> P
  P --> ENV["set ANDROID_EMU_VK_ICD,<br/>ANDROID_EGL_ON_EGL, ANDROID_*_LIB"]
  ENV --> GFX["gfxstream host picks GLES and Vulkan backends"]
```

*Figure 13-2: How -gpu becomes a backend selection*

## 13.3 Decoding the Command Stream: The Render Thread

Each guest graphics context becomes a `RenderThread` (`hardware/google/gfxstream/host/render_thread.cpp`). The
thread owns a `ReadBuffer` and loops: read bytes from the channel, hand them to the decoders, repeat until the
channel closes.

The loop is interesting because a single buffer can contain a mix of Vulkan, GLESv1, GLESv2, and renderControl
commands. So the thread offers the buffer to each decoder in turn and consumes whatever each one recognizes:

```cpp
// Source: hardware/google/gfxstream/host/render_thread.cpp
if (tInfo->m_vkInfo) {
    ...
    last = tInfo->m_vkInfo->m_vkDec.decode(readBuf.buf(), readBuf.validData(), ioStream,
                                           processResources, context);
    if (last > 0) { readBuf.consume(last); progress = true; }
}
...
if (tInfo->m_glInfo) {
    last = tInfo->m_glInfo->m_glDec.decode(   // GLESv1
            readBuf.buf(), readBuf.validData(), ioStream, &checksumCalc);
    if (last > 0) { progress = true; readBuf.consume(last); }

    last = tInfo->m_glInfo->m_gl2Dec.decode(  // GLESv2/v3
            readBuf.buf(), readBuf.validData(), ioStream, &checksumCalc);
    if (last > 0) { progress = true; readBuf.consume(last); }
}
...
last = tInfo->m_rcDec.decode(readBuf.buf(), readBuf.validData(),  // renderControl
                            ioStream, &checksumCalc);
```

There are four decoders here: the Vulkan decoder, the GLESv1 decoder, the GLESv2/v3 decoder, and the
renderControl decoder. Each is generated from `.entries` interface descriptions (Chapter 14) and turns wire
bytes back into real function calls. The `decode()` methods return how many bytes they consumed; the loop
keeps going as long as any decoder makes progress.

### 13.3.1 The driver-workaround lock

Note the `FrameBuffer::getFB()->lockContextStructureRead()` call wrapped around the GLES decode in
`render_thread.cpp`. The comment explains the reason. On Linux with some NVIDIA drivers, a GLES call can crash
inside the driver. This happens when another thread creates or destroys an EGL context (`glXMakeCurrent`) at
the same time. The renderer takes a read lock around GLES dispatch and a write lock around context
create/destroy to serialize against that bug. The Vulkan decode is deliberately left outside this lock.

### 13.3.2 renderControl: the side-channel

The `renderControl` decoder is the renderer's own control protocol. The guest uses it to create, open, and
close color buffers. It also uses it to ask for GL strings, set swap intervals, post frames, and query which
host features are available. Its server-side handlers live in
`hardware/google/gfxstream/host/render_control.cpp`, and most of them call straight into the `FrameBuffer`
singleton. `rcGetGLString` (Section 13.6) and `rcCreateColorBuffer`/`rcFBPost` are all renderControl entry
points.

```mermaid
sequenceDiagram
  participant CH as Channel / RingStream
  participant RT as RenderThread
  participant VK as Vulkan decoder
  participant GL as GLES decoders
  participant RC as renderControl decoder
  participant FB as FrameBuffer
  participant HDRV as Host GL driver
  CH->>RT: bytes
  loop until no progress
    RT->>VK: decode(buf)
    VK->>FB: VkEmulation ops
    RT->>GL: decode(buf)
    GL->>HDRV: GLES via translator
    RT->>RC: decode(buf)
    RC->>FB: createColorBuffer / post / getGLString
  end
```

*Figure 13-3: The render thread decode loop*

## 13.4 GLES Emulation: The Translator

When the GLES decoders execute a call, they dispatch it through a function-pointer table (`GLESv1Dispatch`,
`GLESv2Dispatch`) loaded by `OpenGLDispatchLoader.cpp`. Those tables do not point at the host driver directly
— they point at gfxstream's GLES translator in `hardware/google/gfxstream/host/gl/glestranslator/`. The
translator is the heart of GL host rendering. It implements the GLES 1.x/2.0/3.x API on top of whatever GL the
host actually exposes. It also fixes the impedance mismatches: fixed-function GLES 1.x emulated over shaders,
core-profile desktop GL quirks, extension differences, and format conversions.

The dispatch tables are loaded lazily and chained. The GLES dispatchers force the EGL dispatch to load first,
because GL entry points are resolved through `eglGetProcAddress`:

```cpp
// Source: hardware/google/gfxstream/host/gl/OpenGLESDispatch/OpenGLDispatchLoader.cpp
LazyLoadedGLESv2Dispatch::LazyLoadedGLESv2Dispatch() {
    LazyLoadedEGLDispatch::get();
    mValid = gles2_dispatch_init(&s_gles2);
}
```

### 13.4.1 EGL "on EGL" vs. native windowing

The translator needs an EGL implementation to create contexts and surfaces. It has two ways to get one, chosen
by `EglGlobalInfo`:

```cpp
// Source: hardware/google/gfxstream/host/gl/glestranslator/egl/egl_global_info.cpp
if (sEgl2Egl) {
    m_engine = EglOS::getEgl2EglHostInstance(nullEgl);
} else {
    m_engine = EglOS::Engine::createHostInstance();
}
```

`createHostInstance()` is the native path: it has platform-specific implementations for GLX on Linux
(`egl_os_api_glx.cpp`), WGL on Windows (`egl_os_api_wgl.cpp`), and CGL on macOS (`egl_os_api_darwin.cpp`).
This is what `-gpu host` uses — the translator sits directly on the operating system's desktop OpenGL.

`getEgl2EglHostInstance()` is the "EGL-on-EGL" path (`egl_os_api_egl.cpp`): instead of native windowing GL,
the translator loads a host `libEGL.so`/`.dll`/`.dylib` and runs on top of *that*. The flag that selects it,
`sEgl2Egl`, is set by `eglUseOsEglApi()`, which `EmulationGl` calls during init based on whether the backend
wants EGL-on-EGL:

```cpp
// Source: hardware/google/gfxstream/host/gl/emulation_gl.cpp
if (s_egl.eglUseOsEglApi) {
    s_egl.eglUseOsEglApi(eglOnEgl, EGL_FALSE);
}
```

That `eglOnEgl` flag is ultimately driven by `ANDROID_EGL_ON_EGL=1` set in `emugl_config.cpp` for non-host
GLES backends. The same translator therefore drives ANGLE, SwiftShader GL, and llvmpipe through their `libEGL`
implementations.

```mermaid
flowchart TB
  DEC["GLESv2 decoder"] --> DT["GLESv2Dispatch table"]
  DT --> TR["GLES translator<br/>gles_v2 / gles_cm"]
  TR --> EGLINFO{"sEgl2Egl?"}
  EGLINFO -->|"false, -gpu host"| NATIVE["createHostInstance:<br/>GLX / WGL / CGL"]
  EGLINFO -->|"true, EGL on EGL"| OSEGL["getEgl2EglHostInstance:<br/>host libEGL"]
  NATIVE --> DGL["Desktop GL driver"]
  OSEGL --> AS["ANGLE, SwiftShader GL, or llvmpipe libEGL"]
```

*Figure 13-4: GLES translator dispatch and backend selection*

## 13.5 ANGLE, SwiftShader, mesa: The GLES Substrates

The translator always produces GLES-on-something. What that "something" is depends on the selected backend.

### 13.5.1 Desktop GL (`-gpu host`)

On `host` mode the translator targets the platform's native desktop OpenGL through GLX/WGL/CGL. This is the
fastest path but the most fragile. Real drivers vary wildly in extension support and conformance. This is why
so much of `emulation_gl.cpp` and the translator is workaround code. Examples are the Intel GLES 3.1 cap, the
Imagination fast-blit disable, and the NVIDIA context lock. `EmulationGl::create()` even re-negotiates the
maximum GLES version downward for some vendors:

```cpp
// Source: hardware/google/gfxstream/host/gl/emulation_gl.cpp
if (gpuVendor == gfxstream::host::GpuVendor::kIntel) {
    // BUG: 435712974 ... cap the max gles to 3.0
    if (!ChooseGlesVersionAndPopulateDispatch(GLES_DISPATCH_MAX_VERSION_3_0)) {
        return nullptr;
    }
}
```

### 13.5.2 ANGLE (`-gpu swangle`, macOS `angle`, and Windows fast path)

ANGLE (`external/angle/`) is "Almost Native Graphics Layer Engine." Its job is to implement OpenGL ES on top
of a *different* host API. Per its README, it can translate ES 2.0/3.0/3.1 to Vulkan, desktop GL, Direct3D
9/11, and Metal. In the emulator it is loaded as the host `libEGL`/`libGLESv2` that the translator runs on top
of (the EGL-on-EGL path).

ANGLE serves two distinct configurations in `emugl_config.cpp`:

- **`swangle` (software GLES)** sets `ANGLE_DEFAULT_PLATFORM=swiftshader` for ANGLE's GLES path, while Vulkan
  (`vulkan_mode_selected`) routes separately to Lavapipe (`libvulkan_lvp`).
- **`angle` (macOS hardware GLES 3.1)** sets `ANGLE_DEFAULT_PLATFORM=vulkan` when host Vulkan is active on
  macOS and the guest requires native GLES 3.1. This applies when `api_level >= 35` without `GuestAngle`. On
  Apple Silicon with Metal 4, ANGLE runs GLES 3.1 (including compute shaders missing from macOS desktop
  OpenGL) on top of KosmicKrisp.

The translator's EGL-on-EGL display can also explicitly request D3D11 ANGLE when
`ANDROID_EMUGL_EXPERIMENTAL_FAST_PATH=1` is set. Otherwise, `egl_os_api_egl.cpp` calls
`mDispatcher.eglGetDisplay(EGL_DEFAULT_DISPLAY)` (falling back to headless Vulkan ANGLE if `eglInitialize`
fails):

```cpp
// Source: hardware/google/gfxstream/host/gl/glestranslator/egl/egl_os_api_egl.cpp
const EGLAttrib attr[] = {
    EGL_PLATFORM_ANGLE_TYPE_ANGLE,
    EGL_PLATFORM_ANGLE_TYPE_D3D11_ANGLE,
    EGL_EXPERIMENTAL_PRESENT_PATH_ANGLE,
    EGL_EXPERIMENTAL_PRESENT_PATH_FAST_ANGLE,
    EGL_NONE
};
mDisplay = mDispatcher.eglGetPlatformDisplay(EGL_PLATFORM_ANGLE_ANGLE,
    (void*)EGL_DEFAULT_DISPLAY, attr);
```

There is also a NULL-ANGLE display (`EGL_PLATFORM_ANGLE_TYPE_NULL_ANGLE`) used as a no-op backend for
headless/testing scenarios, requested when `nullEgl` is set.

### 13.5.3 SwiftShader (`-gpu swiftshader`)

SwiftShader is Google's CPU implementation of GLES. Historically it also shipped a software Vulkan ICD
(`vk_swiftshader`), but SwiftShader Vulkan has been removed from the emulator's packaged Vulkan dependencies
(`external/qemu/android/build/cmake/config/emu-vulkan-config.cmake`). In `swiftshader` mode, the translator
still runs GLES-on-EGL against SwiftShader's `libEGL`/`libGLESv2` under `lib64/gles_swiftshader/`, while
`emuglConfig_init()` routes Vulkan to Mesa Lavapipe (`ANDROID_EMU_VK_ICD=lavapipe`).

### 13.5.4 Mesa Lavapipe / llvmpipe

`external/mesa3d/` provides Mesa's software renderers: `llvmpipe` (a Gallium OpenGL driver) and `lavapipe` (a
Vulkan driver built on the same LLVM-based rasterizer). Lavapipe (`libvulkan_lvp` and `lvp_icd.json`) is
bundled across Linux, macOS, and Windows in `emu-vulkan-config.cmake`. It is now the emulator's default
software Vulkan ICD (`ANDROID_EMU_VK_ICD=lavapipe`) for `lavapipe`, `swangle`, `swiftshader`, and software
`auto` modes. On Linux, `-gpu lavapipe` with `ANDROID_EMU_LAVAPIPE_GL_MODE_LLVMPIPE=1` selects `llvmpipe` for
GLES as well. On Linux X11 sessions (`DISPLAY` set), `emuglConfig_setupEnv()` sets `MESA_VK_WSI_DEBUG=noshm`
if unset so Lavapipe avoids an X11 MIT-SHM present hang. `vulkan_dispatch.cpp` also includes a direct-load
path for high-integrity mode (`kLavapipeIcdJson`, resolving `libvulkan_lvp`) that bypasses the Vulkan loader.

A note on `external/virglrenderer/`: virglrenderer is the *other* virtio-gpu host renderer (the OpenGL-focused
"virgl" path used by plain QEMU/crosvm). The Android stack uses gfxstream rather than virgl for Android
guests, but virglrenderer ships in the tree because crosvm can be built with either.

```mermaid
flowchart LR
  TR["GLES translator"] --> M{"backend"}
  M -->|"host"| NGL["Native desktop GL<br/>GLX / WGL / CGL"]
  M -->|"angle"| ANGVK["ANGLE on host Vulkan (macOS)"]
  M -->|"swangle"| ANGLE["ANGLE software GLES"]
  M -->|"swiftshader"| SS["SwiftShader GLES on CPU"]
  M -->|"lavapipe"| MESA["Mesa llvmpipe GLES on CPU"]
```

*Figure 13-5: GLES substrate options behind the translator*

## 13.6 GL Strings and Why the Guest Thinks It Has a GPU

A GLES app on the guest calls `glGetString(GL_VENDOR/GL_RENDERER/GL_VERSION)` and `eglQueryString`. Those
calls are not answered by the host driver directly. They go through the renderControl protocol to
`rcGetGLString` in `render_control.cpp`. This function composes the answer from the host's real strings plus
the negotiated feature set.

```cpp
// Source: hardware/google/gfxstream/host/render_control.cpp
static EGLint rcGetGLString(EGLenum name, void* buffer, EGLint bufferSize) {
    FrameBuffer* fb = FrameBuffer::getFB();
    std::string glStr;
    if (fb->hasEmulationGl()) {
        glStr = fb->getGlString(name);
    }
    const gfxstream::host::FeatureSet& features = fb->getFeatures();
    bool asyncSwapEnabled = shouldEnableAsyncSwap(features);
    ...
}
```

This is also where the host's reported extension string is augmented with the synthetic extensions that the
gfxstream pipe relies on. These include checksum support, async swap, DMA, direct memory, host composition,
and a long list of Vulkan capability flags. Many of these are gated on
`get_gfxstream_renderer() == SELECTED_RENDERER_HOST`, because the software backends do not support them:

```cpp
// Source: hardware/google/gfxstream/host/render_control.cpp
if (asyncSwapEnabled && name == GL_EXTENSIONS) {
    glStr += kAsyncSwapStrV2;
    glStr += " ";
    if (get_gfxstream_renderer() == SELECTED_RENDERER_HOST) {
        glStr += kAsyncSwapStrV3;
        glStr += " ";
        glStr += kAsyncSwapStrV4;
        glStr += " ";
    }
}
```

The GLES version reported back is also rewritten through `replaceESVersionString()`. So the guest sees the
version gfxstream actually negotiated (2.0, 3.0, or 3.1), regardless of what the host happens to expose. The
net effect: the guest's GL stack believes it is talking to a coherent GPU with exactly the extensions
gfxstream chose to advertise.

## 13.7 Vulkan on the Host

Vulkan does not go through a translator. The Vulkan decoder
(`hardware/google/gfxstream/host/vulkan/vk_decoder.cpp`) reconstructs the guest's `vkCmd*`/`vkCreate*` calls
and forwards them, after handle and memory remapping, to a real host Vulkan driver. The host-side bookkeeping
(handle boxing, memory mapping, snapshot reconstruction) is `vk_decoder_global_state.cpp`, and the device and
instance lifecycle lives in `vk_common_operations.cpp`.

### 13.7.1 Loading the host Vulkan loader

`vulkan_dispatch.cpp` finds and `dlopen`s the platform Vulkan loader. The basenames are platform-specific:

```cpp
// Source: hardware/google/gfxstream/host/vulkan/vulkan_dispatch.cpp
static std::vector<std::string> getPossibleLoaderPathBasenames() {
#if defined(__APPLE__)
    return std::vector<std::string>{"libvulkan.dylib"};
#elif defined(__linux__)
    return std::vector<std::string>{"libvulkan.so", "libvulkan.so.1"};
#elif defined(_WIN32)
    return std::vector<std::string>{"vulkan-1.dll"};
    ...
}
```

It searches `lib64/vulkan/` next to the program/launcher first, then the system path; an explicit override is
honored via `ANDROID_EMU_VK_LOADER_PATH`. Once loaded, `vkGetInstanceProcAddr` (or `vk_icdGetInstanceProcAddr`
for a direct ICD) populates the `VulkanDispatch` table.

### 13.7.2 Physical device selection

`VkEmulation::create()` enumerates physical devices and scores them, preferring discrete GPUs and higher API
versions:

```cpp
// Source: hardware/google/gfxstream/host/vulkan/vk_common_operations.cpp
const uint32_t deviceTypeScoreTable[] = {
    100,   // VK_PHYSICAL_DEVICE_TYPE_OTHER = 0,
    1000,  // VK_PHYSICAL_DEVICE_TYPE_INTEGRATED_GPU = 1,
    2000,  // VK_PHYSICAL_DEVICE_TYPE_DISCRETE_GPU = 2,
    500,   // VK_PHYSICAL_DEVICE_TYPE_VIRTUAL_GPU = 3,
    600,   // VK_PHYSICAL_DEVICE_TYPE_CPU = 4,
};
```

A CPU device (such as Lavapipe) scores low but is still usable, which is exactly what software-rendering modes
rely on.

### 13.7.3 KosmicKrisp and MoltenVK on macOS

macOS has no native Vulkan, because Apple ships only Metal. Historically, the emulator built and defaulted to
**MoltenVK**, a Vulkan portability driver layered on Metal. The MoltenVK prebuilt build script (`moltenvk.py`)
has since been removed from `external/qemu`. On Apple Silicon (`DARWIN_AARCH64`) hosts with Metal 4 support
(`hasMetal4()`), the default host Vulkan ICD is now **KosmicKrisp**. It ships as `libvulkan_kosmickrisp.dylib`
and `libkosmickrisp_icd.json` from Mesa (driver ID `VK_DRIVER_ID_MESA_KOSMICKRISP`).

In `emuglConfig_setupEnv()`, `host` Vulkan on a Metal 4 Apple host sets `ANDROID_EMU_VK_ICD=kosmickrisp`
unless `ANDROID_EMU_VK_SELECT_ICD` overrides it. `vulkan_dispatch.cpp` then points the loader at
`libkosmickrisp_icd.json` and sets `MESA_KK_DEBUG=1` when `ANDROID_EMUGL_VERBOSE=1`. On non-Metal-4 macOS
hosts, `-gpu auto` selects software `lavapipe` (outside XR AVDs), whereas forcing `-gpu host` falls back to
`ANDROID_EMU_VK_ICD=moltenvk`.

When `ANDROID_EMU_VK_ICD=moltenvk` is active, `vk_common_operations.cpp` keeps the MoltenVK portability setup:

```cpp
// Source: hardware/google/gfxstream/host/vulkan/vk_common_operations.cpp
#ifdef __APPLE__
    std::vector<const char*> moltenVkDeviceExtNames = {
        VK_KHR_PORTABILITY_SUBSET_EXTENSION_NAME,
    };
    std::vector<const char*> portabilityEnumerationNames = {
        VK_KHR_PORTABILITY_ENUMERATION_EXTENSION_NAME,
    };
#endif
...
    const bool useMoltenVK = (vulkanIcd == "moltenvk");
```

When `useMoltenVK` is true, the renderer enables `VK_KHR_portability_subset` and `VK_EXT_metal_objects` on the
device and tracks `mInstanceSupportsMoltenVK` (queried via `supportsMoltenVk()`). MoltenVK's
`MoltenVK_icd.json` sets `"is_portability_driver": true`, so the host instance enables
`VK_KHR_portability_enumeration` to enumerate the device.

### 13.7.4 Per-application validation-layer filtering

The guest's Vulkan calls are replayed against a real host driver. So the Khronos validation layers (VVL) can
be loaded on the host and will validate whatever the guest sent. For a long time that was an all-or-nothing
switch. When `GFXSTREAM_USE_TESTING_VALIDATION_LAYERS` was set, the layers validated *every* guest
`VkInstance`. So the output was dominated by the framework, SystemUI, and the launcher, even when the app
under investigation was one game. Filtering now happens per guest application.

Three command-line options drive it, declared in
`external/qemu/android/emu/cmdline/include/android/cmdline-options.h`:

```c
// Source: external/qemu/android/emu/cmdline/include/android/cmdline-options.h
OPT_PARAM( vulkan_validation, "<mode>", "Vulkan validation mode (off|print|fail|crash)" )
OPT_PARAM( vulkan_validation_include_filter, "<filters>", "Comma-separated list of app/engine filters to include for Vulkan validation" )
OPT_PARAM( vulkan_validation_exclude_filter, "<filters>", "Comma-separated list of app/engine filters to exclude for Vulkan validation" )
```

`startOpenglesRendererImpl()` copies all three into the gfxstream `FeatureSet` as string features. It is the
body that `android_startOpenglesRenderer()` dispatches to through the ops table (see
`external/qemu/android/android-emu/android/opengles.cpp` and the declarations in
`hardware/google/gfxstream/host/features/include/gfxstream/host/features.h`). Any mode other than `off` also
force-enables `VulkanDebugUtils`, since the whole mechanism is built on `VK_EXT_debug_utils`:

```cpp
// Source: external/qemu/android/android-emu/android/opengles.cpp
if (strcmp(opts->vulkan_validation, "off") != 0) {
    if (!gfxstreamFeatures.VulkanDebugUtils.enabled()) {
        gfxstreamFeatures.VulkanDebugUtils.setEnabled(true);
```

Loading the layer itself is still a process-wide, environment-variable affair.
`ensureVulkanValidationLayersEnabled()` (`hardware/google/gfxstream/host/vulkan/vulkan_dispatch.cpp`) hunts
for `lib64/vulkan/layers` next to the program or launcher. It falls back to `testlib64/layers`, and it also
pushes `VK_ADD_LAYER_PATH` and `VK_INSTANCE_LAYERS=VK_LAYER_KHRONOS_validation` into the environment before
the loader is initialized. It runs in `VulkanDispatchImpl::initialize()` when
`GFXSTREAM_USE_TESTING_VALIDATION_LAYERS` or any of the `ANDROID_EMU_VVL_*` variables
(`ANDROID_EMU_VVL_BEHAVIOR`, `ANDROID_EMU_VVL_INCLUDE_FILTER`, `ANDROID_EMU_VVL_EXCLUDE_FILTER`) is set. The
layer is loaded into the host process, and the filtering decides which instances get checked.

The configuration is resolved once, up front, into an enum rather than re-parsed per call.
`VVLConfiguration::parse()` (`hardware/google/gfxstream/host/vulkan/vk_vvl_configuration.cpp`) maps the mode
string onto `VVLBehavior`. The enum values in `vk_vvl_configuration.h` are `None`, `PrintOnly`, `Fail`, and
`Crash`. It accepts `ANDROID_EMU_VVL_BEHAVIOR` when the feature is unset. It also lowercases each
comma-separated filter token into an `unordered_set`. `VkEmulation::create()` keeps the result only if it
would ever fire:

```cpp
// Source: hardware/google/gfxstream/host/vulkan/vk_common_operations.cpp
auto vvlConfig = VVLConfiguration::parse(features);
if (vvlConfig.getBehavior() != VVLBehavior::None) {
    emulation->mVVLConfig.emplace(std::move(vvlConfig));
}
```

The per-application decision is made when the guest creates an instance. The decoder's `on_vkCreateInstance`
reads the guest's `VkApplicationInfo`. This holds the same `pApplicationName`/`pEngineName` that the guest's
Vulkan loader filled in. The decoder then asks the configuration whether this one matches
(`hardware/google/gfxstream/host/vulkan/vk_decoder_global_state.cpp`). Matching is exact and case-insensitive
against *either* name, and an empty include list means "everything". Exclude beats include:

```cpp
// Source: hardware/google/gfxstream/host/vulkan/vk_vvl_configuration.cpp
return (mIncludeFilters.empty() || mIncludeFilters.find(app) != mIncludeFilters.end() ||
        mIncludeFilters.find(engine) != mIncludeFilters.end()) &&
       (mExcludeFilters.find(app) == mExcludeFilters.end() &&
        mExcludeFilters.find(engine) == mExcludeFilters.end());
```

Exact matching, not substring, is the deliberate choice the unit tests pin down: `com.example.game` in the
include list matches `COM.EXAMPLE.GAME` but not `com.example.game.sub`
(`hardware/google/gfxstream/host/vulkan/vulkan_unittest.cpp`).

When an instance matches, three things happen to the `VkInstanceCreateInfo` the host is about to submit.
`VK_EXT_debug_utils` is appended to the extension list if the guest did not already ask for it. The
messenger's `VkDebugUtilsMessengerCreateInfoEXT` is appended to the `pNext` chain, so instance creation itself
is validated (`vk_decoder_global_state.cpp`). Once the instance exists, a real messenger is created through
`vkCreateDebugUtilsMessengerEXT`. The messenger is stashed alongside the callback payload in `InstanceInfo`
(`vk_decoder_internal_structs.h`).

Failure to create the messenger is a warning, not an error — validation degrades to whatever the `pNext` chain
caught. The teardown path, `destroyInstanceObjects()`, destroys the messenger immediately before calling
`vkDestroyInstance` (`vk_decoder_global_state.cpp`).

The callback consumes the behavior enum. It receives the per-instance `VVLContext` through `pUserData`. It
uses the pre-formatted `appInfo` string (`" [App: <name>, Engine: <name>]"`) to tag every message:

```cpp
// Source: hardware/google/gfxstream/host/vulkan/vk_vvl_configuration.cpp
GFXSTREAM_LOG_INNER(logSeverity, "VVL%s: %s", context->appInfo.c_str(), pCallbackData->pMessage);

if (messageSeverity & VK_DEBUG_UTILS_MESSAGE_SEVERITY_ERROR_BIT_EXT) {
    if (context->behavior == VVLBehavior::Crash) {
        GFXSTREAM_FATAL("VVL requested CRASH on error: %s", pCallbackData->pMessage);
    } else if (context->behavior == VVLBehavior::Fail) {
        GFXSTREAM_ERROR("VVL requested FAIL on error: %s", pCallbackData->pMessage);
        return VK_TRUE;
    }
}
```

Enforcement is scoped to errors. Warnings, info, and verbose messages are logged and nothing more, whatever
the mode. `Crash` aborts the emulator on the first validation error, which is what you want in a bisect.
`Fail` returns `VK_TRUE`, the debug-utils protocol for "abort this call". So the layer fails the offending
Vulkan entry point with `VK_ERROR_VALIDATION_FAILED_EXT`. The error propagates back across the stream to the
guest.

A validation message that was silently ignored becomes something the guest app has to handle. The end-to-end
suite exercises exactly that shape. It registers a log callback and issues a `vkCreateBuffer` with `size = 0`
(VUID-VkBufferCreateInfo-size-00904). Then it asserts that VVL output appears if and only if the
`VulkanValidation` feature was on for that parameterization
(`hardware/google/gfxstream/tests/end2end/gfxstream_end2end_vvl_tests.cpp`).

### 13.7.5 Emulated Memory Types and `AHardwareBuffer` Isolation

On the host, `ColorBuffer` objects back guest `AHardwareBuffer` (AHB) allocations, which are imported or
exported across graphics APIs. The guest must not CPU-map those allocations via `vkMapMemory`. The
`VulkanUseDedicatedAhbMemoryType` feature (enabled by default in
`external/qemu/android/data/advancedFeatures.ini`, forwarded by
`external/qemu/android/android-emu/android/opengles.cpp` to `FeatureSet::VulkanUseDedicatedAhbMemoryType` in
`hardware/google/gfxstream/host/features/include/gfxstream/host/features.h`) enforces that boundary in
`EmulatedPhysicalDeviceMemoryProperties`
(`hardware/google/gfxstream/host/vulkan/vk_emulated_physical_device_memory.cpp`).

When `VulkanUseDedicatedAhbMemoryType` is enabled, the constructor inserts a synthetic guest memory type
(`isReservedForAhbAllocations = true`) that exposes only `VK_MEMORY_PROPERTY_DEVICE_LOCAL_BIT` on the host
color-buffer heap:

```cpp
// Source: hardware/google/gfxstream/host/vulkan/vk_emulated_physical_device_memory.cpp
if (features.VulkanUseDedicatedAhbMemoryType.enabled()) {
    ...
    const VkMemoryType memoryType = {
        .propertyFlags = VK_MEMORY_PROPERTY_DEVICE_LOCAL_BIT,
        .heapIndex =
            mHostMemoryProperties.memoryTypes[hostColorBufferMemoryTypeIndex].heapIndex,
    };
    const uint32_t index = findIndexForNewMemoryType(memoryType.propertyFlags);
    mGuestMemoryTypes.insert(mGuestMemoryTypes.begin() + index,
                             EmulatedGuestMemoryType{
                                 .hostMemoryTypeIndex = hostColorBufferMemoryTypeIndex,
                                 .isReservedForAhbAllocations = true,
                                 .memoryType = memoryType,
                             });
    mGuestColorBufferMemoryTypeIndex = index;
}
```

Even if the underlying host memory type is host-visible, the guest sees only
`VK_MEMORY_PROPERTY_DEVICE_LOCAL_BIT` for AHB-backed buffers and images, preventing `vkMapMemory` attempts.
Meanwhile, `transformToGuestMemoryRequirements()` skips any entry with `isReservedForAhbAllocations = true` so
ordinary non-AHB allocations never pick that synthetic type.

```mermaid
flowchart TB
  GVK["Guest Vulkan call"] --> VDEC["vk_decoder.cpp"]
  VDEC --> VGS["vk_decoder_global_state.cpp<br/>handle + memory remap"]
  VGS --> DISP["VulkanDispatch table"]
  DISP --> LOADER["Host Vulkan loader<br/>libvulkan / vulkan-1"]
  LOADER --> ICD{"selected ICD"}
  ICD -->|"Linux/Win HW"| HW["GPU vendor driver"]
  ICD -->|"software"| LVP["Lavapipe (libvulkan_lvp)"]
  ICD -->|"macOS"| KK["KosmicKrisp (or MoltenVK fallback) on Metal"]
```

*Figure 13-6: Host Vulkan forwarding path*

## 13.8 ColorBuffers: Where Rendered Pixels Live

The unit of rendered output is the `ColorBuffer` (`hardware/google/gfxstream/host/color_buffer.h`). The guest
allocates one through `rcCreateColorBuffer`. On the virtio-gpu path, the guest uses a `RESOURCE_CREATE` with a
fixed handle instead. The guest renders into it and posts it for display. On the host a `ColorBuffer` can have
a GL backing (`gl/color_buffer_gl.cpp`), a Vulkan backing (`vulkan/color_buffer_vk.cpp`), or both, created
from whichever emulation backends exist:

```cpp
// Source: hardware/google/gfxstream/host/color_buffer.h
static std::shared_ptr<ColorBuffer> create(gl::EmulationGl* emulationGl,
                                           vk::VkEmulation* emulationVk,
                                           uint32_t width, uint32_t height,
                                           GfxstreamFormat format,
                                           HandleType handle, Stream* stream = nullptr);
```

Both APIs may touch a buffer (rendered by GLES, displayed or read back by Vulkan, or vice versa). So
`ColorBuffer` exposes explicit flush/invalidate operations to move content between the GL and Vulkan
representations:

```cpp
// Source: hardware/google/gfxstream/host/color_buffer.h
bool flushFromGl();
bool flushFromVk();
bool invalidateForGl();
bool invalidateForVk();
```

`FrameBuffer` owns the handle-to-`ColorBuffer` map and reference counts (`createColorBuffer`,
`openColorBuffer`, `closeColorBuffer`). It also exposes `borrowColorBufferForComposition()` and
`borrowColorBufferForDisplay()`, which hand the compositor or display path a `BorrowedImageInfo` describing
the image in whichever API will consume it next.

### 13.8.1 Composition

Before display, multiple `ColorBuffer` layers (from SurfaceFlinger's HWC layers, Chapter 17) may be composited
into a single target. The host has two compositors that implement the same `Compositor` interface.
`CompositorGl` (`gl/compositor_gl.cpp`) uses `TextureDraw` to blit textured quads. `CompositorVk`
(`vulkan/compositor_vk.cpp`) uses a Vulkan graphics pipeline with GLSL shaders
(`compositor.vert`/`compositor.frag`). These shaders are pre-compiled to SPIR-V and embedded in the generated
headers `compositor_vertex_shader.h`/`compositor_fragment_shader.h`. The renderer picks the compositor that
matches the display backend.

## 13.9 Posting: From ColorBuffer to Screen and Encoder

The last step is "post". It takes the final `ColorBuffer` and gets it to the user's eyes (or the recorder).
The guest triggers this through `rcFBPost`, which calls `FrameBuffer::post()` (a host-side
`FrameBuffer::postWithCallback()` variant exists for callers that need a completion callback). Posting always
happens on a dedicated `PostWorker` thread (`common/post_worker.cpp`) so that the GL/Vulkan presentation work
does not block the render threads. `FrameBuffer::sendPostWorkerCmd()` enqueues a `Post` command:

```cpp
// Source: hardware/google/gfxstream/host/common/include/gfxstream/host/post_commands.h
enum class PostCmd {
    Post = 0,
    Viewport = 1,
    Compose = 2,
    Clear = 3,
    Screenshot = 4,
    ...
};
```

There are two `PostWorker` subclasses for the two display backends. `PostWorkerGl` (`gl/post_worker_gl.cpp`)
has a `postImpl()` that builds a `ComposeLayer` and hands it to `DisplayGl::post()`. This is ultimately a
`TextureDraw` blit into the on-screen window surface, followed by `eglSwapBuffers`. `PostWorkerVk`
(`vulkan/post_worker_vk.cpp`) has a `postImpl()` that drives `DisplayVk`. It presents through a
`SwapChainStateVk` and `vkQueuePresentKHR`.

### 13.9.1 Two ways out: window or callback

`FrameBuffer::initialize()` takes a `useSubWindow` flag. There are two consumers of a posted frame:

1. The on-screen sub-window — when the emulator UI creates a child window (`setupSubWindow()`), the
   `PostWorker` blits/presents directly into it. The native window handle is platform-specific
   (`native_sub_window_*` for X11, Cocoa, Win32 — the Cocoa variant is `native_sub_window_cocoa.mm`).
2. A registered post callback. For headless use, screen recording, and WebRTC streaming, the consumer
   registers an `OnPostCallback`. The renderer then reads the posted frame back into CPU memory and hands it
   over.

The callback signature, in `Renderer.h`, always delivers RGBA bytes:

```cpp
// Source: hardware/google/gfxstream/host/include/render-utils/Renderer.h
using OnPostCallback = void (*)(void* context, uint32_t displayId,
                                int width, int height, int ydir,
                                int format, int type, unsigned char* pixels);
```

### 13.9.2 Readback

Reading pixels back from a GPU is the slowest part of the pipeline. So the renderer maintains a
`ReadbackWorker`. Its `doNextReadback()` is called on the render thread, inline inside `postImpl()`.
`setPostCallback()` allocates a CPU buffer per display and enqueues setup commands to `m_readbackThread`. This
is a WorkerThread that handles Init, AddRecordDisplay, DelRecordDisplay, and GetPixels commands, but not
per-frame readback:

```cpp
// Source: hardware/google/gfxstream/host/frame_buffer.cpp
m_onPost[displayId].img = new unsigned char[4 * w * h];
m_onPost[displayId].readBgra = useBgraReadback;
...
m_readbackThread.enqueue({ ReadbackCmd::AddRecordDisplay, displayId, nullptr, 0, w, h });
```

For the GL path, `ReadbackWorkerGl` uses pixel-buffer objects to pipeline the `glReadPixels`. So a frame can
be read back asynchronously while the next is rendered. `asyncReadbackSupported()` reports whether this fast
path is available. The Vulkan path reads the color buffer's `VkImage` back through `VkEmulation`. Either way
the bytes land in the per-display `img` buffer and are handed to the `OnPostCallback`. On the emulator side
that callback is wired up in
`external/qemu/android/android-ui/modules/aemu-gl-bridge/src/android/gpu_frame.cpp`, feeding the display
surface, the screen recorder, and the WebRTC encoder (Chapter 23).

```mermaid
sequenceDiagram
  participant RC as renderControl rcFBPost
  participant FB as FrameBuffer
  participant PW as PostWorker thread
  participant DISP as DisplayGl / DisplayVk
  participant CB as OnPostCallback
  RC->>FB: post(colorBuffer)
  FB->>PW: enqueue PostCmd Post
  par PostWorker presents async
    PW->>DISP: postImpl, blit or present
    DISP-->>PW: presented to sub-window
  and readback on render thread
    FB->>FB: doNextReadback via ReadbackWorker
    FB->>CB: pixels (RGBA)
    CB-->>CB: window / recorder / WebRTC encoder
  end
```

*Figure 13-7: The post and readback pipeline*

## 13.10 Try It

The following commands let you observe backend selection and the host renderer at work. Run them from a shell
where the `emulator` binary is on `PATH`. Replace `@<avd>` with one of your AVD names (see
`emulator -list-avds`).

Check which accelerators and renderers the host advertises:

```bash
emulator -accel-check
emulator -list-avds
```

Force each backend and watch the selection log line `vulkan_mode_selected ... gles_mode_selected ...`:

```bash
# Native desktop GL (or ANGLE on Vulkan on macOS) + native Vulkan
emulator @<avd> -gpu host -verbose 2>&1 | grep -i "mode_selected\|renderer"

# ANGLE software GLES + Lavapipe software Vulkan
emulator @<avd> -gpu swangle -verbose 2>&1 | grep -i "mode_selected\|ANDROID_EGL_ON_EGL\|ANDROID_EMU_VK_ICD"

# SwiftShader software GLES + Lavapipe software Vulkan (Windows/Linux)
emulator @<avd> -gpu swiftshader_indirect -verbose 2>&1 | grep -i "mode_selected\|ANDROID_EMU_VK_ICD"

# Experimental Skia Graphite RenderEngine on API 37+
emulator @<avd> -gpu host -systemui-renderer graphite -verbose 2>&1 | grep -i "graphite"
```

Inspect the GL strings the guest actually sees (these come from `rcGetGLString`, not the raw host driver).
From an `adb shell` on the running device:

```bash
adb shell dumpsys SurfaceFlinger | grep -iA2 "GLES:"
```

Point the host Vulkan path at a specific ICD or loader to confirm the selection logic in
`vulkan_dispatch.cpp`:

```bash
# Force software Vulkan (Lavapipe) regardless of host GPU
ANDROID_EMU_VK_ICD=lavapipe emulator @<avd> -gpu host -verbose 2>&1 | grep -i vulkan

# Inspect KosmicKrisp (default on Metal 4 Apple Silicon) or force MoltenVK fallback on macOS
ANDROID_EMU_VK_SELECT_ICD=kosmickrisp emulator @<avd> -gpu host -verbose 2>&1 | grep -i "kosmickrisp\|icd"
ANDROID_EMU_VK_SELECT_ICD=moltenvk emulator @<avd> -gpu host -verbose 2>&1 | grep -i "moltenvk\|portability"

# Override which Vulkan loader is dlopen'd
ANDROID_EMU_VK_LOADER_PATH=/some/path/libvulkan.so emulator @<avd> -gpu host
```

Turn on the validation layers for one guest application and watch the `VVL [App: ...]` lines appear only for
it:

```bash
# Log validation errors from one package and from ANGLE, nothing else.
emulator @<avd> -gpu host \
  -vulkan-validation print \
  -vulkan-validation-include-filter "ANGLE,com.example.game" 2>&1 | grep VVL

# Validate everything except the framework, and fail the offending call on error.
emulator @<avd> -gpu host \
  -vulkan-validation fail \
  -vulkan-validation-exclude-filter "android framework,system_ui"
```

Browse the source that implements each stage:

```bash
# Backend selection
grep -n "emuglConfig_get_renderer\|switchToSoftwareGles\|ANDROID_EGL_ON_EGL" \
  external/qemu/android/android-ui/modules/aemu-gl-init/src/android/opengl/emugl_config.cpp
# The decode loop
grep -n "m_vkDec.decode\|m_glDec.decode\|m_gl2Dec.decode\|m_rcDec.decode" \
  hardware/google/gfxstream/host/render_thread.cpp
# Vulkan loader basenames, physical-device scoring, and macOS ICD selection
grep -n "getPossibleLoaderPathBasenames\|deviceTypeScoreTable\|useMoltenVK\|kosmickrisp" \
  hardware/google/gfxstream/host/vulkan/*.cpp
```

## Summary

- The host renderer is gfxstream's host library (formerly `libOpenglRender`). The emulator UI loads it through
  the `Renderer`/`RenderLib` interface. `RendererImpl` owns it, and the singleton `FrameBuffer` is its global
  display state.
- The `-gpu` flag is resolved in `emugl_config.cpp` into separate GLES and Vulkan modes (`host`,
  `swiftshader`, `swangle`, `angle`, `lavapipe`/`llvmpipe`, and `error`). The `auto` mode chooses `host` when
  a usable GPU exists, and software otherwise, with macOS selecting `angle` on host Vulkan for GLES 3.1.
- `-systemui-renderer` selects the guest HWUI and RenderEngine backend (`skiagl`, `skiavk`, or experimental
  `graphite` on API 37+, which sets `androidboot.surface_flinger.renderengine_graphite_vulkan=true`).
- Each guest graphics context becomes a `RenderThread` whose loop offers each command buffer to four decoders
  in turn (Vulkan, GLESv1, GLESv2/v3, renderControl). The loop consumes whatever each decoder recognizes. A
  read/write lock serializes GLES dispatch against EGL context changes to avoid a driver crash.
- A translator handles GLES. It implements GLES on top of either native desktop GL (GLX/WGL/CGL) or a host
  `libEGL` (the EGL-on-EGL path, set by `ANDROID_EGL_ON_EGL`). The same translator therefore drives desktop
  GL, ANGLE, SwiftShader GL, and Mesa llvmpipe.
- ANGLE translates GLES to Vulkan/D3D/Metal/desktop-GL, powering `swangle`
  (`ANGLE_DEFAULT_PLATFORM=swiftshader`) and macOS `angle` on Vulkan (`ANGLE_DEFAULT_PLATFORM=vulkan`).
  SwiftShader Vulkan (`vk_swiftshader`) has been removed, so `swangle`, `swiftshader`, and software `auto`
  modes all route Vulkan to Mesa Lavapipe (`libvulkan_lvp`, `ANDROID_EMU_VK_ICD=lavapipe`). virglrenderer is
  the alternative virtio-gpu renderer that Android does not use.
- `rcGetGLString` synthesizes the GL vendor/renderer/version and extension strings the guest sees. It augments
  the host's real strings with gfxstream's pipe extensions. It also gates GPU-only extensions on
  `SELECTED_RENDERER_HOST`.
- Vulkan is forwarded, not translated. The decoder remaps handles and memory and calls a real host driver via
  a dlopen'd loader. Physical-device scoring prefers discrete GPUs. On Apple Silicon macOS with Metal 4,
  **KosmicKrisp** (`ANDROID_EMU_VK_ICD=kosmickrisp`) is the default host Vulkan ICD. MoltenVK is retained only
  as a fallback, and its prebuilt build script has been removed.
- `VulkanUseDedicatedAhbMemoryType` reserves a synthetic device-local-only guest memory type for
  `AHardwareBuffer`-backed `ColorBuffer` allocations so the guest cannot attempt `vkMapMemory` on them.
- The Khronos validation layers are loaded process-wide through `VK_INSTANCE_LAYERS`. Listening to them is
  decided per guest application. `-vulkan-validation` picks a behavior (`off`/`print`/`fail`/`crash`). The
  include/exclude filters match the guest's `VkApplicationInfo` app and engine names exactly and
  case-insensitively, so only matching instances get a `VK_EXT_debug_utils` messenger attached. Enforcement
  applies to errors only. `fail` returns `VK_TRUE` from the callback so the layer fails the call with
  `VK_ERROR_VALIDATION_FAILED_EXT`, while `crash` aborts.
- Rendered pixels live in `ColorBuffer` objects. These may have GL and/or Vulkan backings, with explicit
  flush/invalidate between them. A `PostWorker` thread blits/presents the final buffer into the on-screen
  sub-window. `ReadbackWorker::doNextReadback()` handles per-frame pixel readback. It is called on the render
  thread inside `postImpl()`, and it delivers RGBA bytes to an `OnPostCallback` for recording and WebRTC.

### Key Source Files

| File | Purpose |
|------|---------|
| `hardware/google/gfxstream/host/frame_buffer.h` | Renderer global state; color-buffer registry, post, readback, display API |
| `hardware/google/gfxstream/host/renderer_impl.h` | `Renderer` implementation; owns render window, channels, threads |
| `hardware/google/gfxstream/host/render_thread.cpp` | Per-context decode loop dispatching to the four decoders |
| `external/qemu/android/android-ui/modules/aemu-gl-init/src/android/opengl/emugl_config.cpp` | `-gpu` mode resolution, macOS `angle`/`kosmickrisp` and `lavapipe` wiring |
| `external/qemu/android/android-emu/android/userspace-boot-properties.cpp` | `-systemui-renderer` (`skiagl`/`skiavk`/`graphite`) boot-property wiring |
| `hardware/google/gfxstream/host/gl/glestranslator/egl/egl_global_info.cpp` | Native-GL vs. EGL-on-EGL backend selection in the GLES translator |
| `hardware/google/gfxstream/host/gl/glestranslator/egl/egl_os_api_egl.cpp` | EGL-on-EGL display, including ANGLE platform requests |
| `hardware/google/gfxstream/host/gl/emulation_gl.cpp` | GL emulation init, version negotiation, `eglUseOsEglApi` |
| `hardware/google/gfxstream/host/render_control.cpp` | renderControl handlers; `rcGetGLString` GL-string synthesis |
| `hardware/google/gfxstream/host/vulkan/vk_common_operations.cpp` | Vulkan instance/device creation, device scoring, MoltenVK fallback setup |
| `hardware/google/gfxstream/host/vulkan/vulkan_dispatch.cpp` | Host Vulkan loader discovery, Lavapipe/KosmicKrisp/MoltenVK ICD & VVL setup |
| `hardware/google/gfxstream/host/vulkan/vk_emulated_physical_device_memory.cpp` | `VulkanUseDedicatedAhbMemoryType` synthetic AHB memory-type isolation |
| `hardware/google/gfxstream/host/vulkan/vk_vvl_configuration.cpp` | Validation behavior/filter parsing, per-app matching, debug-utils callback |
| `hardware/google/gfxstream/host/vulkan/vk_decoder_global_state.cpp` | Guest instance creation; attaches the debug messenger for matching apps |
| `hardware/google/gfxstream/host/color_buffer.h` | `ColorBuffer` GL/Vulkan dual backing and flush/invalidate |
| `hardware/google/gfxstream/host/gl/post_worker_gl.cpp` | Posting a color buffer to the GL display/sub-window |
| `hardware/google/gfxstream/host/include/render-utils/Renderer.h` | `OnPostCallback` / readback callback signatures |
