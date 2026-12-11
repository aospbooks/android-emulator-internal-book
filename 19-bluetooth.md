# Chapter 19: Bluetooth

The Android Emulator does not talk to any real Bluetooth radio. There is no physical antenna, no baseband
chip, and no over-the-air RF. Instead the guest's Bluetooth stack speaks to a software controller called
Rootcanal. Rootcanal is a virtual HCI controller that implements the Host Controller Interface accurately. It
is so accurate that the guest's `android.hardware.bluetooth` HAL, the Bluetooth stack, and the apps above it
cannot tell the difference.

Rootcanal does not run inside QEMU. A separate process, `netsimd` (the network simulator daemon), hosts it.
The guest reaches it over a chain of transports. The chain has a guest virtio serial port, a QEMU character
device, a gRPC bidirectional stream, and finally `BluetoothActor` wrapping Rootcanal.

The same machinery emulates Wi-Fi, UWB (Pica), and NFC (Casimir), so this chapter focuses on the Bluetooth
slice of `netsimd`.

The payoff of routing every controller through one daemon is multi-device emulation. Two emulators that point
at the same `netsimd` instance land on the same Rootcanal controller mesh. So a phone AVD can discover and
pair with a watch AVD, or with a synthetic `beacon` device. None of them ever leaves the host.

This chapter follows an HCI packet from `/dev/vhci` in the guest all the way to Rootcanal's
`DualModeController`. Then it looks at the control plane: the netsim frontend gRPC API, the REST API, the CLI,
and BLE beacon devices. It finishes with the legacy GATT-over-gRPC path through `nimble_bridge`.

---

## 19.1 Rootcanal: The Virtual HCI Controller

Rootcanal lives in `tools/rootcanal/`. Its own README states the goal plainly. It is "a virtual Bluetooth
Controller" whose emulation "is limited to features that have direct consequences on connected hosts," so
"accurate implementation of HCI commands and events is thus critical to RootCanal's goal, while accurate
emulation of the scheduler and base-band is out of scope" (`tools/rootcanal/README.md`).

The heart of Rootcanal is the `DualModeController`, declared in
`tools/rootcanal/model/controller/dual_mode_controller.h`. A dual-mode controller supports both Bluetooth
Classic (BR/EDR) and Bluetooth Low Energy (LE). It exposes eight HCI packet-handling entry points. Four
inbound handlers consume packets from the host. Four outbound register-callbacks route packets back to the
host.

- `HandleCommand` consumes HCI command packets issued by the host.
- `HandleAcl` consumes ACL (asynchronous connectionless) data packets.
- `HandleSco` consumes SCO (synchronous connection-oriented, used for audio) data packets.
- `HandleIso` consumes ISO (isochronous) data packets.
- `RegisterEventChannel` registers the callback for HCI event packets sent back to the host.
- `RegisterAclChannel` registers the callback for ACL data sent back to the host.
- `RegisterScoChannel` registers the callback for SCO data sent back to the host.
- `RegisterIsoChannel` registers the callback for ISO data sent back to the host.

```cpp
// Source: tools/rootcanal/model/controller/dual_mode_controller.h
void HandleAcl(std::shared_ptr<std::vector<uint8_t>> acl_packet);
void HandleCommand(std::shared_ptr<std::vector<uint8_t>> command_packet);
void HandleSco(std::shared_ptr<std::vector<uint8_t>> sco_packet);
void HandleIso(std::shared_ptr<std::vector<uint8_t>> iso_packet);
...
void RegisterEventChannel(
        const std::function<void(std::shared_ptr<std::vector<uint8_t>>)>& send_event);
void RegisterAclChannel(
        const std::function<void(std::shared_ptr<std::vector<uint8_t>>)>& send_acl);
void RegisterScoChannel(
        const std::function<void(std::shared_ptr<std::vector<uint8_t>>)>& send_sco);
void RegisterIsoChannel(
        const std::function<void(std::shared_ptr<std::vector<uint8_t>>)>& send_iso);
```

A `DualModeController` by itself only knows how to react to HCI traffic. `HciDevice`
(`tools/rootcanal/model/devices/hci_device.h`; `class HciDevice : public DualModeController`) subclasses it to
become a usable controller. It binds the controller's output channels to an `HciTransport`, and it routes
inbound transport packets back into the controller. The constructor in
`tools/rootcanal/model/devices/hci_device.cc` wires every channel direction:

```cpp
// Source: tools/rootcanal/model/devices/hci_device.cc
RegisterEventChannel([this](std::shared_ptr<std::vector<uint8_t>> packet) {
  transport_->Send(PacketType::EVENT, *packet);
});
RegisterAclChannel([this](std::shared_ptr<std::vector<uint8_t>> packet) {
  transport_->Send(PacketType::ACL, *packet);
});
...
transport_->RegisterCallbacks(
        [this](PacketType packet_type, const std::shared_ptr<std::vector<uint8_t>> packet) {
          switch (packet_type) {
            case PacketType::COMMAND:
              HandleCommand(packet);
```

So `HciDevice` is the seam. It dispatches HCI bytes that arrive from the transport by type into the
controller. Packets the controller emits flow back out the transport. Everything else in this chapter is about
how those transport bytes get from the guest to this `HciDevice`.

### 19.1.1 The H4 Transport Protocol

Bluetooth controllers historically attach over a UART. The framing on that UART is the H4 protocol: a one-byte
packet-type indicator followed by a type-specific preamble and payload. Rootcanal parses H4 with `H4Parser` in
`tools/rootcanal/model/hci/h4_parser.h`. The parser is a small state machine with states `HCI_TYPE`,
`HCI_PREAMBLE`, `HCI_PAYLOAD`, and `HCI_RECOVERY`. It knows the preamble layout of each packet kind directly
from the spec:

