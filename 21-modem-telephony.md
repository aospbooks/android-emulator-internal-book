# Chapter 21: Modem and Telephony

A physical Android phone has a baseband processor that speaks a radio protocol to a real cellular tower. The
emulator has none of that. Instead it ships a software modem that pretends to be a baseband. It accepts the
same AT commands that the guest's Radio Interface Layer (RIL) would send to real hardware. It answers with the
same response strings that a real modem would return.

The guest never knows the difference. From `system_server`'s telephony stack down through the vendor RIL,
everything believes it is talking to a GSM/LTE radio over a serial line.

This chapter follows the AT-command modem from the bytes the guest writes on a serial port. These bytes go to
the command-dispatch table that interprets them. Then they reach the in-memory model of calls, SMS, signal
strength, and network registration. The host-side console and gRPC commands let you inject an inbound call or
text message.

It also covers the second, newer backend: the Cuttlefish-derived modem simulator. The emulator can run it
instead of the classic in-process modem. It is selected by a feature flag and wired over virtio-serial. The
code lives mostly under `external/qemu/android/emu/telephony/`, with the QEMU glue in
`external/qemu/android-qemu2-glue/` and the host control surfaces in
`external/qemu/android/android-emu/android/console.cpp` and the gRPC services.

---

## 21.1 The Modem as a Serial Peripheral

On a real device the RIL daemon (`rild`) opens a character device and exchanges text with the baseband. The
emulator reproduces that channel exactly. The classic modem driver implements a QEMU character device and
treats every line the guest writes as an AT command. It gives the line to the modem model and writes the
model's answer back.

The driver state is small: a serial line handle, the modem object, and a line-assembly buffer.

```c
// Source: external/qemu/android/emu/telephony/src/android/telephony/modem_driver.c
typedef struct {
    CSerialLine*      serial_line;
    AModem            modem;
    char              in_buff[ 1024 ];
    int               in_pos;
    int               in_sms;
} ModemDriver;
```

The comment at the top of that file names the contract. It says the device "communicates through a serial port
with 'rild' (Radio Interface Layer Daemon) on the emulated device." The function that handles guest writes has
a confusing name, `modem_driver_read`. Its comment notes that "despite its name, this function is called when
the device writes to the modem." It accumulates bytes until it sees a carriage return or newline, terminates
the buffer, and hands the complete line to `amodem_send`.

```c
// Source: external/qemu/android/emu/telephony/src/android/telephony/modem_driver.c
md->in_buff[ md->in_pos ] = 0;
md->in_pos                = 0;
answer = amodem_send(android_modem, md->in_buff);
if (answer != NULL) {
    len = strlen(answer);
    if (len == 2 && answer[0] == '>' && answer[1] == ' ')
        md->in_sms = 1;
    android_serialline_write(md->serial_line, (const uint8_t*)answer, len);
    android_serialline_write(md->serial_line, (const uint8_t*)"\r", 1);
}
```

The `in_sms` flag captures a subtlety of the AT protocol. When the modem answers a send-SMS command with the
two-byte prompt `"> "`, the guest next writes the raw PDU body, not a command. A Ctrl-Z (byte 26) ends the
body. The driver switches into a mode where it collects that body verbatim instead of splitting on the first
newline.

Unsolicited messages flow in the opposite direction through `modem_driver_unsol`. The modem proactively tells
the guest about an incoming call, a new SMS, or a registration change. The function simply writes the message
string to the serial line. The guest makes no request first.

The whole thing is set up by `android_modem_init`, which creates the modem and registers the read/can-read
handlers on the serial line.

### 21.1.1 The serial-line write path

The data path from guest to modem and back

```mermaid
flowchart LR
    RIL["Guest rild<br/>(vendor RIL)"]
    SL["CSerialLine<br/>goldfish tty"]
    MD["ModemDriver<br/>modem_driver.c"]
    AM["AModem model<br/>modem.c"]

    RIL -->|"AT command line"| SL
    SL -->|modem_driver_read| MD
    MD -->|amodem_send| AM
    AM -->|"answer string"| MD
    MD -->|android_serialline_write| SL
    SL -->|"OK / +Cxxx response"| RIL
    AM -.->|"unsolicited<br/>RING, +CMT, +CREG"| MD
```

Every box here is real. `CSerialLine` is the abstraction that `modem_driver.h` includes from
`android/emulation/serial_line.h`. `ModemDriver` is the struct above. `AModem` is the opaque handle declared
in `external/qemu/android/emu/telephony/include/android/telephony/modem.h`.

## 21.2 The AT-Command Dispatch Table

The heart of the modem is one big static table mapping AT-command strings to handlers. Each entry has a
command string, an optional canned answer, and an optional handler function. The dispatch loop in
`amodem_send` walks the table looking for a match.

```c
// Source: external/qemu/android/emu/telephony/src/android/telephony/modem.c
static const struct {
    const char*      cmd;     /* command coming from libreference-ril.so, if first
                                 character is '!', then the rest is a prefix only */
    const char*      answer;  /* default answer, NULL if needs specific handling or
                                 if OK is good enough */
    ResponseHandler  handler; /* specific handler, ignored if 'answer' is not NULL,
                                 NULL if OK is good enough */
} sDefaultResponses[] =
```

A leading `!` in the command marks a prefix match — `"!+CMGS="` matches any line starting with `AT+CMGS=`,
because the rest of the line carries arguments. Without the `!`, the match must be exact. The matching rule is
right there in the loop:

```c
// Source: external/qemu/android/emu/telephony/src/android/telephony/modem.c
if (scmd[0] == '!') { /* prefix match */
    int  len = strlen(++scmd);
    if ( !memcmp( scmd, cmd, len ) ) {
        found = 1;
        break;
    }
} else { /* full match */
    if ( !strcmp( scmd, cmd ) ) {
        found = 1;
        break;
    }
}
```

Three outcomes are possible for a matched entry, and the resolution order matters:

1. If `answer` is non-NULL, the modem returns that canned string followed by `OK` — used for static queries
   like `AT+CTEC=?` returning `"+CTEC: 0,1,2,3"`.
2. If `handler` is NULL, the modem returns a bare `OK` — used for commands the guest sends during init that
   the model can safely ignore.
3. Otherwise the handler runs and its return value becomes the response, with `OK` appended unless the handler
   already returned an error or a continuation prompt.

The `REPLY` macro and the error-prefix checks enforce that last rule. If a handler returns a string beginning
with `"> "`, `"ERROR"`, or `"+CME ERROR"`, that string is sent as-is; anything else is wrapped with a trailing
`"\rOK"`.

The table comments are a map of the guest RIL's expectations. Lines like `/* see requestSignalStrength() */`
above `{ "+CSQ", NULL, handleSignalStrength }` name the exact RIL request that triggers each command. This is
the contract between the emulator and the reference RIL. The modem implements the commands that the reference
RIL is known to send. Unknown commands fall through to `"ERROR: UNSUPPORTED"`.

### 21.2.1 A tour of the command families

The table covers the AT command families the Android telephony stack exercises. A representative slice:

- Radio power: `+CFUN=0`/`+CFUN=1` toggle the radio via `handleRadioPower`; `+CFUN?` reports it via
  `handleRadioPowerReq`.