```cpp
// Source: tools/rootcanal/model/hci/h4_parser.h
// 2 bytes for opcode, 1 byte for parameter length (Volume 2, Part E, 5.4.1)
static constexpr size_t COMMAND_PREAMBLE_SIZE = 3;
static constexpr size_t COMMAND_LENGTH_OFFSET = 2;
// 2 bytes for handle, 2 bytes for data length (Volume 2, Part E, 5.4.2)
static constexpr size_t ACL_PREAMBLE_SIZE = 4;
```

The parser takes five callbacks at construction time, one per packet type (command, event, ACL, SCO, ISO). It
invokes the matching one when it assembles a complete packet. This is the lowest common denominator that the
emulator's QEMU glue, the netsim daemon, and Rootcanal all agree on. For this reason the same `H4Parser` class
is also copied into the QEMU glue tree.

```mermaid
flowchart LR
    BYTES["H4 byte stream"] --> P["H4Parser state machine"]
    P -->|"COMMAND"| HC["HciDevice transport callback"]
    P -->|"ACL"| HC
    HC --> DMC["DualModeController HandleCommand / HandleAcl"]
    DMC -->|"EVENT / ACL out"| EV["RegisterEventChannel / RegisterAclChannel"]
    EV --> T["HciTransport Send"]
    T --> BYTES2["H4 byte stream back to host"]
```

*Figure 19-1: How an HCI packet reaches the controller*

---

## 19.2 The Four TCP Ports of a Standalone Rootcanal

Rootcanal can be built and run on its own, outside any emulator, which is how its own test suite exercises it.
Built as `root-canal` from AOSP, it exposes four TCP ports, each documented in `tools/rootcanal/README.md` and
constructed in `TestEnvironment::TestEnvironment` in `tools/rootcanal/desktop/test_environment.cc`. The four
ports are:

- The HCI channel (default `6402`), which speaks H4 over TCP; each new connection "spawns a new virtual
  controller."
- The test channel (default `6401`), a custom control protocol for injecting commands.
- The BR/EDR phy channel (default `6403`), carrying link-layer packets between Classic devices.
- The LE phy channel (default `6404`), carrying link-layer packets between LE devices.

```cpp
// Source: tools/rootcanal/desktop/test_environment.cc
test_socket_server_ = open_server(&async_manager_, test_port);
link_socket_server_ = open_server(&async_manager_, link_port);
link_ble_socket_server_ = open_server(&async_manager_, link_ble_port);
connector_ = open_connector(&async_manager_);
```

When a host connects to the HCI port, `SetUpHciServer` builds the same stack that section 19.1 shows. The
stack has an `HciSocketTransport` that wraps the socket, optionally an `HciSniffer` for PCAP capture, and an
`HciDevice`. Finally `test_model_.AddHciConnection(device)` registers the controller with the model:

```cpp
// Source: tools/rootcanal/desktop/test_environment.cc
auto transport = HciSocketTransport::Create(socket);
if (enable_hci_sniffer_) {
  transport = HciSniffer::Create(transport);
}
auto device = HciDevice::Create(transport, properties);
auto device_id = test_model_.AddHciConnection(device);
```

The README confirms the integration story for the shipped emulator: "RootCanal is natively integrated in the
Cuttlefish and Goldfish emulators. Bluetooth is enabled by default on these platforms. External hosts can
connect to the HCI port 7300 to interact with the emulated device." Note that the emulator integration does
*not* go through these raw TCP ports for the guest's own controller. The guest path is the gRPC packet
streamer that sections 19.4 through 19.6 cover. The TCP ports remain available for external test tooling and
for connecting accessory devices.

### 19.2.1 The PCAP Sniffer

The `HciSniffer` and `BaseBandSniffer` (`tools/rootcanal/model/hci/hci_sniffer.h`,
`tools/rootcanal/model/devices/baseband_sniffer.h`) are transparent shims that tee traffic to a PCAP file. The
standalone tool enables them with `--enable_hci_sniffer` and `--enable_baseband_sniffer`. The HCI sniffer
captures everything the controller exchanges with its host. The baseband sniffer captures the link-layer
packets that controllers exchange on a phy. This is the only way to debug Rootcanal's own behavior. In the
emulator the same capture capability is reached through netsim's capture API (section 19.8).

---

## 19.3 The Phy Mesh and Multi-Device Topology

Rootcanal's `TestModel` (`tools/rootcanal/model/setup/test_model.h`) is the object that owns every controller
and every radio medium. It keeps two maps: `phy_layers_` (the radio media) and `phy_devices_` (the controllers
attached to those media). A "phy" is a `PhyLayer` of a given `Phy::Type` — and there are exactly two types,
declared in `tools/rootcanal/include/phy.h`:

```cpp
// Source: tools/rootcanal/include/phy.h
enum class Type {
  LOW_ENERGY,
  BR_EDR,
};
```

The model's vocabulary for building topology is a handful of methods:

- `AddPhy(Phy::Type)` creates a radio medium and returns its identifier.
- `AddHciConnection(device)` registers a controller and returns its device identifier.
- `AddDeviceToPhy(device_id, phy_id)` places a controller on a medium so it can hear traffic.
- `RemoveDeviceFromPhy(device_id, phy_id)` takes it off again.