- Network registration: `+CREG`/`+CGREG` set and report voice and data registration through
  `handleNetworkRegistration`.
- Signal strength: `+CSQ` returns the current RSSI/BER through `handleSignalStrength`.
- Calls: `D` dials (`handleDial`), `+CLCC` lists current calls (`handleListCurrentCalls`), `A`/`H`/`+CHLD`
  answer and hang up.
- SMS: `+CMGS=` sends, `+CMGW=` writes to SIM, `+CNMI` configures new-message indications.
- SIM access: `+CRSM` and `+CSIM` perform restricted and generic SIM file I/O via the SIM card model.
- Operator and technology: `+COPS` selects the operator, `+CTEC` switches the radio technology.

Notice that the IMEI is hard-coded: `{ "+CGSN", "358240051111110", NULL }`. A comment explains that the Type
Allocation Code prefix `35824005` identifies a Nexus 5, followed by a serial and a check digit. The IMSI
returned by `+CIMI` is built from the home MCC/MNC.

The dispatch decision flow

```mermaid
flowchart TD
    START["amodem_send(cmd)"]
    WAITSMS{"wait_sms set?"}
    RUNH_SMS["handleSendSMSText"]
    REPLY_SMS["REPLY immediately"]
    PFX{"starts with AT<br/>and non-empty?"}
    SCAN["scan sDefaultResponses"]
    FOUND{"match found?"}
    ANS{"answer non-NULL?"}
    HND{"handler NULL?"}
    RUNH["run handler"]
    ERR["return ERROR: UNSUPPORTED"]
    CANNED["return answer + OK"]
    OKONLY["return OK"]
    WRAP["wrap handler result with OK"]
    RET_NULL["return NULL (no response)"]

    START --> WAITSMS
    WAITSMS -->|yes| RUNH_SMS
    RUNH_SMS --> REPLY_SMS
    WAITSMS -->|no| PFX
    PFX -->|no| RET_NULL
    PFX -->|yes| SCAN
    SCAN --> FOUND
    FOUND -->|no| ERR
    FOUND -->|yes| ANS
    ANS -->|yes| CANNED
    ANS -->|no| HND
    HND -->|yes| OKONLY
    HND -->|no| RUNH
    RUNH --> WRAP
```

## 21.3 The Modem Object and Its State

The modem is a single C struct, `AModemRec_`, declared opaque in the public header and defined in `modem.c`.
It holds everything the emulated baseband needs to remember between commands. This includes radio state,
signal parameters, the SIM card, registration state for voice and data, operator names, data contexts, and the
active call array.

```c
// Source: external/qemu/android/emu/telephony/src/android/telephony/modem.c
typedef struct AModemRec_
{
    char          supportsNetworkDataType;
    ARadioState   radio_state;
    int           area_code;
    int           cell_id;
    int           base_port;
    int             use_signal_profile;
    signal_strength quality;
    int             rssi;
    int             ber;
    ASimCard      sim;
    ARegistrationState       voice_state;
    ARegistrationState       data_state;
    ADataNetworkType         data_network;
    AVoiceCallRec       calls[ MAX_CALLS ];
    int                 call_count;
    AModemUnsolFunc     unsol_func;
    void*               unsol_opaque;
    /* ... */
} AModemRec;
```

`amodem_reset` seeds the defaults that the guest sees on first boot. The radio comes up off
(`A_RADIO_STATE_OFF`); the guest turns it on with `AT+CFUN=1`. Signal quality defaults to `MODERATE` (two
bars). The operator table is preloaded with two entries: the home network "Android" with MCC/MNC `310260`, and
a roaming network "TelKila" with `310295`.

```c
// Source: external/qemu/android/emu/telephony/src/android/telephony/modem.c
strcpy( modem->operators[0].name[0], OPERATOR_HOME_NAME );    // "Android"
strcpy( modem->operators[0].name[2], OPERATOR_HOME_MCCMNC );  // "310260"
strcpy( modem->operators[1].name[0], OPERATOR_ROAMING_NAME ); // "TelKila"
strcpy( modem->operators[1].name[2], OPERATOR_ROAMING_MCCMNC );// "310295"
modem->voice_state  = A_REGISTRATION_HOME;
modem->data_state   = A_REGISTRATION_HOME;
modem->data_network = A_DATA_NETWORK_LTE;
```

The maximum of four concurrent calls is fixed by `#define MAX_CALLS 4`. Each slot is an `AVoiceCallRec`. It
contains the `ACallRec` (id, direction, state, mode, number) and a timer that advances the dialing/alerting
states. It also has a back-pointer to the modem and an `is_remote` flag. The flag is set when the dialed
number belongs to another running emulator.

### 21.3.1 Snapshot save and load

Because the modem is part of the virtual machine, its state must survive snapshots. `modem_init.c` registers a
save/load handler with QEMU's migration framework under the name `"android_modem"`, versioned by
`MODEM_DEV_STATE_SAVE_VERSION` (currently 2). The save and load functions bridge QEMU's `QEMUFile` to the
modem's `SysFile` abstraction.

```c
// Source: external/qemu/android-qemu2-glue/telephony/modem_init.c
register_savevm_live(NULL,
                "android_modem",
                0,
                MODEM_DEV_STATE_SAVE_VERSION,
                &modem_vmhandlers,
                android_modem);
```

The save routine has a stale TODO comment about saving only calls and call count. In practice
`amodem_state_save` in `modem.c` goes further than that. After it serializes the call list, it also saves
`radio_state`, `data_network`, `data_network_requested`, and the `send_phys_channel_cfg_unsol` flag. Signal
parameters such as `rssi`, `area_code`, and `cell_id` remain unsaved. On restore, `modem_state_load` in
`modem_init.c` calls `android_modem_driver_send_nitz_now()` when `android_snapshot_update_timer()` is enabled.
This call pushes a NITZ time update to the guest over the serial line at once.

## 21.4 Voice Calls

A voice call has a lifecycle that the modem advances both in response to guest commands and on its own timers.
The model is small but captures the essential GSM call states: dialing, alerting, active, held, incoming, and
waiting.

When the guest dials with `ATD<number>;`, `handleDial` allocates a call slot, sets it to `A_CALL_DIALING` with
direction `A_CALL_OUTBOUND`, copies the number, and arms a timer:

```c
// Source: external/qemu/android/emu/telephony/src/android/telephony/modem.c
call->dir   = A_CALL_OUTBOUND;
call->state = A_CALL_DIALING;
call->mode  = A_CALL_VOICE;
vcall->is_remote = (remote_number_string_to_port(call->number) > 0);
vcall->timer = sys_timer_create();
sys_timer_set( vcall->timer, sys_time_ms() + CALL_DELAY_DIAL,
               voice_call_event, vcall );
```

`CALL_DELAY_DIAL` and `CALL_DELAY_ALERT` are both 1000 ms. When the timer fires, `voice_call_event` walks the
state machine: a dialing call becomes alerting, and an alerting call becomes active. For a local number it
just chains another timer to simulate the ring. For a remote number (another emulator on the host) it places
an actual inter-emulator call through `remote_call_dial`.

The success or failure of a dial is never returned synchronously. The table comment notes the result "is
ignored, the call state will be polled through +CLCC instead." The guest discovers what happened by repeatedly
issuing `AT+CLCC`.

The call state machine

```mermaid
stateDiagram-v2
    [*] --> DIALING : ATD outbound
    DIALING --> ALERTING : timer 1s
    ALERTING --> ACTIVE : timer 1s
    [*] --> INCOMING : gsm call inbound
    INCOMING --> ACTIVE : ATA answer
    ACTIVE --> HELD : ATA while active
    HELD --> ACTIVE : CHLD resume
    INCOMING --> [*] : ATH busy
    ACTIVE --> [*] : gsm cancel
    HELD --> [*] : gsm cancel
```

The function `amodem_add_inbound_call` creates an inbound call. It first checks that the radio is on. Then it
allocates a slot with state `A_CALL_INCOMING` and direction `A_CALL_INBOUND`, and calls
`amodem_send_calls_update`. That function's name is misleading; its body just sends the unsolicited string
`"RING\r"`:

```c
// Source: external/qemu/android/emu/telephony/src/android/telephony/modem.c
amodem_send_calls_update( AModem  modem )
{
   /* despite its name, this really tells the system that the call
    * state has changed */
    amodem_unsol( modem, "RING\r" );
}
```

`RING` is the cue for the guest to poll `+CLCC` and discover the new incoming call. The whole protocol is
poll-driven: the modem only ever nudges the guest, and the guest reads the authoritative list.
`amodem_add_inbound_call` returns one of the `ACallOpResult` codes — `A_CALL_RADIO_OFF`,
`A_CALL_EXCEED_MAX_NUM`, or `A_CALL_OP_OK` — which the gRPC layer maps to gRPC status codes.

### 21.4.1 Calls between two emulators

A useful feature falls out of the `is_remote` flag. If you dial a number that decodes to the console port of
another emulator running on the same host, `remote_number_string_to_port` returns a positive port. Then the
call becomes a real socket conversation between the two emulators via `remote_call.c`. State changes
propagate. If the call goes on hold, `REMOTE_CALL_HOLD` goes to the peer. If the call is accepted,
`REMOTE_CALL_ACCEPT` goes to the peer.

```c
// Source: external/qemu/android/emu/telephony/src/android/telephony/modem.c
case A_CALL_HELD:
    remote_call_other( number, port, REMOTE_CALL_HOLD );
    break;
case A_CALL_ACTIVE:
    remote_call_other( number, port, REMOTE_CALL_ACCEPT );
    break;
```

## 21.5 SMS

SMS in the emulator is genuine GSM 03.40 PDU handling, not a shortcut. The `sms.h` header exposes a full PDU
toolkit. It can build SMS-DELIVER PDUs from UTF-8 text, parse SMS-SUBMIT PDUs the guest sends, convert to and
from hex, and reassemble multipart messages.

```c
// Source: external/qemu/android/emu/telephony/include/android/telephony/sms.h
typedef struct SmsPDURec*   SmsPDU;

extern SmsPDU*  smspdu_create_deliver_utf8( const unsigned char*   utf8,
                                            int                    utf8len,
                                            const SmsAddressRec*   sender_address,
                                            const SmsTimeStampRec* timestamp );
extern SmsPDU   smspdu_create_from_hex( const char*  hex, int  hexlen );
extern int      smspdu_to_hex( SmsPDU  pdu, char*  hex, int  hexsize );
```

`smspdu_create_deliver_utf8` returns an array because a long message must be split into several concatenated
SMS PDUs; the array is NULL-terminated. The address handling follows the spec. `SMS_ADDRESS_MAX_SIZE` is 10
octets. Characters are packed at `BITS_PER_SMS_CHAR` (7 bits) for the GSM default alphabet.
`is_in_gsm_default_alphabet` decides whether a character can use the 7-bit packing in `sms.c`.

To deliver an inbound SMS to the guest, `amodem_receive_sms` encodes the PDU as hex and wraps it in a `+CMT:`
unsolicited header. Then it pushes it down the serial line.

```c
// Source: external/qemu/android/emu/telephony/src/android/telephony/modem.c
#define  SMS_UNSOL_HEADER  "+CMT: 0\r\n"
strcpy( modem->out_buff, SMS_UNSOL_HEADER );
p   = modem->out_buff + (sizeof(SMS_UNSOL_HEADER)-1);
len = smspdu_to_hex( sms, p, max );
/* ... terminate with \r\n ... */
modem->unsol_func( modem->unsol_opaque, modem->out_buff );
```

When the guest sends an SMS, the flow runs the other way. `AT+CMGS=` matches `handleSendSMS`, and the modem
returns the `"> "` prompt. The driver flips into `in_sms` mode, and the guest writes the PDU body. Then
`handleSendSMSText` parses the SMS-SUBMIT.

Sending an SMS from the host to the guest

```mermaid
sequenceDiagram
    participant Host as Host console or gRPC
    participant AM as AModem model
    participant MD as ModemDriver
    participant RIL as Guest RIL

    Host->>AM: smspdu_create_deliver_utf8
    Host->>AM: amodem_receive_sms (one per PDU)
    AM->>MD: unsol +CMT: 0 + hex PDU
    MD->>RIL: write to serial line
    RIL->>RIL: decode PDU, post to Messaging
    RIL->>MD: AT+CNMA
    MD->>AM: amodem_send
```

## 21.6 Signal Strength and Network Registration

The guest polls signal strength roughly every 15 seconds by sending `AT+CSQ`. There are two ways the modem
decides what to report. If a profile is active (`use_signal_profile`), it returns a precomputed row from
`NET_PROFILES`, a five-entry table indexed by quality from `NONE` to `GREAT`. Otherwise it returns the raw
`rssi`/`ber` values that the host last set.

```c
// Source: external/qemu/android/emu/telephony/src/android/telephony/modem.c
static const signal_t NET_PROFILES[5] = {
    /* NONE  */ {0, 7, 105, 160, 110, 160, 0, 105, 140, 3, -200, 0, 500},
    /* POOR  */ {5, 5, 100, 150, 100, 150, 2, 100, 110,  5, 0, 2, 300},
    /* MODERATE */ {12, 4, 90, 120, 80, 120, 4, 90, 100, 10, 30, 7, 200},
    /* GOOD  */ {20, 2, 80, 100, 70, 100, 6, 70, 90, 15, 100, 12, 100},
    /* GREAT */ {30, 0, 70, 80, 60, 80, 7, 60, 80, 20, 200, 15, 50},
};
```

The thirteen fields cover GSM, CDMA, EVDO, and LTE signal metrics: RSSI, BER, dBm, Ec/Io, SNR, RSRP, RSRQ,
CQI, and timing advance. Per the source comment, the fields derive from the ranges that the `SignalStrength`
class uses in the framework's telephony layer. `handleSignalStrength` emits them all in one `+CSQ:` line.

Because `+CSQ` is periodic, the modem piggybacks other one-time updates onto it. On the first poll and on wake
from sleep, the handler also sends a NITZ time update (`%CTZV:`) and a physical-channel-configuration update.
The comments note this as an explicit workaround. There is no clean way to prod the guest, so the modem rides
the signal poll it knows is coming. After a snapshot restore, NITZ is delivered differently —
`modem_state_load` in `modem_init.c` calls `android_modem_driver_send_nitz_now()` when
`android_snapshot_update_timer()` is enabled. It does not wait for the next poll.