The README explains the rule that makes multi-device work: "Controllers can exchange link layer packets only
when they are part of the same phy. One controller can be added to multiple phys, the simplest example being
BR/EDR and LE dual phys." So a normal dual-mode controller sits on *both* the BR/EDR phy and the LE phy. Any
two controllers on the same phy can see each other's advertisements, scan requests, and connection traffic.
There is no spatial model by default, so every device on a phy is in range of every other. However, the netsim
layer adds RSSI computation on top (section 19.7).

The phy channels carry a simplified link-layer protocol defined in
`tools/rootcanal/packets/link_layer_packets.pdl`. As the README warns, this protocol "simplifies the LL and
LMP protocol packets defined in the Bluetooth specification to abstract over negotiation details." The README
adds that it "can change in backward incompatible ways."

```mermaid
flowchart TB
    subgraph TM["TestModel"]
        PL["LE PhyLayer"]
        PB["BR_EDR PhyLayer"]
    end
    C1["Phone controller<br/>HciDevice"] --> PL
    C1 --> PB
    C2["Watch controller<br/>HciDevice"] --> PL
    C2 --> PB
    BEAC["Beacon device"] -->|"advertisements"| PL
    PL -.->|"link-layer packets"| C1
    PL -.->|"link-layer packets"| C2
```

*Figure 19-2: The Rootcanal phy mesh*

---

## 19.4 The Guest-to-Host Transport: virtio, chardev, gRPC

In the goldfish emulator the guest's Bluetooth HAL opens a virtual HCI device. That device is backed by a QEMU
virtio serial port, which the emulator only creates when Bluetooth emulation is enabled. The decision and the
device wiring happen in `external/qemu/android-qemu2-glue/main.cpp`:

```cpp
// Source: external/qemu/android-qemu2-glue/main.cpp
if ((feature_is_enabled(kFeature_BluetoothEmulation) ||
     feature_is_enabled_by_guest(kFeature_BluetoothEmulation)) &&
    !bluetooth_explicitly_disabled) {
    // Register the rootcanal device, this will activate rootcanal
    dprint("Bluetooth requested by %s", ...);
    args.add2("-chardev", "netsim,id=bluetooth");
    args.add2("-device", "virtserialport,chardev=bluetooth,name=bluetooth");
}
```

Two QEMU command-line fragments do all the work. The `-device virtserialport,...,name=bluetooth` line creates
the guest-visible virtio serial port that the HAL talks to. The `-chardev netsim,id=bluetooth` line creates a
host-side character device of a custom type, `chardev-netsim`, whose entire job is to forward bytes to netsim.

UWB (`netsim,id=uwb`) and NFC (`netsim,id=nfc`) use the same `chardev-netsim` type. `UseUwbVirtserialport`
(`external/qemu/android-qemu2-glue/utils/uwb_device.h`) attaches UWB as `virtserialport` (`/dev/uwb0`) by
default and falls back to `virtconsole` only on pre-cutover images. `UwbPacketProtocol`
(`external/qemu/android-qemu2-glue/netsim/UwbPacketProtocol.cpp`) frames both UCI control and
`UCI_MESSAGE_TYPE_DATA` packets for `uwb-actor` (Pica), as covered in Chapter 18. Wi-Fi takes a separate
forwarder.

The `chardev-netsim` type is registered in
`external/qemu/android-qemu2-glue/netsim/qemu-packet-stream-agent-impl.cpp`. It is a QEMU `TypeInfo` with a
write handler that hands guest bytes to a `PacketStreamerTransport`:

```cpp
// Source: external/qemu/android-qemu2-glue/netsim/qemu-packet-stream-agent-impl.cpp
static int netsim_chr_write(Chardev* chr, const uint8_t* buf, int len) {
    DD("Received %d bytes from /dev/vhci", len);
    PacketStreamChardev* netsim = NETSIM_CHARDEV(chr);
    uint64_t consumed = 0;
    if (auto transport = netsim->transport.lock()) {
        consumed = transport->fromQemu(buf, len);
    }
    return consumed;
}
```

When the chardev opens, it spawns a detached thread to connect to netsim asynchronously. The reason is that
"Directly opening the channel can take >2 seconds". So QEMU never blocks while it waits for the daemon. The
connect routine builds a gRPC channel to the packet streamer, picks a protocol by device label, and creates
the transport:

```cpp
// Source: external/qemu/android-qemu2-glue/netsim/qemu-packet-stream-agent-impl.cpp
auto protocol = android::qemu2::getPacketProtocol(
        netsim->parent.label, gNetsimConfiguration.device_info);
auto channel = channelFactory();
...
auto transport = PacketStreamerTransport::create(
        netsim, std::move(protocol), channel, std::move(channelFactory));
transport->start();
```

```mermaid
flowchart LR
    HAL["Guest BT HAL<br/>/dev/vhci"] --> VSP["virtio serial port<br/>name=bluetooth"]
    VSP --> CHR["chardev-netsim<br/>netsim_chr_write"]
    CHR --> PST["PacketStreamerTransport"]
    PST -->|"gRPC StreamPackets"| ND["netsimd<br/>PacketStreamerService"]
    ND --> DEV["DeviceActor<br/>perform_add_chip"]
    DEV --> BA["BluetoothActor<br/>on_stream"]
    BA --> RC["rootcanal crate<br/>Rootcanal + ControllerImpl"]
```

*Figure 19-3: The transport chain from guest to Rootcanal*

---

## 19.5 The Bluetooth Packet Protocol

The `chardev-netsim` device is generic: it forwards bytes for Bluetooth, UWB, and Wi-Fi over the same gRPC
`PacketStreamer` service. What differs per radio is the `PacketProtocol` that translates between the raw guest
byte stream and the typed `PacketRequest`/`PacketResponse` protobufs. For Bluetooth that translator is
`BluetoothPacketProtocol` in `external/qemu/android-qemu2-glue/netsim/BluetoothPacketProtocol.cpp`.