Network registration is split into voice (`+CREG`) and data (`+CGREG`). The guest sets the unsolicited
reporting mode with `AT+CREG=2`, and thereafter the modem reports `stat` plus the area code and cell id
whenever they change.

```c
// Source: external/qemu/android/emu/telephony/src/android/telephony/modem.c
if (modem->voice_mode == A_REGISTRATION_UNSOL_ENABLED_FULL)
    return amodem_printf( modem, "+CREG: %d,%d, \"%04x\", \"%04x\"",
                           modem->voice_mode, modem->voice_state,
                           modem->area_code, modem->cell_id );
```

The `stat` values come from `ARegistrationState`: unregistered, home, searching, denied, unknown, roaming.
When the host changes the data registration to anything other than home or roaming, the QEMU glue also
disables the host network shaper. This simulates loss of connectivity.

## 21.7 The SIM Card

The modem owns an `ASimCard`, created in `amodem_create` from `asimcard_create(base_port, sim_present)`.
Whether a SIM is present at all is decided at startup by `sim_is_present` in the glue. That function returns
false only if the command line passed `-no-sim`.

```c
// Source: external/qemu/android-qemu2-glue/telephony/modem_init.c
bool sim_is_present() {
    EmulatorWindow* const ew = getConsoleAgents()->emu->getEmulatorWindow();
    if (ew) {
        if (ew->opts->no_sim)
            return false;
    }
    return true;
}
```

SIM file access uses the standard `AT+CRSM` (restricted SIM access) and `AT+CSIM` (generic SIM access)
commands, which the modem forwards to `asimcard_io` and `asimcard_csim`. The SIM model in `sim_card.c` holds a
small table of elementary files keyed by their hex file ids. For example, `0x2fe2` is the ICCID file, `0x6f14`
is a Service Provider Name file, and `0x6f11` is a voicemail configuration file. The model also holds a set of
canned `+CRSM:` responses for the exact command lines the RIL is known to send. SIM files can be marked
read-only or PIN-protected via flags like `SIM_FILE_READ_ONLY` and `SIM_FILE_NEED_PIN`.

The modem also models logical channels for the carrier-API / UICC applet world. `AT+CCHO` opens a logical
channel and returns its number, `AT+CCHC` closes it, and `AT+CGLA` transmits an APDU on it. There are
`MAX_LOGICAL_CHANNELS` (16) slots; channel 0 is the always-open basic channel with the master-file id
`0x3F00`.

## 21.8 The Host Control Plane

So far everything has been guest-facing. The host injects events such as inbound calls, text messages, and
signal changes through two surfaces. They are the text console (telnet) and gRPC. Both call the same modem
functions.

### 21.8.1 Console commands

`console.cpp` registers three command groups: `gsm`, `cdma`, and `sms`. The `gsm` group is the largest, with
subcommands `list`, `call`, `busy`, `hold`, `accept`, `cancel`, `data`, `meter`, `voice`, `status`, `signal`,
and `signal-profile`. Each maps to a `do_gsm_*` handler.

`gsm call` validates the number format and then injects an inbound call:

```cpp
// Source: external/qemu/android/android-emu/android/console.cpp
static int do_gsm_call(ControlClient client, char* args) {
    if (gsm_check_number(args)) {
        control_write(client,
                "KO: bad phone number format, use digits, # and + only\r\n");
        return -1;
    }
    if (!android_modem_get()) {
        control_write(client, "KO: modem emulation not running\r\n");
        return -1;
    }
    amodem_add_inbound_call_vx(android_modem_get(), args);
    return 0;
}
```

`gsm signal <rssi> [<ber>]` validates that RSSI is 0..31 or 99 and BER is 0..7 or 99 before calling
`amodem_set_signal_strength`. `sms send <number> <text>` un-escapes the text into UTF-8, builds a list of
SMS-DELIVER PDUs with `smspdu_create_deliver_utf8`, and delivers each with `amodem_receive_sms_vx`.
`sms sendpdu <hexstring>` lets you inject a raw PDU directly.

### 21.8.2 The cellular agent

The gRPC layer and the UI do not call the modem directly for cellular-state changes. They go through the
`QAndroidCellularAgent`, a vtable of function pointers defined in `cellular_agent.h` and implemented in
`qemu-cellular-agent-impl.c`. This indirection keeps the UI and control code free of modem internals.

The telnet console, by contrast, calls the `amodem_*`/`amodem_*_vx` functions directly. `do_gsm_signal` calls
`amodem_set_signal_strength`, and `do_gsm_signal_profile` calls `amodem_set_signal_strength_profile_vx`.
`do_gsm_data` and `do_gsm_voice` call `amodem_set_data_registration_vx` and
`amodem_set_voice_registration_vx`, and `do_gsm_call` calls `amodem_add_inbound_call_vx`.

```c
// Source: external/qemu/android-qemu2-glue/qemu-cellular-agent-impl.c
static const QAndroidCellularAgent sQAndroidCellularAgent = {
    .setSignalStrength = cellular_setSignalStrength,
    .setSignalStrengthProfile = cellular_setSignalStrengthProfile,
    .setVoiceStatus = cellular_setVoiceStatus,
    .setMeterStatus = cellular_setMeterStatus,
    .setDataStatus = cellular_setDataStatus,
    .setStandard = cellular_setStandard,
    .setSimPresent = cellular_setSimPresent};
```

`cellular_setStandard` is the interesting one: a change of the data standard (GSM, EDGE, UMTS, LTE, 5G, ...)
does double duty. It looks up download/upload rates in a speed table and reprograms the network shaper with
`netshaper_set_rate`. Then it tells the modem the new radio technology with `amodem_set_data_network_type_vx`.
So a change of the cellular standard from the UI throttles the emulated network. It also changes what the
guest's telephony stack reports as its network type.

### 21.8.3 The gRPC Modem service

The modern control surface is the gRPC `Modem` service in `modem_service.proto`, served by `ModemService.cpp`.
It exposes `setCellInfo`, `getCellInfo`, `createCall`, `updateCall`, `deleteCall`, `listCalls`, `receiveSms`,
`updateClock`, and a streaming `receivePhoneEvents`. The service comment notes it is "supported for API > 31."

The server maps proto enums to the modem's C enums with translation tables and then calls the same `_vx`
functions. `createCall` shows this pattern: it injects the call, translates result codes to gRPC status, then
reads the call back to return its state:

```cpp
// Source: external/qemu/android/android-grpc/services/incubating/modem/server/src/android/emulation/control/incubating/ModemService.cpp
int result = amodem_add_inbound_call_vx(mModem, request->number().c_str());
if (result == A_CALL_RADIO_OFF) {
    return ::grpc::Status(::grpc::StatusCode::FAILED_PRECONDITION,
                          "The radio is turned off.");
}
if (result == A_CALL_EXCEED_MAX_NUM) {
    return ::grpc::Status(::grpc::StatusCode::FAILED_PRECONDITION,
                          "There are too many active calls.");
}
```

`receivePhoneEvents` registers a `telephony_callback` with the telephony agent. Whenever the active-call count
changes, the modem fires the callback. The callback lists the calls and broadcasts a `PhoneEvent` to all gRPC
stream listeners. The `receiveSms` RPC accepts either plain `text` or a hex `encodedMessage`, mirroring the
two console SMS commands.

How host control surfaces reach the modem

```mermaid
flowchart TD
    TELNET["telnet console<br/>gsm / sms / cdma"]
    GRPC["gRPC Modem service"]
    AGENT["QAndroidCellularAgent<br/>vtable"]
    VX["amodem_*_vx<br/>dispatch"]
    LEGACY["ModemLegacy<br/>modem.c"]
    SIM["ModemSimulator<br/>Cuttlefish"]

    TELNET -->|"do_gsm_signal etc"| VX
    TELNET -->|"do_gsm_call / sms send"| VX
    GRPC -->|"setCellInfo"| AGENT
    GRPC -->|"createCall / receiveSms"| VX
    AGENT --> VX
    VX --> LEGACY
    VX --> SIM
```

## 21.9 Two Backends: Legacy Modem and the Modem Simulator

Everything above describes the classic in-process modem (`modem.c`), but the emulator can run a second, newer
baseband: the modem simulator imported from Cuttlefish. It lives under
`external/qemu/android/third_party/modem-simulator/`. The choice is hidden behind the `_vx` functions in
`android_modem_v2.cpp`, which delegate to a `ModemBase` pointer.

```cpp
// Source: external/qemu/android/third_party/modem-simulator/android_modem_v2.cpp
static std::unique_ptr<android::modem::ModemBase> s_modem{
        new android::modem::ModemLegacy()};

void init_modem_simulator() {
    static std::once_flag just_once;
    std::call_once(just_once, [&]() {
            s_modem.reset(new android::modem::ModemSimulator());
    });
}
```

The default is `ModemLegacy`, a thin adapter over the `modem.c` model this chapter covered. `ModemBase` is a
pure-virtual interface (`number_of_calls`, `add_inbound_call`, `receive_sms`, `set_signal_strength_profile`,
and so on), so the rest of the emulator never knows which backend is live.

`init_modem_simulator` swaps in `ModemSimulator` only when the `ModemSimulator` feature flag is enabled. The
glue in `main.cpp` does the wiring:

```cpp
// Source: external/qemu/android-qemu2-glue/main.cpp
if (feature_is_enabled(kFeature_ModemSimulator) && !opts->ui_only) {
    if (create_modem_simulator_configs(hw, opts->icc_profile)) {
        init_modem_simulator();
        /* ... */
        int modem_simulator_guest_port =
                cuttlefish::start_android_modem_simulator_detached(
                        modem_simulator_port, isIpv4, std::move(timezone),
                        opts->phone_number);
        args.add("-device");
        args.add("virtio-serial,ioeventfd=off");
        args.add("-chardev");
        args.addFormat(
                "socket,port=%d,host=%s,nowait,nodelay,reconnect=10,%s,id=modem",
                modem_simulator_guest_port, ...);
        args.add("-device");
        args.add("virtserialport,chardev=modem,name=modem");
    }
}
```

The transport differs from the legacy path. The legacy path uses a goldfish tty wired straight into the
in-process modem. The simulator instead runs as a detached server on a TCP socket. QEMU bridges the guest to
it with a `virtio-serial` port named `modem` over a reconnecting socket chardev.
`start_android_modem_simulator_detached` sets `android_modem_version = 2`, starts the Cuttlefish
`ModemSimulator` instances with a timezone and phone number, and returns the guest-side port.

This is the same modem code path that Cuttlefish uses. This is why the simulator carries its own NVRAM config,
ICCID profiles, and a richer AT-command implementation than the legacy table.

Both C++ backends are in maintenance mode. Maintenance changes in `external/qemu/android/emu/telephony/`
harden the code against malformed input without adding new features. `amodem_add_line` in `modem.c` clamps its
contribution to the room left in `out_buff`, and it does not trust the return value of `vsnprintf`.
`amodem_end_line` clamps `out_size` before it writes the terminator.

`make_SRES_Kc` in `sim_card.c` takes an unsigned length and returns canned `'0'` digits when it is zero. It
does not use the length as a modulus. The length is parsed straight out of an `AT+CSIM` hex field, so a guest
could make it zero.

In `sms.c`, `sms_get_text_utf8` rejects a user-data length that cannot fit in the remaining PDU bytes.
`sms_receiver_add_submit_pdu` links a freshly allocated fragment into the receiver list only after it
validates the fragment index against that fragment's own `max`. So a bogus concatenation header can no longer
leave a half-initialized fragment reachable.

The Cuttlefish simulator got the same treatment. Its host thread in
`external/qemu/android/third_party/modem-simulator/modem_main.cpp` length-checks and hand-parses the four-byte
`REMx` remote-call request. It no longer calls `std::stoi`, which throws on unparseable input.

The two backends and their transports

```mermaid
flowchart LR
    subgraph HOST["Host process"]
        VX2["amodem_*_vx"]
        LEG["ModemLegacy<br/>modem.c table"]
        SIMC["ModemSimulator<br/>Cuttlefish server"]
    end
    subgraph QEMU["QEMU device layer"]
        TTY["goldfish serial line"]
        VS["virtio-serial<br/>chardev=modem"]
    end
    GUEST["Guest RIL"]

    VX2 --> LEG
    VX2 --> SIMC
    LEG --> TTY
    SIMC -->|"TCP socket"| VS
    TTY --> GUEST
    VS --> GUEST
```

## 21.10 The Rust Modem in netsim

A third baseband lives outside the emulator entirely. `hayes` is a Rust crate under `tools/netsim/src/hayes/`,
paired with the `hayes-derive` macro crate under `tools/netsim/src/hayes-derive/` and the `cell-actor` service
under `tools/netsim/src/cell-actor/`. Its roadmap states the goal plainly: it "is a replacement for the
existing C++ Unisoc library." That library is the Cuttlefish modem simulator of section 21.9.

The stated reason is architectural. The C++ simulator uses one process per emulated device. So a test of a
call between two devices needs console commands or hand-built TCP bridges. The Rust implementation "runs as a
single service within Netsim that manages multiple modem instances" (`tools/netsim/src/hayes/ROADMAP.md`).
This makes device-to-device calls and SMS a matter of routing inside one process.

### 21.10.1 One service per command family

Whereas `modem.c` keeps one flat dispatch table in a single C file, `hayes` splits the AT surface into eight
service modules. Each module owns its commands and its state.

```rust
// Source: tools/netsim/src/hayes/src/modem.rs
pub struct ModemImpl {
    pub id: ModemId,
    pub enable_unsolicited_urcs: bool,
    initial_profile: SimProfile,
    initial_sim_present: bool,
    sim_service: SimService,
    network_service: NetworkService,
    sms_service: SmsService,
    call_service: CallService,
    stk_service: StkService,
    sup_service: SupService,
    misc_service: MiscService,
    data_service: DataService,
    pub quirks: Quirks,
    _state: State,
}
```