On the guest-to-netsim direction, `forwardToPacketStreamer` feeds the byte stream into an `H4Parser` (the same
parser from section 19.1.1, vendored into the glue). For each complete H4 packet, it enqueues a typed
`HCIPacket` protobuf:

```cpp
// Source: external/qemu/android-qemu2-glue/netsim/BluetoothPacketProtocol.cpp
BluetoothPacketProtocol(std::shared_ptr<DeviceInfo> deviceInfo)
    : mH4Parser([this](auto data) { enqueue(HCIPacket::COMMAND, data); },
                [this](auto data) { enqueue(HCIPacket::EVENT, data); },
                [this](auto data) { enqueue(HCIPacket::ACL, data); },
                [this](auto data) { enqueue(HCIPacket::SCO, data); },
                [this](auto data) { enqueue(HCIPacket::ISO, data); }),
      mDeviceInfo(deviceInfo) {}
```

On the netsim-to-guest direction, `forwardToQemu` does the inverse. It takes an `HCIPacket` out of a
`PacketResponse`, prepends the one-byte H4 type, and writes the H4 frame back toward the guest. The protobuf
`HCIPacket` (`tools/netsim/proto/netsim/hci_packet.proto`) carries the five HCI packet types (`COMMAND`,
`ACL`, `SCO`, `EVENT`, and `ISO`) plus the data bytes. So the wire format is type-tagged. It does not rely on
H4 framing across the gRPC hop.

The protocol also handles connection lifecycle. When the gRPC stream is established (`REMOTE_CONNECTED`), it
sends an "initial info" registration packet that describes the chip. It also injects a deliberate HCI Hardware
Error event toward the guest, so the Android stack resets cleanly:

```cpp
// Source: external/qemu/android-qemu2-glue/netsim/BluetoothPacketProtocol.cpp
// This is a HCI Hardware Error Event, which indicates a serious problem
// with the Bluetooth hardware. As a result, the Bluetooth stack should
// crash and restart.
static const uint8_t constexpr reset_sequence[] = {0x04, 0x10, 0x01, 0x42};
```

This `reset_sequence` matters for snapshots. When an emulator restores from a snapshot, the netsim connection
is rebuilt with a fresh, uninitialized Rootcanal controller. The guest stack has no idea that anything
changed. A forced hardware-error event makes the guest re-initialize the controller from scratch (see also
section 19.6.2). The `chip_info()` method even disables LE Connected Isochronous Stream for SDK 33 Play Store
images that depend on older controller behavior. This is a real compatibility workaround, keyed off
`ro.build.version.sdk` (`apply_le_workaround_if_needed`).

### 19.5.1 The Registration Handshake

The first message on every packet stream is a `ChipInfo` describing the device — its name, chip kind, and AVD
metadata. The emulator builds this `DeviceInfo` in `register_netsim`, which is called from
`external/qemu/android-qemu2-glue/qemu-setup.cpp` with the AVD name, DNS server, proxy, and AVD path:

```cpp
// Source: external/qemu/android-qemu2-glue/qemu-setup.cpp
register_netsim(to_string(opts->packet_streamer_endpoint), name,
                to_string(opts->dns_server), to_string(opts->http_proxy),
                to_string(opts->netsim_args), avdPath);
```

`register_netsim` fills the `DeviceInfo` with the AVD name, kind `EMULATOR`, the emulator version, and several
build properties (`ro.build.version.sdk`, `ro.build.id`, `ro.build.flavor`, `ro.product.cpu.abi`). That
metadata is what shows up next to the device in `netsim` CLI listings and REST/gRPC responses.

---

## 19.6 Inside netsim: Embedding Rootcanal

`netsimd` (`tools/netsim/src/`, built with Bazel via `tools/netsim/MODULE.bazel`) embeds Rootcanal directly
through a C ABI wrapper rather than over TCP. The `rootcanal` crate (`tools/netsim/src/rootcanal/src/ffi.rs`)
binds to Rootcanal's `ffi.h` C API:

```rust
// Source: tools/netsim/src/rootcanal/src/ffi.rs
unsafe extern "C" {
    pub(crate) fn ffi_controller_new(...) -> *mut c_void;
    pub(crate) fn ffi_controller_delete(controller: *mut c_void);
    pub(crate) fn ffi_controller_receive_hci(
        controller: *mut c_void, idc: c_int, data: *const uint8_t, data_len: size_t,
    );
    pub(crate) fn ffi_controller_receive_ll(
        controller: *mut c_void, data: *const uint8_t, data_len: size_t, phy: c_int, rssi: c_int,
    );
    pub(crate) fn ffi_controller_tick(controller: *mut c_void);
}
```

`ControllerImpl` (`tools/netsim/src/rootcanal/src/controller.rs`) wraps each opaque controller pointer in a
`Mutex<FfiController>` and installs `extern "C"` trampolines (`send_hci_trampoline`, `send_ll_trampoline`,
`invalid_packet_trampoline`, `ranging_estimator_trampoline`). Above it, `Rootcanal`
(`tools/netsim/src/rootcanal/src/rootcanal.rs`) tracks all active controllers by `ControllerId` and broadcasts
link-layer packets across peers through `broadcast_to_peers`, consulting a `Callbacks::on_send_ll` hook on
every hop.

`BluetoothActor` (`tools/netsim/src/bluetooth-actor/src/bluetooth_actor.rs`) owns that `Arc<Rootcanal>`
instance alongside the active `ChipMap` (`chips: Arc<RwLock<HashMap<ChipId, Chip>>>`) and implements
`RootcanalCallbacksImpl`.