Each service declares a Rust enum of the commands it handles. Each command carries an annotation with its AT
string. The `CommandParser` derive macro (`command_parser_derive` in
`tools/netsim/src/hayes-derive/src/lib.rs`) generates the parser from those annotations. `Command::parse` in
`tools/netsim/src/hayes/src/parser.rs` is an `alt` combinator over the eight per-service parsers.
`ModemImpl::execute` in `tools/netsim/src/hayes/src/modem.rs` matches each variant and routes it to its
service. There is no `!`-prefix convention and no shared answer table: a command either parses into a typed
variant or fails the `alt`.

```rust
// Source: tools/netsim/src/hayes/src/network_service/mod.rs
#[derive(Debug, PartialEq, Clone, Copy, CommandParser)]
pub enum NetworkCommand<'a> {
    #[command(tag = "AT+COPS?")]
    QueryOperator,
    #[command(tag = "AT+COPS=?")]
    QueryAvailableOperators,
    #[command(tag = "AT+COPS=")]
    SetOperator {
        mode: CopsMode,
        format: Option<CopsFormat>,
        oper: Option<QuotedString<'a>>,
        act: Option<u8>,
    },
```

The state each service holds is likewise scoped. `NetworkService` keeps `cops_mode` and `cops_format` in
`tools/netsim/src/hayes/src/network_service/mod.rs`. `SupService` keeps `clir_mode` plus `ccwa_status`, a
per-service-class call-waiting map in `tools/netsim/src/hayes/src/sup_service.rs`. `ModemImpl` owns the eight
services rather than flattening all fields into one `AModemRec_` struct.

### 21.10.2 Typed commands, typed parameters

Rather than working on raw byte slices, `hayes` parses AT commands into typed Rust values. Dial arguments are
the clearest case. The legacy handler receives the raw command tail as `const char*` and picks it apart
inline. `hayes` parses `ATD` into a `DialArgs` struct carrying a validated number, a CLIR mode, and an
emergency flag.

```rust
// Source: tools/netsim/src/hayes/src/types.rs
pub struct DialArgs {
    pub number: PhoneNumber,
    pub clir: ClirMode,
    pub is_emergency: bool,
}
```

`DialString::parse` does the parsing behind `DialArgs` (`tools/netsim/src/hayes/src/types.rs`). It reads a
`PhoneNumber`, an optional trailing `i` (`ClirMode::Suppression`) or `I` (`ClirMode::Invocation`), optional
comma pause digits, and an optional `@<category>,#<clir>` `EmergencyInfo` suffix. `DialArgs::parse` stops at
the terminating semicolon and marks `is_emergency` whenever `EmergencyInfo` is present.

`PhoneNumber` in `tools/netsim/src/hayes/src/types.rs` owns the formatting helpers the services ask for.
`normalized` strips a leading `+`. `toa` returns `TypeOfAddress::International` (145) for numbers starting
with `+` and `TypeOfAddress::Unknown` (129) otherwise. `is_gprs_dial` recognizes the `*99...#` family so
`ModemImpl::execute` can route GPRS dials to `DataService`.

The network and supplementary services build on those typed parsers. `AT+COPS=?`
(`NetworkCommand::QueryAvailableOperators`) returns a `NetworkResponse::AvailableOperators` list of
`OperatorInfo` entries followed by the supported `CopsMode` and `CopsFormat` values
(`tools/netsim/src/hayes/src/network_service/mod.rs`). `AT+CLIR` provides both a query and a setter, plus a
separate variant for a non-standard spelling the goldfish RIL emits:

```rust
// Source: tools/netsim/src/hayes/src/sup_service.rs
    #[command(tag = "AT+CLIR?")]
    QueryClir,
    /// Non-standard Goldfish CLIR syntax
    #[command(tag = "AT+CLIR: ")]
    SetClirGoldfish(ClirMode),
    #[command(tag = "AT+CLIR=")]
    SetClir(ClirMode),
```

`AT+CCWA` (call waiting) tracks status per basic service class (`VOICE`, `DATA`, `FAX`) in
`SupService::handle_set_call_waiting`. A query returns one `+CCWA:` line per active class, or a single
not-active line for the queried class when none are active.

For SIM Toolkit support, `StkService` in `tools/netsim/src/hayes/src/stk_service.rs` implements
`AT+CUSATD?`/`AT+CUSATD=` (profile download readiness), `AT+CUSATE=` (envelope), and `AT+CUSATT=` (terminal
response).

`StkService` parses menu-selection envelopes and terminal responses down to BER-TLV tags: `0xD3`
(`TAG_MENU_SELECTION`), `0x81` (`TAG_COMMAND_DETAILS`), and `0x83` (`TAG_RESULT`). It walks the menu tree
defined by the SIM profile and tracks selected menu ids in `current_path`. Responses go back as `+CUSATD:`,
`+CUSATE:`, and `+CUSATT:`, while proactive commands and session ends go out as `+CUSATP:` and `+CUSATEND`
unsolicited results. In `tools/netsim/src/hayes/README.md`, a feature table dated February 2026 still lists
`AT+COPS=`, `AT+CREG=`, `AT+CUSATT`, and `AT+CLIP?` as missing. The code implements all four.

### 21.10.3 SIM profiles and the goldfish default

A `hayes` SIM is an XML ICC profile. It describes a nested file system of dedicated and elementary files, PIN
state, facility locks, and an STK setup menu. `parse_xml_profile` in
`tools/netsim/src/hayes/src/xml_profile/mod.rs` deserializes it into the `SimProfile` types in
`tools/netsim/src/hayes/src/config.rs`. Three profiles are compiled into
`tools/netsim/src/hayes/src/profiles.rs`, and `ModemNetworkSimulator::new_modem_with_options` picks between
them.

```rust
// Source: tools/netsim/src/hayes/src/modem_network_simulator.rs
let profile = if let Some(xml) = &options.sim_profile {
    crate::xml_profile::parse_xml_profile(xml).map_err(|e| {
        ModemError::InvalidConfig(format!("Failed to parse SIM profile XML: {e}"))
    })?
} else {
    let numeric_type = match options.sim_type {
        Some(0) => crate::profiles::SIM_TYPE_DEFAULT,
        Some(t) => t,
        None => {
            if options.quirks.is_cuttlefish {
                crate::profiles::SIM_TYPE_TEL_ALASKA
            } else {
                crate::profiles::SIM_TYPE_DEFAULT
            }
        }
    };
    get_builtin_profile(numeric_type).ok_or_else(|| {
        ModemError::InvalidProfile(format!("Unknown sim_type: {numeric_type}"))
    })?
};
```

An explicit XML profile passed at chip creation wins. Otherwise, `sim_type` 2 (`SIM_TYPE_CTS`) selects
`PROFILE_CTS_XML` for CTS carrier-API tests, and `sim_type` 0 loads `PROFILE_DEFAULT_XML` with the SIM marked
absent via `set_initial_sim_present`. When `sim_type` is omitted, Cuttlefish gets `PROFILE_TEL_ALASKA_XML`
(PLMN `311740`, IMSI `311740123456789`). Goldfish and other guests get `PROFILE_DEFAULT_XML` (T-Mobile IMSI
`310260000000000` with an STK setup menu in `tools/netsim/src/hayes/src/profiles/iccprofile_for_sim0.xml`).

Because profiles vary, the home PLMN comes from the SIM rather than a fixed constant. `SimProfile::home_plmn`
in `tools/netsim/src/hayes/src/config.rs` calls `Plmn::from_imsi` to derive the 5- or 6-digit PLMN from the
profile's IMSI. Profiles without an explicit phone number, or with `DEFAULT_FALLBACK_MSISDN` (`15551234567`),
receive a generated MSISDN in `tools/netsim/src/hayes/src/modem_network_simulator.rs`. It combines
`DEFAULT_MSISDN_PREFIX` (`15555211`) with the lowest unused three-digit index, such as `15555211001` for the
first modem.

The guest-kind decision arrives through `Quirks`, which `netsimd` constructs from `DeviceInfo` via
`Quirks::from_device_info` in `tools/netsim/src/model/src/cell.rs`.

```rust
// Source: tools/netsim/src/daemon/src/netsimd.rs
ChipKind::CELLULAR => {
    let quirks = netsim_model::Quirks::from_device_info(device_config.device_info.as_ref());
    let network_configs = if quirks.is_cuttlefish {
        crate::cuttlefish::resolve_cuttlefish_network_config(&device_name)
            .await
            .into_iter()
            .collect()
    } else {
        Vec::new()
    };
```

Inside `Quirks::from_kind_and_sdk_version` (`tools/netsim/src/model/src/cell.rs`),
`goldfish_ril_37_or_earlier` is set when `kind` is `EMULATOR` and the major SDK version is below 38. That flag
adjusts responses for legacy Goldfish RIL expectations. When unregistered, `NetworkResponse::OperatorQuery` in
`tools/netsim/src/hayes/src/network_service/mod.rs` emits `+COPS: <mode>,0,0` instead of `+COPS: <mode>`. In
`ModemNetworkSimulator::process_effects`, it also converts `\r\n` responses to `\r`.

### 21.10.4 Reaching the guest, and controlling it from the host

There is no QEMU chardev in this design and no `_vx` dispatch. To `hayes` and `cell-actor`, the guest is a
netsim chip of kind `CELLULAR`. Bytes arrive on the same `packet-stream` plumbing that netsim uses for
Bluetooth, UWB, and NFC over file descriptors, Unix sockets, TCP, or gRPC. The startup proto carries
`sim_type` and `sim_profile` on `Chip`, plus `CellularProperties` (`sim_type`, `sim_profile`, `phone_number`)
in `tools/netsim/proto/netsim/startup.proto`.

Framing lives in `ModemCodec` (`tools/netsim/src/packet-stream/src/transport/modem.rs`). It splits the byte
stream on `\r` or `\n`, and yields `\x1a` (Ctrl-Z) and `\x1b` (ESC) inside the frame so the SMS prompt still
works. On the modem side, `ModemImpl::receive_at_command` (`tools/netsim/src/hayes/src/modem.rs`) checks
`SmsService::is_waiting_for_prompt` and calls `SmsService::handle_prompt_input`
(`tools/netsim/src/hayes/src/sms_service.rs`). That method aborts on ESC, completes on a trailing Ctrl-Z, and
otherwise waits for more bytes.

`CellActor` in `tools/netsim/src/cell-actor/src/service.rs` bridges netsim and `hayes`. Its `handle_create`
takes `packet_sink` and `packet_stream` from `ChipCreate` and bridges the async `PacketSink` to a synchronous
`ModemSink` via an unbounded channel and `forward_packets`. It also allocates a SLIRP lease when
`quirks.dynamic_slirp_lease` is set, then calls `add_modem_with_options` with `ModemOptions`.

Timers work in reverse through `HostEvent::TimerRequest`. `ModemNetworkSimulator` sends `TimerRequest` to
`CellActor::handle_host_event` in `tools/netsim/src/cell-actor/src/lifecycle.rs`, which schedules a callback
with `ctx.run_later` that invokes `controller.on_timer`. Ring and network-attach timeouts advance through that
loop without a private clock thread.

```mermaid
flowchart LR
    subgraph GUESTP["Guest"]
        RIL2["rild / vendor RIL"]
    end
    subgraph NETSIM["netsimd process"]
        PS["packet-stream<br/>ModemCodec framing"]
        CA["CellActor"]
        SIMU["hayes::ModemNetworkSimulator<br/>one entry per modem"]
        SVC["8 services<br/>sim / network / call / sms<br/>data / sup / stk / misc"]
        GRPC2["gRPC CellService"]
    end

    RIL2 -->|"AT lines over fd,<br/>socket, or gRPC"| PS
    PS --> CA
    CA -->|"add_modem_with_options,<br/>send_data"| SIMU
    SIMU --> SVC
    SVC -.->|"responses and URCs"| CA
    CA -.-> PS
    PS -.-> RIL2
    GRPC2 -->|"IncomingCall, ReceiveSms, ..."| CA
```

*Figure 21-7: The hayes path from guest AT lines to the per-modem services, with host control arriving through
netsim's gRPC CellService.*

Host control goes through netsim's gRPC `CellService` (`tools/netsim/proto/netsim/cell.proto`, implemented by
`CellServiceImpl` in `tools/netsim/src/grpc-server/src/cell.rs`), which exposes `Get`, `List`, and `Execute`.
`ExecuteCellRequest` mirrors the emulator console commands with `IncomingCall`, `UpdateCall`, `EndCall`,
`ReceiveSms`, `ReceivePdu`, `SetSignalStrength`, `SetVoiceRegistration`, `SetDataRegistration`,
`RemoteAnswer`, `RemoteHold`, `SetSimStatus`, `SetNetworkTechnology`, `SetNetworkTimezone`, `SetOperator`, and
`SetPhoneNumber`.

`CellActor::handle_action` (`tools/netsim/src/cell-actor/src/service.rs`) calls `CellAction::validate`
(`tools/netsim/src/cell-actor/src/actions.rs`) to check phone numbers with
`hayes::PhoneNumber::parse_formatted`, SMS senders, and even-length hex PDUs before translating the request
into a `ModemAction`. Reads go the other way: `Get` calls `ModemNetworkInterface::get_modem_info` in
`tools/netsim/src/hayes/src/modem_network.rs` to return ringing state, SMS count, RSSI, BER, registration
status, active calls, and network configs.

Cuttlefish connects through `DualFdListener` (`tools/netsim/src/packet-stream/src/transport/dual_fd.rs`),
enabled on Linux by `init_dualfd_listener` in `tools/netsim/src/daemon/src/platform/cuttlefish.rs`. For a
`ChipKind::CELLULAR` chip, it wraps the guest's descriptor reader in `ModemCodec` and hands the stream and
sink to `handle_new_connection` in `tools/netsim/src/daemon/src/netsimd.rs`. The `netsim` CLI
(`tools/netsim/src/cli/src/main.rs`) also exposes `gsm` and `sms` subcommands against `CellServiceClient`,
while `hayes` itself compiles as a library (`lib` and `staticlib` in `tools/netsim/src/hayes/Cargo.toml`).

For the emulator, the wiring is not finished. `netsimd` already recognizes an `EMULATOR` device on a
`CELLULAR` chip and sets Goldfish quirks for it. But nothing in `external/qemu` opens that chip yet. The QEMU
glue registers netsim chardevs only for UWB, NFC, and Bluetooth (`external/qemu/android-qemu2-glue/main.cpp`),
and `PacketStreamTransport` implements packet protocols for those three kinds
(`external/qemu/android-qemu2-glue/netsim/PacketStreamTransport.cpp`).