### 19.6.1 Adding a Controller

When an emulator's gRPC stream sends its initial `ChipInfo`, `DeviceActor` allocates a `ChipId` and calls
`BluetoothActor`'s `ActorService::handle_create` (`tools/netsim/src/bluetooth-actor/src/actor_service.rs`).
That method registers the inbound `packet_stream`, spawns `hci_callbacks::sink_loop` on the outbound
`packet_sink`, serializes the controller protobuf configuration, and calls `self.rootcanal.new_controller`:

```rust
// Source: tools/netsim/src/bluetooth-actor/src/actor_service.rs
let config_bytes = bluetooth
    .bt_properties
    .config
    .serialize_config(is_device)
    .map_err(BluetoothError::invalid_arg)?;
...
self.rootcanal
    .new_controller(chip_id.0, address, Box::new(callback), Some(&config_bytes))
    .to_chip_error()?;
```

The `chip_id` becomes the `ControllerId` in `Rootcanal`. `BluetoothActor` keeps per-chip state in
`self.chips`, `self.initial_chips` (for resets), and `self.invalid_packets`.

### 19.6.2 The Snapshot Quirk

When `BtControllerConfig::to_controller_config` serializes controller properties
(`tools/netsim/src/types/src/lib.rs`), it defaults `hardware_error_before_reset` to `true` for emulator
devices (`BluetoothMode::Device`) whenever no explicit override is set:

```rust
// Source: tools/netsim/src/types/src/lib.rs
if is_device && self.quirks.as_ref().and_then(|q| q.hardware_error_before_reset).is_none() {
    cfg.quirks.mut_or_insert_default().set_hardware_error_before_reset(true);
}
```

This is the controller-side companion to the `reset_sequence` injection in section 19.5. Together they make
Bluetooth survive snapshot save and restore. The host creates a fresh controller, and either
`BluetoothPacketProtocol` injects a hardware-error event or Rootcanal raises one when it receives a non-reset
command. Either event prompts the guest stack to re-run its initialization sequence.

### 19.6.3 The Bluetooth Actor Lifecycle and Radio State

`BluetoothActor` implements `ActorLifecycle` (`tools/netsim/src/bluetooth-actor/src/lifecycle.rs`). Its
`on_start` hook registers a 10 ms `ROOTCANAL_TICK_INTERVAL` timer, so `on_tick` advances all Rootcanal
controllers via `self.rootcanal.tick()`. Inbound H4 packets from the guest arrive in `on_stream`:

```rust
// Source: tools/netsim/src/bluetooth-actor/src/lifecycle.rs
async fn on_stream(
    &mut self,
    id: netsim_model::ChipId,
    message: bytes::Bytes,
    _ctx: &mut DynContext<Self>,
) {
    if let Err(error) = self.rootcanal.receive_hci(id.0, message) {
        error!(%error, code = crate::err::Code::ReceiveHciError as u32,
               "Receive HCI error for chip {id}");
    }
}
```

Peer link-layer packets pass through an internal `mpsc` channel to `on_typed_stream`, which calls
`self.rootcanal.deliver_packet`. Radio toggles no longer detach controllers from C++ `PhyLayer` objects.
Instead, `RootcanalCallbacksImpl::on_send_ll` (`tools/netsim/src/bluetooth-actor/src/bluetooth_actor.rs`)
checks `chip.is_le_enabled()` and `chip.is_classic_enabled()` on both endpoints. It returns `None` to drop
traffic whenever either radio is off:

```rust
// Source: tools/netsim/src/bluetooth-actor/src/bluetooth_actor.rs
let is_enabled = |chip: &Chip| match phy {
    Phy::LowEnergy => chip.is_le_enabled(),
    Phy::BrEdr => chip.is_classic_enabled(),
};

if !is_enabled(src) || !is_enabled(dst) {
    return None;
}
```

When a stream or sink closes (`on_stream_closed` or `on_task_closed`), `handle_delete` calls
`self.rootcanal.remove_controller(chip_id.0)` and drops `ControllerImpl`, which invokes
`ffi_controller_delete` on the C++ side.

```mermaid
flowchart TB
    subgraph RUST["netsimd actors"]
        PS["PacketStreamerService<br/>stream_packets"]
        DA["DeviceActor<br/>perform_add_chip"]
        BA["BluetoothActor<br/>ActorService + ActorLifecycle"]
        CB["HciCallbacks +<br/>RootcanalCallbacksImpl"]
    end
    subgraph RC["rootcanal crate"]
        RCM["Rootcanal +<br/>ControllerImpl"]
        FFI["ffi.rs<br/>ffi_controller_*"]
    end
    CPP["Rootcanal C++ controller<br/>ffi.h"]
    PS -->|"handle_new_connection"| DA
    DA -->|"ChipCreate"| BA
    BA -->|"receive_hci / tick"| RCM
    RCM --> FFI --> CPP
    CPP -->|"trampolines"| CB
    CB -->|"sink_loop"| DA
```

*Figure 19-4: netsim daemon internal layering*

---

## 19.7 RSSI, Counters, and Radio Stats

Because `BluetoothActor` intercepts every link-layer hop in `RootcanalCallbacksImpl::on_send_ll`
(`tools/netsim/src/bluetooth-actor/src/bluetooth_actor.rs`), it computes signal strength and tracks packet
statistics across all connected chips. First, `on_send_ll` checks explicit per-chip `links` overrides managed
by `LinkActor` (`tools/netsim/src/link-actor/`). Otherwise, it calls `ranging::distance_to_rssi` or
`ranging::beacon_distance_to_rssi` (`tools/netsim/src/bluetooth-actor/src/ranging.rs`), which compute
free-space path loss from device positions (`tx_power - 20 * log10(distance)`). (For UWB, `UwbActor` in
`tools/netsim/src/uwb-actor/` applies a parallel spatial model via `UwbRangingEstimator` on top of Pica,
covered in Chapter 18.)

The per-controller counters in `rootcanal::controller::Stats` (`tools/netsim/src/rootcanal/src/controller.rs`)
feed the daemon's radio stats. In `BluetoothActor::handle_action` for `BluetoothAction::GetStatistics`
(`tools/netsim/src/bluetooth-actor/src/actor_service.rs`), the actor reads `self.rootcanal.get_stats(id.0)`
and builds two `NetsimRadioStats` records per controller, one `BluetoothLowEnergy` and one `BluetoothClassic`:

```rust
// Source: tools/netsim/src/bluetooth-actor/src/actor_service.rs
radio_stats.kind = netsim_model::RadioKind::BluetoothLowEnergy;
radio_stats.tx_count = stats.ll_packets_out_ble;
radio_stats.rx_count = stats.ll_packets_in_ble;
radio_stats.p2p_tx_count = stats.ble_p2p_tx_count;
radio_stats.p2p_rx_count = stats.ble_p2p_rx_count;
```

Rootcanal can also report malformed HCI traffic through `invalid_packet_trampoline` to
`HciCallbacks::invalid_packet_received` (`tools/netsim/src/bluetooth-actor/src/hci_callbacks.rs`). Those
records land in a bounded per-chip `VecDeque` capped at `NetsimRadioStats::MAX_INVALID_PACKETS`, so guest
errors show up in radio stats without breaking the link silently.

---

## 19.8 The Control Plane: Frontend gRPC and the CLI

Everything so far is the data plane: HCI packets moving between guest and controller. netsim also exposes a
control plane: the `FrontendService` gRPC API in `tools/netsim/proto/netsim/frontend.proto` (implemented in
`tools/netsim/src/grpc-server/src/frontend.rs`) and the `/v1` HTTP REST API
(`tools/netsim/src/rest-api/src/server.rs`). Per the proto comments, clients include the CLI and Mobly test
harnesses (`netsim-ui` has been removed). The relevant RPCs for Bluetooth are:

- `ListDevice` enumerates every device and chip currently attached to the simulation.
- `PatchDevice` mutates a device — for example toggling its BLE or Classic radio on or off.
- `CreateDevice` adds a synthetic device such as a BLE beacon.
- `DeleteChip` / `DeleteDevice` remove them.
- `Reset` returns the whole simulation to its initial state.
- `PatchCapture` / `ListCapture` / `GetCapture` control PCAP capture per chip, backed by `CaptureActor` and
  `BluetoothH4Writer` (`tools/netsim/src/capture-actor/src/bt_pcap.rs`).

The CLI is the Rust binary under `tools/netsim/src/cli/`. Its argument grammar
(`tools/netsim/src/cli/src/args.rs`) maps subcommands onto those RPCs: `radio` (control a device's radio
state), `devices`, `capture` (aliased `pcap`), `reset`, `beacon` (`anchor`), `bumble`, and `link`. Device
radio toggling uses `radio`, not a top-level `patch`. The `radio` subcommand takes a `RadioType` (`Ble` or
`Classic` for Bluetooth) and an `UpDownStatus`. It issues a `PatchDevice` that updates the chip's radio flag
in `BluetoothActor`, which causes `on_send_ll` to allow or drop link-layer traffic.

```mermaid
flowchart TB
    CLI["netsim CLI"] -->|"PatchDevice / ListDevice"| FE["FrontendService<br/>gRPC"]
    REST["REST API /v1"] --> DEV["DeviceActor"]
    FE --> DEV
    DEV -->|"update radio state"| BA["BluetoothActor"]
    BA -->|"on_send_ll filter"| RC["rootcanal crate"]
    EMU["Emulator stream"] -->|"HCI PacketStreamer"| BA
```

*Figure 19-5: Control plane vs. data plane*

### 19.8.1 BLE Beacon Devices

A beacon is a controller-less synthetic device that just advertises. Rootcanal ships a `Beacon` device
(`tools/rootcanal/model/devices/beacon.h`). Its header describes it as a "Simple device that advertises with
non-connectable advertising in general discoverable mode, and responds to LE scan requests." netsim wraps
beacons as first-class `CreateDevice` targets. The model proto defines a `BleBeacon` message with advertise
settings, advertise data, and optional GATT service definitions (`tools/netsim/proto/netsim/model.proto`). The
CLI exposes `beacon create ble`, `beacon patch`, and `beacon remove` (`tools/netsim/src/cli/src/args.rs`).

A beacon lets you test scanning and discovery from a single emulator without a second AVD. Create the beacon
in netsim, and the guest's LE scanner sees its advertisements on the shared controller mesh. The beacon
implementation in `tools/netsim/src/bluetooth-actor/src/beacon.rs` translates `BeaconParams` into HCI extended
advertising commands (`LeSetExtendedAdvertisingParameters`, `LeSetExtendedAdvertisingData`,
`LeSetExtendedAdvertisingEnable`) sent directly to the beacon's `Rootcanal` controller.

---

## 19.9 Multi-Device Bluetooth

The architectural reason netsim hosts Rootcanal out-of-process is so that multiple AVDs can share one
simulation. Each emulator's `register_netsim` receives a `packet_streamer_endpoint`
(`external/qemu/android-qemu2-glue/qemu-setup.cpp`). When several emulators target the same `netsimd`,
`BluetoothActor` registers every controller on the same `Rootcanal` instance. From Rootcanal's perspective
there is no difference between "two emulators" and "two HCI connections" — they are just controllers in one
simulation.