Until that wiring lands, there is no feature flag to flip. An emulator still gets `ModemLegacy` or, with
`kFeature_ModemSimulator`, the Cuttlefish C++ simulator. Cuttlefish and the `hayes` integration tests exercise
the Rust modem today, driving a `World` of modems through AT strings (`tools/netsim/src/hayes/tests/`).

## 21.11 Try It

The console commands work on any running emulator. Connect to the console and authenticate first.

- Connect to the console: `telnet localhost 5554`. Then run `auth <token>` with the token from the auth-token
  file. The console prints the path of that file when you connect.
- Simulate an incoming call: at the console prompt type `gsm call 5551234`. The dialer should ring. List the
  call state with `gsm list`.
- End the call from the host: `gsm cancel 5551234`.
- Deliver a text message: `sms send 5551234 Hello from the host`. Check the Messaging app in the guest.
- Inject a raw PDU: `sms sendpdu <hexstring>` with a valid SMS-DELIVER hex string.
- Drop the signal to one bar: `gsm signal-profile 1`. Wait about 15 seconds for the next `+CSQ` poll. Then
  restore it with `gsm signal-profile 4`.
- Force a roaming indicator: `gsm voice roaming`, and put the data connection into searching:
  `gsm data searching`.
- Change the network technology and watch the status bar: `network speed lte` versus `network speed gprs`.
  Confirm with `gsm status`.
- Watch the AT traffic. Start the emulator with `emulator -avd <name> -verbose`, and add `-debug modem` to log
  every AT command line the modem handles. The driver wires `VERBOSE_CHECK(modem)` into
  `android_telephony_debug_modem`.
- Boot without a SIM to exercise the no-SIM path: `emulator -avd <name> -no-sim`, then check `gsm status` and
  the SIM state in Settings.

## Summary

- The emulated modem presents itself to the guest RIL as a serial peripheral. The guest writes AT command
  lines and reads back the same response strings a real GSM/LTE baseband would return.
- `modem_driver.c` assembles serial bytes into command lines, forwards each to `amodem_send`, and handles the
  `"> "` prompt that switches into raw SMS-body capture.
- A single static dispatch table, `sDefaultResponses`, maps AT commands to canned answers or handler
  functions. A leading `!` marks prefix matches. Unknown commands return `ERROR: UNSUPPORTED`.
- All modem state lives in one `AModemRec_` struct. It holds radio power, signal parameters, SIM card,
  voice/data registration, operator table, and up to four active calls. The struct is saved and restored
  across snapshots under the QEMU device name `android_modem`.
- Voice calls advance through a timer-driven state machine. The modem only sends `RING` to nudge the guest,
  which then polls `+CLCC` for the authoritative call list. Dialing another emulator's port produces a real
  inter-emulator call.
- SMS uses genuine GSM 03.40 PDU encoding; inbound messages arrive as unsolicited `+CMT:` lines and multipart
  messages are split into concatenated PDUs.
- Signal strength is polled by the guest with `+CSQ` about every 15 seconds. It is served either from a
  five-level profile table or raw host-set values. The modem piggybacks NITZ time and physical-channel-config
  updates onto that poll.
- Host control flows through the telnet console (`gsm`/`sms`/`cdma`), the `QAndroidCellularAgent` vtable, and
  the gRPC `Modem` service. All of them funnel into the same `amodem_*_vx` functions.
- A feature flag selects between the legacy in-process modem and the Cuttlefish modem simulator. The simulator
  runs as a detached TCP server bridged to the guest over virtio-serial. Both C++ backends are in maintenance
  mode, with bounds checks in `modem.c`, `sms.c`, `sim_card.c`, and the Cuttlefish `modem_main.cpp`.
- A third baseband, the Rust `hayes` crate (paired with `hayes-derive` and `cell-actor`), runs inside netsim
  as a replacement for the C++ Cuttlefish simulator. It splits the AT surface into eight service modules with
  derive-macro-generated parsers. It parses dial strings into typed `PhoneNumber`/`DialArgs` values and
  implements `AT+COPS=?`, `AT+CLIR`, `AT+CCWA`, and a SIM Toolkit service.
- `hayes` runs as one service inside `netsimd` and manages every modem on the virtual network. The guest
  reaches it as a `CELLULAR` netsim chip rather than a QEMU chardev. SIM profiles are chosen by guest kind
  (T-Mobile for goldfish, TelAlaska for Cuttlefish), and host control goes through netsim's gRPC
  `CellService`. The emulator's QEMU glue does not open that chip yet.

### Key Source Files

| File | Purpose |
|------|---------|
| `external/qemu/android/emu/telephony/src/android/telephony/modem.c` | The AT-command model: dispatch table, calls, registration, signal, SIM glue |
| `external/qemu/android/emu/telephony/include/android/telephony/modem.h` | Public modem API and the call/registration/signal enums |
| `external/qemu/android/emu/telephony/src/android/telephony/modem_driver.c` | Serial-line character device that feeds AT lines to the modem |
| `external/qemu/android/emu/telephony/src/android/telephony/sms.c` | GSM 03.40 SMS PDU encode/decode |
| `external/qemu/android/emu/telephony/src/android/telephony/sim_card.c` | SIM elementary-file model and `+CRSM`/`+CSIM` responses |
| `external/qemu/android-qemu2-glue/telephony/modem_init.c` | QEMU init and snapshot save/load registration |
| `external/qemu/android-qemu2-glue/qemu-cellular-agent-impl.c` | `QAndroidCellularAgent` implementation bridging host controls to the modem |
| `external/qemu/android/android-emu/android/console.cpp` | `gsm`/`sms`/`cdma` console command handlers |
| `external/qemu/android/android-grpc/services/incubating/modem/server/src/android/emulation/control/incubating/ModemService.cpp` | gRPC `Modem` service implementation |
| `external/qemu/android/third_party/modem-simulator/android_modem_v2.cpp` | `_vx` dispatch selecting `ModemLegacy` vs `ModemSimulator` |
| `tools/netsim/src/hayes/src/modem.rs` | Rust modem: the eight per-family services and AT command execution |
| `tools/netsim/src/hayes/src/parser.rs` | `Command` enum unifying the per-service command parsers |
| `tools/netsim/src/hayes-derive/src/lib.rs` | `CommandParser` and `ParsableEnum` derive macros for AT commands |
| `tools/netsim/src/hayes/src/types.rs` | Typed AT parameters: `PhoneNumber`, `DialString`, `DialArgs` |
| `tools/netsim/src/hayes/src/stk_service.rs` | SIM Toolkit envelopes, terminal responses, and menu navigation |
| `tools/netsim/src/hayes/src/modem_network_simulator.rs` | Multi-modem network: SIM profile selection, event scheduling, routing |
| `tools/netsim/src/cell-actor/src/service.rs` | netsim `CELLULAR` chip actor bridging packet streams to `hayes` |
| `tools/netsim/src/packet-stream/src/transport/modem.rs` | `ModemCodec` AT-line framing, including the Ctrl-Z SMS body |
| `tools/netsim/proto/netsim/cell.proto` | gRPC `CellService` host control surface for the Rust modem |