Concretely, `PacketStreamerService::stream_packets` in `tools/netsim/src/grpc-server/src/packet_streamer.rs`
reads the `InitialInfo` message via `handle_grpc_initial_info` and sends the stream to
`NetsimDaemon::run_daemon` (`tools/netsim/src/daemon/src/netsimd.rs`). `handle_new_connection` resolves the
chip variant and calls `device_client.add_chip`:

```rust
// Source: tools/netsim/src/daemon/src/netsimd.rs
if chip.kind == ChipKind::BLUETOOTH {
    let avd_path =
        chip_info.device_info.as_ref().map(|d| d.avd_path.as_str()).unwrap_or_default();
    chip.address = crate::avd_config::resolve_bluetooth_mac_for_device(
        avd_path,
        &device_name,
        &chip.address,
    )
    .await;
}
...
if let Err(error) = device_client.add_chip(request).await {
    error!(%error, name = %chip_info.name, "Failed to register stream");
}
```

Each connection also gets a stable Bluetooth address. `resolve_bluetooth_mac_for_device`
(`tools/netsim/src/daemon/src/avd_config.rs`, backed by `tools/netsim/src/common/src/util/bluetooth_mac.rs`)
persists a `bluetooth.address` entry in the AVD's `netsim.ini` when `avd_path` is known, or tracks it in
memory by device name. So the same virtual device keeps the same MAC across runs.

With stable addresses, two emulators that have paired once stay paired across reboots. This is what makes
phone-plus-watch testing, fast-pair flows, and BLE mesh scenarios reproducible on a single host.

```mermaid
sequenceDiagram
    box "Emulators"
    participant E1 as Emulator A
    participant E2 as Emulator B
    end
    box "netsimd"
    participant ND as PacketStreamerService + DeviceActor
    participant BA as BluetoothActor + Rootcanal
    end
    E1->>ND: StreamPackets InitialInfo kind BLUETOOTH
    ND->>BA: new_controller
    E2->>ND: StreamPackets InitialInfo kind BLUETOOTH
    ND->>BA: new_controller
    E1->>ND: HCI LE Set Advertising Enable
    ND->>BA: receive_hci
    BA-->>E2: link-layer advertisement via broadcast_to_peers
    E2->>ND: HCI LE Create Connection
    ND->>BA: receive_hci
    BA-->>ND: connection complete event
    ND-->>E1: connection complete event
```

*Figure 19-6: Two emulators on one mesh*

---

## 19.10 The Legacy GATT-over-gRPC Path

Separate from the packet-streaming data plane, the emulator also exposes a host-side gRPC service that lets an
external program register a virtual GATT device. It is the `EmulatedBluetoothService`, defined in
`external/qemu/android/android-grpc/python/aemu-grpc/src/aemu/proto/emulated_bluetooth.proto`, with one RPC:

```proto
// Source: external/qemu/android/android-grpc/python/aemu-grpc/src/aemu/proto/emulated_bluetooth.proto
service EmulatedBluetoothService {
    rpc registerGattDevice(GattDevice) returns (RegistrationStatus);
};
```

The implementation
(`external/qemu/android/android-grpc/services/bluetooth/server/src/android/emulation/bluetooth/EmulatedBluetoothService.cpp`)
does not implement GATT itself. It serializes the `GattDevice` description to a temp file and launches a
bundled helper process called `nimble_bridge`. It returns the new process's PID as the device's callback
identity:

```cpp
// Source: .../bluetooth/server/src/android/emulation/bluetooth/EmulatedBluetoothService.cpp
std::vector<std::string> cmdArgs{executable, "--with_device_proto",
                                 temp_file_path};
auto process =
        android::base::Command::create(cmdArgs).asDeamon().execute();
...
response->mutable_callback_device_id()->set_identity(
        std::to_string(process->pid()));
```

`nimble_bridge` (`external/qemu/android/bluetooth/nimble_bridge/`) embeds the Apache Mynewt NimBLE host stack
and connects as its own controller and exposes the GATT services described in the proto. The companion
`GattDeviceService` (`emulated_bluetooth_device.proto`) lets the registering client implement the device
behavior: it receives `OnCharacteristicReadRequest`, `OnCharacteristicWriteRequest`,
`OnCharacteristicObserveRequest`, and `OnConnectionStateChange` callbacks. The proto's own comment says such a
device "will appear as a real bluetooth device" on "the rootcanal mesh." So this is really a convenience layer
to spin up custom peripherals that join the same phy mesh as everything else. It is the higher-level,
profile-aware counterpart to the raw beacon devices of section 19.8.1.

---

## 19.11 Try It

The commands below assume an emulator and a built `netsim`/`netsimd` from the SDK's `emulator/` directory.
Adjust paths to your installation.

- Launch an emulator with Bluetooth emulation forced on, then sanity-check the host accelerator:

```bash
emulator -avd <your_avd> -feature BluetoothEmulation
# In another shell:
emulator -accel-check
```

- Use the netsim CLI to list the simulated devices and their Bluetooth chips. Run it from the SDK `emulator/`
  directory where `netsim` lives:

```bash
./netsim devices
```

- Toggle a device's BLE radio off and back on (each toggle adds/removes the controller from the LE phy):

```bash
./netsim radio ble down <device_name>
./netsim radio ble up   <device_name>
```

- Create a BLE beacon so a single emulator's scanner has something to discover, then remove it:

```bash
./netsim beacon create ble
./netsim devices
./netsim beacon remove <device_name>
```

- Capture HCI traffic for a chip and inspect it with Wireshark:

```bash
./netsim capture list
./netsim capture patch on <device_name>
./netsim capture get <device_name>   # writes a pcap you can open in Wireshark
```

- Build and run a standalone Rootcanal to see the four TCP ports from section 19.2. Then connect an HCI client
  to port 6402:

```bash
source build/envsetup.sh
lunch aosp_cf_x86_64_phone-userdebug
m root-canal
./out/host/linux-x86/bin/root-canal --enable_hci_sniffer
```

- For multi-device testing, start two emulators that point at the same `netsimd`. Run `./netsim devices`. Both
  controllers will appear on the same mesh and can discover each other.

---

## Summary

- The emulator has no real Bluetooth hardware. The guest stack talks to Rootcanal, a software HCI controller
  in `tools/rootcanal/`. Its `DualModeController` accurately implements HCI commands and events, and it leaves
  the baseband out of scope.
- `HciDevice` subclasses `DualModeController` (`tools/rootcanal/model/devices/hci_device.cc`) and binds all
  eight HCI channels (command, ACL, SCO, ISO inbound; event, ACL, SCO, ISO outbound) to an `HciTransport`. The
  H4 protocol frames the byte stream, and `H4Parser` reassembles it.
- Rootcanal's `TestModel` owns two phys, `LOW_ENERGY` and `BR_EDR`; controllers on the same phy can exchange
  link-layer packets, which is the entire mechanism behind multi-device emulation.
- The guest reaches Rootcanal through a transport chain. The chain has a virtio serial port named `bluetooth`,
  a `chardev-netsim` QEMU character device, a gRPC `PacketStreamer` stream, and finally `DeviceActor` routing
  to `BluetoothActor`. This chain is set up in `external/qemu/android-qemu2-glue/main.cpp` only when
  `kFeature_BluetoothEmulation` is on.
- `BluetoothPacketProtocol` translates between the H4 byte stream and typed `HCIPacket` protobufs. It also
  injects a hardware-error reset sequence on (re)connect, so the guest stack re-initializes cleanly across
  snapshots.
- `netsimd` (`tools/netsim/src/`, `v1.0.35`, Bazel `tools/netsim/MODULE.bazel`) runs `BluetoothActor`
  (`tools/netsim/src/bluetooth-actor/`). It drives Rootcanal through the `rootcanal` crate
  (`tools/netsim/src/rootcanal/src/ffi.rs`) and filters link-layer packets in
  `RootcanalCallbacksImpl::on_send_ll` when a radio is off.
- The control plane exposes `FrontendService` gRPC (`ListDevice`, `PatchDevice`, `CreateDevice`, capture RPCs)
  and the `/v1` HTTP REST API (`rest-api`). Both are driven by the `netsim` CLI (`netsim-ui` has been
  removed). `CaptureActor` writes Bluetooth H4 PCAP files, BLE beacons and `nimble_bridge` add synthetic
  peripherals, and `UwbActor` (Pica) shares the same actor infrastructure.

### Key Source Files

| File | Purpose |
|------|---------|
| `tools/rootcanal/model/controller/dual_mode_controller.h` | The virtual HCI controller: command/event/ACL handling |
| `tools/rootcanal/model/devices/hci_device.cc` | Binds the controller's channels to an HCI transport |
| `tools/rootcanal/model/hci/h4_parser.h` | H4 UART transport state machine |
| `tools/rootcanal/model/setup/test_model.h` | Standalone Rootcanal phy mesh (`TestModel`) |
| `tools/rootcanal/desktop/test_environment.cc` | Standalone Rootcanal with its four TCP ports |
| `external/qemu/android-qemu2-glue/main.cpp` | Adds the `netsim` chardev and virtio Bluetooth/UWB/NFC ports |
| `external/qemu/android-qemu2-glue/netsim/qemu-packet-stream-agent-impl.cpp` | `chardev-netsim` QEMU device and gRPC connect |
| `external/qemu/android-qemu2-glue/netsim/BluetoothPacketProtocol.cpp` | H4 to `HCIPacket` protobuf translation |
| `external/qemu/android-qemu2-glue/netsim/UwbPacketProtocol.cpp` | UWB UCI control and data packet framing for Pica |
| `tools/netsim/src/rootcanal/src/ffi.rs` | C FFI bindings to Rootcanal's `ffi.h` controller API |
| `tools/netsim/src/rootcanal/src/rootcanal.rs` | `Rootcanal` controller registry and `broadcast_to_peers` |
| `tools/netsim/src/bluetooth-actor/src/bluetooth_actor.rs` | `BluetoothActor` and `RootcanalCallbacksImpl` RSSI/radio filtering |
| `tools/netsim/src/bluetooth-actor/src/actor_service.rs` | Controller creation, stats, and reset handling |
| `tools/netsim/src/bluetooth-actor/src/beacon.rs` | BLE beacon setup via HCI extended advertising commands |
| `tools/netsim/src/grpc-server/src/packet_streamer.rs` | `PacketStreamerService` bidirectional gRPC stream handler |
| `tools/netsim/src/device-actor/src/service.rs` | `DeviceActor` chip registration and routing |
| `tools/netsim/src/capture-actor/src/bt_pcap.rs` | `BluetoothH4Writer` for Bluetooth HCI PCAP capture |
| `tools/netsim/proto/netsim/frontend.proto` | netsim control-plane gRPC API |
| `external/qemu/android/android-grpc/services/bluetooth/server/src/android/emulation/bluetooth/EmulatedBluetoothService.cpp` | Legacy GATT registration via `nimble_bridge` |
