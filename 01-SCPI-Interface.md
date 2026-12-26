# SCPI Parameter Syntax
| Hexadecimal | #HFF | |
| --- | --- | --- |
| Octal | #Q77 | | 
| Binary | #B11 | | 
| String | "text", 'text' | String parameters must be enclosed in single or double quotes. **Always quote any free-form string** — filenames, paths, SSIDs, passwords, IP addresses, hostnames. Example: `SYSTem:COMMunicate:LAN:SSID "test me"`, `SYSTem:WIFI:IPERF:TCPClient "192.168.1.133",5001,10`, `SYSTem:STORage:SD:GET "data.csv"`. **Unquoted strings only work for plain SCPI keywords** (uppercase letters and digits, no dots, no special characters) such as `ON`/`OFF`/`AUTO`. A bare dotted-decimal IP like `192.168.1.133` is parsed as a malformed number and rejected with `-101 "Invalid character"` — quote it. |

# Quiescence Rule — No Queries During a Benchmarked Test

**Send no SCPI commands while a streaming or iperf2 test is running.** Every
query preempts the data path you're measuring (USB SCPI = priority 7; TCP
SCPI runs on the WifiTask itself), so polling skews the result.

The firmware preserves end-of-test stats in IDLE: `IPERF:STATs?` returns
`gCtx.last_stats` (frozen by `FinalizeStats`); `STR:STATS?` survives across
`SYST:STR:STOP` until the next `SYST:STR:START` or `STATS:CLEar`.

**Pattern:** `start → time.sleep(duration + margin) → single STATS query`.

For progress visibility on long runs, use an out-of-band signal (Saleae,
PC-side iperf2.log) — never poll the device under test.

# List of SCPI Commands

## IEEE 488.2 Standard Commands
| SCPI Command | Description | Example | Firmware Callback |
| -- | -- | -- | -- |
| *IDN? | Get device identification: manufacturer, model, serial, firmware version | *IDN? | SCPI_CoreIdnQ |
| *CLS | Clear status registers and error queue | *CLS | SCPI_CoreCls |
| *ESE | Set event status enable register | *ESE 255 | SCPI_CoreEse |
| *ESE? | Get event status enable register | *ESE? | SCPI_CoreEseQ |
| *ESR? | Get event status register (clears on read). Bit 5 = command error, bit 0 = OPC | *ESR? | SCPI_CoreEsrQ |
| *OPC | Set operation complete bit in ESR when all pending operations finish | *OPC | SCPI_CoreOpc |
| *OPC? | Query operation complete (returns 1 when all operations done) | *OPC? | SCPI_CoreOpcQ |
| *SRE | Set service request enable register | *SRE 255 | SCPI_CoreSre |
| *SRE? | Get service request enable register | *SRE? | SCPI_CoreSreQ |
| *STB? | Get status byte register. Bit 2 = error queue not empty, bit 7 = operation status | *STB? | SCPI_CoreStbQ |
| *RST | Reset the device. On v3.4.6+ this also drives the WINC reset GPIO (`wifi_manager_Deinit()` runs before `RCON_SoftwareReset`), so the WiFi chip and the PIC32 reset together — earlier firmware left the WINC running with stale state across `*RST`. It is the same callback as `SYSTem:REboot`, but it does not restore the power state (IEEE 488.2: a known state independent of the device's past-use history). The device boots as from a power cycle: STANDBY, or POWERED_UP when `SYSTem:POWer:AUTOOn` is set and USB is present ([#1071](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1071)). | *RST | SCPI_Reset |
| *TST? | Run self-test (returns 0 = pass) | *TST? | SCPI_CoreTstQ |
| *WAI | Wait for all pending operations to complete | *WAI | SCPI_CoreWai |

## Error and Status Commands

> **Placeholder commands.** A handful of commands are *registered* but not implemented — they are
> listed here with `SCPI_NotImplemented` as their callback, and `SYSTem:HELP?` groups them under
> its `Not Implemented:` heading. Calling one returns **`-200 Execution error`**, which is how it
> differs from a command that is not registered at all: an unregistered header returns
> **`-113 Undefined header`**.
>
> The reason for the command's failure is retrieved with `SYSTem:LOG?`, which names the specific
> pattern (`SCPI: '<pattern>' is registered but not implemented`). Firmware before v3.7.3 instead
> wrote a bare `Not Implemented!` token into the **response stream**, where a client parsing a
> reply read it as data; that token is gone, and the error code is unchanged.

> **A reply the transport cannot take is cut, and says so: `-400 Query error`** ([#1689](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1689)). Every
> reply goes out in writes that each wait up to ~1 s for the transport to take them: USB's
> output ring, or over WiFi the TCP output ring, which needs the PC to acknowledge earlier data.
> If a write is still not taken after that wait, the rest of the reply is lost. The command then
> queues **one** `-400 Query error` for the whole program message and drops every later write
> of that message at once. **Later settings in the same message still run; later queries do
> not.** A query's reply could not be delivered, and several queries consume what they report
> (`SYSTem:ERRor?`, `*ESR?`, the `STATus:...:EVENt?` registers), so they are skipped: the
> `-400` is still in the error queue for the next message, and the event registers keep their
> bits. A link that is slow but keeps draining is not affected: a write that
> is taken on a retry within the wait counts as written. Over WiFi, a pause in delivery (a
> retransmission after a lost packet takes 1 to 3 s) can outlast the wait, so a cut can still
> happen; it is now reported rather than silent. If the TCP client that sent the command has
> disconnected, or another client has taken its place, by the time the reply is cut, nothing is
> queued; the loss is only logged in `SYSTem:LOG?`. (A client that vanished without the device
> noticing yet does get its `-400` queued, but the queue starts empty for the next TCP
> connection, so no other client reads it.) Earlier firmware dropped the
> remaining lines **silently** — a `STR:STATS?` could lose fields and still report no error —
> and spent a further ~1 s on each later write of the message.
>
> After a cut, the part that did go out is not left hanging: if it stopped mid-line, the
> message's own line end is still sent at the end of the message, with one more wait of its
> own, so the next reply begins on its own line. If the link refuses that too, the device gives
> up: no second error is queued, and the next reply can start on the fragment's line (as on
> earlier firmware). A cut message therefore costs at most two waits. If the only bytes lost
> were line ends (the final line end, or the line end before an error line) and that extra wait
> delivers the line end, the reply arrived whole and no `-400` is queued. `SYSTem:LOG?` keeps every
> record it did not send whole, so the next `SYSTem:LOG?` returns them.
>
> **SD transfers after a cut.** `SYSTem:STORage:SD:LISt?` is not started when its reply was
> already cut, and a tagged `SYSTem:STORage:SD:GET` whose message reply was cut is not started
> at the end of its line. Neither holds the card: the next SD command is accepted. **A tagged
> GET whose reply was cut sends no end marker, so the client sees a timeout plus `-400` on its
> next error read.**

> **Too many parameters: refused before the command runs** ([#1401](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1401)). Every command has a maximum number of
> parameters, the most its handler can read. A command sent with more than that is refused with
> **`-108 Parameter not allowed`** and **does nothing**: a setter stages and changes nothing, and
> a query sends **no reply** (only the `-108`), and does not perform any action it would have
> performed (an I2C or SPI transfer, for example). This applies to setters and queries alike, on
> both interfaces, idle or streaming: an over-long command is refused before the mid-stream check,
> so mid-stream it answers `-108`, not `-221`.
>
> Before this, the firmware ran the command first and raised `-108` afterwards, so the extra
> parameter's `-108` did **not** mean nothing changed: `SYSTem:COMMunicate:LAN:ADDRess "1.2.3.4","x"`
> staged the address, and an over-long query still replied before its `-108`. A client that
> waited for a query's reply after sending extra parameters will now wait for a line that never
> comes; read `SYSTem:ERRor?`.
>
> - Each unit of a compound line (`;`) is judged on its own parameters; the other units run.
> - **Placeholder commands** (registered but not implemented, above) are not subject to this
>   rule: they do nothing, so they keep answering `-200` with their `SYSTem:LOG?` line whatever
>   parameters are sent.
> - A parameter list that does not parse (for example one ending in a comma, `"f.csv",5,`) is not
>   counted, and the command handles it exactly as before.
> - Commands that already check for one extra parameter themselves keep their own error for
>   **exactly one** extra parameter: `-200` from the 14 `SYSTem:COMMunicate:SPI|UART|I2C:*`
>   commands that refuse a trailing parameter (setters, and the queries `SPI:TRANsfer?`,
>   `UART:READ?`, `I2C:SCAN?`, `I2C:SEGment?` and `I2C:TRANsfer?`), and `-108` from `LAN:SSID`,
>   `LAN:PASs` and `SD:GET`. Two or more extra parameters are refused by the rule above, with
>   `-108`.
> - `SYSTem:STORage:SD:FILE` takes at most three parameters: a fourth
>   (`SD:FILE "x",0,1,9`) is refused with `-108` and changes nothing (before, the name was staged
>   and then `-108` raised).
>
> The maxima are computed from the firmware source and checked in CI
> (`tools/lint/scpi_param_bound.py`), so a command's documented parameters are always accepted.

| SCPI Command | Description | Example | Firmware Callback |
| -- | -- | -- | -- |
| SYSTem:ERRor? | Pop oldest error from SCPI error queue (FIFO, 17 slots). Returns error code and description. Returns `0,"No error"` when queue is empty. Over WiFi the queue starts empty on each new TCP connection ([#1713](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1713)): what an earlier client left is discarded before the new client's first command runs, so read an error on the connection that caused it. | SYSTem:ERRor? | SCPI_SystemErrorNextQ |
| SYSTem:ERRor:NEXT? | Alias for SYSTem:ERRor? | SYSTem:ERRor:NEXT? | SCPI_SystemErrorNextQ |
| SYSTem:ERRor:COUNt? | Get number of errors in the SCPI error queue (non-destructive) | SYSTem:ERRor:COUNt? | SCPI_SystemErrorCountQ |
| SYSTem:VERSion? | Get SCPI standard version (returns "1999.0") | SYSTem:VERSion? | SCPI_SystemVersionQ |
| STATus:QUEStionable? | Get questionable event register (clears on read) | STATus:QUEStionable? | SCPI_QuesEventQ |
| STATus:QUEStionable:EVENt? | Get questionable event register (clears on read) | STATus:QUEStionable:EVENt? | SCPI_QuesEventQ |
| STATus:QUEStionable:CONDition? | Get questionable condition register (real-time, does not clear on read) | STATus:QUEStionable:CONDition? | SCPI_QuesConditionQ |
| STATus:QUEStionable:ENABle | Set questionable status enable mask | STATus:QUEStionable:ENABle 255 | SCPI_StatusQuestionableEnable |
| STATus:QUEStionable:ENABle? | Get questionable status enable mask | STATus:QUEStionable:ENABle? | SCPI_StatusQuestionableEnableQ |
| STATus:OPERation? | Get operation event register (clears on read). Shorthand for STATus:OPERation:EVENt? per SCPI standard. Returns 0 until firmware sets condition bits. | STATus:OPERation? | SCPI_OperEventQ |
| STATus:OPERation:EVENt? | Get operation event register (clears on read) | STATus:OPERation:EVENt? | SCPI_OperEventQ |
| STATus:OPERation:CONDition? | Get operation condition register (real-time, does not clear on read) | STATus:OPERation:CONDition? | SCPI_OperConditionQ |
| STATus:OPERation:ENABle | Set operation status enable mask (controls which bits propagate to *STB?) | STATus:OPERation:ENABle 255 | SCPI_StatusOperationEnable |
| STATus:OPERation:ENABle? | Get operation status enable mask | STATus:OPERation:ENABle? | SCPI_StatusOperationEnableQ |
| STATus:PRESet | Reset all status enable registers to default values | STATus:PRESet | SCPI_StatusPreset |

### OPERation Condition Register Bits

The firmware sets these bits in the OPER condition register to reflect real-time device state:

| Bit | Value | Name | Description |
|-----|-------|------|-------------|
| 4   | 16    | Measuring | Streaming/measuring is active |
| 10  | 1024  | SD Logging | SD card logging is active **right now** — see below |
| 11  | 2048  | SD Finalising | The previous `STR:STOP` left the SD manager still closing — see below |

Bit 4 (Measuring) is set on `STR:START` and cleared on `STR:STOP`.

**Bit 10 (SD Logging) is recomputed from live SD state on every OPER query
(#691).** It previously followed the same start/stop pattern as bit 4, which
meant it kept reporting "SD logging active" after logging had *stopped
mid-session* — the #689 directory-file cap firing on a rotation, a disk-full,
or an filesystem write error all stop SD logging without ending the streaming
session. A client polling the status registers saw a healthy SD archive that
was no longer being written.

Two consequences for clients:

* **Poll `STATus:OPERation:CONDition?`, not the event register.** libscpi
  latches only *positive* transitions into the OPER event register when no
  transition filters are configured, and the OPER group declares none — so an
  SD-logging **stop** (1 -> 0) never appears in `STATus:OPERation?` or
  `STATus:OPERation:EVENt?`. The CONDition register does reflect it.
* The bit is scoped to an active streaming session. A standalone
  `SYSTem:STORage:SD:BENCHmark` run *outside* a stream does not set it. A
  benchmark run *concurrently* with a stream is not excluded — that window is
  outside supported use (see the quiescence guidance).

A mid-session stop is also now counted in `SdDroppedBytes`
(`SYSTem:STReam:STATS?`), which previously stayed at 0 for the USB+SD
override configuration.

### QUEStionable Condition Register Bits

The firmware sets these bits in the QUES condition register to reflect streaming health:

| Bit | Value | Name | Description |
|-----|-------|------|-------------|
| 0   | 1     | Voltage Clipped | One or more enabled channels is **at a rail right now** — raw code 0 or the module's full-scale code, and on the AD7609 (NQ2/NQ3) the signed extremes −131072/+131071 rather than 0/262143 ([#814](https://github.com/daqifi/daqifi-nyquist-firmware/issues/814)). **Live**, not latched: set while true, cleared as soon as it stops being true and on `SYST:STReam:STOP`. Bit 0 is IEEE 488.2's VOLTAGE summary bit, which is what a railed channel makes questionable. A clipped sample is still delivered — the bit says the value cannot be trusted as a *measurement*, because a genuine full-scale reading and a clamped one are the same number on the wire. Cumulative counts: `ClippedSamples` / `ClippedChannelMask` in `SYST:STR:STATS?` |
| 4   | 16    | Data Loss | Windowed sample loss >= threshold (default 5%, configurable via `SYST:STR:LOSS:THREshold`) |
| 7   | 128   | WINC No Buffers | The WiFi module was reset at least once for having no TX buffers left ([#1592](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1592)): `WincZeroGrantResets` in `SYSTem:STReam:STATS?` is nonzero. Not a streaming bit: set by the WiFi manager whenever it happens, survives streaming-session clears, cleared by `SYSTem:STReam:STATS:CLEar`. |
| 8   | 256   | USB Overflow | USB circular buffer overflow detected |
| 9   | 512   | WiFi Overflow | WiFi circular buffer overflow detected |
| 10  | 1024  | SD Overflow | SD write failure detected |
| 11  | 2048  | Encoder Fail | Encoder returned 0 bytes with data available |
| 12  | 4096  | Transport Down | All configured transports unhealthy beyond the grace window; streaming auto-stopped (#397) |
| 13  | 8192  | SPI Bus Fault | Shared SPI4 bus jam detected (#589) - set by the WiFi-init jam check; survives streaming-session clears; cleared by `SYSTem:STORage:SD:ENAble 1` after card removal/reseat |
| 14  | 16384 | Analog Limit | An ADC hardware threshold alarm has tripped (#670) - a digital comparator armed via `CONFigure:ADC:THREshold` has latched. Reflects the comparator latch (not stored streaming state); survives streaming-session stop; cleared by `CONFigure:ADC:THREshold:CLEar` |

Most QUES bits are set in real-time during streaming and cleared when streaming stops. Bit 0 (Voltage Clipped) is the most live of them: it is re-evaluated for every delivered sample, so it clears by itself the moment the channel comes off the rail.

**Clipping is also reported in the protobuf `device_status` word as bit `0x100`** ([#814](https://github.com/daqifi/daqifi-nyquist-firmware/issues/814)), sharing the convention with other DAQiFi-family boards. Note where it is and is not visible on the Nyquist: `device_status` appears in the **info and discovery** messages, **not** in streaming frames — the streaming protobuf fast encoder emits only `msg_time_stamp`, `analog_in_data`, `digital_data` and `digital_port_dir`, deliberately, to keep the hot path small. For a live in-session signal use `STATus:QUEStionable:CONDition?` bit 0, read over a link that is **not carrying the stream** (stream to SD or WiFi and query over USB, or stream to USB and query over TCP) — a reply issued over the link carrying the stream arrives embedded in protobuf and needs a format-dependent parse.

**A test pattern sets this bit, and that is intended.** `SYST:STR:TEST:PATtern 3` (fullscale) streams the module's maximum code on every channel, so 100% of samples genuinely are at a rail and both the bit and `ClippedSamples` report it. Pattern 2 (midscale) reports none. The bit describes **the value on the wire**, not the analog input — under a pattern the wire really is railed. This is how the feature is regression-tested without an analog signal source, and patterns are runtime-only (reset on reboot), so a field deployment cannot land in that state by accident. If you are interpreting clipping during a bench run, check `SYST:STR:TEST:PATtern?` first. The QUES CONDition register reflects current health; the QUES EVENt register latches transitions (clears on read). Two bits are exceptions that persist across streaming sessions until explicitly cleared: SPI Bus Fault (bit 13) and Analog Limit (bit 14).


### Bit 11 (SD Finalising) — poll this after stopping a long SD session

`SYST:STR:STOP` gives the SD manager a bounded **5 s** to drain its buffer,
close the file and go idle. The bit is set only when that wait expires **and**
the close is genuinely still in flight — a drain that lands in the final
moments of the wait is not reported as a timeout. After a long split session that is not always
enough. When it expires:

* `STR:STOP` **still reports success** — the *stream* did stop, so failing the
  command would report the wrong thing.
* **Bit 11 is set**, and stays set until the SD manager actually reaches idle.
* Every SD command in the meantime is refused with `-200` / "SD card busy".

Before [#783](https://github.com/daqifi/daqifi-nyquist-firmware/issues/783)
this condition was invisible: the expiry was logged and the error surfaced on
whatever unrelated SD command came next, which reads as "the card broke"
rather than "the previous stop is still finishing". A client had no signal to
wait on and no way to tell the two apart.

**How to use it.** After stopping a session that wrote a lot of files, poll
`STAT:OPER:COND?` and treat bit 11 as "wait, do not retry yet":

```
SYST:STR:STOP
STAT:OPER:COND?        -> 2048   (bit 11 set: still finalising)
...wait...
STAT:OPER:COND?        -> 0      (clear: SD commands will now succeed)
SYST:STOR:SD:LISt?     -> ...
```

The bit clears by itself — no command is needed to acknowledge it. It is
cleared in three places, all of which mean *the finalise is done*:

* the per-query sync that maintains bit 10, when the SD manager reaches idle
  (this is the one that makes polling work: the bit drops the moment the drain
  completes, without the client doing anything);
* a later `STR:STOP` whose drain completed inside the bounded wait;
* **`STR:START`** — a successful start proves the previous finalise completed,
  because the buffer re-partition it performs aborts the start unless the SD
  manager has reached idle first.

That last one matters to a client that did **not** poll during the drain: were
it absent, the bit would still be set when the next session began, and would
stay set for that session's whole duration (the manager is never idle while
logging), reporting a finalise that had long since finished.

**Why the wait was not simply made longer.** Bench-measured 2026-08-14: after
a torture-rotation fill the manager stayed busy well past any wait that could
reasonably be put inside a SCPI command — bit 11 was still set after **20
minutes** of polling. A bounded wait long enough to cover that would block the
SCPI task for minutes, which is far worse than the condition it hides.

**If bit 11 never clears**, the SD manager has not returned to idle at all —
that is [#782](https://github.com/daqifi/daqifi-nyquist-firmware/issues/782), a
separate defect. Measured recovery for that state:

| action | result |
|---|---|
| wait (20 min of polling, no commands) | still set — it does **not** self-heal |
| `SYST:STOR:SD:ENAble 0` → settle → `ENAble 1` | **clears in ~8 s** |
| `SYST:REBoot` | clears |

So a client that finds bit 11 stuck should try re-enabling the SD card before
resorting to a reboot.

> Two earlier revisions of this page said the manager "completed on its own"
> after 100–300 s, and that only a reboot recovered it. Both were wrong: the
> apparent self-recovery was a test harness sending `SYST:STReam:STOP`, which
> the stop path itself uses to clear bit 11.

## System Commands
| SCPI Command | Description | Example | Firmware Callback |
| -- | -- | -- | -- |
| SYSTem:REboot | Reboots the device immediately. Returns "System reset initiated" before restarting. The power state survives the reboot ([#1071](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1071)): a unit that was POWERED_UP (1) or POWERED_UP_EXT_DOWN (2) comes back powered, with WiFi switched back on, and a unit in STANDBY (0) stays in STANDBY. A power-state change still pending when the reboot runs is honoured rather than the state it is changing from: `SYSTem:POWer:STATe 0` immediately before `SYSTem:REboot` comes back STANDBY. The restore goes through the normal power-up path, so the usual sufficient-power check still applies. A power cycle, brown-out or MCLR reset still boots in STANDBY (unless `SYSTem:POWer:AUTOOn` is set). Earlier firmware always came back in STANDBY. `*RST` shares this callback but does NOT restore the power state — see its own row. | SYSTem:REboot | SCPI_Reset |
| help | Display available SCPI commands | help | SCPI_Help |
| SYSTem:SYSInfoPB? | Returns protobuf message with board information - actual message fields are listed below this section. Includes the streaming timebase since [#730](https://github.com/daqifi/daqifi-nyquist-firmware/issues/730): `timestamp_freq` (16), `stream_timer_freq` (70), `timestamp_ticks_per_sample` (71), `actual_rate_millihz` (72) — see [Streaming timebase](https://github.com/daqifi/daqifi-nyquist-firmware/wiki/03-Capabilities-JSON-Schema#timing). Allowed while streaming, except on the transport that carries the stream, where it is refused with `-221` (see "Commands allowed while streaming"). | SYSTem:SYSInfoPB? | SCPI_SysInfoGet |
| SYSTem:INFo? | Get human-readable system information including detailed power state names (STANDBY, POWERED_UP, etc.), battery voltage, charge state, network config, and system status | SYSTem:INFo? | SCPI_SysInfoTextGet |
| SYSTem:LOG? | Get system log entries (dumps all, clears buffer). An entry is removed only after it was written in full: if the transport stops taking bytes (a host that is not reading, a full USB or WiFi output ring for ~1 s, a dropped TCP client), the dump stops at that entry, **keeps it and every later entry**, and the command returns **`-200 Execution error`** — send `SYSTem:LOG?` again once the host is reading to get the rest. Before [#1248](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1248) such entries were removed without being sent and the command reported success. A dump that was cut short adds no log entry of its own (it would evict the entry it kept); the `-200` is the only signal. Resets one-shot suppression flags so ISR one-shot log sites can fire again — only when the dump completes. Independent from SCPI error queue. 64 entries x 128 bytes, circular buffer; when full, a new entry still replaces the oldest. **Crash record ([#1190](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1190)):** when the previous run ended in a captured crash (stack-overflow hook, general exception, or heap-allocation failure) and the device was reset without losing power, the dump begins with one line `CRASH reason=<n>(<name>) exccode=<n> epc=0x<addr> tcb=0x<addr> task=<name> image=current id=<8 hex>` (reason 1 = stack-overflow-hook, 2 = general-exception, 3 = malloc-failed; `exccode` and `epc` are 0 for reasons 1 and 3). `id` is the identity of the firmware image that wrote the record: that build's CRC32 fingerprint, the same value as `firmware_crc32` in `CONFigure:CAPabilities:JSON?`. The record survives a firmware update (the bootloader does not touch RAM), so a record written by a different image is still reported but tagged: `CRASH reason=<n>(<name>) exccode=<n> epc(prev)=0x<addr> tcb=0x<addr> task=<name> image=previous id=<8 hex>`. `epc(prev)` is an address in the OLD binary and must not be looked up in the current build's map; `id` names the old image (`00000000` when it had not yet published its identity, which also reads as previous). No such line means no record: a clean boot, a power cycle (SRAM is undefined) and a record corrupted by anything that ran before the firmware all read as no record. The line is repeated by every `SYSTem:LOG?` until `SYSTem:LOG:CLEar`; reading does not consume it. | SYSTem:LOG? | SCPI_SysLogGet |
| SYSTem:LOG:CLEar | Clear log buffer without reading. Also resets one-shot suppression flags, and discards a persisted crash record (see `SYSTem:LOG?`). | SYSTem:LOG:CLEar | SCPI_SysLogClear |
| SYSTem:LOG:TEST | **Diagnostic; present in release builds.** Add test messages to log buffer (for verification) | SYSTem:LOG:TEST | SCPI_SysLogTest |
| SYSTem:LOG:LEVel | Set runtime log level for a module. Module names: POWER, WIFI, SD, USB, SCPI, ADC, DAC, STREAM, ENCODER, GENERAL. Levels: 0=NONE, 1=ERROR, 2=INFO, 3=DEBUG. Each module is clamped to its compile-time ceiling (all modules: DEBUG). Runtime-only, resets on reboot. | SYST:LOG:LEV STREAM,2 | SCPI_SysLogLevelSet |
| SYSTem:LOG:LEVel? | Query runtime log level. With module name returns integer level; without parameter dumps all modules with levels and ceilings. | SYST:LOG:LEV? STREAM<br>SYST:LOG:LEV? | SCPI_SysLogLevelGet |
| SYSTem:LOG:LEVel:ALL | Set all modules to the same runtime log level. Each module still clamped to its compile-time ceiling. | SYST:LOG:LEV:ALL 3 | SCPI_SysLogLevelAllSet |
| SYSTem:LOG:CMDHistory? | Get recent SCPI command history. Replies `Last N commands:` then one `<index>: <command>` line per entry, counting N down to 1; `No command history` when the ring is empty. **The reply can be TRUNCATED and the command can FAIL** ([#995](https://github.com/daqifi/daqifi-nyquist-firmware/issues/995)): every line goes out through a bounded write, and if the transport stops accepting bytes -- a host that has stopped reading -- the remaining writes are abandoned and the command returns an execution error (`-200`) after however much of the reply already went out. So a caller must treat a reply as complete only if every index from N down to 1 arrived AND no error followed; an index line present without its command text, or an error appended after a full-looking reply, both mean truncation. This bound exists so the command cannot hold the shared SCPI response buffer for ~11 s against a stalled reader, which is what it did before the fix. | SYSTem:LOG:CMDHistory? | SCPI_GetCommandHistory |
| SYSTem:ECHO | Set echo for use with terminal/human readable. Default = 1. `-1` turns off all echoed characters, `0` turns off echo but leaves the `DAQiFi>` prompt, `1` turns on echo. While streaming only `-1` is accepted; any other value (`0`, `1`, or one out of range) is refused with `-221` (see "Commands allowed while streaming"). | SYSTem:ECHO -1<br>SYSTem:ECHO 0<br>SYSTem:ECHO 1 | SCPI_SetEcho |
| SYSTem:ECHO? | Get echo status | SYSTem:ECHO? | SCPI_GetEcho |
| SYSTem:IDENtify | Visually identify the board: 1 = flash both LEDs rapidly for ~1 s, then off for ~1 s, repeating; 0 = stop and return to the normal LED pattern. Overrides every other LED pattern while on. Not saved; a reboot turns it off. Any other value: -224. | SYSTem:IDENtify 1<br>SYSTem:IDENtify 0 | SCPI_SetIdentify |
| SYSTem:IDENtify? | Get identify state (0 = off, 1 = flashing) | SYSTem:IDENtify? | SCPI_GetIdentify |
| SYSTem:FORceBoot | Force device to enter bootloader mode for firmware updates | SYSTem:FORceBoot | SCPI_ForceBootloader |
| SYSTem:SERialNUMber? | Get device serial number in SCPI hex format (#H prefix followed by 16 hex digits) | SYSTem:SERialNUMber? | SCPI_GetSerialNumber |
| SYSTem:USB:TRANSparent:MODE | Set USB transparent mode for WiFi radio firmware updates (0=SCPI mode, 1=transparent mode). Legacy alias: `SYSTem:USB:SetTransparentMode` (added canonical form in [#324](https://github.com/daqifi/daqifi-nyquist-firmware/pull/324) — both spellings dispatch to the same callback). | SYSTem:USB:TRANSparent:MODE 0 | SCPI_UsbSetTransparentMode |
| SYSTem:USB:SetTransparentMode | **Legacy alias** for `SYSTem:USB:TRANSparent:MODE` — same callback. New code should use the canonical form ([#324](https://github.com/daqifi/daqifi-nyquist-firmware/pull/324)). | SYSTem:USB:SetTransparentMode 0 | SCPI_UsbSetTransparentMode |
| SYSTem:COMMunication:TCPIP:CONTROL? | **NOT IMPLEMENTED — returns `-113 Undefined header`.** Not implemented. (Original description: (not implemented)) | - | SCPI_NotImplemented |
| SYSTem:DEVice:NAME | Set the friendly device name (up to 31 characters). Control characters, non-ASCII, `"` and `\` are rejected with `-224` — an unescaped name would otherwise emit malformed JSON in the info message. Runtime only until saved. | SYSTem:DEVice:NAME "Bench Nq1" | SCPI_SetDeviceName |
| SYSTem:DEVice:NAME? | Get the current friendly device name. | SYSTem:DEVice:NAME? | SCPI_GetDeviceName |
| SYSTem:DEVice:NAME:SAVE | Persist the current friendly name to NVM so it survives reboot. Other top-level settings are preserved. | SYSTem:DEVice:NAME:SAVE | SCPI_SaveDeviceName |
| SYSTem:DEVice:NAME:LOAD | Reload the friendly name from NVM, discarding an unsaved runtime change. | SYSTem:DEVice:NAME:LOAD | SCPI_LoadDeviceName |
| SYSTem:DIAGnostic:ADC? | Dump the enabled on-board monitoring rails with their last-known ADC values. Diagnostic aid for the OBDiag monitoring channels; the dead temperature sensor (AN44, silicon erratum 18) is never scanned and is skipped, so the rail set is deterministic across variants. The reply ends `AGE=<s>,STALE=<0\|1>`: `AGE` is whole seconds since the last completed monitoring scan (`-1` if none since boot). `STALE=1` means the values are not current: the last scan is 2 s old or more, no scan has completed since boot, or a stream with `CONFigure:ADC:OBDiag 0` is freezing the monitoring channels. The values are reported either way, never hidden (#1485). In standby, firmware after v3.9.1 takes a fresh scan for this query (at most one per second), so the reply can take a little longer, and `10V` reads `NA` there because its rail is off. Firmware up to v3.9.1 repeats the values from before standby. | SYSTem:DIAGnostic:ADC? | SCPI_DiagADCGet |
| SYSTem:DIAGnostic:WINC:FAULT | **BENCH/TEST-ONLY; present only in builds with the test hooks on (`DAQIFI_HOOK_WINC_FAULT`, Util/TestHooks.h).** Fault injection into the WiFi module's TX buffer handshake and its init, so the [#1592](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1592) buffer-leak fix and its backstop, and the [#1602](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1602) failed-init recovery, can be regression-tested. `<kind>,<n>`: **1** = for the next `n` buffer requests, lose the SPI response after the command has landed (the field fault; the fix leaks nothing, older firmware leaked one buffer each); **2** = duplicate the next `n` buffer requests (one buffer leaked per use, whatever the driver does; about 50 leave the module with no buffers, which the zero-grant backstop then resets); **3** = fail the next `n` WiFi-module inits the way a dead SPI read fails them, which latches the module driver's error state: the firmware then resets the module and retries, 2 s doubling to 60 s, and `WincInitFaultResets` counts it ([#1602](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1602)); **0** (or `n` 0) = disarm. `n` 0-1000 (0-5 for kind 3); any other kind or `n` is `-224`. Each call replaces the previous arm, of any kind. Kinds 1 and 2 are disarmed by any WiFi module reset; kind 3 is used up by them, one per init. A reboot disarms all. **USB-only:** over the TCP transport it is refused with `-200` and logged, and nothing is armed. Logs one `LOG_E` on every arm, and on a disarm `disarmed; N unused, U used, R reinit.`, reporting the previous arm: N injections it left armed, U it consumed, and R WiFi-module driver re-initialisations since it. For kinds 1 and 2 a re-init also clears the armed count, so N alone cannot tell consumed from cleared; U is cleared only by the next arm, and R says whether a re-init happened. | SYSTem:DIAGnostic:WINC:FAULT 1,200<br>SYSTem:DIAGnostic:WINC:FAULT 2,100<br>SYSTem:DIAGnostic:WINC:FAULT 3,2<br>SYSTem:DIAGnostic:WINC:FAULT 0,0 | SCPI_DiagWincFaultSet |
| SYSTem:WINC:GATE? | Dump the WINC idle-gate debug state as `Status=`, `StatusValue=`, `StreamingNonWifi=`, `TcpClient=`, `ComputedDelayMs=`. Diagnostic for how the WiFi driver's idle pacing is currently being computed. | SYSTem:WINC:GATE? | SCPI_WincGateQ |

## Power Commands
| SCPI Command | Description | Example | Firmware Callback |
| -- | -- | -- | -- |
| SYSTem:POWer:SOURce? | Get external power source type (0=none, 1=unknown, 2=1A charger, 3=2A charger, 4=USB 100mA, 5=USB 500mA) | SYSTem:POWer:SOURce? | SCPI_PowerSourceGet |
| SYSTem:BAT:LEVel? | Get battery charge level percentage (0-100). In standby, firmware after v3.9.1 answers from a fresh battery reading, or -1 if none could be taken; firmware up to v3.9.1 always answers -1 there (#1485). | SYSTem:BAT:LEVel? | SCPI_BatteryLevelGet |
| SYSTem:POWer:STATe? | Get power state. Returns binary values:<br>• **0** = STANDBY (device in low-power mode)<br>&nbsp;&nbsp;- On USB power: MCU remains on, 3.3V rail enabled<br>&nbsp;&nbsp;- On battery power: MCU powers off to save battery<br>• **1** = POWERED (device fully operational)<br>&nbsp;&nbsp;- Maps to internal states POWERED_UP or POWERED_UP_EXT_DOWN<br>&nbsp;&nbsp;- All systems operational, ADC readings valid<br><br>Device automatically manages 3.3V rail to prevent power loss on USB disconnect | SYSTem:POWer:STATe? | SCPI_GetPowerState |
| SYSTem:POWer:STATe | Set power state:<br>• **0** = STANDBY (low-power mode)<br>• **1** = POWERED (fully operational)<br>While streaming, only `0` is allowed (standby ends the session); `1` and `2` are refused with `-221` ([#1353](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1353)).<br><br>**A transition is applied asynchronously, and a command for the opposite direction is never silently dropped** ([#1481](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1481)). `0` answers once standby has been reached: it first shuts WiFi down (~0.5 s), then waits up to 2 s for the power task (a stream to USB keeps being sent during both waits), which also closes an open SD log. If the transition to standby is still completing at that bound, `0` answers OK anyway — it is committed and will complete. `0` returns `-200` only if the transition to standby was cancelled before it completed (a newer power-up from the button). While a transition to standby is pending, until it has completed — from SCPI on either transport, the button or low battery — `1` and `2` are refused with `-200`; while a power-up is pending from STANDBY, `0` is refused with `-200`; and while either power-up is pending (`1` or `2`, in any state, including one from the button or USB auto-power-on), the other one is refused with `-200` and the same one answers OK (it is already requested) — a power-up already being applied would otherwise overwrite the newer one. A refusal lasts until the opposite transition completes, typically about one power-task pass (~1 s), longer while an SD log is being closed: **retry**, e.g. after `SYSTem:POWer:STATe?` reads the state you expect. Earlier firmware returned OK and then ran the pending transition anyway, so the later command was lost with an empty error queue. | SYSTem:POWer:STATe 1 | SCPI_SetPowerState |
| SYSTem:POWer:OTG? | **NOT IMPLEMENTED — returns `-113 Undefined header`.** OTG is managed automatically by the power system; see the setter row. (Original description: Get OTG boost mode status (0=off, 1=on)) | SYSTem:POWer:OTG? | SCPI_GetOTGMode |
| SYSTem:POWer:OTG | **NOT IMPLEMENTED — returns `-113 Undefined header`.** OTG is managed automatically by the power system — always disabled when external power is present, and board-configuration controlled on battery — so manual control is deliberately not exposed. (Original description: Set OTG boost mode:<br>• **0** = Disable OTG<br>• **1** = Enable battery boost operation<br><br>**Notes:**<br>• OTG provides 5V output from battery<br>• Cannot be enabled while USB is connected<br>• Disable when no longer needed to save battery) | SYSTem:POWer:OTG 1 | SCPI_SetOTGMode |
| SYSTem:FORce5V5POWer:STATe | **Diagnostic; present in release builds.** Force enable/disable external 5V supply (overrides automatic control) | SYSTem:FORce5V5POWer:STATe 1 | SCPI_Force5v5PowerStateSet |
| SYSTem:POWer:AUTO:EXTernal | Set auto-external power behavior | SYSTem:POWer:AUTO:EXTernal 1 | SCPI_SetAutoExtPower |
| SYSTem:POWer:AUTO:EXTernal? | Query auto-external power setting | SYSTem:POWer:AUTO:EXTernal? | SCPI_GetAutoExtPower |
| SYSTem:POWer:AUTOOn | Enable (`1`) or disable (`0`) automatic promotion to the powered-up state when USB is plugged in. Setting `1` also re-arms the per-session latch, so toggling `0`→`1` with USB **already** connected promotes on the next power task pass rather than waiting for the next VBUS rising edge. | SYSTem:POWer:AUTOOn 1 | SCPI_SetAutoPowerOnUsb |
| SYSTem:POWer:AUTOOn? | Query whether auto power-on-USB is enabled (`0`/`1`). | SYSTem:POWer:AUTOOn? | SCPI_GetAutoPowerOnUsb |
| SYSTem:POWer:AUTOOn:SAVE | Persist the auto power-on-USB setting to NVM. | SYSTem:POWer:AUTOOn:SAVE | SCPI_SaveAutoPowerOnUsb |
| SYSTem:POWer:AUTOOn:LOAD | Reload the auto power-on-USB setting from NVM. | SYSTem:POWer:AUTOOn:LOAD | SCPI_LoadAutoPowerOnUsb |


### SD commands during a WiFi stream — `SUSPENDED` ([#589](https://github.com/daqifi/daqifi-nyquist-firmware/issues/589))

**SD is unavailable while the device streams over WiFi.** SPI4 is shared
between the SD card and the WINC WiFi module, so for the duration of a WiFi
streaming session the SD task is parked: it stops servicing the SD driver and
the card's state machine entirely.

Every SD command in that window is refused with `-200`. This is a **gate, not
a fault** — nothing is wrong with the card, and nothing needs resetting.

**Since [#1353](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1353)**, the mid-stream command gate refuses SD commands (`-221`) before they reach this check, during ANY live session, so over SCPI the `SUSPENDED` refusal below is no longer what a client sees. `SYSTem:DIAGnostic:SPIBus?` (allowed mid-stream) still reports `SUSPENDED`. The text below describes the SD task's own behaviour.

```
SYST:STOR:SD:ENAble 0  -> needed since #1529, or START answers -221
SYST:STR:INTerface 1
SYST:STReam:START 1000
SYST:DIAG:SPIBus?      -> "CLEAR,SUSPENDED"    <- why your SD command failed
SYST:STOR:SD:LISt?     -> -200                 <- refused immediately (~20 ms)
SYST:LOG?              -> SD:LISt - SD suspended: WiFi streaming owns SPI4;
                          stop streaming (SYST:STReam:STOP) before SD operations
SYST:STReam:STOP
SYST:DIAG:SPIBus?      -> "CLEAR"
SYST:STOR:SD:ENAble 1
SYST:STOR:SD:LISt?     -> ...                  <- works again
```

**How a client should handle it.** Check `SYST:DIAG:SPIBus?` for `SUSPENDED`
before reporting an SD failure to the user, or simply stop the stream before
issuing SD commands. Do **not** retry in a loop and do **not** re-enable or
remount the card — the state clears by itself the moment streaming stops.

`SYST:STOR:SD:ENAble` is deliberately **not** refused while suspended: it is
the manual escape hatch, and it also clears a `QUARANTINED` state.

**Before the fix**, each of these commands instead armed an operation that
nothing would ever advance, so it waited out the full internal timeout —
**10.38 s measured** for `SD:SPACe?` — and then returned `-200` with a hint
blaming *"directory too large (#689: clear the card)"*, which was wrong and
reproduced on a freshly formatted card. Worse, the first such command left the
state machine parked, so every later one failed instantly while reporting a
state that looked wedged. If you are on older firmware and see that pattern,
this is what it was.

### SD commands in standby — refused at once ([#1439](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1439))

**SD operations need the device out of standby.** In standby
(`SYSTem:POWer:STATe 0`) the SD task is parked and services nothing, so an SD
operation could never run. Since
[#1475](https://github.com/daqifi/daqifi-nyquist-firmware/pull/1475), these
commands are refused **at once** with `-200` while the device is in standby:

`SYST:STOR:SD:LISt?`, `SYST:STOR:SD:SPACe?`, `SYST:STOR:SD:DELete`,
`SYST:STOR:SD:GET`, `SYST:STOR:SD:CRC`, `SYST:STOR:SD:FORmat`,
`SYST:STOR:SD:BENCHmark`.

Before this change, `LISt?`, `SPACe?` and `DELete` waited out their full
timeout (about 10 s) before failing. `GET`, `CRC` and `FORmat` answered OK
without running: a `GET` sent in standby delivered nothing, either then or
after power-up.

`SYST:STOR:SD:ENAble 0` is **still accepted** in standby. Other SD settings
are not affected.

```
SYST:POW:STAT 0
SYST:STOR:SD:LISt?     -> -200                 <- refused immediately
SYST:LOG?              -> SD:LISt refused - device in STANDBY; SYST:POW:STAT 1 first
SYST:STOR:SD:ENAble 0  -> (accepted)
```

**A power-up that is requested but not yet applied is refused too.**
`SYST:POW:STAT 1` takes effect over a short interval. An SD command sent during
it answers `-200`, rather than the silent empty listing it used to give (the
card mount lost the shared SPI bus to WiFi start-up).

**How a client should handle it.** After `SYSTem:POWer:STATe 1`, poll
`SYSTem:POWer:STATe?` until it reads `1`, **then** send SD commands. A `-200`
from an SD command with `SD:<cmd> refused - device in STANDBY` in `SYSTem:LOG?`
means "power the device up first". It does not mean an SD fault: do not reset,
remount or re-format the card.

### BQ24297 Battery Charger Diagnostics
| SCPI Command | Description | Example | Firmware Callback |
| -- | -- | -- | -- |
| SYSTem:POWer:BQ:REGisters? | Dump all BQ24297 registers (REG00-REG0A hex values) | SYSTem:POWer:BQ:REGisters? | SCPI_GetBQRegisters |
| SYSTem:POWer:BQ:ILIM | **Diagnostic; present in release builds.** Set IINLIM directly (0=100mA, 2=500mA, 6=2A, 7=3A) | SYSTem:POWer:BQ:ILIM 2 | SCPI_SetBQILim |
| SYSTem:POWer:BQ:DPDM | **Diagnostic; present in release builds.** Force D+/D- re-detection. **WARNING:** Disrupts USB connection — requires cable replug to recover. Diagnostic only. | SYSTem:POWer:BQ:DPDM | SCPI_ForceDPDM |
| SYSTem:POWer:BQ:FAULT:CLEar | **Diagnostic; present in release builds.** Clear latched BQ24297 fault flags | SYSTem:POWer:BQ:FAULT:CLEar | SCPI_ClearBQFaults |
| SYSTem:POWer:BQ:DIAGnostics? | Comprehensive diagnostics: battery state, registers, GPIO, IINLIM state machine, power state, VBUS level. Note: reads REG09 which clears latched fault flags. | SYSTem:POWer:BQ:DIAGnostics? | SCPI_GetBQDiagnostics |

## DIO Commands
| SCPI Command | Description | Example | Firmware Callback |
| -- | -- | -- | -- |
| DIO:PORt:DIRection | Sets Digital Port Direction. First parameter is the DIO number. Second parameter is for Direction, '0' for input and '1' for output. | DIO:PORt:DIRection 0,1 | SCPI_GPIODirectionSet |
| DIO:PORt:DIRection? | Gets Digital Port Direction. Parameter passed is the DIO number whose Direction needs to be checked. | DIO:PORt:DIRection? 0 | SCPI_GPIODirectionGet |
| DIO:PORt:STATe | Sets Digital Port State. First parameter is the DIO number. Second parameter is for State, '0' for LOW State and '1' for HIGH State. | DIO:PORt:STATe 0,1 | SCPI_GPIOStateSet |
| DIO:PORt:STATe? | Gets Digital Port State. Parameter passed is the DIO number whose State needs to be checked. | DIO:PORt:STATe? 0 | SCPI_GPIOStateGet |
| DIO:PORt:ENAble | Enables Digital Port. This command should be used everytime a new DIO needs to be used, before using commands like DIO:PORt:DIRection, and DIO:PORt:STATe. The parameter passed should be '1' to Enable the DIO port. | DIO:PORt:ENAble 1 | SCPI_GPIOEnableSet |
| DIO:PORt:ENAble? | Gets Digital Port Enabled State. | DIO:PORt:ENAble? | SCPI_GPIOEnableGet |

### DIO Input-Capture Measurements

Hardware frequency / period / pulse-width / duty measurement on a DIO input, via the PIC32 Input Capture peripheral (issue #666). The parameter is the DIO channel number (0–15); the channel must be an input-capture-reachable pin (a subset of the terminal pins — an unreachable pin is rejected with `-200 Execution error`). Errors go to the log, not the stream: on no/too-slow signal, FIFO overflow, or a non-measurable capture the command returns `-200 Execution error` and the reason is retrievable via `SYSTem:LOG?` (errors are never sent inline).

| SCPI Command | Description | Example | Firmware Callback |
| -- | -- | -- | -- |
| DIO:MEASure:FREQuency? | Measures the input frequency in Hz. First parameter is the DIO number; optional second parameter is the gate/measurement window in ms (default 100). Returns the averaged frequency over the captured edges. | DIO:MEASure:FREQuency? 5,200 | SCPI_DioMeasFrequency |
| DIO:MEASure:PERiod? | Measures the input period in microseconds. Parameter is the DIO number. | DIO:MEASure:PERiod? 5 | SCPI_DioMeasPeriod |
| DIO:MEASure:PWIDth? | Measures the pulse width in microseconds. First parameter is the DIO number; optional second parameter is the polarity to measure (0 = low pulse, 1 = high pulse; default 1). | DIO:MEASure:PWIDth? 5,1 | SCPI_DioMeasPulseWidth |
| DIO:MEASure:DUTY? | Measures the duty cycle in percent (high time / period × 100), averaged over complete cycles. Parameter is the DIO number. | DIO:MEASure:DUTY? 5 | SCPI_DioMeasDuty |

### DIO Edge Events (#667)

Hardware-timestamped edge capture on a DIO input, via the PIC32 external-interrupt units INT1–INT4 (issue #667, epic #664). Each armed pin raises a priority-3 ISR per edge, which stamps the transition from the streaming timebase (TMR6) and pushes it into a shared FIFO that holds up to **15** edges (a 16-slot ring that keeps one slot empty to tell full from empty). Because the stamp comes from the same clock the ADC samples use, an edge and a sample correlate by construction.

**TMR6 free-runs from boot**, so edge timestamps are valid and monotonic whether or not a stream is running — an idle edge simply has no samples to correlate against yet. The stamp is a 32-bit counter and **wraps**, so difference two stamps with unsigned arithmetic; the wrap period follows from the device-reported `timestamp_freq` (`SYSTem:SYSInfoPB?`).

**Reachable pins.** One pin may be active per INT unit, so at most **4 pins** can be armed at once:

| INT unit | reachable DIO |
|---|---|
| INT1 | 0, 11 |
| INT2 | 3, 12 |
| INT3 | 5, 7, 15 |
| INT4 | 2, 4, 6, 14 |

A pin outside this map, or a second pin on an already-used unit, is rejected with `-200 Execution error` (reason via `SYSTem:LOG?`). Arming and disarming are **rejected while streaming** (`-221`, the #1353 gate) — that would change PPS/ownership mid-session — but the reads (`DIO:EVENt:COUNt?`, `NEXT?`, `ENAble?`) stay allowed mid-stream: they are in the "allowed while streaming" table.

**Storm guard.** A pin producing more than 32 edges in a 1 ms window is **auto-muted** so an oscillating input cannot starve the CPU. A muted pin stays armed and reports its mode as a **negative** number (`-1`/`-2`/`-3`), which is how you distinguish "firmware muted this" from "the signal stopped" (mode > 0, count simply not advancing).

**The FIFO is a window, not the record.** It holds only the 15 most recent edges and drops oldest on overflow (the 16th unread edge already drops one); the per-pin `COUNt?` and the hardware totalizer are the lossless data. `NEXT?` reports a cumulative drop count so a gap is always visible rather than silent.

| SCPI Command | Description | Example | Firmware Callback |
| -- | -- | -- | -- |
| DIO:EVENt:ENAble | Arm or disarm edge capture on a DIO channel. First parameter is the DIO number (0–15); second is the mode: `0`=off, `1`=rising, `2`=falling, `3`=both. Rejected while streaming, on an unreachable pin, or when the pin's INT unit is already in use. | DIO:EVENt:ENAble 3,1 | SCPI_DioEventEnable |
| DIO:EVENt:ENAble? | Query the armed mode of a DIO channel. Returns `0` (off) or `1`/`2`/`3` (armed and live). A **negative** value (`-1`/`-2`/`-3`) means armed but auto-muted by the storm guard. | DIO:EVENt:ENAble? 3 | SCPI_DioEventEnableGet |
| DIO:EVENt:COUNt? | Cumulative edge count for a DIO channel, as a 64-bit value. Lossless — unlike the FIFO, this never drops. Returns `0` for a pin that is not an event source. | DIO:EVENt:COUNt? 3 | SCPI_DioEventCount |
| DIO:EVENt:NEXT? | Pop the oldest queued edge. Returns four values: `dio,timestamp,edge,dropped`. `edge` is the polarity of the captured transition; `dropped` is the cumulative count of FIFO drop-oldest losses, so a non-zero and growing value means you are not reading fast enough. When the FIFO is empty it returns `-1,0,0,<dropped>` — the `-1` is the empty sentinel, not a channel. | DIO:EVENt:NEXT? | SCPI_DioEventNext |

### DIO Pulse Totalizers (#667)

Hardware pulse counting on a DIO input using Timer8/Timer9 clocked directly from the pin (`TxCON.TCS=1`), so counting is done entirely in hardware and costs no CPU per pulse. The 16-bit hardware counter is extended in a rollover ISR to a 48-bit total, reported as a 64-bit value.

Two totalizer units exist, so at most **2 pins** can count at once:

| unit | reachable DIO |
|---|---|
| T8CK | 3, 12 |
| T9CK | 0, 11 |

As with edge events, arming and disarming are rejected while streaming (`-221`); the reads and `DIO:COUNter:CLEar` stay allowed mid-stream ("allowed while streaming" table; `CLEar` as a live-measurement clear).

| SCPI Command | Description | Example | Firmware Callback |
| -- | -- | -- | -- |
| DIO:COUNter:ENAble | Arm or disarm the hardware totalizer on a DIO channel. First parameter is the DIO number (0–15); second is `1` to enable, `0` to disable. Rejected on a pin that is not totalizer-reachable (use 0, 3, 11 or 12) and while streaming. | DIO:COUNter:ENAble 3,1 | SCPI_DioCounterEnable |
| DIO:COUNter:ENAble? | Whether a totalizer is armed on this channel. Returns a boolean. | DIO:COUNter:ENAble? 3 | SCPI_DioCounterEnableGet |
| DIO:COUNter? | Current accumulated pulse count for a DIO channel, as a 64-bit value. Returns `0` if no totalizer is armed on that pin. | DIO:COUNter? 3 | SCPI_DioCounterGet |
| DIO:COUNter:CLEar | Reset the totalizer for a DIO channel to zero. Returns `-200 Execution error` if no totalizer is armed on that pin. | DIO:COUNter:CLEar 3 | SCPI_DioCounterClear |


## DIO Debug Probe Commands

Lightweight framework for toggling or pulsing DIO pins from anywhere in the streaming pipeline to enable logic-analyzer timing analysis. While a probe is assigned to a DIO channel, that channel is owned exclusively — normal `DIO:PORt:STATe` / `DIO:PORt:DIRection` / PWM commands on an owned channel are rejected with `-200 Execution error`. Clearing a probe restores the user-configured state automatically.

Two probe classes:
- **Standard** probes 0–9 mapped 1:1 to DIO_0..DIO_9, permanently wired to streaming pipeline stages, controlled at runtime via these SCPI commands.
- **Ad-hoc** probes 10–15 mapped 1:1 to DIO_10..DIO_15, compile-time only (set bits in `DIO_PROBE_ENABLE_MASK` in `BoardConfig.h`).

Standard probe map — hardcoded call sites:

| Probe | Stage |
|-------|-------|
| 0 | Streaming timer ISR entry |
| 1 | ADC EOS ISR entry |
| 2 | Deferred task wake |
| 3 | Deferred task: alloc + channel loop + queue push |
| 4 | Deferred task: ADC + DIO trigger |
| 5 | ADC EOS task wake |
| 6 | ADC EOS task: result read loop |
| 7 | Encoder task wake |
| 8 | Encoder: encode call |
| 9 | Encoder: output write |

Modes:
- `OFF` — inert, no toggles
- `TOGGLE` — flip pin on each call (use for event rate / cadence capture)
- `PULSE` — drive HIGH on `PulseStart`, LOW on `PulseEnd` (use for duration capture)

| SCPI Command | Description | Example | Firmware Callback |
| -- | -- | -- | -- |
| SYSTem:DIOProbe:CLEar | **Diagnostic; present in release builds.** Release a standard probe, return the channel to normal DIO control. | SYSTem:DIOProbe:CLEar 0 | SCPI_DioProbeClear |
| SYSTem:DIOProbe:CLEar:ALL | **Diagnostic; present in release builds.** Release all 10 standard probes (ad-hoc probes are not affected). | SYSTem:DIOProbe:CLEar:ALL | SCPI_DioProbeClearAll |
| SYSTem:DIOProbe:PIPELine | **Diagnostic; present in release builds.** Set all 10 standard probes to the given mode in one call. Convenience for capturing the full pipeline. | SYSTem:DIOProbe:PIPELine TOGGLE | SCPI_DioProbePipeline |
| SYSTem:DIOProbe:LIST? | **Diagnostic; present in release builds.** Dump all 16 slots (10 standard + 6 ad-hoc) with channel, mode, and compile-time flag. | SYSTem:DIOProbe:LIST? | SCPI_DioProbeList |
| SYSTem:DIOProbe:MODE | **Diagnostic; present in release builds.** Assign a standard probe (0–9) to a mode (`OFF` / `TOGGLE` / `PULSE`). The probe id **is** the DIO channel for standard probes. Rejected with `-200` if the channel is already owned (for example by PWM). *(Renamed from the former `SYSTem:DIOProbe:ASSign`.)* | SYSTem:DIOProbe:MODE 0,TOGGLE | SCPI_DioProbeModeSet |
| SYSTem:DIOProbe:MODE? | **Diagnostic; present in release builds.** Query a probe's current mode. Works for standard (0–9) and ad-hoc (10–15) slots. Returns `OFF`, `TOGGLE`, or `PULSE`. *(Renamed from `SYSTem:DIOProbe:ASSign?`.)* | SYSTem:DIOProbe:MODE? 0 | SCPI_DioProbeModeGet |
| SYSTem:DIOProbe:ROUTe | **Diagnostic; present in release builds.** Route any probe slot (0–15) to an explicit DIO channel (0–15) with a mode, rather than the default 1:1 slot-to-channel mapping. Three parameters: probe id, channel, mode. Rejected with `-200` if PWM is active on the target channel or it is otherwise owned. | SYSTem:DIOProbe:ROUTe 12,7,PULSE | SCPI_DioProbeMap |

**Caps-only abbreviations**: `DIOProbe` abbreviates to `DIOP` (not `DIOPR`). `MODE` → `MODE`, `ROUTe` → `ROUT`, `CLEar` → `CLE`, `PIPELine` → `PIPEL`. E.g. `SYST:DIOP:MODE 0,TOGGLE`.

See `docs/PIPELINE_TIMING.md` in the firmware repo for captured timing measurements and per-stage CPU-budget tables.

## PWM Commands
| SCPI Command | Description | Example | Firmware Callback |
| -- | -- | -- | -- |
| PWM:CHannel:FREQuency | Sets the Frequency of a PWM channel (0,3,4,5,6,7) in Hz. All PWM channels share one timer, so this sets every channel. Below the floor reported as `min_freq_hz` in `CONF:CAP:JSON?` (6 Hz at 100 MHz) it is refused with `-222` and nothing changes (#902). The same holds for a frequency so high that the duty already set on one of the PWM channels does not fit (above about 1.6 MHz at the earliest): the stored values and the running output stay as they were, and `SYST:LOG?` names the channel (#1544). | PWM:CHannel:FREQuency 0,10000 | SCPI_PWMChannelFrequencySet |
| PWM:CHannel:FREQuency? | Gets the PWM frequencty in Hz. Parameter passed is the PWM channel number. | PWM:CHannel:FREQuency? 0 | SCPI_PWMChannelFrequencyGet |
| PWM:CHannel:DUTY | Sets the duty cycle of a PWM channel in percentage, 0 to 100. 0 keeps the pin low and 100 keeps it high. It can be set before or after the frequency; without a frequency it is stored and takes effect when one is set. A running output changes at the end of its current period. If the frequency is too high for the duty (above about 1.6 MHz at the earliest, for 1 % or 99 %), it is refused with `-222`: the stored duty and the running output stay as they were. A channel without PWM is refused with `-200` (#1544). | PWM:CHannel:DUTY 0,50 | SCPI_PWMChannelDUTYSet |
| PWM:CHannel:DUTY? | Gets the duty cycle of a PWM channel in percentage. Parameter passed is the PWM channel number. | PWM:CHannel:DUTY? 0 | SCPI_PWMChannelDUTYGet |
| PWM:CHannel:ENable| Enable PWM in a particular channel. This command should be used everytime a new PWM channel needs to be used, before using commands like PWM:CHannel:FREQuency, and PWM:CHannel:DUTY. `0,1` enables PWM in channel 0, `0,0` disables it. | PWM:CHannel:ENable 0,1<br>PWM:CHannel:ENable 0,0 | SCPI_PWMChannelEnableSet |
| PWM:CHannel:ENable? | Check if PWM is enabled in a channel. Parameter passed is the PWM channel number that needs to be checked. | PWM:CHannel:ENable? 0 | SCPI_PWMChannelEnableGet |

## SPI Commands (User SPI Master on DIO Terminal)

A general-purpose **SPI1 master** on the 16-pin user DIO terminal (issue #665, part of the digital-sensor epic #664), for driving SPI sensors / MCUs / SBCs.

**Pin roles:** **SCK is always DIO0** (fixed SCK1). **MOSI** may be DIO 2, 4, 5, 6, 7, 14, or 15 (SDO1 via PPS). **MISO** may be DIO 5, 7, or 15 (SDI1, PPS group 1). **CS** may be any free DIO (driven as an active-low software GPIO); DIO1 is ideal (no PPS functions). Pass `-1` for an unused MOSI/MISO/CS line. A pin cannot serve two roles, and DIO0 is reserved for SCK.

**Electrical:** outputs (SCK/MOSI/CS) swing at the terminal's +5V_D buffer rail (mind 3.3 V-only slaves). MISO returns through the terminal's 100K series read resistor (~1–2 µs RC), so full-duplex reads are bounded to roughly 100–500 kHz SCK regardless of the requested baud; write-only devices can clock faster (silicon max 42 MHz). Default suggestion 100 kHz.

**Ownership:** enabling SPI claims its pins through the DIO ownership registry — `DIO:PORt:*` writes and `PWM:CHannel:*` on a claimed pin return an execution error naming the owner (retrieve via `SYST:LOG?`); conversely, an active PWM on a needed pin blocks SPI enable.

| SCPI Command | Description | Example | Firmware Callback |
| -- | -- | -- | -- |
| SYSTem:COMMunicate:SPI:CONFig | Configure the SPI master: `SYST:COMM:SPI:CONF <mosiDio\|-1>,<misoDio\|-1>,<csDio\|-1>,<baudHz\|0=100kHz default>,<mode 0-3>[,<order 0=MSB\|1=LSB>]`. SCK is implicitly DIO0. Rejected while enabled. | SYST:COMM:SPI:CONF 2,5,1,100000,0<br>SYST:COMM:SPI:CONF 2,5,1,100000,0,1 | SCPI_SpiConfigSet |
| SYSTem:COMMunicate:SPI:CONFig? | Get the stored config + state as JSON: `{Sck,Mosi,Miso,Cs,Baud,Mode,LsbFirst,Enabled,ActualBaud}` (`-1` = unused line). | SYST:COMM:SPI:CONF? | SCPI_SpiConfigGet |
| SYSTem:COMMunicate:SPI:ENAble | Apply the config (claim pins, remap PPS, power SPI1, start) with `1`, or tear it down with `0`. | SYST:COMM:SPI:ENA 1 | SCPI_SpiEnableSet |
| SYSTem:COMMunicate:SPI:ENAble? | Query whether the SPI master is active (1/0). | SYST:COMM:SPI:ENA? | SCPI_SpiEnableGet |
| SYSTem:COMMunicate:SPI:TRANsfer? | Full-duplex transfer of a hex byte string (quoted). CS is asserted around the whole frame; returns the received MISO bytes as hex. With no slave, MISO reads `00` (180K pull-down). **Frame size:** up to **237 bytes per command** — the hex payload (2 chars/byte) plus the command framing and CRLF must fit the 512-byte SCPI input buffer, so a larger request is rejected (`INPUT_BUFFER_OVERRUN`, `-363`) before it runs. (Bench-measured: 237 B on the long command form, 243 on the abbreviated `SYST:COMM:SPI:TRAN?`; use 237 to be safe on both.) Split larger transfers across multiple commands (a normal SPI pattern); the underlying HAL scratch is 256 bytes. | SYST:COMM:SPI:TRAN? "9F00" | SCPI_SpiTransfer |

## UART Commands (User UART on DIO Terminal)

User async UART (#16, epic #664) on the 16-pin DIO terminal. The firmware auto-selects one of U1/U2/U3/U5/U6 from the requested RX/TX DIO pair (U4 is the debug UART). TX swings at the +5V_D buffer rail (mind 3.3 V-only devices); RX returns through the 100K terminal read path (~1–2 µs RC), so clean reception is bounded to roughly 100–250 kbit/s — **115200 is the validated default**. Reachable pairs: U1/U5 RX{5,7,15} TX{2,4,6,14}; U3 RX{2,4,6,14} TX{5,7,15}; U2 RX{3,12} TX{0,11}; U6 RX{0,11} TX{3,12}. Pins are claimed through the DIO ownership registry (DIO:PORt and streaming won't stomp them). **Phase 1: RX is polled** — READ? drains the hardware FIFO, so read promptly for bursts longer than the FIFO (an interrupt-fed RX ring is a follow-up); 8-bit data only.

| Command | Description | Example | Callback |
| -- | -- | -- | -- |
| SYSTem:COMMunicate:UART:CONFig | Configure: `SYST:COMM:UART:CONF <rxDio\|-1>,<txDio\|-1>,<baud>[,<data 8>,<parity 0=N\|1=E\|2=O>,<stop 1\|2>]`. -1 = unused direction. Baud rounds to the nearest achievable rate. Rejected while enabled. | SYST:COMM:UART:CONF 5,2,115200<br>SYST:COMM:UART:CONF 5,2,115200,8,1,2 | SCPI_UartConfigSet |
| SYSTem:COMMunicate:UART:CONFig? | Stored config + state as JSON: `{Rx,Tx,Baud,Data,Parity,Stop,RxInv,TxInv,Enabled,ActualBaud}` (`-1` = unused line). | SYST:COMM:UART:CONF? | SCPI_UartConfigGet |
| SYSTem:COMMunicate:UART:ENAble | Apply the config (claim pins, remap PPS, power the UART, start) with `1`, or tear it down with `0`. | SYST:COMM:UART:ENA 1 | SCPI_UartEnableSet |
| SYSTem:COMMunicate:UART:ENAble? | Query whether the UART is active (1/0). | SYST:COMM:UART:ENA? | SCPI_UartEnableGet |
| SYSTem:COMMunicate:UART:INVert | Set RX/TX idle inversion: `<rx 0\|1>,<tx 0\|1>` (RXINV / UTXINV — inverted-idle sensors, optical links). | SYST:COMM:UART:INV 1,0 | SCPI_UartInvertSet |
| SYSTem:COMMunicate:UART:INVert? | Query inversion as JSON `{RxInv,TxInv}`. | SYST:COMM:UART:INV? | SCPI_UartInvertGet |
| SYSTem:COMMunicate:UART:WRITe | Transmit a hex byte string (≤128 bytes; split larger frames). **Put the hex in quotes:** without them some values, such as `48656C6C6F`, are refused with `-101`. Blocking with timeout. | SYST:COMM:UART:WRIT "4154" | SCPI_UartWrite |
| SYSTem:COMMunicate:UART:READ? | Return up to `<maxN>` (≤256) pending RX bytes as hex (empty if none). | SYST:COMM:UART:READ? 64 | SCPI_UartRead |
| SYSTem:COMMunicate:UART:COUNt? | RX status as JSON `{Pending,Overflow}` (Pending ≥1 if a byte is ready; Overflow counts FIFO/OERR overruns). | SYST:COMM:UART:COUN? | SCPI_UartCount |

## I2C Commands (User I2C on DIO Terminal)

User I2C master (#15, epic #664) via the on-board **PCA9516A 5-channel hub** on PIC **I2C2** (SDA2=RA3, SCL2=RA2). The hub is a transparent repeater — **it has no I2C address**; its two stuffed segments are switched by GPIO enables, not by I2C. **Segment 1**: SCL→DIO10, SDA→DIO11 (on by default); **Segment 2**: SCL→DIO8, SDA→DIO9. Enabling a segment claims its two DIO channels through the ownership registry (set to input so the open-drain hub drives the terminal) — `DIO:PORt`/PWM on a claimed pin is rejected and names I2C. All enabled segments + the upstream form **one logical bus / one address space**. Bus levels are 3.3 V. Frequencies ≥400 kHz are rejected (erratum #37); a combined write+read is capped at 500 B (erratum #6). Transfers are polled from SCPI context (yield during long waits) and bounded — a stuck bus times out and self-recovers (9 SCL pulses + STOP); a plain NACK does not.

| Command | Description | Example | Callback |
| -- | -- | -- | -- |
| SYSTem:COMMunicate:I2C:ENAble | Master on/off: `1` powers I2C2 (ungates PMD, verifies the module clocked), claims the enabled segments' DIO pairs, and raises their hub enables; `0` tears it down. | SYST:COMM:I2C:ENA 1 | SCPI_I2cEnableSet |
| SYSTem:COMMunicate:I2C:ENAble? | Query whether the master is active (1/0). | SYST:COMM:I2C:ENA? | SCPI_I2cEnableGet |
| SYSTem:COMMunicate:I2C:SEGment | Enable/disable a hub segment: `<1\|2>,<0\|1>` (drives EN1=RH14 / EN2=RA14; claims/releases that DIO pair live when the master is on). Default seg1=on, seg2=off. | SYST:COMM:I2C:SEG 2,1 | SCPI_I2cSegmentSet |
| SYSTem:COMMunicate:I2C:SEGment? | Query a segment's enabled state (1/0): `<1\|2>`. | SYST:COMM:I2C:SEG? 1 | SCPI_I2cSegmentGet |
| SYSTem:COMMunicate:I2C:FREQuency | Set the bus frequency in Hz (default 100000; ≥400000 rejected — erratum #37). BRG is rounded so the actual rate never exceeds the request. | SYST:COMM:I2C:FREQ 100000 | SCPI_I2cFreqSet |
| SYSTem:COMMunicate:I2C:FREQuency? | Frequency as JSON `{Freq,ActualFreq}` (requested vs BRG-rounded actual). | SYST:COMM:I2C:FREQ? | SCPI_I2cFreqGet |
| SYSTem:COMMunicate:I2C:SCAN? | 7-bit address sweep (0x08–0x77); returns a comma list of ACKing addresses (empty if none). The addresses come back as `0x48`, but `SYSTem:COMMunicate:I2C:TRANsfer?` wants `72` or `#H48`. Diagnostic — issue off the streaming path. | SYST:COMM:I2C:SCAN? | SCPI_I2cScan |
| SYSTem:COMMunicate:I2C:TRANsfer? | Combined transfer to a 7-bit address: `<addr>,<hexWrite>,<nRead>`. `<addr>` is decimal, or hex written as `#H48`; `0x48` is refused with `-101`. Writes the hex bytes, then (if nRead>0) a repeated-START read; `""` write = pure read, nRead=0 = pure write. Returns the read bytes as hex. | SYST:COMM:I2C:TRAN? 72,"00",2 | SCPI_I2cTransfer |

## Clock Commands (User Clock Outputs on DIO Terminal)

Programmable reference-clock outputs (#668, epic #664) using the PIC's three PPS-reachable **REFCLKO** units, so a downstream sensor board / MCU can be fed a programmable clock (or a clock-out pin can loop into an input-capture pin as a self-validating timing rig). One REFCLKO unit serves a whole PPS pin-group, so a given DIO maps to exactly one unit and only **one pin per group** can output a clock at a time:

- **REFCLKO4** → DIO 5 / 7 / 15
- **REFCLKO1** → DIO 2 / 4 / 6 / 14
- **REFCLKO3** → DIO 3 / 12
- DIO 0/1/8/9/10/11/13 are **not** clock-capable (use PWM there).

Source is **POSC (24 MHz)** — SYSCLK/SPLL are illegal reference sources (erratum #1, DS80000663) and are never offered. The 15-bit RODIV + 9-bit fractional ROTRIM divider gives `Fout = Fsrc / (2 × (RODIV + ROTRIM/512))`, or Fsrc passthrough at RODIV=0. **Achievable set:** 24 MHz (passthrough) and ~366 Hz … 12 MHz; the (12 MHz, 24 MHz) span is unreachable (smallest non-passthrough divisor is /2) and requests there clamp to 12 MHz. The divider quantizes, so read the **achieved (quantized) Hz** back with `DIO:CLOCk?` after enabling. Output swings at the +5V_D buffer rail (needs `SYST:POWer:STATe 1`). Enabling a clock claims its DIO pin through the ownership registry — `DIO:PORt`/PWM on a claimed pin is rejected and names **Clock** (retrieve via `SYST:LOG?`). Reconfiguring a unit while it is enabled is rejected — disable first.

| Command | Description | Example | Callback |
| -- | -- | -- | -- |
| DIO:CLOCk:CONFig | Configure a REFCLKO output on a clock-capable DIO: `<dio>,<hz>`. Picks the pin's unit and computes RODIV/ROTRIM. Silent setter (does not touch hardware until ENAble; read the achieved Hz back with `DIO:CLOCk?` once enabled). Rejects non-clock pins and out-of-range Hz (366 … 24 000 000), and rejects reconfiguring a unit that is currently enabled. | DIO:CLOCk:CONFig 12,100000 | SCPI_DioClockConfig |
| DIO:CLOCk:ENAble | Start/stop the clock: `<dio>,<0\|1>`. `1` claims the pin, starts the reference (verifies it clocked), routes PPS, and drives the terminal buffer; `0` unroutes, stops, releases the pin. | DIO:CLOCk:ENAble 12,1 | SCPI_DioClockEnable |
| DIO:CLOCk? | Achieved output frequency on a DIO in Hz while enabled (**0 = off**). | DIO:CLOCk? 12 | SCPI_DioClockGet |

## WiFi Commands

> **Note:** Commands marked **Requires WiFi powered** return `SCPI_ERROR_EXECUTION_ERROR` when WiFi is disabled (STANDBY mode). Configuration SET commands and queries for settings (SSID?, NETType?, SECurity?) work in any power state. ⚠ `NETType? 1` is an exception in substance rather than in availability: it is always answered, but it reports the ACTIVE mode, which is `0` whenever the board is not `POWERED_UP` / `POWERED_UP_EXT_DOWN`. Read `NETType?` (or `NETType? 0`) for the configured setting, which is power-independent. In STA mode with DHCP, `ADDRess?`, `MASK?`, and `GATEway?` return DHCP-assigned values; use the `CONFigure:` variants to read user-configured values.

| SCPI Command | Description | Example | Firmware Callback |
| -- | -- | -- | -- |
| SYSTem:COMMunicate:LAN:ENAbled? | Get WiFi enabled status (0=disabled, 1=enabled) | SYSTem:COMMunicate:LAN:ENAbled? | SCPI_LANEnabledGet |
| SYSTem:COMMunicate:LAN:ENAbled | Enable or disable WiFi (0=disable, 1=enable) | SYSTem:COMMunicate:LAN:ENAbled 1 | SCPI_LANEnabledSet |
| SYSTem:COMMunicate:LAN:NETType? `[<which>]` | Get the network mode. Optional `<which>` selects WHICH mode: **0 = staged** (the configured setting; the default when the argument is absent) or **1 = active** (what the radio is actually doing now). Staged returns 1 = NETWORK_TYPE_INFRASTRUCTURE or 4 = NETWORK_TYPE_SOFT_AP. **Active may also return 0, meaning no mode is up** -- the board is not powered up, or the WiFi module is down or mid-reset. Any other `<which>` is rejected with `-224 Illegal parameter value`; a non-numeric `<which>` is rejected with `-104 Data type error`. Neither rejection returns a value. | SYSTem:COMMunicate:LAN:NETType? 1 | SCPI_LANNetModeGet |
| SYSTem:COMMunicate:LAN:NETType | Set network type: 1 = Infrastructure (connect to router) <br>4 = Soft AP (device creates access point). 0 is invalid and is rejected; the previous mode is left in place. | SYSTem:COMMunicate:LAN:NETType 1 | SCPI_LANNetModeSet |
| SYSTem:COMMunicate:LAN:ADDRess? | Get actual IP address (DHCP-assigned in STA mode). **Requires WiFi powered.** | SYSTem:COMMunicate:LAN:ADDRess? | SCPI_LANAddrGet |
| SYSTem:COMMunicate:LAN:ADDRess | Set device IP address | SYSTem:COMMunicate:LAN:ADDRess "192.168.1.100" | SCPI_LANAddrSet |
| SYSTem:COMMunicate:LAN:CONFigure:ADDRess? | Get configured (pre-DHCP) IP address | SYSTem:COMMunicate:LAN:CONF:ADDR? | SCPI_LANConfAddrGet |
| SYSTem:COMMunicate:LAN:MASK? | Get actual subnet mask (DHCP-assigned in STA mode). **Requires WiFi powered.** | SYSTem:COMMunicate:LAN:MASK? | SCPI_LANMaskGet |
| SYSTem:COMMunicate:LAN:MASK | Set subnet mask | SYSTem:COMMunicate:LAN:MASK "255.255.255.0" | SCPI_LANMaskSet |
| SYSTem:COMMunicate:LAN:CONFigure:MASK? | Get configured (pre-DHCP) subnet mask | SYSTem:COMMunicate:LAN:CONF:MASK? | SCPI_LANConfMaskGet |
| SYSTem:COMMunicate:LAN:GATEway? | Get actual gateway IP (DHCP-assigned in STA mode). **Requires WiFi powered.** | SYSTem:COMMunicate:LAN:GATEway? | SCPI_LANGatewayGet |
| SYSTem:COMMunicate:LAN:GATEway | Set gateway IP address | SYSTem:COMMunicate:LAN:GATEway "192.168.1.1" | SCPI_LANGatewaySet |
| SYSTem:COMMunicate:LAN:CONFigure:GATEway? | Get configured (pre-DHCP) gateway IP | SYSTem:COMMunicate:LAN:CONF:GATE? | SCPI_LANConfGatewayGet | 
| SYSTem:COMMunicate:LAN:IPV6? | **NOT IMPLEMENTED — returns `-113 Undefined header`.** IPv6 is not implemented. (Original description: Get IPv6 support status (not implemented)) | - | SCPI_NotImplemented |
| SYSTem:COMMunicate:LAN:IPV6 | **NOT IMPLEMENTED — returns `-113 Undefined header`.** IPv6 is not implemented. (Original description: Set IPv6 support (not implemented)) | - | SCPI_NotImplemented |
| SYSTem:COMMunicate:LAN:DNS1? | **NOT IMPLEMENTED.** The getter is not registered at all, so it returns `-113 Undefined header` — unlike the setter below, which is registered against a placeholder callback. | - | (not registered) |
| SYSTem:COMMunicate:LAN:DNS1 | **NOT IMPLEMENTED.** Registered, but bound to the placeholder callback: it answers `-200 Execution error` and logs `... registered but not implemented` (`SYSTem:LOG?`), where the unregistered getter answers `-113`. | - | SCPI_NotImplemented |
| SYSTem:COMMunicate:LAN:DNS2? | Get secondary DNS server (not implemented: answers `-200 Execution error`, reason in `SYSTem:LOG?`) | - | SCPI_NotImplemented | 
| SYSTem:COMMunicate:LAN:DNS2 | Set secondary DNS server (not implemented: answers `-200 Execution error`, reason in `SYSTem:LOG?`) | - | SCPI_NotImplemented | 
| SYSTem:COMMunicate:LAN:MAC? | Get device MAC address. **Requires WiFi powered.** | SYSTem:COMMunicate:LAN:MAC? | SCPI_LANMacGet | 
| SYSTem:COMMunicate:LAN:MAC | Set custom MAC address (not implemented: answers `-200 Execution error`, reason in `SYSTem:LOG?`) | - | SCPI_NotImplemented | 
| SYSTem:COMMunicate:LAN:CONnected? | Get the WiFi link state as a bare mnemonic — one of `INIT`, `INITFAULT`, `NOLINK`, `APIDLE`, `CONNECTED`. Distinguishes a WINC stuck at INIT from a soft-AP that is up and beaconing, which no other query could ([#951](https://github.com/daqifi/daqifi-nyquist-firmware/issues/951)). See [CONnected? Response Values](#systemcommunicatelanconnected-response-values) for the per-value contract. **Requires WiFi powered** — returns `-200` when WiFi is disabled or deinitialised, like every other LAN getter, except during a failed-init episode, when it answers `INITFAULT` ([#1602](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1602)). | SYSTem:COMMunicate:LAN:CONnected? | SCPI_LANConnectedGet |
| SYSTem:COMMunicate:LAN:HOST? | Get device hostname (returns runtime hostname with MAC suffix, e.g. "DAQiFi-95A7") | SYSTem:COMMunicate:LAN:HOST? | SCPI_LANHostnameGet |
| SYSTem:COMMunicate:LAN:HOST | Set device hostname (not implemented: answers `-200 Execution error`, reason in `SYSTem:LOG?`) | - | SCPI_NotImplemented | 
| SYSTem:COMMunicate:LAN:SSID? | Get WiFi SSID. Returns an empty string (`""`) while the SSID is the bare default `DAQiFi` and its MAC suffix has not been applied yet — e.g. the first ~1–3 s after boot, or while WiFi is unpowered (STANDBY) — because the device never broadcasts the unsuffixed name (#1266). SYSInfoPB field 58 (`ssid`) follows the same rule. | SYSTem:COMMunicate:LAN:SSID? | SCPI_LANSsidGet |
| SYSTem:COMMunicate:LAN:SSID | Set WiFi SSID to connect to (1–32 characters, staged in the runtime settings until `APPLY`/`SAVE`). Takes exactly one quoted string: a second parameter (`SSID "lab","x"`) is refused with `-108` and stages nothing (#1395; before, the first value was staged and then `-108` raised). An empty or over-32-character value stages nothing. | SYSTem:COMMunicate:LAN:SSID "MyNetwork" | SCPI_LANSsidSet |
| SYSTem:COMMunicate:LAN:SSIDSTR? | Get WiFi signal strength (RSSI %). **Requires WiFi powered.** | SYSTem:COMMunicate:LAN:SSIDSTR? | SCPI_LANSsidStrengthGet |
| SYSTem:COMMunicate:LAN:AvSSIDScan | **NOT IMPLEMENTED — returns `-113 Undefined header`.** AP scanning is not implemented. (Original description: Scan for available WiFi networks (not implemented)) | - | SCPI_NotImplemented |
| SYSTem:COMMunicate:LAN:AvSSID? | **NOT IMPLEMENTED — returns `-113 Undefined header`.** AP scanning is not implemented. (Original description: Get list of available WiFi networks from scan (not implemented)) | - | SCPI_NotImplemented | 
| SYSTem:COMMunicate:LAN:SECurity? | Get security type: 0 = OPEN, 3 = WPA_AUTO_WITH_PASS_PHRASE<br>(Other options deprecated or not implemented) | SYSTem:COMMunicate:LAN:SECurity? | SCPI_LANSecurityGet | 
| SYSTem:COMMunicate:LAN:SECurity | Set security type: 0 = OPEN, 3 = WPA/WPA2 | SYSTem:COMMunicate:LAN:SECurity 3 | SCPI_LANSecuritySet | 
| SYSTem:COMMunicate:LAN:PASs | Set WiFi password/passphrase, staged in the runtime settings until `APPLY`/`SAVE`. Requires `SECurity 3` (WPA) to be set first; on an open network it is refused. Accepts an 8–63 character passphrase, or exactly 64 hex digits (a raw PSK). Refused with `-224`, staging nothing (#1395): 1–7 characters, and 64 characters that are not all hex. A second parameter (`PASs "a","b"`) is refused with `-108` and stages nothing. An empty or over-64-character value stages nothing (as before). Read the staged key back with `PASSCHECK?`. | SYSTem:COMMunicate:LAN:PASs "MyPassword123" | SCPI_LANPasskeySet | 
| SYSTem:COMMunicate:LAN:PASSCHECK? | Check if given password matches stored password (returns 1 if match, 0 if not) | SYSTem:COMMunicate:LAN:PASSCHECK? "MyPassword123" | SCPI_LANPasskeyGet | 
| SYSTem:COMMunicate:LAN:BSSID? | Get the BSSID (MAC) of the associated AP as `XX:XX:XX:XX:XX:XX`. **Requires an active STA association** (returns error -200 if not connected). Useful on multi-AP/mesh networks to see *which* radio the device joined. | SYSTem:COMMunicate:LAN:BSSID? | SCPI_LANBssidGet | 
| SYSTem:COMMunicate:LAN:DISPlay | Display network settings (not implemented: answers `-200 Execution error`, reason in `SYSTem:LOG?`) | - | SCPI_NotImplemented | 
| SYSTem:COMMunicate:LAN:APPLY | Apply WiFi settings to device (required for network changes to take effect). **After APPLY the WiFi module re-initializes, associates with the AP (STA mode) or starts the AP (AP mode), and brings the TCP server back up. Allow up to 20 s for the TCP server on port 9760 to accept connections; `SYST:COMM:LAN:ADDR?` may return the DHCP-assigned IP before TCP is actually listening.** **Optional argument:** `SYST:COMM:LAN:APPLY 1` applies the settings first, then also saves them to NVM, as `SAVE` would; without it, or with `0`, they are lost at the next reboot. If only the save fails, the command still succeeds and the new settings are in use; the failure is reported as `-200` by `SYST:ERR?`, so check it after `APPLY 1`. APPLY is a *soft restart* — see WiFi Command Notes for hardware reset (`HRESet`). | SYSTem:COMMunicate:LAN:APPLY<br>SYSTem:COMMunicate:LAN:APPLY 1 | SCPI_LANSettingsApply |
| SYSTem:COMMunicate:LAN:HRESet | Hardware-reset the WINC1500 chip via the GPIO reset path (DEINIT → CHIP_EN/RESET_N toggle → INIT). Originally validated as a recovery primitive for wedged outbound TCP stack (#383, 2026-04-28). **Throughput recovery is stochastic, not reliable.** Larger-n testing (2026-05-18, #476): n=49 trials @ 5 s settle after ADDR → 47 % CLEAN (Wilson 95 % CI [33 %, 61 %]); n=15 @ 20 s settle → 67 % CLEAN (CI [42 %, 85 %], CIs overlap). When DEGRADED, `WifiDroppedBytes` jumps to 17–53 KB — bimodal failure mode. The earlier "5/5 reliable" result was selection bias from a small sample. Additionally, ~50 rapid back-to-back HRESets can wedge USB CDC entirely, requiring reflash to recover. Use case: still useful as a one-shot recovery attempt for `#383`-style wedges; **do not rely on it** for repeatable throughput recovery cadence. Returns immediately; full recovery (chip reset + STA reassoc + DHCP) takes ~6 s. Poll `LAN:ADDR?` until non-`192.168.1.1` to confirm DHCP. Mechanically equivalent to `POW:STAT 0/1` (both run `nm_reset()`); neither cuts WINC Vcc on a USB-powered bench. **Refused with `-200` while WiFi is off by request** (after `LAN:POWer 0`, or while WiFi is disabled by `ENAbled 0` + `APPLY` or by standby) so that it can never bring WiFi back against an explicit power-off; firmware before [PR #1259](https://github.com/daqifi/daqifi-nyquist-firmware/pull/1259) re-enabled WiFi instead. | SYSTem:COMMunicate:LAN:HRESet | SCPI_LANHardReset |
| SYSTem:COMMunicate:LAN:LOAD | Load WiFi settings from NVM into the staged settings; the running WiFi does not change until `APPLY`. **Optional argument:** `SYST:COMM:LAN:LOAD 1` also applies them at once. | SYSTem:COMMunicate:LAN:LOAD<br>SYSTem:COMMunicate:LAN:LOAD 1 | SCPI_LANSettingsLoad | 
| SYSTem:COMMunicate:LAN:SAVE | Save current WiFi settings to NVM (allow settings to persist after power-off) | SYSTem:COMMunicate:LAN:SAVE | SCPI_LANSettingsSave | 
| SYSTem:COMMunicate:LAN:IDLEtimeout | Set the TCP console (:9760) idle timeout in **seconds** (0 = off, max 86400 = 24 h; default 300). A connected client with no RX **or** TX for this long is closed — the connect-and-never-send guard (#663). A streaming client is continuously TX-active, so it is never idle and is never torn down. Runtime-only (resets to 300 on reboot). Out-of-range values return `-224`. | SYSTem:COMMunicate:LAN:IDLEtimeout 300 | SCPI_LANIdleTimeoutSet |
| SYSTem:COMMunicate:LAN:IDLEtimeout? | Get the TCP console idle timeout in seconds (0 = disabled) | SYSTem:COMMunicate:LAN:IDLEtimeout? | SCPI_LANIdleTimeoutGet |
| SYSTem:COMMunicate:LAN:FACRESET | Load factory default WiFi settings (SSID="DAQiFi", Open security, etc.) into the staged settings; the running WiFi does not change until `APPLY`, and NVM does not change until `SAVE`. **Optional argument:** `SYST:COMM:LAN:FACRESET 1` also applies them at once. | SYSTem:COMMunicate:LAN:FACRESET<br>SYSTem:COMMunicate:LAN:FACRESET 1 | SCPI_LANSettingsFactoryLoad |
| SYSTem:COMMunicate:LAN:GETChipInfo? | Get WiFi module chip information as JSON: ChipId, firmware version, and build date | SYSTem:COMMunicate:LAN:GETChipInfo? | SCPI_LANGetChipInfo |
| SYSTem:COMMunicate:LAN:MDNS? | Get mDNS/DNS-SD responder diagnostics as JSON (#58). Reports whether the responder is still receiving/answering queries and how often the self-heal re-opened a deaf socket — answerable on-device, independent of host mDNS tooling. Fields: `Active` (owns a socket), `RecvArmed` (a recvfrom is outstanding; 0 = deaf), `Rx`/`Match`/`Resp` (datagrams received / matched our service / answered, since STA connect), `ArmFail` (recvfrom re-arm failures = the wedge signal), `Heal` (self-heal socket re-opens), `LastArmRc` (rc of the last re-arm), `Instance`/`Host` (advertised names). STA mode only. | SYSTem:COMMunicate:LAN:MDNS? | SCPI_LANMdnsDiagGet |
| SYSTem:COMMUnicate:LAN:FWUpdate | Sets the serial interface to transparent mode for WiFi radio WiFi module firmware updates, bypassing the SCPI interface.<br><br>**Command Sequence to enter WINC FW update mode:**<br>1. SYSTem:POWer:STATe 1 <br>2. SYSTem:COMMUnicate:LAN:FWUpdate <br>3. SYSTem:COMMUnicate:LAN:APPLY <br><br>**Now, flash using the MCHP winc_flash_tool.cmd**<br><br>**Command Sequence to exit WINC FW update mode:**<br>1. SYSTem:USB:TRANSparent:MODE 0<br>2. SYSTem:COMMunicate:LAN:ENabled 1<br>3. SYSTem:COMMUnicate:LAN:APPLY<br><br>**Note:** This uses the same transparent mode functionality as SYSTem:USB:TRANSparent:MODE | | SCPI_LANFwUpdate |
| SYSTem:COMMunicate:LAN:HIDden | In AP mode, hide (`1`) or broadcast (`0`) the SSID. Values other than 0/1 are rejected with `-224`. Takes effect on the next `APPLy`; persist with `SAVE`. | SYSTem:COMMunicate:LAN:HIDden 1 | SCPI_LANHiddenSet |
| SYSTem:COMMunicate:LAN:HIDden? | Query the SSID-hidden flag (`0`/`1`). | SYSTem:COMMunicate:LAN:HIDden? | SCPI_LANHiddenGet |
| SYSTem:COMMunicate:LAN:POWer | Power the WiFi module off (`0`) or on (`1`). Returns `-200 Execution error` if the WiFi manager is not ready. Useful to drop the radio without changing the stored configuration. | SYSTem:COMMunicate:LAN:POWer 0 | SCPI_LANPowerSet |
| SYSTem:COMMunicate:LAN:POWer? | Query WiFi module power (`0` = powered off, `1` = on). | SYSTem:COMMunicate:LAN:POWer? | SCPI_LANPowerGet |
| SYSTem:COMMunicate:LAN:PSave | Enable (`1`) or disable (`0`) WINC power-save mode. Values other than 0/1 are rejected with `-224`. Each time the module leaves power save for full power (in STA mode with an address, whatever caused it: a TCP client connecting, a WiFi stream or an iperf run starting), the board sends one 1-byte UDP datagram to `255.255.255.255` port 9 (discard), so the AP delivers traffic held for it at once (#1407). | SYSTem:COMMunicate:LAN:PSave 1 | SCPI_LANPowerSaveSet |
| SYSTem:COMMunicate:LAN:PSave? | Query power save. Returns **two** values: enabled (`0`/`1`) and the current power-save mode. | SYSTem:COMMunicate:LAN:PSave? | SCPI_LANPowerSaveGet |

### SYSTem:COMMunicate:LAN:CONnected? Response Values

`CONnected?` returns a **bare mnemonic** (IEEE 488.2 character-data response —
unquoted, like `ADDRess?`). **Compare it whole, never by prefix:** `INIT` and
`INITFAULT` share a prefix and mean opposite things.

It is a strict refinement of the firmware's internal 3-value WiFi status: it
splits the one "not connected" bucket that used to collapse *"the WINC never
finished bring-up"* onto *"the soft-AP is up and beaconing, just idle"*
([#951](https://github.com/daqifi/daqifi-nyquist-firmware/issues/951)).

| Reply | Meaning | Self-clears? |
|---|---|---|
| `INIT` | WINC bring-up is in progress and the driver reports no error. Normal for the first couple of seconds after power-up or `APPLY`. | Yes — poll again |
| `INITFAULT` | The WINC answers SPI but its full init never completed. Since [#1602](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1602) the firmware resets the WINC and retries on its own, the delay doubling from 2 s to 60 s. This query keeps answering `INITFAULT` through the whole episode, backoff included (including where the link state would otherwise read as `NOLINK` or WiFi off), and `INIT` while a retry's init runs. The other LAN getters answer `-200` during a reset, because the reset holds WiFi off. `WincInitFaultResets` in `SYSTem:STReam:STATS?` counts the resets. | Only if a retry succeeds. A module that never initialises (blank or mismatched WINC firmware) keeps failing: reflash it (a `LAN:FWUpdate` request ends the episode and stops the resets, so its `APPLY` takes the rescue path). Resets run only while WiFi is enabled: an `APPLY` does not recover an init fault that latched while WiFi was disabled; `LAN:POWer 0`/`1`, standby, `HRESet` or a reboot do ([#1609](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1609)) |
| `NOLINK` | Radio is up but there is no link: a STA that has not associated yet, or an AP whose start has not (or will never) completed. | Depends — a STA usually associates within a few seconds |
| `APIDLE` | The soft-AP is up and **beaconing** with nobody on it — no station associated and no TCP client. This is the value that says "the module is live" without needing a peer. | n/a — steady state |
| `CONNECTED` | A peer is attached: a STA association to an AP, **or** a station associated to our soft-AP. A connected TCP client (port 9760) also reaches this. Identical to what the device reports internally as "WiFi connected". | n/a — steady state |

> **`APIDLE` and `CONNECTED` are not split on "has a TCP client", and cannot be.**
> An earlier revision of this page said `CONNECTED` in AP mode required a TCP
> client. It does not: a station that merely *associates* to the soft-AP raises
> the same internal flag a STA association does, and the link-state decision
> tests that flag first — so `APIDLE` is unreachable while any station is
> associated, TCP session or not. Splitting them on TCP would mean reordering
> that test, which would also flip the device's internal 3-value status to
> "disconnected" for the same case and reach consumers well outside this query
> (an `IPERF` client start refuses unless the status is exactly connected, and a
> WiFi streaming session would begin its transport-down grace timer and
> auto-stop). Treat `CONNECTED` as "a peer is attached".

WiFi disabled or deinitialised is **not** a reply value: the shared LAN-getter
readiness gate refuses the query with `-200` first, the same as `ADDRess?`,
`MASK?`, `MAC?` and `BSSID?`.

**Readiness check for tests.** `LAN:ADDRess?` not refusing is *not* proof the
module is live — a board stuck at INIT passes it, because the readiness gate
only refuses the disabled/deinitialised case. Use `CONnected?` and require
`APIDLE` or `CONNECTED` instead.

### WiFi Command Notes

- The device creates an open WiFi access point by default with SSID "DAQiFi"
- WiFi must be enabled (`ENAbled 1`) and applied (`APPLY`) for changes to take effect
- Settings must be saved (`SAVE`) to persist across power cycles
- The device must be in POWERED_UP state (power state 1) for WiFi to operate
- **Post-APPLY timing:** the WiFi module takes time to re-initialize, associate/start, obtain DHCP, and reopen the TCP server on port 9760. Allow up to **~20 s** before attempting a client TCP connection — pinging may succeed earlier than TCP accepts, and `ADDR?` may report the DHCP IP before the TCP server is actually listening. A handy readiness pattern: after `APPLY`, poll `ADDR?` until it returns a non-default IP, then attempt `connect(ip, 9760)` with a short retry loop.
- **APPLY is a soft restart, NOT a hardware reset.** Internally `APPLY` triggers `WIFI_MANAGER_EVENT_REINIT` which the state machine handles by `BSSDisconnect` + reconnect with new settings — it explicitly **avoids** `WDRV_WINC_Deinitialize` (Microchip driver bug: leaves the chip in permanent reset; see `wifi_manager.c:867`). APPLY does not toggle the WINC's `CHIP_EN` / `RESET_N` GPIOs.
- **WINC hardware reset path:** use `SYST:COMM:LAN:HRESet`. Internally fires `WIFI_MANAGER_EVENT_DEINIT` → `WDRV_WINC_Close` → `WDRV_WINC_Deinitialize` → `wifi_manager_FixWincResetState()` (asserts `CHIP_EN`, deasserts `RESET_N` on the WINC GPIO pins) → 2 s settle → `WIFI_MANAGER_EVENT_INIT` to bring the chip back up cleanly. Validated 2026-04-28: recovers a wedged outbound TCP stack within ~25 s. Symptoms requiring this: ICMP ping still works but TCP `connect()` from MCU times out indefinitely. Returns immediately; poll `LAN:ADDR?` until non-`192.168.1.1` to confirm DHCP completed.
- **`*RST` now also resets the WINC.** From the v3.4.6+ firmware, the `*RST` handler fires `wifi_manager_Deinit()` before `RCON_SoftwareReset`, so the WINC chip GPIO reset and the PIC32 soft reset happen together — the user gets the expected "everything fresh" state. Earlier firmware left the WINC running with stale state across `*RST`.
- **Recovery hierarchy (least to most invasive):**
  1. `SYST:WIFI:IPERF:STOP` — clears iperf2 module's gCtx; rarely sufficient
  2. `LAN:APPLY` — soft restart; refreshes association but leaves WINC chip state untouched (does not recover wedge)
  3. `SYST:POWer:STATe 0` → `1` — cycles 10V rail; doesn't drive WINC reset GPIOs (does not recover wedge)
  4. **`SYST:COMM:LAN:HRESet`** — drives DEINIT → GPIO reset → INIT; recovers wedged TCP stack ✓ validated
  5. `*RST` — full PIC32 reset; on v3.4.6+ also drives WINC reset GPIO via the bundled `wifi_manager_Deinit` ✓
  6. Physical power cycle — last resort. Required only if even the GPIO reset doesn't recover (rare; see #384 for ongoing investigation).
- **Manual ENA 0 / APPLY / ENA 1 / APPLY recipe is NOT reliable.** Earlier wiki revisions described this as the recovery path. Empirical testing (2026-04-28) showed it sometimes works and sometimes doesn't, depending on what state the WiFi state machine is in. Use `LAN:HRESet` instead.

### Automatic SSID/Hostname MAC Suffix

When the SSID or hostname is the bare default "DAQiFi", the firmware automatically appends the last 4 hex digits of the device's MAC address to make each device distinguishable on the network (e.g. "DAQiFi-95A7"). This applies to:

- **AP SSID**: The broadcast network name visible to WiFi clients
- **DHCP hostname**: The device name reported to routers and network discovery tools (DHCP Option 12)

The suffix is applied on every WiFi init and reinit (including after `APPLY`), so factory resets and default values always get the suffix. User-customized values (anything other than bare "DAQiFi") are preserved without modification. The `HOST?` and `SSID?` queries return the suffixed values. Until the suffix has been applied (WiFi unpowered, or the first seconds after boot), `SSID?` and SYSInfoPB field 58 return empty rather than the bare default (#1266). Exceptions: `SYSTem:INFo?` prints the stored SSID and can still show the bare `DAQiFi` during start-up, and the host name (`HOST?`, the SYSInfoPB host name) is not covered. While WiFi is powered, the bare name can also be read back between setting it (`SSID "DAQiFi"`, or a bare `FACRESET`) and the `APPLY` that adds the suffix ([#1351](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1351)).

## iperf2 Commands

> [Quiescence rule](#quiescence-rule--no-queries-during-a-benchmarked-test) applies. Query `IPERF:STATs?` once *after* the run; firmware returns `last_stats` in IDLE.

| SCPI Command | Description | Example | Firmware Callback |
| -- | -- | -- | -- |
| SYSTem:WIFI:IPERF:TCPServer | **Diagnostic; present in release builds.** Start iperf2 TCP server. **Requires WiFi associated.** | SYSTem:WIFI:IPERF:TCPServer 5002 | SCPI_Iperf2_TcpServer |
| SYSTem:WIFI:IPERF:UDPServer | **Diagnostic; present in release builds.** Start iperf2 UDP server. | SYSTem:WIFI:IPERF:UDPServer 5002 | SCPI_Iperf2_UdpServer |
| SYSTem:WIFI:IPERF:TCPClient | **Diagnostic; present in release builds.** TCP client `<ip>`,`[port=5001]`,`[dur_s=10]`. IP must be quoted. | SYSTem:WIFI:IPERF:TCPClient "192.168.1.133",5002,12 | SCPI_Iperf2_TcpClient |
| SYSTem:WIFI:IPERF:UDPClient | **Diagnostic; present in release builds.** UDP client (also reports loss). | SYSTem:WIFI:IPERF:UDPClient "192.168.1.133",5002,10 | SCPI_Iperf2_UdpClient |
| SYSTem:WIFI:IPERF:TXBLast | **Diagnostic; present in release builds.** TX-blast TCP server `<port>`,`<dur_s>`. Pure raw-byte blasting from a static buffer — no iperf2 protocol overhead. PC connects with any TCP byte-counter (`nc`, `iperf -c` if you ignore the protocol noise, or a custom socket reader). Useful for separating "iperf2 protocol cost" from "WINC SPI staging ceiling." Duration is measured from peer accept, not bind. `<port>` 1–65535, `<dur_s>` 1–3600; a value outside either range is refused with `-222` (Data out of range) — before [#1506](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1506) a duration over 3600 answered `-200`. | SYSTem:WIFI:IPERF:TXBLast 5003,60 | SCPI_Iperf2_TxBlast |
| SYSTem:WIFI:IPERF:STOP | **Diagnostic; present in release builds.** Finalize stats and return to IDLE. | SYSTem:WIFI:IPERF:STOP | SCPI_Iperf2_Stop |
| SYSTem:WIFI:IPERF:STATs? | **Diagnostic; present in release builds.** End-of-test snapshot (in IDLE) or live counters (during run — don't poll). | SYSTem:WIFI:IPERF:STATs? | SCPI_Iperf2_Stats |
| SYSTem:WIFI:IPERF:DIAGnostics? | **Diagnostic; present in release builds.** Diagnostic dump for #399 investigations: current mode, listen/data socket fds, pending_tx, abort_pending, bytes_confirmed, last_send_rc, send_err_count, WINC state, plus a free-socket probe when idle. | SYSTem:WIFI:IPERF:DIAGnostics? | SCPI_Iperf2_Diag |
| SYSTem:WIFI:IPERF:AUTOReset | **Diagnostic; present in release builds.** Toggle auto-HRESet on session end (`0`=off, `1`=on, default `1`). When on, runs `wifi_manager_HardReset` after every iperf2 session — costs ~12 s WiFi reassociation but gives clean WINC state per session (#399 workaround). Set to `0` for back-to-back fast trials where reassoc overhead dominates measurement. The reset is skipped while WiFi is off by request (`LAN:POWer 0`, disabled, or standby), including a `POWer 0` that lands while the session is stopping ([PR #1259](https://github.com/daqifi/daqifi-nyquist-firmware/pull/1259)). | SYSTem:WIFI:IPERF:AUTOReset 0 | SCPI_Iperf2_SetAutoReset |
| SYSTem:WIFI:IPERF:AUTOReset? | **Diagnostic; present in release builds.** Query auto-HRESet state. | SYSTem:WIFI:IPERF:AUTOReset? | SCPI_Iperf2_GetAutoReset |
| SYSTem:WIFI:IPERF:MAXPending | **Diagnostic; present in release builds.** **Dormant debug knob**, default `0` (use compile-time IPERF2_MAX_PENDING_TX = 4). Set `0..4` to throttle the WINC HIF queue depth at runtime (N=3 ≈ 75% rate, N=2 ≈ 50%). Tested 2026-04-30 / 2026-05-01 against #399 sustained-rate decay — did not improve stability or throughput. Kept available for future investigations. | SYSTem:WIFI:IPERF:MAXPending 2 | SCPI_Iperf2_SetMaxPending |
| SYSTem:WIFI:IPERF:MAXPending? | **Diagnostic; present in release builds.** Query effective MAXPending (returns the override if set, else the compile-time default). | SYSTem:WIFI:IPERF:MAXPending? | SCPI_Iperf2_GetMaxPending |

### IPERF:STATs? Response Fields

| Field | Description |
|-------|-------------|
| Mode | 0=IDLE, 1=TCP svr, 2=TCP cli, 3=UDP svr, 4=UDP cli, 5=TX-blast (always 0 in IDLE) |
| Active / Completed | 1/0 in-test; 0/1 after completion |
| Bytes | uint64, transferred bytes (preserved in IDLE) |
| DurationMs | actual elapsed at end-of-test (preserved in IDLE) |
| KBps | `Bytes × 1000 / DurationMs / 1024` |
| UdpTotalPkt / UdpLostPkt / UdpOutOfOrder | UDP only |

### IPERF:DIAGnostics? Response Fields

| Field | Description |
|-------|-------------|
| Mode | Same encoding as `STATs? Mode` |
| DataSock / ListenSock | Current socket fds (`-1` if not allocated) |
| PendingTx | TX in flight, bounded by `IPERF2_MAX_PENDING_TX` (default 4) or `MAXPending` override |
| AbortPending | `1` if a deferred abort was scheduled in callback context (cleared by `Iperf2_Tasks`) |
| BytesConfirmed | Cumulative bytes the WINC SOCKET_MSG_SEND callback has acknowledged this session |
| LastSendRc / SendErrCount | Sticky tracking of `m2m_send` failures (reset on `Iperf2_Initialize`, not by `ResetContext`) |
| WincState | `wifi_manager` state machine value (see `WIFI_STATE` enum) |
| FreeTcpSockets / FreeUdpSockets | Probed at IDLE only — opens then closes a throwaway socket of each type to verify WINC pool isn't exhausted (#399 hypothesis check) |

### Mode 5 — TX-blast notes

- Server-mode: **device** binds and listens on the requested port, **PC** connects.  Duration starts at accept, not bind, so the user has time to start the PC reader after sending the SCPI.
- Throughput is the upper bound for any iperf2 mode — protocol overhead is zero (raw 1400-byte payloads from a static buffer).  PC and device byte counts agree to ≤2% (E: 2026-05-02 5×60s battery).
- Stats schema is the same as iperf2 modes — `Bytes`, `DurationMs`, `KBps` populate at session end via `FinalizeStats`.

## ADC Commands
| SCPI Command | Description | Example | Firmware Callback |
| -- | -- | -- | -- |
| MEASure:VOLTage:DC? | Measure DC voltage on the specified channel, or on every channel with no argument. A disabled channel returns 0. An enabled channel that has not been converted since boot returns 9.91E+37 (SCPI not-a-number) at every precision; firmware before #1443(b) returned 0 there, and its all-channel form returned 0 for every channel until the first stream. **Monitoring channels in standby** (firmware after v3.9.1, #1485): a monitoring channel answers a fresh value, or -200 if no reading could be taken. The 10 V monitor always answers -200 there; in the all-channel form its slot reads 9.91E+37. **Analog inputs in standby** (firmware after v3.9.1, [#1563](https://github.com/daqifi/daqifi-nyquist-firmware/pull/1563)): the board measures no input there, so the single-channel form answers -200 for any input, enabled or not, with the reason in `SYSTem:LOG?`; the all-channel form reads 9.91E+37 for an enabled input and 0 for a disabled one. Earlier firmware answered the last value from before standby, with no error. **Right after power-up** every channel, monitors included, reads 9.91E+37 until its first conversion (a few ms); earlier firmware answered the value from standby as if it were new. | MEASure:VOLTage:DC? 0 | SCPI_ADCVoltageGet |
| CONFigure:ADC:OBDiag | Enable (`1`) or disable (`0`) on-board diagnostic monitoring channels (supply rails, temperature). Monitoring rides the **same shared MODULE7 scan** as the Type 2 user channels, so enabling it lengthens the scan and **lowers the enforced streaming cap** — visible in `CONF:CAP:JSON?`. Rejected while streaming (#116/#541): the session was admitted under a cap computed from its scan list, which this would invalidate. | CONFigure:ADC:OBDiag 1 | SCPI_ADCOnboardDiagSet |
| CONFigure:ADC:OBDiag? | Query whether on-board diagnostic monitoring is enabled (`0`/`1`). | CONFigure:ADC:OBDiag? | SCPI_ADCOnboardDiagGet | 
| ENAble:VOLTage:DC | Enable/disable ADC channels for voltage measurement. `0,1` enables channel 0, `1,1` enables channel 1, `65535` enables all. | ENAble:VOLTage:DC 0,1<br>ENAble:VOLTage:DC 1,1<br>ENAble:VOLTage:DC 65535 | SCPI_ADCChanEnableSet | 
| ENAble:VOLTage:DC? | Get channel enable status | ENAble:VOLTage:DC? 0 | SCPI_ADCChanEnableGet | 
| CONFigure:ADC:SINGleend | Set channel to single-ended (1) or differential (0) mode (if device supports it). Rejected while streaming (`-221`). | CONFigure:ADC:SINGleend 0,1 | SCPI_ADCChanSingleEndSet | 
| CONFigure:ADC:SINGleend? | Get channel single-ended/differential setting | CONFigure:ADC:SINGleend? 0 | SCPI_ADCChanSingleEndGet | 
| CONFigure:ADC:RANGe | Set the AD7609 module's voltage range: `0`=±5V, `1`=±10V. One argument, module-wide -- not per-channel. Rejected while streaming (`-221`). | CONFigure:ADC:RANGe 1 | SCPI_ADCChanRangeSet | 
| CONFigure:ADC:RANGe? | Get the AD7609 module's voltage range (`0`=±5V, `1`=±10V). Takes no argument -- the range is per-module, not per-channel. | CONFigure:ADC:RANGe? | SCPI_ADCChanRangeGet | 
| CONFigure:ADC:CHANnel | Enable/disable ADC channel (alias for ENAble:VOLTage:DC for backwards compatibility) | CONFigure:ADC:CHANnel 0,1 | SCPI_ADCChanEnableSet | 
| CONFigure:ADC:CHANnel? | Get channel enable status (alias for ENAble:VOLTage:DC? for backwards compatibility) | CONFigure:ADC:CHANnel? 0 | SCPI_ADCChanEnableGet | 
| CONFigure:ADC:CHANCALM | Sets the m (slope) calibration value on a single channel. Rejected while streaming (`-221`). Rejects a non-finite value -- NaN, or an overflowing literal such as `1e400` -- with `-222` ([#1154](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1154)); a finite value, however large, is still accepted, and no other magnitude bound is enforced. Respelled all-caps in [#907](https://github.com/daqifi/daqifi-nyquist-firmware/issues/907) -- the node started lowercase (`chanCALM`), which gave it an EMPTY short form (only the full 8-character spelling was ever legal, silently); all-caps honestly declares "exactly one legal spelling" per the SCPI Abbreviation Rule above. `compareStr` is case-insensitive, so the pre-#907 spelling `CONFigure:ADC:chanCALM` (same letters) still works unchanged. | CONFigure:ADC:CHANCALM 0,1.0023 | SCPI_ADCChanCalmSet | 
| CONFigure:ADC:CHANCALB | Sets the b (intercept) calibration value on a single channel. Rejected while streaming (`-221`). Rejects a non-finite value -- NaN, or an overflowing literal such as `1e400` -- with `-222` ([#1154](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1154)); a finite value, however large, is still accepted, and no other magnitude bound is enforced. Same all-caps respelling as the row above ([#907](https://github.com/daqifi/daqifi-nyquist-firmware/issues/907)); `CONFigure:ADC:chanCALB` still works. | CONFigure:ADC:CHANCALB 0,0.0012 | SCPI_ADCChanCalbSet | 
| CONFigure:ADC:CHANCALM? | Gets the m (slope) calibration value for a channel. Same all-caps respelling ([#907](https://github.com/daqifi/daqifi-nyquist-firmware/issues/907)); `CONFigure:ADC:chanCALM?` still works. | CONFigure:ADC:CHANCALM? 0 | SCPI_ADCChanCalmGet | 
| CONFigure:ADC:CHANCALB? | Gets the b (intercept) calibration value for a channel. Same all-caps respelling ([#907](https://github.com/daqifi/daqifi-nyquist-firmware/issues/907)); `CONFigure:ADC:chanCALB?` still works. | CONFigure:ADC:CHANCALB? 0 | SCPI_ADCChanCalbGet | 
| CONFigure:ADC:SAVEcal | Saves current user calibration values for all channels to NVM. Rejected while streaming (`-221`). | CONFigure:ADC:SAVEcal | SCPI_ADCCalSave | 
| CONFigure:ADC:SAVEFcal | Saves current calibration as factory values (use with caution). Rejected while streaming (`-221`). | CONFigure:ADC:SAVEFcal | SCPI_ADCCalFSave | 
| CONFigure:ADC:LOADcal | Loads user calibration values from NVM. Rejected while streaming (`-221`). | CONFigure:ADC:LOADcal | SCPI_ADCCalLoad | 
| CONFigure:ADC:LOADFcal | Loads factory calibration values from NVM. Rejected while streaming (`-221`). | CONFigure:ADC:LOADFcal | SCPI_ADCCalFLoad | 
| CONFigure:ADC:USECal | Select factory (0) or user (1) calibration values | CONFigure:ADC:USECal 1 | SCPI_ADCUseCalSet | 
| CONFigure:ADC:USECal? | Get calibration mode: factory (0) or user (1) | CONFigure:ADC:USECal? | SCPI_ADCUseCalGet |
| CONFigure:ADC:SAMC:DEDicated | Set the acquisition time (SAMC) for the dedicated Type-1 ADC modules, in TAD units, range 0–1023. Acquisition = `(SAMC+2) x TAD`, TAD = 100 ns at the current clock configuration. **Rejected while streaming is enabled or running** — SAMC feeds the live scan-rate bound, so a mid-stream change would invalidate the cap the session was admitted under. | CONFigure:ADC:SAMC:DEDicated 4 | SCPI_ADCSamcDedicatedSet |
| CONFigure:ADC:SAMC:DEDicated? | Query the dedicated-module acquisition SAMC value. | CONFigure:ADC:SAMC:DEDicated? | SCPI_ADCSamcDedicatedGet |
| CONFigure:ADC:SAMC:SHARed | Set the acquisition time (SAMC) for the shared MODULE7 scan, in TAD units, range 0–1023. Same formula, same mid-stream rejection as the dedicated variant. This value feeds the #539 scan-busy frequency bound, so raising it lowers the maximum admissible streaming rate. | CONFigure:ADC:SAMC:SHARed 4 | SCPI_ADCSamcSharedSet |
| CONFigure:ADC:SAMC:SHARed? | Query the shared-scan acquisition SAMC value. | CONFigure:ADC:SAMC:SHARed? | SCPI_ADCSamcSharedGet |

### ADC channel argument errors

**From [#888](https://github.com/daqifi/daqifi-nyquist-firmware/issues/888) ([fw#1137](https://github.com/daqifi/daqifi-nyquist-firmware/pull/1137)).** A channel number that this board does not have is refused with exactly one `-222` in the error queue, plus a `SYSTem:LOG?` line naming the command and the channel (`<command>: channel <n> not addressable`). This covers `MEASure:VOLTage:DC?`, the two-argument form of `CONFigure:ADC:CHANnel` (and `ENAble:VOLTage:DC`), their query forms with a channel argument, `CONFigure:ADC:SINGleend` and its query, and `CONFigure:ADC:CHANCALM`/`CHANCALB` and their queries. Earlier firmware answered a generic `-200` and logged nothing on seven of these nine paths; `MEASure:VOLTage:DC?` already answered `-222` but logged nothing, and `CONFigure:ADC:CHANnel` already did both.

The same change makes an absent or malformed required argument queue one error instead of two on `SYSTem:WIFI:IPERF:TCPClient`, `SYSTem:WIFI:IPERF:UDPClient`, `SYSTem:DEVice:NAME`, `SYSTem:STORage:SD:MAXSize`, `SYSTem:STORage:SD:MINFree`, `SYSTem:STORage:SD:CRC` and `SYSTem:STORage:SD:BENCHmark`. The entry that remains is the parser's own, for example `-109` for a missing argument. Earlier firmware followed it with a second code (`-109` or `-224`).

### ADC channel mask range

**From [#1427](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1427) ([fw#1431](https://github.com/daqifi/daqifi-nyquist-firmware/pull/1431)).** The one-argument mask form of `ENAble:VOLTage:DC <mask>` (and `CONFigure:ADC:CHANnel <mask>`) refuses a mask the enable query could never report, with `-222` and a `SYSTem:LOG?` line, and changes nothing. That covers a negative mask and any bit at or above the query's width (16 slots on every board, so `65536` and above).
- Earlier firmware dropped such bits without an error, so `65536` disabled every analog channel and answered OK, and `-1` enabled every one.
- Any value `ENAble:VOLTage:DC?` returns is accepted when sent back, so a saved reply always restores.
- On NQ3 the query's 16 slots are the 8 user channels plus 8 always-on monitoring channels (bits 8-15). Those bits are accepted and ignored, so `256` on an NQ3 still turns every user channel off with no error ([#1430](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1430)).

### ADC Hardware Threshold Alarms (#670)

Hardware analog threshold alarms use the PIC32MZ ADCHS digital comparators to watch an ADC channel against raw-code limits and latch a trip in hardware — no host polling, no streaming samples consumed. Up to 6 alarms (one per comparator unit). Supported on MC12b (NQ1/NQ2) channels whose ADC input is AN < 32; channels on AN ≥ 32 are rejected with a clear message. The trip counter and latch persist past `SYSTem:STReam:STOP` and are cleared by `CONFigure:ADC:THREshold:CLEar`. A latched alarm also sets QUES condition bit 14 (Analog Limit). Threshold changes are rejected while streaming (the session config is frozen at start).

Modes (raw 12-bit codes 0–4095): `0`=off, `1`=below (fires when DATA < lo), `2`=above (fires when DATA ≥ hi), `3`=inside window (lo ≤ DATA < hi), `4`=outside window (DATA < lo OR DATA ≥ hi). Below uses only `lo` and above only `hi`, so the unused bound is ignored; only the window modes require lo ≤ hi.

| SCPI Command | Description | Example | Firmware Callback |
| -- | -- | -- | -- |
| CONFigure:ADC:THREshold | Arm/disarm a threshold alarm: channel,mode(0–4),lo,hi (raw codes). Mode 0 disarms. | CONFigure:ADC:THREshold 1,2,0,2048 | SCPI_ADCThresholdSet |
| CONFigure:ADC:THREshold? | Query a channel's alarm: returns mode,lo,hi,tripCount,latched (all 0 if none) | CONFigure:ADC:THREshold? 1 | SCPI_ADCThresholdGet |
| CONFigure:ADC:THREshold:CLEar | Clear latch + trip counter. Optional channel arg; no arg = all channels. Deliberately **NOT** rejected while streaming, unlike CONFigure:ADC:THREshold above -- it clears a latch/counter rather than a conversion input, and is the only way to re-arm a live alarm during a run. The #1353 gate keeps it allowed as a live-measurement clear ("allowed while streaming" table); `CONFigure:ADC:THREshold?` is allowed too. If the value is still past the limit, the alarm trips again with the next conversion. In firmware after v3.9.1 this also happens without a stream, because the board then keeps converting while idle; a channel with its own converter (for example channel 8 on the NQ1) does so only while it is enabled. | CONFigure:ADC:THREshold:CLEar<br>CONFigure:ADC:THREshold:CLEar 3 | SCPI_ADCThresholdClear |

## Capabilities Discovery
| SCPI Command | Description | Example | Firmware Callback |
| -- | -- | -- | -- |
| CONFigure:CAPabilities:JSON? | Returns a single-line JSON document describing every device capability — identity, channel topology, ADC ranges, streaming limits, transports, power, storage, triggers. Intended for client tools that need to discover what the device can do at connect time. ~5 KB on NQ1. See [Capabilities JSON Schema](https://github.com/daqifi/daqifi-nyquist-firmware/wiki/03-Capabilities-JSON-Schema) for the full field reference. | CONFigure:CAPabilities:JSON? | SCPI_CapabilitiesJsonGet |
| CONFigure:CAPabilities:APIVersion? | Returns the integer capabilities-API version (currently `2`). Lets a client check the shape of the capabilities document before parsing it, rather than inferring support from the payload. | CONFigure:CAPabilities:APIVersion? | SCPI_CapabilitiesApiVersionGet |

## DAC Commands (NQ3 Only)
| SCPI Command | Description | Example | Firmware Callback |
| -- | -- | -- | -- |
| SOURce:VOLTage:LEVel | Set DAC channel voltage. Two params: channel,voltage. Or one param: set all channels. **Error paths are now honest ([#980](https://github.com/daqifi/daqifi-nyquist-firmware/issues/980)):** a failed DAC7718 register write or latch update returns `SCPI_RES_ERR` (execution error, detail via `SYST:LOG?`) instead of silently reporting success — `BoardData`/readback is only updated for channels whose write AND the subsequent latch both succeeded. The all-channel form tries every channel even after one fails (an SPI failure is bus-level, not channel-specific), fires the shared load-latch unconditionally, and reports which channels (by index mask) were not set if any failed. The whole write+latch+`BoardData` sequence is serialized against the other SCPI transport (USB/WiFi) so readback cannot observe a torn or stale result from a concurrent command on the other transport. Known residual (tracked, [#1023](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1023)): a register write that times out mid-SPI-frame leaves that channel's shadow register state indeterminate rather than provably unchanged. | SOURce:VOLTage:LEVel 0,5.0 | SCPI_DACVoltageSet |
| SOURce:VOLTage:LEVel? | Query DAC channel voltage. Optional param: channel number. Omit for all channels. | SOURce:VOLTage:LEVel? 0 | SCPI_DACVoltageGet |
| CONFigure:DAC:UPDATE | Update all DAC outputs (apply pending voltage changes). **[#980](https://github.com/daqifi/daqifi-nyquist-firmware/issues/980):** a failed DAC7718 latch update now returns `SCPI_RES_ERR` instead of assumed success. Serialized against the other SCPI transport and against `SOURce:VOLTage:LEVel`, same as that command. | CONFigure:DAC:UPDATE | SCPI_DACUpdate |
| CONFigure:DAC:CHANCALM | **NOT IMPLEMENTED — returns `-200 Execution error`.** Registered, routed to the shared not-implemented callback (#919); DAC7718 is NQ3-only hardware, not available on any bench to validate a real implementation. `SYST:LOG?` names the command. (Original description: Set DAC channel calibration slope) Respelled all-caps in [#907](https://github.com/daqifi/daqifi-nyquist-firmware/issues/907), same reason as the ADC pair above; the old spelling `CONFigure:DAC:chanCALM` still resolves here, so it still answers -200 rather than regressing to -113. | CONFigure:DAC:CHANCALM 0,1.0 | SCPI_NotImplemented |
| CONFigure:DAC:CHANCALM? | **NOT IMPLEMENTED — returns `-200 Execution error`.** Same disposition as the setter above (#919). (Original description: Get DAC channel calibration slope) Respelled all-caps ([#907](https://github.com/daqifi/daqifi-nyquist-firmware/issues/907)); `CONFigure:DAC:chanCALM?` still resolves. | CONFigure:DAC:CHANCALM? 0 | SCPI_NotImplemented |
| CONFigure:DAC:CHANCALB | **NOT IMPLEMENTED — returns `-200 Execution error`.** Same disposition (#919). (Original description: Set DAC channel calibration offset) Respelled all-caps ([#907](https://github.com/daqifi/daqifi-nyquist-firmware/issues/907)); `CONFigure:DAC:chanCALB` still resolves. | CONFigure:DAC:CHANCALB 0,0.0 | SCPI_NotImplemented |
| CONFigure:DAC:CHANCALB? | **NOT IMPLEMENTED — returns `-200 Execution error`.** Same disposition (#919). (Original description: Get DAC channel calibration offset) Respelled all-caps ([#907](https://github.com/daqifi/daqifi-nyquist-firmware/issues/907)); `CONFigure:DAC:chanCALB?` still resolves. | CONFigure:DAC:CHANCALB? 0 | SCPI_NotImplemented |
| CONFigure:DAC:USECal | **NOT IMPLEMENTED — returns `-200 Execution error`.** Registered, routed to the shared not-implemented callback (#1002) — the setter used to parse and discard its argument, reporting success it never established. `SYST:LOG?` names the command. (Original description: Select factory (0) or user (1) DAC calibration) | CONFigure:DAC:USECal 1 | SCPI_NotImplemented |
| CONFigure:DAC:USECal? | **NOT IMPLEMENTED — returns `-200 Execution error`.** Same disposition as the setter above (#1002) — the getter used to fabricate a constant `0` rather than reading anything. (Original description: Get DAC calibration mode) | CONFigure:DAC:USECal? | SCPI_NotImplemented |
| CONFigure:DAC:SAVEcal | **NOT IMPLEMENTED — returns `-200 Execution error`.** Same disposition (#919). (Original description: Save user DAC calibration to NVM) | CONFigure:DAC:SAVEcal | SCPI_NotImplemented |
| CONFigure:DAC:LOADcal | **NOT IMPLEMENTED — returns `-200 Execution error`.** Same disposition (#919). (Original description: Load user DAC calibration from NVM) | CONFigure:DAC:LOADcal | SCPI_NotImplemented |
| CONFigure:DAC:SAVEFcal | **NOT IMPLEMENTED — returns `-200 Execution error`.** Same disposition (#919). (Original description: Save factory DAC calibration to NVM) | CONFigure:DAC:SAVEFcal | SCPI_NotImplemented |
| CONFigure:DAC:LOADFcal | **NOT IMPLEMENTED — returns `-200 Execution error`.** Same disposition (#919). (Original description: Load factory DAC calibration to NVM) | CONFigure:DAC:LOADFcal | SCPI_NotImplemented |

## Voltage Output Precision
| SCPI Command | Description | Example | Firmware Callback |
| -- | -- | -- | -- |
| CONFigure:VOLTage:PRECision | Set voltage output precision. 0 = integer millivolts, 1-10 = volts with N decimal places. | CONF:VOLT:PREC 4 | SCPI_SetDataPrecision |
| CONFigure:VOLTage:PRECision? | Get current voltage output precision | CONF:VOLT:PREC? | SCPI_GetDataPrecision |
| CONFigure:VOLTage:SAVE | Save current precision to NVM (persists across reboots) | CONF:VOLT:SAVE | SCPI_SaveDataPrecision |
| CONFigure:VOLTage:LOAD | Load precision from NVM | CONF:VOLT:LOAD | SCPI_LoadDataPrecision |

**Precision Values:**
| Value | Unit | Format Example | Notes |
| -- | -- | -- | -- |
| 0 | millivolts (integer) | `1221` | Backwards compatible, fastest output path |
| 1-3 | volts | `1.2`, `1.22`, `1.221` | Low precision |
| 4 | volts | `1.2207` | **Default (NQ1)** — 0.1mV resolution, preserves 12-bit ADC |
| 5-6 | volts | `1.22070`, `1.220703` | **Default 6 (NQ3)** — 18-bit ADC (AD7609) |
| 7-10 | volts | `1.2207031` ... | **Default 7 (NQ2)** — 24-bit ADC (AD7173) |

**Board-Specific Defaults:**
| Board | ADC | Resolution | Default Precision |
| -- | -- | -- | -- |
| NQ1 | MC12bADC | 12-bit | 4 |
| NQ3 | AD7609 | 18-bit | 6 |
| NQ2 | AD7173 | 24-bit | 7 |

**Notes:**
- Applied systemwide: CSV streaming, JSON streaming, and SCPI voltage queries (`MEAS:VOLT:DC?`, `SOUR:VOLT:LEV?`)
- Protobuf streaming is unaffected
- **Refused while streaming: stop first.** Precision is an input to the session's rate cap, so it cannot change mid-session (#832). Earlier firmware refused it with `-200`; since [#1353](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1353) the mid-stream gate refuses it first, with `-221`. `CONFigure:VOLTage:PRECision?` is allowed mid-stream.
- Use `CONF:DATA:SAVE` to persist across reboots; otherwise resets to board default

## SPI Commands
| SCPI Command | Description | Example | Firmware Callback |
| -- | -- | -- | -- |
| OUTPut:SPI:WRIte | **NOT IMPLEMENTED — returns `-113 Undefined header`.** Not implemented — the registration was bound to a placeholder callback. For the user SPI master see the **SPI Commands (User SPI Master on DIO Terminal)** section. (Original description: Write data to SPI bus (not implemented)) | OUTPut:SPI:WRIte 0xFF,0x00 | SCPI_NotImplemented | 

## Streaming Commands

### Stream-control namespace migration (#311 / #322 / #323 / #324)

The streaming command surface was consolidated under the `SYSTem:STReam:*` namespace across four PRs to remove single-letter abbreviations, awkward camelCase, and inconsistent grouping. **All legacy command spellings continue to work as aliases** — existing client libraries (`daqifi-python-core`, `daqifi-core` (.NET), `daqifi-java-api`, etc.) do not need to change. New code, docs, and tooling should use the canonical forms below.

| Canonical (preferred)         | Legacy alias (still works)        | Migration PR |
|-------------------------------|-----------------------------------|--------------|
| `SYSTem:STReam:START <freq>`  | `SYSTem:StartStreamData <freq>`   | [#324](https://github.com/daqifi/daqifi-nyquist-firmware/pull/324) |
| `SYSTem:STReam:STOP`          | `SYSTem:StopStreamData`           | [#324](https://github.com/daqifi/daqifi-nyquist-firmware/pull/324) |
| `SYSTem:STReam:DATA?`         | `SYSTem:StreamData?`              | [#324](https://github.com/daqifi/daqifi-nyquist-firmware/pull/324) |
| `SYSTem:STReam:STATS?`        | (was `STReam:Stats?` — renamed)   | [#322](https://github.com/daqifi/daqifi-nyquist-firmware/pull/322) |
| `SYSTem:STReam:STATS:CLEar`   | (was `STReam:ClearStats` — renamed) | [#322](https://github.com/daqifi/daqifi-nyquist-firmware/pull/322) |
| `SYSTem:STReam:TEST:PATtern`  | (was `STReam:TESTpattern` — renamed) | [#323](https://github.com/daqifi/daqifi-nyquist-firmware/pull/323) |
| `SYSTem:STORage:SD:FILE`      | (was `STORage:SD:LOGging` — renamed) | [#323](https://github.com/daqifi/daqifi-nyquist-firmware/pull/323) |
| `SYSTem:POWer:BQ:FAULT:CLEar` | (was `POWer:BQ:FAULTCLear` — renamed) | [#316](https://github.com/daqifi/daqifi-nyquist-firmware/pull/316) |
| `SYSTem:USB:TRANSparent:MODE` | `SYSTem:USB:SetTransparentMode`   | [#324](https://github.com/daqifi/daqifi-nyquist-firmware/pull/324) |

Tracking ticket: [#311 — SCPI command surface cleanup](https://github.com/daqifi/daqifi-nyquist-firmware/issues/311).
The four migration PRs were named-only renames in `STATS` / `TESTpattern` / `LOGging` / `FAULTCLear` (#316/#322/#323 — old spellings removed), plus alias-preserving additions for `START` / `STOP` / `DATA?` / `TRANSparent:MODE` (#324 — both forms continue to dispatch to the same callback). Renamed commands without a "legacy alias" cell above no longer accept the old spelling.

The legacy aliases in the right-hand column will not be removed without a separate, scheduled deprecation cycle (months out, with explicit comm to client maintainers).

### Is the board busy? Checking for a running session

Before it changes any setting, a client should check whether the board is already streaming or recording, for example after an app crashed or another app started a session. These queries are answered during a session without stopping it:

| Query | Answer |
|---|---|
| `SYSTem:STReam:DATA?` | `1` if a session is running (a stream or an SD recording), `0` if not |
| `SYSTem:STReam:INTerface?` | Where the session goes: `0` USB, `1` WiFi, `2` SD card, `3` USB and SD |
| `STATus:OPERation:CONDition?` | Bit 4 (`16`, Measuring): a session is running. Bit 10 (`1024`, SD Logging): the SD card is being written right now |

**Asking over the USB port that is carrying a USB stream:** the reply arrives mixed into the stream data. Either ask over another connection, or rely on this: the board sends nothing on a USB port unless asked, except a USB stream. So a client that opens the port, sends nothing and still receives data is looking at a USB stream on that port.

**While a session is running,** setup commands are refused with `-221` (see the next section). To take over the board, stop the session first with `SYSTem:STReam:STOP`. It is allowed at any time and from any connection, and it ends the stream or recording and closes the SD file. To watch without stopping, use only the commands in the next section.

### Commands allowed while streaming ([#1353](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1353))

While a streaming session is live (armed, running, starting or stopping), the
firmware refuses every command that is **not** in the table below, before the
command runs. The refusal is `-221 Settings conflict` on the issuing
transport's error queue, and the command has no effect. Stop the stream first
(`SYSTem:STReam:STOP`). When idle, every command behaves as before.

- **Visibility.** The first refusal of a session is logged (`SYSTem:LOG?`,
  `<command> refused: not allowed mid-stream (stop first)`); every refusal is
  counted in `SYSTem:STReam:STATS?`'s `MidStreamRefusals`.
- **Quiet in-band errors.** While USB carries the stream (`USB` or
  `UsbAndSd`), errors on USB are not echoed as `**ERROR: ...` lines into the
  data stream; the same holds for TCP while the stream goes over WiFi. The
  error stays on the queue: read it with `SYSTem:ERRor?`. While the **other**
  transport holds the session-start claim (a START before it arms), neither
  transport writes an in-band line, because the new session's interface is not
  settled until it arms. A START's own errors are still written on its own
  transport. Idle behaviour is unchanged.
- **No empty framing in the stream ([#1403](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1403)).**
  On the transport carrying the stream, a message that puts no reply on the
  wire, such as a query with nothing to report or one whose only output would
  be a suppressed error, writes nothing at all: no end-of-message line and no
  blank line between stream frames. A message that does reply is still closed
  normally, so its reply stays a whole line, and every empty unit before that
  reply keeps its `;` field (`SYSTem:LOG?;:SYSTem:LOG?;*IDN?` answers
  `;;<idn>`, as idle). A suppressed error closes the response line it
  interrupts, and the empty fields before it go with that line:
  `SYSTem:LOG?;:SYSTem:LOG?;:NOSUCH:HEADER?;*IDN?` answers `<idn>` alone.
  One consequence differs from idle: the blank line a suppressed error would
  have closed is not written. Idle framing is unchanged, with one exception
  (below).
- **A stray parameter on a query answers only the error.** A query rejected
  with `-108 Parameter not allowed` that wrote nothing (e.g. `SYSTem:LOG? 1` on
  an empty log) answers just the `**ERROR` line, without an empty line ahead
  of it for a reply that never existed. This applies idle and mid-stream alike
  ([#1403](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1403)).
- **Behaviour changes.** Every SD command
  except `ENAble?` and `MAXSize?` is refused mid-stream, whatever the
  interface (see the SD `SUSPENDED` section). `SCPI_RejectCfgClaim` answers
  `-221` (it was `-200`), so a setter gets one refusal code whichever layer
  refused it.
- **START while streaming** is allowed only as a restart: it stops the
  running session and starts a new one. It can also be refused `BUSY` while a
  command that is not allowed mid-stream is still executing on the other
  transport; retry.

| Allowed while streaming | Tag | Notes |
|---|---|---|
| `*IDN?` | `STREAM_OK` | State read: touches no bus, heap or SD path |
| `SYSTem:ERRor?` | `STREAM_OK` | State read: touches no bus, heap or SD path |
| `SYSTem:ERRor:NEXT?` | `STREAM_OK` | State read: touches no bus, heap or SD path |
| `SYSTem:ERRor:COUNt?` | `STREAM_OK` | State read: touches no bus, heap or SD path |
| `STATus:QUEStionable?` | `STREAM_OK` | State read: touches no bus, heap or SD path |
| `STATus:QUEStionable:EVENt?` | `STREAM_OK` | State read: touches no bus, heap or SD path |
| `SYSTem:SYSInfoPB?` | `STREAM_OK` | State read from RAM (no WiFi-module, I2C, SD or heap access). Allowed so a client can discover a board that is still recording or streaming (firmware after v3.9.1 refused it at first; v3.10.0 allows it). Refused with `-221` on the transport carrying the stream, and while a session start on the other transport is in progress: there the binary reply and its line ending would land inside the protobuf stream. Query it over the other transport, or from an SD-only session |
| `SYSTem:LOG?` | `STREAM_OK` | State read: touches no bus, heap or SD path |
| `SYSTem:ECHO` | `STREAM_OK` | Client-session setting, value `-1` only: a client sends `SYSTem:ECHO -1` when it discovers or connects to a board that may still be recording. Any other value, out-of-range ones included, is refused with `-221` mid-session before it is parsed (counted and logged like any refusal), because echo and the `DAQIFI> ` prompt would be written into the stream |
| `SYSTem:ECHO?` | `STREAM_OK` | State read: touches no bus, heap or SD path |
| `STATus:OPERation?` | `STREAM_OK` | State read: touches no bus, heap or SD path |
| `STATus:OPERation:EVENt?` | `STREAM_OK` | State read: touches no bus, heap or SD path |
| `STATus:OPERation:CONDition?` | `STREAM_OK` | State read: touches no bus, heap or SD path |
| `STATus:QUEStionable:CONDition?` | `STREAM_OK` | State read: touches no bus, heap or SD path |
| `SYSTem:POWer:SOURce?` | `STREAM_OK` | State read: touches no bus, heap or SD path |
| `SYSTem:BAT:LEVel?` | `STREAM_OK` | State read: touches no bus, heap or SD path |
| `SYSTem:POWer:STATe?` | `STREAM_OK` | State read: touches no bus, heap or SD path |
| `SYSTem:POWer:STATe` | `STANDBY` | Value `0` (standby) only: it ends the session, like a stop. `1` and `2` are refused with `-221` |
| `DIO:PORt:DIRection` | `STREAM_OK` | Output write or its read (outputs are allowed mid-stream) |
| `DIO:PORt:DIRection?` | `STREAM_OK` | Output write or its read (outputs are allowed mid-stream) |
| `DIO:PORt:STATe` | `STREAM_OK` | Output write or its read (outputs are allowed mid-stream) |
| `DIO:PORt:STATe?` | `STREAM_OK` | Output write or its read (outputs are allowed mid-stream) |
| `DIO:PORt:ENAble?` | `STREAM_OK` | State read: touches no bus, heap or SD path |
| `DIO:EVENt:ENAble?` | `STREAM_OK` | State read: touches no bus, heap or SD path |
| `DIO:EVENt:COUNt?` | `STREAM_OK` | State read: touches no bus, heap or SD path |
| `DIO:EVENt:NEXT?` | `STREAM_OK` | State read: touches no bus, heap or SD path |
| `DIO:COUNter:ENAble?` | `STREAM_OK` | State read: touches no bus, heap or SD path |
| `DIO:COUNter?` | `STREAM_OK` | State read: touches no bus, heap or SD path |
| `DIO:COUNter:CLEar` | `STREAM_OK` | Live-measurement clear: zeroes a running totalizer |
| `PWM:CHannel:ENable` | `STREAM_OK` | Output write or its read (outputs are allowed mid-stream) |
| `PWM:CHannel:ENable?` | `STREAM_OK` | Output write or its read (outputs are allowed mid-stream) |
| `PWM:CHannel:FREQuency` | `STREAM_OK` | Output write or its read (outputs are allowed mid-stream) |
| `PWM:CHannel:FREQuency?` | `STREAM_OK` | Output write or its read (outputs are allowed mid-stream) |
| `PWM:CHannel:DUTY` | `STREAM_OK` | Output write or its read (outputs are allowed mid-stream) |
| `PWM:CHannel:DUTY?` | `STREAM_OK` | Output write or its read (outputs are allowed mid-stream) |
| `SYSTem:COMMunicate:LAN:ENAbled?` | `STREAM_OK` | State read: touches no bus, heap or SD path |
| `SYSTem:COMMunicate:LAN:POWer?` | `STREAM_OK` | State read: touches no bus, heap or SD path |
| `SYSTem:COMMunicate:LAN:NETType?` | `STREAM_OK` | State read: touches no bus, heap or SD path |
| `SYSTem:COMMunicate:LAN:ADDRess?` | `STREAM_OK` | State read: touches no bus, heap or SD path |
| `SYSTem:COMMunicate:LAN:CONnected?` | `STREAM_OK` | State read: touches no bus, heap or SD path |
| `SYSTem:COMMunicate:LAN:SSID?` | `STREAM_OK` | State read: touches no bus, heap or SD path |
| `CONFigure:ADC:CHANCALM?` | `STREAM_OK` | State read: touches no bus, heap or SD path |
| `CONFigure:ADC:CHANCALB?` | `STREAM_OK` | State read: touches no bus, heap or SD path |
| `CONFigure:ADC:THREshold?` | `STREAM_OK` | State read: touches no bus, heap or SD path |
| `CONFigure:ADC:THREshold:CLEar` | `STREAM_OK` | Live-measurement clear: the only way to re-arm a latched #670 alarm during a run |
| `CONFigure:VOLTage:PRECision?` | `STREAM_OK` | The read is allowed; the setter is refused mid-stream (stop first) |
| `SOURce:VOLTage:LEVel` | `STREAM_OK` | Output write or its read (outputs are allowed mid-stream) |
| `SOURce:VOLTage:LEVel?` | `STREAM_OK` | Output write or its read (outputs are allowed mid-stream) |
| `CONFigure:DAC:UPDATE` | `STREAM_OK` | Output write or its read (outputs are allowed mid-stream) |
| `SYSTem:STReam:START` | `SESSION` | A START while streaming is allowed only as a restart: it stops the running session and starts a new one |
| `SYSTem:STReam:START?` | `STREAM_OK` | State read: touches no bus, heap or SD path |
| `SYSTem:STReam:STOP` | `STREAM_OK` | Stop: always works |
| `SYSTem:STReam:DATA?` | `STREAM_OK` | State read: touches no bus, heap or SD path |
| `SYSTem:StartStreamData` | `SESSION` | Legacy alias of `SYSTem:STReam:START`; same restart-only rule |
| `SYSTem:StopStreamData` | `STREAM_OK` | Stop: always works |
| `SYSTem:StreamData?` | `STREAM_OK` | State read: touches no bus, heap or SD path |
| `SYSTem:STReam:FORmat?` | `STREAM_OK` | State read: touches no bus, heap or SD path |
| `SYSTem:STReam:INTerface?` | `STREAM_OK` | State read: touches no bus, heap or SD path |
| `SYSTem:STReam:STATS?` | `STREAM_OK` | State read: touches no bus, heap or SD path |
| `SYSTem:STReam:STATS:CLEar` | `STREAM_OK` | Live-measurement clear: zeroes the session's counters |
| `SYSTem:STReam:THRoughput` | `SESSION` | Holds the session-start claim for its whole run, so other transports' untagged commands are refused throughout |
| `SYSTem:STReam:WIFI:FINd?` | `SESSION` | Holds the session-start claim for its whole sweep, so other transports' untagged commands are refused throughout |
| `SYSTem:DIAGnostic:SPIBus?` | `STREAM_OK` | State read: touches no bus, heap or SD path |
| `SYSTem:STORage:SD:ENAble?` | `STREAM_OK` | State read only; every other SD command is refused mid-stream |
| `SYSTem:STORage:SD:MAXSize?` | `STREAM_OK` | State read only; the setter is refused mid-stream |

### Command Reference
| SCPI Command | Description | Example | Firmware Callback |
| -- | -- | -- | -- |
| SYSTem:STReam:START | Start streaming enabled channels at specified frequency. `SYSTem:STReam:START 0` is the disable form, and since [#860](https://github.com/daqifi/daqifi-nyquist-firmware/issues/860) it performs the **same complete teardown as `SYSTem:STReam:STOP`** — it closes an open SD log file (with the bounded wait for the manager to drain) and clears the streaming `OPER` condition bits (4 Measuring, 10 SD Logging), not just the enable flag (always allowed, even under heap pressure). Before #860 it cleared the enable flag, ran the streaming state update and flushed USB only, so a logging session was left with its file open in `WRITE` mode — every later SD command refused `-200` as busy — and `STAT:OPER:COND?` still reading `16` while the command reported success. When `STR:INTerface` is set to WiFi, the start is refused if free FreeRTOS heap is below ~10 KB (see [#475](https://github.com/daqifi/daqifi-nyquist-firmware/issues/475) — defensive guard against accumulated heap pressure that causes the WiFi TCP listen socket to silently fail). Pure USB or SD streams are not gated. **Frequency cap (#524):** a `<freq>` above the device's max safe rate for the current interface/format/channel set is **rejected** with SCPI error `-222` (Data out of range) plus a `LOG_E` detail line (`SYST:LOG?`) — streaming does **not** start and the rate is never silently lowered. The cap is per-interface and per-format (USB / WiFi / SD / USB+SD × Protobuf / CSV); query the current max with `CONF:CAP:JSON?` → `current_max_rate_hz`. **A USB stream that also logs to SD is capped for the log too ([#1628](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1628)):** with `SYSTem:STORage:SD:ENAble 1` and a file name, `STR:INTerface 0` is the same workload as `STR:INTerface 3` (USB+SD) and gets the same cap: the USB+SD transport curve, plus on NQ1 the SD writer-vs-scan term. `CONF:CAP:JSON?` reports that cap. Example: CSV, 5 channels, OBDiag 1 drops from 5,978 Hz to 3,000 Hz; CSV, 2 channels stays at 7,500 Hz. Older firmware applied the USB cap alone, and at that rate the SD log could lose most of its data while the USB stream stayed clean. **`STR:INTerface 3` on NQ1 now also gets the SD writer term**, so some scan-armed Protobuf configurations are capped lower than before (e.g. one Type 2 channel with OBDiag 0: from the 8,000 Hz transport cap to the SD writer's ceiling). That bound is the SD-only measurement carried over by argument (same writer, plus the USB stream's load), not a USB+SD measurement. **Scan-rate bound ([#541](https://github.com/daqifi/daqifi-nyquist-firmware/issues/541)):** the cap also includes the shared ADC scan's in-spec retrigger limit, computed from the session's scan list — enabled Type 2 channels plus the monitoring channels when `CONF:ADC:OBDiag` is 1. **OBDiag=1 therefore lowers the cap** (monitoring rides the same scan; e.g. 1×T1 OBDiag=1 caps at ~10.4 kHz where OBDiag=0 reaches the 15 kHz transport cap). Use `SYST:STR:BENCHmark 1` to bypass the cap — but note exceeding the scan bound runs the ADC scan out-of-spec (FRM-documented undefined behavior; observed consequences range from frozen scanned data to a USB-fatal device wedge requiring a hardware reset). **While streaming ([#1353](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1353)):** a START is allowed only as a restart (it stops the running session and starts a new one), and can be refused `BUSY` while a command not allowed mid-stream is still executing on the other transport. **While an iperf2 run is active ([#1506](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1506)):** refused with `-200` plus a `LOG_E`, whatever the stream interface. During an iperf2 run (a listening server counts) the log says `... an iperf2 run is active. SYST:WIFI:IPERF:STOP first.` A session started in the short window just after a run ends can still lose its WiFi to that run's queued auto-reset (`SYST:WIFI:IPERF:AUTOReset 1`, the default); see [#1511](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1511). This mirrors the existing rule that every `SYST:WIFI:IPERF:*` start is refused while streaming. `SYSTem:STReam:START 0` (the disable form) is not affected. Legacy alias: `SYSTem:StartStreamData` (#324). **If `START` to SD answers `-200` after 5 s** and `SYST:LOG?` says `SD file not ready after 5000 ms`, the card may hold too many recorded files in one directory, even if it has plenty of room ([#1530](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1530)). **What to do:** set a new directory with `SYSTem:STORage:SD:DIRectory` and start again (the files already on the card stay), or format the card. Deleting the files alone does not bring the speed back, because the numbered folders (`P001`, `P002`, ..., 64 files each) stay. **When:** on the card we measured, somewhere between about 2,000 files (still started, after 4.8 s) and 3,000 files (refused); other cards may differ. Below that, `START` just answers later: 0.1 to 0.2 s after a format, 2.2 s with about 700 files, 3.3 s with about 1,300. **Over WiFi with SD enabled, `START` is refused with `-221` ([#1529](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1529)).** WiFi and the SD card share one bus, so nothing can be recorded during a WiFi stream. This applies to any `START` that would stream to WiFi, whether or not an `SD:FILE` was set, because the file name has a default. The refusal changes nothing and does not stop a running stream. **What to do:** to stream over WiFi, send `SYSTem:STORage:SD:ENAble 0` first; to record to SD, set `SYSTem:STReam:INTerface 2` (the samples then go to the card and not to the WiFi client). After `SD:FORmat`, SD is still enabled: wait until `SD:FORmat?` reports the end, then send `SD:ENAble 0`. Older firmware streams over WiFi without recording and without saying so. | SYSTem:STReam:START 100 | SCPI_StartStreaming | 
| SYSTem:STReam:START? | Read back the streaming rate `SYSTem:STReam:START` last published (`StreamingRuntimeConfig.Frequency`) — [#1007](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1007). Added because nothing could read the stored rate back: a client that changed it for one test had no way to restore the prior value, and `CONF:CAP:JSON?`'s `actual_rate_millihz` is not a substitute (quantized, and reads 0 before any rate has been configured). Reads the boot default, **`1`** (1 Hz), before any `START` has ever run on this session — `COMMON_STREAMING_RUNTIME_DEFAULTS` (`CommonRuntimeDefaults.h`) sets `.Frequency = 1`, described there as "the only rate legal in EVERY config". **Reads the CURRENT stored rate, which two callers temporarily borrow.** `SYSTem:STReam:THRoughput` overwrites it for the duration of its benchmark (up to 60 s) and `SYSTem:STReam:WIFI:FINd?` does the same, each restoring it afterwards. SCPI over TCP runs on a different task from USB SCPI, so a query issued on one transport while the other runs a benchmark returns the **benchmark's** rate, not the last `START`ed one — and a client that snapshots then restores would write that value back as the device setting. Snapshot before starting a benchmark, not during one (pre-merge audit, #1014). **`SYSTem:STReam:STOP` does NOT revert this value** — deliberately out of scope for #1007 — so after a stop this still reads the last rate that was running, and `SYSTem:STReam:START 0` (the explicit-disable form) does not store a value either, so the boot default `1` cannot be observed again through this command once a nonzero rate has been published. | SYSTem:STReam:START? | SCPI_GetStreamRate | 
| SYSTem:STReam:STOP | Stop data streaming: clears the enable flag, flushes USB, tears down SD logging (bounded wait for the file to close) and clears `OPER` bits 4 and 10. Since [#860](https://github.com/daqifi/daqifi-nyquist-firmware/issues/860) the SD teardown runs **only when the card's armed `WRITE` is this session's streaming log**; a write armed by `SYSTem:STORage:SD:BENCHmark` is left running. Before #860 either stop spelling set `mode = NONE` on any armed `WRITE`, which aborted a concurrent benchmark and made it report a truncated result. Legacy alias: `SYSTem:StopStreamData` (#324). | SYSTem:STReam:STOP | SCPI_StopStreaming | 
| SYSTem:STReam:DATA? | Check if streaming is active (0=stopped, 1=streaming). Legacy alias: `SYSTem:StreamData?` (#324). | SYSTem:STReam:DATA? | SCPI_IsStreaming | 
| SYSTem:StartStreamData | **Legacy alias** for `SYSTem:STReam:START` — same callback, same behaviour including the frequency cap and the [#1506](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1506) refusal while an iperf2 run is active. Kept for existing clients; new code should use the canonical form ([#324](https://github.com/daqifi/daqifi-nyquist-firmware/pull/324)). | SYSTem:StartStreamData 100 | SCPI_StartStreaming | 
| SYSTem:StopStreamData | **Legacy alias** for `SYSTem:STReam:STOP` — same callback. New code should use the canonical form ([#324](https://github.com/daqifi/daqifi-nyquist-firmware/pull/324)). | SYSTem:StopStreamData | SCPI_StopStreaming | 
| SYSTem:StreamData? | **Legacy alias** for `SYSTem:STReam:DATA?` — same callback. New code should use the canonical form ([#324](https://github.com/daqifi/daqifi-nyquist-firmware/pull/324)). | SYSTem:StreamData? | SCPI_IsStreaming | 
| SYSTem:STReam:FORmat <br> \<format\>| Argument: \<format\> <ul><li> 0 = Protobuf (default)</li> <li> 1 = JSON</li><li> 2 = CSV</li><li> 3 = CSV compact (#619) &mdash; identical to CSV except each row carries ONE leading `timestamp` column instead of a per-channel `ain&lt;N&gt;_ts` column. The per-channel stamps were all the same value (one timestamp is shared across a sample set), so this drops ~9 bytes per extra channel per row. DIO keeps its own `dio_ts`, because a DIO sample carries an independent timestamp. Values 0/1/2 are unchanged, so existing clients are unaffected.</li></ul> An unrecognised value is **rejected** with `-224` (illegal parameter value) and the current encoding is left unchanged &mdash; [#801](https://github.com/daqifi/daqifi-nyquist-firmware/issues/801). **Firmware before that fell back to JSON and returned OK**, so a client that sent a value this firmware did not implement silently got the byte-heaviest encoding while `FORmat?` disagreed with what it had asked for. If you are targeting both, treat a `-224` here as "that encoding does not exist on this build" rather than as a transport error. | SYSTem:STReam:FORmat 3 | SCPI_SetStreamFormat |
| SYSTem:STReam:FORmat? | Get current stream format (0=Protobuf, 1=JSON, 2=CSV, 3=CSV compact) | SYSTem:STReam:FORmat? | SCPI_GetStreamFormat |
| SYSTem:STReam:INTerface | Set streaming output interface:<br>• 0 = USB (default)<br>• 1 = WiFi. Needs SD disabled (`SD:ENAble 0`)<br>• 2 = SD card only<br>• 3 = USB and SD card together (not WiFi)<br>`2` and `3` need `SYSTem:STORage:SD:ENAble 1` first, otherwise `-200`.<br>**With `0`, each `START` streams to the connection it came from.** After a `START` sent over WiFi, `INTerface?` reads `1`, also after `STOP`, but that is the device's own choice and not a setting: the next `START` chooses again by its own connection ([#1536](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1536)). Only an `INTerface 1` you send yourself is kept for a `START` over USB, even if `INTerface?` already reads `1`. A `START` sent while a WiFi stream is running restarts it on WiFi, whichever connection sent it. This setting is not saved: after a restart it is `0`. On older firmware the `1` left by a WiFi `START` counted as set, so a later `START` over USB sent its data to WiFi; send `INTerface 0` first there.<br>**`1` cannot stream while SD is enabled**: `START` is refused with `-221` ([#1529](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1529)).<br>**To record to SD from a WiFi client, set `2` before `START`**; that client then gets no samples. While SD records, its connection can stall or be reset ([#1234](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1234)), so check that a `STOP` sent over WiFi was carried out.<br>With `0`, a session started over USB also records to SD whenever SD is enabled (to `default.bin` if no `SD:FILE` was set), but if nothing reads the USB port most of the recording can be lost ([#1425](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1425)); use `2` to record to SD alone, or `3` for USB and SD together. | SYSTem:STReam:INTerface 2 | SCPI_SetStreamInterface |
| SYSTem:STReam:INTerface? | Get current streaming interface. A `1` can be your own setting or left over from a `START` sent over WiFi; see `INTerface` | SYSTem:STReam:INTerface? | SCPI_GetStreamInterface |
| SYSTem:STReam:STATS? | Get streaming loss/throughput statistics (see response fields below). **Query *after* `SYST:STR:STOP` for trustworthy benchmark numbers** — see [Quiescence Rule](#quiescence-rule--no-scpi-queries-during-a-benchmarked-test). Counters survive across the stop until the next `SYST:STR:START` (auto-clears) or explicit `STATS:CLEar`. | SYSTem:STReam:STATS? | SCPI_GetStreamStats |
| SYSTem:STReam:STATS:CLEar | Clear all streaming statistics counters | SYSTem:STReam:STATS:CLEar | SCPI_ClearStreamStats |
| SYSTem:STReam:LOSS:THREshold | Set sample-loss percentage threshold that triggers QUES data-loss bit (range 1-100, default 5) | SYSTem:STReam:LOSS:THREshold 10 | SCPI_SetLossThreshold |
| SYSTem:STReam:LOSS:THREshold? | Get current loss threshold percentage | SYSTem:STReam:LOSS:THREshold? | SCPI_GetLossThreshold |
| SYSTem:STReam:LOSS:WINDow | Set flow window size override (0 = auto, 20-10000 = explicit). Auto = clamp(freq×2, 20, 10000). Takes effect at next streaming start. | SYSTem:STReam:LOSS:WINDow 500 | SCPI_SetFlowWindow |
| SYSTem:STReam:LOSS:WINDow? | Get current flow window size override (0 = auto) | SYSTem:STReam:LOSS:WINDow? | SCPI_GetFlowWindow |
| SYSTem:STReam:LOSS:GRACe | Set startup-drop grace window in seconds (range 0-60, default 3). Drops within this window of `STR:START` count only in `*DroppedBytes` totals; drops after also accumulate in `*DroppedBytesSteady` counters. See [#450](https://github.com/daqifi/daqifi-nyquist-firmware/issues/450). | SYSTem:STReam:LOSS:GRACe 5 | SCPI_SetLossGrace |
| SYSTem:STReam:LOSS:GRACe? | Get current startup-drop grace window in seconds | SYSTem:STReam:LOSS:GRACe? | SCPI_GetLossGrace |
| SYSTem:STReam:CONSumer:GRACe | Set transport grace window in seconds before auto-stopping streaming when all configured transports are unhealthy (range 5-300, default 60). See [#397](https://github.com/daqifi/daqifi-nyquist-firmware/pull/397) for the dead-transport auto-stop behavior (QUES bit 12). | SYSTem:STReam:CONSumer:GRACe 30 | SCPI_SetTransportGrace |
| SYSTem:STReam:CONSumer:GRACe? | Get current transport grace window in seconds | SYSTem:STReam:CONSumer:GRACe? | SCPI_GetTransportGrace |
| SYSTem:STReam:TEST:PATtern | **Diagnostic; present in release builds.** Set test pattern mode: 0=off (real ADC), 1=counter, 2=midscale, 3=fullscale, 4=walking, 5=triangle, 6=sine. Renamed from `STReam:TESTpattern` in [#323](https://github.com/daqifi/daqifi-nyquist-firmware/pull/323) — old spelling removed. | SYSTem:STReam:TEST:PATtern 1 | SCPI_SetTestPattern |
| SYSTem:STReam:TEST:PATtern? | **Diagnostic; present in release builds.** Query current test pattern (0=disabled) | SYSTem:STReam:TEST:PATtern? | SCPI_GetTestPattern |
| SYSTem:STReam:WIFI:FINd? | Search for the highest clean WiFi streaming rate and report it. Optional parameters are the start and maximum frequency in Hz, `SYST:STR:WIFI:FIN? <startHz>,<maxHz>` (`0`/absent = defaults; a negative value or one above `25000` is refused with `-222`, before anything changes). Requires the device powered up, `ActiveInterface=WiFi` (`SYST:STR:INT 1`), at least one public ADC channel enabled, no stream already running, **and a connected TCP client** (a USB caller with none is refused with `-200`, log `connect a TCP client first`; a TCP caller is its own client). The client check sees a connected socket, not a reader. A sweep sent over TCP ends by itself when its client leaves or stops reading (see `LINK_STALLED`, [#1492](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1492)). For a sweep sent over USB, a TCP client that stops reading, or leaves mid-sweep, is not detected, and the sweep can then hold the USB port for over 12 minutes ([#939](https://github.com/daqifi/daqifi-nyquist-firmware/issues/939)). Returns `recommendedHz,recommendedKBps,reason,ceilingHz,ceilingKBps` — `recommendedHz` is the soak-confirmed clean rate, clamped to the bench cap (`0` if none survived), and `recommendedKBps` is its wire rate when `recommendedHz` > 0 but is NOT zeroed when no streak locked, so clients must key on `recommendedHz` (#1239); the *ceiling* pair is the raw pre-soak arc/refine overestimate, kept so the soak correction stays visible. `reason` is one of `START_REFUSED`, `START_FAIL`, `NO_LINK`, `NO_CLEAN_SOAK`, `BENCH_CAP`, `LINK_SATURATED`, `HIT_MAX`, `NO_SAMPLES`, `LINK_STALLED` — see [WIFI:FINd? reason values](#wifiafind-reason-values). **While an iperf2 run is active ([#1506](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1506)):** refused with `-200` plus a `LOG_E`, whatever the stream interface. During an iperf2 run (a listening server counts) the log says `... an iperf2 run is active. SYST:WIFI:IPERF:STOP first.` A session started in the short window just after a run ends can still lose its WiFi to that run's queued auto-reset (`SYST:WIFI:IPERF:AUTOReset 1`, the default); see [#1511](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1511). This mirrors the existing rule that every `SYST:WIFI:IPERF:*` start is refused while streaming. The refusal comes after the checks above, and returns no reply row. The sweep also runs with SD enabled; the `START` rule of [#1529](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1529) does not apply to it. | SYSTem:STReam:WIFI:FINd?<br>SYSTem:STReam:WIFI:FINd? 1000,10000 | SCPI_WifiFindRate |

### Streaming Statistics Response Fields

`SYSTem:STReam:STATS?` returns the following key=value pairs:

| Field | Type | Description |
|-------|------|-------------|
| TotalSamplesStreamed | uint64 | Samples successfully queued from ISR to encoder. **Queued, not delivered**: a sample still queued at STOP is freed unsent by the session drain and is counted in `StopDiscardedSamples` below, so a host's exact delivered count is `TotalSamplesStreamed - StopDiscardedSamples` only when BOTH hold: no `STATS:CLEar` was issued while the session streamed, and nothing was lost after queueing (`UsbDroppedBytes`, `WifiDroppedBytes`, `SdDroppedBytes` and `EncoderDroppedSamples` all 0; a dropped packet's samples stay in `TotalSamplesStreamed` and are not stop discards, so with any of those nonzero the formula over-states delivery) ([#1390](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1390)). Across a mid-stream clear only `StopDiscardedSamples <= TotalSamplesStreamed` holds: samples queued before the clear are delivered after it and are in neither field, and 256 or more clears while samples are held back suspend discard counting until nothing is retained (an under-count, never an over-count). Deliberately left as the queued count: the `TimerISRCalls` invariant and the loss percentages are defined on it. |
| StopDiscardedSamples | uint32 | Samples that were queued (so already in `TotalSamplesStreamed`) and then freed unsent: encoded into a packet STOP abandoned before any byte of it was written, or freed by the session drain at STOP, or by its backstop at the next START, which runs before the stats clear and so books them to the session that queued them ([#1390](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1390), the drain is [#533](https://github.com/daqifi/daqifi-nyquist-firmware/issues/533)). At most one queue depth per session. **Not loss**: discarding the tail at STOP is by design, so it is excluded from every loss percentage (same exclusion as `ScanStaleDropped`). Delivered = `TotalSamplesStreamed - StopDiscardedSamples`. |
| StopDiscardedDioSamples | uint32 | DIO samples the same drain frees unsent ([#1390](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1390)). DIO has no streamed counter to subtract it from; this makes the discard visible rather than silent. Same exclusions as `StopDiscardedSamples`. |
| TotalBytesStreamed | uint64 | Total bytes encoded and offered to output buffers |
| QueueDroppedSamples | uint32 | Samples lost when the 700-sample queue is full |
| UsbDroppedBytes | uint32 | Bytes lost due to USB circular buffer full (16KB) |
| WifiDroppedBytes | uint32 | Bytes lost due to WiFi circular buffer full (14KB default; auto-balance raises it to 96KB when WiFi is the only active interface — `STREAMING_WIFI_WIFI_ONLY`, [#497](https://github.com/daqifi/daqifi-nyquist-firmware/issues/497)) |
| SdDroppedBytes | uint32 | Data the SD path could not take. **No fixed retry count** — the two paths differ: *multi-output* (USB+SD) counts a short write immediately with **no retry**, deliberately, so a stalled SD cannot block USB; *SD-only* spins and backs off up to a 10 s write timeout before counting. It no longer carries a split-file rotation strand: [#824](https://github.com/daqifi/daqifi-nyquist-firmware/issues/824) removed it by writing each file's header directly into the newly opened file instead of through the circular buffer, so a rotation no longer resets that buffer and those bytes simply become the new file's first data rows. [#838](https://github.com/daqifi/daqifi-nyquist-firmware/pull/838) made the rotation-drain's own failure exits count here too. Bytes lost to a failed write in the stop-time drain count here as well ([#915](https://github.com/daqifi/daqifi-nyquist-firmware/issues/915)). So do the bytes a closed file never got onto the card: those written since its last sync that worked, which a lost card takes with it ([#1445](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1445)). Such a file's manifest record carries `,PARTIAL`. Older firmware lost these bytes without counting them, 1.5 to 4 KB per lost card in the drops measured. |
| SdWriteCalls | uint32 | Total `disk_write()` invocations |
| SdWriteSectors | uint32 | Total sectors written to SD card |
| SdBytesWritten | uint64 | Total bytes confirmed written to SD card |
| SdWriteErrors | uint32 | `disk_write()` failures (covers CRC rejects, timeouts, all FatFS-level errors) |
| SdWriteMaxLatencyMs | uint32 | Worst-case single write latency in milliseconds |
| SdWriteAlignedCopies | uint32 | Writes requiring cacheable→aligned buffer copy (performance penalty indicator) |
| SdRingFillMaxBytes | uint32 | Most bytes the SD circular ring held in this session, including an add the ring refused (the ring at its fullest). Cleared by `SYST:STR:STATS:CLEar` (also mid-stream) and whenever a session starts: START, `SYST:STR:THRoughput` and `SYST:STR:WIFI:FINd?`. `SYST:STOR:SD:BENCHmark` is not a session: from when it starts until the next session or `STATS:CLEar`, this field and the two below it do not change, so a benchmark run after STOP leaves the last session's values. |
| SdRingMinFreeBytes | int32 | The SD ring's free space at that high-water mark; `-1` until a write has reached the ring. A session that lost SD data shows this near 0. |
| SdRingDrainWaitMaxMs | uint32 | Longest gap between drains of the SD ring while at least one full 512-byte sector was buffered: the whole no-drain window (`f_write`, `f_sync`, a file split's close and open, scheduling), where `SdWriteMaxLatencyMs` is one `disk_write`. A card stall the ring rode out shows a large value with `SdDroppedBytes` 0. Not covered: a failed write's remount discards the ring, so that loss shows only in `SdDroppedBytes`. |
| SdFreeBytes | int64 | **New in [#1167](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1167).** Free space on the SD card, in bytes, during and after an SD logging session. **Exact when read, in whole clusters, but not live:** it is FatFs's own free-cluster count times the cluster size, the same count `SYST:STOR:SD:SPACe?` reports. The query does no SD or SPI I/O, so it never takes the bus a session is writing on. The SD task refreshes the value about once a second while it writes, so a reading can be about a second old; `SdFreeAgeMs` says how old. `-1` until the first valid reading of the current stream: `SYST:STR:START` resets it, `SYST:STR:STATS:CLEar` does not. If the count becomes unavailable mid-session, the last valid value is kept, never replaced by a guess or a fresh scan. The value is also kept after `STOP`; read the card itself with `SPACe?`, which is unchanged and still refused during a session. Firmware before #1167 omits this field, so parse by key. |
| SdFreeAgeMs | int64 | **New in [#1167](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1167).** ms since the last valid reading in `SdFreeBytes`. It grows if the count becomes unavailable, and keeps growing after `STOP`. `-1` whenever `SdFreeBytes` is `-1`. |
| WifiTcpBytesSent | uint64 | Bytes accepted by WiFi radio `send()` (WiFi streaming only). Safe for multi-day sessions. |
| WifiTcpBytesConfirmed | uint64 | Bytes confirmed delivered by WiFi radio callback. If less than WifiTcpBytesSent, data was lost inside the radio module. |
| WifiTcpInFlight | uint32 | **New in [#1388](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1388).** Sends handed to the WiFi module whose completion has not arrived yet (at most 4). Every WiFi field in this reply comes from one snapshot, taken under the TCP write lock. **Drained, from one reply:** `WifiTcpInFlight` = 0 and `WifiCirbufProduced` = `WifiCirbufConsumed` means the WiFi send path holds no byte: none in the circular buffer, none in a write-buffer swap's staging buffer, none in the module. `WifiTcpBytesSent` − `WifiTcpBytesConfirmed` is then final for the epoch. Without this field a client can only infer "drained" from the counters standing still, which proves nothing in either direction. **Client contract:** if this field is absent or unparseable (firmware before #1388), the reading is **not judgeable**. Report n/a, never a pass and never a loss. **Resets:** `SYST:STR:START` and `SYST:STR:STATS:CLEar` zero Sent and Confirmed without waiting for sends still in flight. A completion that lands after the reset adds to Confirmed with its Sent erased, and that offset can cancel a real loss later in the epoch. So reset only after a drained reading, with nothing written to the TCP client in between. A TCP console's own replies go through this same send path, so the reply to a drained check is itself in flight when the next command arrives over TCP. Sending the reset over USB while the TCP client is idle avoids that. **Teardown:** closing the TCP client zeroes this field while the module may still owe completions for that connection. The WiFi driver discards those completions (it matches each one to its connection's session ID). So a teardown leaves its outstanding sends counted as unconfirmed in Sent − Confirmed, never hidden, and an epoch that spans a client teardown is not a clean epoch. |
| WifiTcpSendErrors | uint32 | WiFi send callback errors (negative sentBytes — real failures) |
| WifiTcpPartialSends | uint32 | Partial sends (callback confirmed fewer bytes than requested). **An elevated band around 23–26 KB/s of wire rate is EXPECTED** ([#500](https://github.com/daqifi/daqifi-nyquist-firmware/issues/500)) — though *expected* is established and *harmless* is **not**; see the warning at the end of this row. It keys on wire *byte* rate, not sample rate — 1×T1 @ 2250 Hz (24.7 KB/s) and 5×T1 @ 1250 Hz (23.6 KB/s) peak together — is near-zero below ~22 KB/s and low again by ~33 KB/s, and is not circular-buffer-size dependent (8 K → 64 K of `SYSTem:MEMory:WIFI:BUFfer` moves it ~14 %). `WifiTcpSendErrors` and `WifiDroppedBytes` were 0 throughout, but those see only negative `send()` returns and circular-buffer overflow — neither can see this shortfall. **⚠️ Do not read the band as proven lossless.** #500 concluded that; [#935](https://github.com/daqifi/daqifi-nyquist-firmware/issues/935) reopened it, because `WifiTcpBytesSent` − `WifiTcpBytesConfirmed` is identically `WifiPartialBytesMissing` when `WifiTcpSendErrors` = 0, and #500 reported *both* an exact `Sent` = `Confirmed` *and* a non-zero shortfall, which cannot both hold. Treat a rise as expected in this band but **not** yet proven harmless. (Earlier wording here read "indicates link pressure"; the measurements do rule back-pressure out — rates *above* the band push more bytes and produce far fewer partial sends, and congestion cannot produce a local maximum with quiet on both sides.) |
| WifiPartialBytesMissing | uint32 | Cumulative byte shortfall (`sendSize - sentBytes`) summed across all partial sends ([#367](https://github.com/daqifi/daqifi-nyquist-firmware/issues/367)). Inside the band documented on `WifiTcpPartialSends` above, this averages **11–19 B against the 1400 B send cap** (`WIFI_WBUFFER_SIZE` = `SOCKET_BUFFER_MAX_LENGTH`), i.e. ~1 % of a send, and stays roughly constant while the partial-send *frequency* varies with rate. **These bytes are not re-queued** — `TcpServerFlush` zeroes the write buffer immediately after a successful `send()` and no retry path exists, so this counts bytes the WINC did not accept and the firmware did not resend. Because `WifiTcpBytesSent` counts the *requested* length and `WifiTcpBytesConfirmed` the callback's, this field is identically their difference whenever `WifiTcpSendErrors` = 0. Whether that constitutes real stream loss is **open** — see [#935](https://github.com/daqifi/daqifi-nyquist-firmware/issues/935). |
| WifiTcpOverBytesExtra | uint32 | **New in [#956](https://github.com/daqifi/daqifi-nyquist-firmware/issues/956).** Cumulative byte EXCESS in the arithmetically-impossible direction — the completion confirmed MORE bytes than its own send offered (`sentBytes > sendSize`). A completion cannot legitimately do that, so any accrual here means it was paired with the wrong in-flight ring slot, or with no slot at all when `sendSize` was 0. It is the negative half of the pairing mismatch that `WifiPartialBytesMissing` silently discarded before #956, and it exists so that `WifiTcpBytesSent − WifiTcpBytesConfirmed == WifiPartialBytesMissing − WifiTcpOverBytesExtra` becomes a **checkable identity** rather than a hoped-for one, bounded by the same in-flight residual. **Absent on firmware that predates #956** — its presence is what distinguishes fixed firmware, so treat absence as *unfixed*, never as a zero. |
| WifiTcpInflightOverflow | uint32 | **New in [#956](https://github.com/daqifi/daqifi-nyquist-firmware/issues/956).** Sends refused because the in-flight ring was genuinely full, counted from inside `TcpServerFlush`'s own critical section — the authoritative check, as opposed to the two callers' unlocked pre-checks which remain only as a fast path. A refusal is **back-pressure, not an error**: the bytes stay in the circular buffer and the next drain retries them, so this is not a loss counter. **A non-zero value is expected under a contended link** once the cap is enforced under the lock; read its magnitude relative to link contention, not against zero. |
| WifiListenUptimeSec | uint32 | Seconds the TCP listen socket has been continuously open.  0 = currently closed.  Long values combined with the silent-failure log lines (per [#475](https://github.com/daqifi/daqifi-nyquist-firmware/issues/475)) help spot stuck listen sockets even when other fields report healthy state. |
| WifiAcceptFails | uint32 | `SOCKET_MSG_ACCEPT` arrived with a NULL message. Single-writer (`SocketEventCallback`). Live counter. |
| WifiClientForceClosed | uint32 | Self-heal action count: dead TCP client force-closed. ⚠ **Structurally always 0 on current firmware** — the counter shipped ([#560](https://github.com/daqifi/daqifi-nyquist-firmware/issues/560) Opt 0) but the self-heal action that would increment it (Opt 1) has not. A reading of `0` therefore means **the feature is absent**, NOT that no client needed force-closing. Declared as `0 until Opt 1` in `wifi_tcp_server.h`. |
| WifiListenReopens | uint32 | Self-heal action count: host re-listen. ⚠ **Structurally always 0** — same mechanism as `WifiClientForceClosed`; awaits [#560](https://github.com/daqifi/daqifi-nyquist-firmware/issues/560) Opt 2. `0` means the action does not exist yet. |
| WifiListenHardResets | uint32 | Self-heal action count: WINC `HardReset` escalations. ⚠ **Structurally always 0** — awaits [#560](https://github.com/daqifi/daqifi-nyquist-firmware/issues/560) Opt 3. `0` means the action does not exist yet. |
| EncoderFailures | uint32 | Encode attempts that returned 0 bytes with data available — the event only; it implies nothing about how many samples that call consumed ([#970](https://github.com/daqifi/daqifi-nyquist-firmware/issues/970)) |
| EncoderDroppedSamples | uint32 | Samples an encoder consumed from a queue and then failed to emit (a real loss). Since [#970](https://github.com/daqifi/daqifi-nyquist-firmware/issues/970) it is booked by the encoder that destroyed the sample (`Streaming_ReportEncoderSampleLoss()`), not inferred from a zero-byte return — so it no longer counts still-queued samples that a later call re-encodes successfully. Reads 0 in sessions where nothing was actually destroyed, including sustained encoder-buffer-full conditions. `Json_Encode` reports from its oversize-sample drop arm; `csv_Encode` reports from its oversize-row eviction arm — a row that cannot fit the encoder buffer is discarded, and it books **one** drop per discarded row regardless of how many queue heads composed it (an AIN+DIO row is one lost row), and books nothing when the pop finds the queue already torn down; `Nanopb_EncodeStreamingFast` reports from both paths that destroy an already-popped sample (the AIN-message encode failure and the standalone-DIO fallback). The protobuf AIN path can return a non-zero byte count while booking a loss, so this counter can move while `EncoderFailures` does not — **do not treat the two as paired.** |
| T1ArdyMisses | uint32 | Ticks where a Type 1 (dedicated-module) channel's `ARDY` flag was not set when the deferred streaming task performed its direct result-register read ([#541](https://github.com/daqifi/daqifi-nyquist-firmware/issues/541)). Expected 0 (the T1 conversion completes ~1.3 µs after the hardware trigger; the task reads several µs later). A miss leaves that channel's validMask bit clear for the tick — one empty field pair in CSV output. Observed only under sample-pool saturation (<0.1% of ticks). |
| EosOverruns | uint32 | The end-of-scan deferred task got ≥2 notifications before it serviced one ([#541](https://github.com/daqifi/daqifi-nyquist-firmware/issues/541)). Monitoring-channel readout is decimated/overwritten, but the streamed *user*-channel data stays fresh — so this is a staleness indicator, **excluded** from the loss total/percentage. |
| ClippedSamples | uint64 | Samples in which at least one enabled channel sat at a rail ([#814](https://github.com/daqifi/daqifi-nyquist-firmware/issues/814)). Cumulative per session, cleared by `SYST:STR:STATS:CLEar`. 64-bit because a fully railed channel makes this **equal** to `TotalSamplesStreamed`. **Not loss**: the sample was delivered, so it is absent from every loss percentage. Counted only for samples actually **delivered** — a tick dropped to pool exhaustion or a full queue does not inflate it. |
| ClippedChannelMask | uint32 | Bitwise OR of the channel SLOTS seen at a rail this session — bit *j* is the *j*-th enabled channel in the session, matching `validMask`, **not** a board channel number ([#814](https://github.com/daqifi/daqifi-nyquist-firmware/issues/814)). |
| CatchUpSamples | uint32 | Streaming iterations that began with another tick **already pending** — the deferred task was catching up rather than keeping pace ([#735](https://github.com/daqifi/daqifi-nyquist-firmware/issues/735)). Those iterations may emit a value belonging to a **later tick than their timestamp**: the stamp is counter-derived ([#722](https://github.com/daqifi/daqifi-nyquist-firmware/issues/722)) and fixed when the iteration runs, but the value is read live from the one-deep `BOARDDATA_AIN_LATEST` slot, which the priority-1 ADC data-ready ISRs keep overwriting during a backlog drain. An **upper bound** — a backlog makes the skew possible, not certain. **Excluded** from the loss total: the sample is streamed and its value is real, only its attribution to a tick is uncertain (same exclusion as `EosOverruns`). `ScanStaleDropped` does **not** cover this — that fires when a scan fails to *complete*, and during catch-up the scan completes normally. **Measured 0 at the enforced cap** for 1×T1, 5×T1, 11×T2, 16ch CSV and 16ch PB (real ADC over USB, 2026-08-21); it becomes non-zero only well past cap under `BENCHmark 1`, and even then stays under 0.1% while `QueueDroppedSamples` dominates. A client doing absolute phase alignment, or correlating samples against edge events, should treat a non-zero value here as "the stamp-to-value offset is not fixed in this session". **Correction ([#1723](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1723)):** on firmware up to v3.10.0, a long USB staging copy inside a critical section made it non-zero at cap: 3 in one 30-minute USB CSV 5×T1 run at 8533 Hz, and 10 after three 2 s host read pauses. |
| TimerTicksLost | uint32 | **New in [#1725](https://github.com/daqifi/daqifi-nyquist-firmware/pull/1725) (not yet released; absent on v3.10.0 and earlier).** Period matches of the streaming timer that got **no ISR of their own** ([#1723](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1723)). The timer interrupt is one flag: while interrupts stay masked for longer than a sample period, a second match lands on the still-pending flag and the two share one ISR. That sample is **never taken**, and since timestamps are `base + tickIndex × period`, **every later timestamp in the session is one period early** (keeping them true is [#1726](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1726)). Counted in the timer ISR against the free-running TMR6 timestamp counter, on a schedule anchored on the first tick's exact match. No other field sees it: `TimerISRCalls == TotalSamplesStreamed + QueueDroppedSamples` holds regardless. **Not** in `SampleLossPercent` — a client judging a session lossless must check this field too. Expected 0. Cleared at START and by `SYSTem:STReam:STATS:CLEar`. |
| ScanStaleDropped | uint32 | Streaming ticks where the shared MODULE7 scan was armed but its EOS had **not** fired by the next hardware trigger ([#557](https://github.com/daqifi/daqifi-nyquist-firmware/issues/557)/[#563](https://github.com/daqifi/daqifi-nyquist-firmware/issues/563)) — the prior scan didn't complete (scan-busy / frozen data, the [#539](https://github.com/daqifi/daqifi-nyquist-firmware/issues/539) condition). A **separate** staleness metric, **not** folded into `SampleLossPercent` (the sample was still streamed, just with frozen data — same exclusion as `EosOverruns`). ~0 with the scan rate cap in place; non-zero flags over-rate / NOCAP scan-busy operation. **Lifetime counter, never reset by the startup grace window** — see `ScanStaleDroppedSteady` below for the post-grace subset. |
| ScanStaleDroppedSteady | uint32 | Post-grace subset of `ScanStaleDropped` above ([#1018](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1018)) — increments beside the raw counter, in the same TIMER_5 ISR, only once the startup grace window (`SYSTem:STReam:LOSS:GRACe`, default 3 s) has expired for the session. This — not the raw `ScanStaleDropped` — is the term folded into the session-end `LOG_E` "Stream end: lost ..." summary's total loss figure; before #1018, that summary used the raw counter and could mislabel an in-grace-window scan freeze as post-grace loss. |
| TimerISRCalls | uint64 | Actual streaming timer ISR entry count this session ([#265](https://github.com/daqifi/daqifi-nyquist-firmware/issues/265)). Distinguishes "timer firing at requested rate" from downstream bottlenecks. Invariant: `TimerISRCalls == TotalSamplesStreamed + QueueDroppedSamples`. Compare against `freq × duration` to detect rate-limiting at the PIC32MZ ~90 kHz hardware ceiling. |
| SampleLossPercent | uint32 | `QueueDroppedSamples / (TotalSamples + Dropped) * 100`. Integer percent, truncated, so **any loss below 1% reads `0`** ([#1249](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1249)); use `SampleLossPPM` for sub-1% loss. |
| SampleLossPPM | uint32 | The same ratio in parts per million: `QueueDroppedSamples * 1000000 / (TotalSamples + Dropped)`, so a 0.44% loss reads about `4400`. Emitted right after `SampleLossPercent`. Firmware before [#1249](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1249) omits it; parse by key. |
| PoolExhaustedSamples | uint32 | Sub-counter of `QueueDroppedSamples`: `AInSampleList_AllocateFromPool()` returned NULL — **the sample pool depth is too shallow for the rate** ([#499](https://github.com/daqifi/daqifi-nyquist-firmware/issues/499)). |
| QueueOverflowSamples | uint32 | Sub-counter of `QueueDroppedSamples`: `AInSampleList_PushBack()` failed — **`streaming_Task` drain too slow** (queue full while the pool still has slots) ([#499](https://github.com/daqifi/daqifi-nyquist-firmware/issues/499)). `QueueDroppedSamples` is the sum of these two. |
| QueueDroppedSamplesSteady | uint32 | Post-grace subset of `QueueDroppedSamples`. See **Steady counters** below. |
| EncoderFailuresSteady | uint32 | Post-grace subset of `EncoderFailures`. See **Steady counters** below. |
| EncoderDroppedSamplesSteady | uint32 | Post-grace subset of `EncoderDroppedSamples`. See **Steady counters** below. |
| DioDroppedSamples | uint32 | **Retired by [#1570](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1570); always 0.** Kept for clients that read it. It counted DIO samples lost because the separate DIO queue was full ([#296](https://github.com/daqifi/daqifi-nyquist-firmware/issues/296)). Since #1570 each tick's digital sample rides in its analog sample set, so it is lost only with its set, and counted there (`QueueDroppedSamples`, `EncoderDroppedSamples`). |
| DioDroppedSamplesSteady | uint32 | Post-grace subset of `DioDroppedSamples`; **always 0 since #1570**. See **Steady counters** below. |
| CircularBufferEndBytes | uint32 | Bytes still sitting in the WiFi circular buffer at Stop — data produced but never drained to the wire. |
| UsbBytesSent | uint64 | Bytes handed to the USB CDC wire (`UsbCdc_GetWireBytesSent()`). |
| UsbHostHaltClears | uint32 | Host `CLEAR_FEATURE(ENDPOINT_HALT)` requests on the bulk IN endpoint: the host's pipe recovery after USB transaction errors. The device keeps the transfer in flight across each one. A non-zero count means the host link is taking errors; a host on such a link can also lose data in its own driver stack, which the device cannot see, so verify large transfers with `SYST:STOR:SD:CRC?`. Cumulative since boot; `SYST:STR:STATS:CLEar` does not reset it. ([#1361](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1361)) |
| UsbHostRxHaltClears | uint32 | Host `CLEAR_FEATURE(ENDPOINT_HALT)` requests on the bulk OUT endpoint: the host resetting its OUT (host-to-device) pipe, for example after cancelling a write. Counted only; the device clears the halt the way the USB stack always has. `UsbHostHaltClears` does not include these. Cumulative since boot (#1455). |
| UsbWriteDropBytes | uint64 | Bytes of a previous opener's USB reply that the device discarded when a new host opened the port (DTR 0 to 1): the write in flight at that moment, counted whole, plus the bytes queued behind it. They are deliberately not sent to the new opener. The in-flight write is counted whole even if the old host had already received part of it, so this is an upper bound. Cumulative since boot. ([#1361](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1361)) |
| UsbReopenAborts | uint32 | Port opens (DTR 0 to 1) that abandoned the previous opener's USB reply: an SD:GET or SD:LISt still running, or a write still in flight, is dropped so the new opener does not receive it. Cumulative since boot. ([#1361](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1361)) |
| UsbSuspendEvents | uint32 | USB `SUSPENDED` events the application received (the host stopped bus traffic, e.g. a PC sleep or selective suspend). Cumulative since boot. A boot normally reads `UsbSuspendEvents=1 UsbResumeEvents=0 UsbResetEvents=1 UsbConfiguredEvents=1`: the bus idles before enumeration, and the enumeration reset ends that suspend without a `RESUMED`. Compare against that baseline, not against 0. Diagnostic only; readable over TCP while USB is not answering (`UsbCdc_GetBusEventSnapshot()`). ([#1449](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1449)) |
| UsbResumeEvents | uint32 | USB `RESUMED` events received. A plain suspend and resume moves only this and UsbSuspendEvents. Cumulative since boot. |
| UsbResetEvents | uint32 | USB bus `RESET` events received (the host re-enumerating the device; 1 after a normal boot). Cumulative since boot. |
| UsbConfiguredEvents | uint32 | USB `CONFIGURED` events received (the host selected the configuration; needed before the port can be opened). A reset with no matching rise here means the re-configuration never reached the application. Cumulative since boot. |
| UsbDeconfiguredEvents | uint32 | USB `DECONFIGURED` events received. Cumulative since boot. |
| UsbCdcState | 0-4 | The CDC session state: 0 INIT, 1 PROCESS (serving the host), 2 BEGIN_CLOSE, 3 WAIT (parked until the host asserts DTR), 4 CLOSED. |
| UsbConfigured | 0/1 | 1 after the last `CONFIGURED` the application received, 0 after a reset, a deconfigure, an error, or a VBUS detect or removal (cable plug/unplug). |
| UsbTaskPasses | uint32 | Finished passes of the USB task, about one per millisecond. Not moving between two reads means the task is stuck. Cumulative since boot, like every count in this group; the group is readable over TCP while USB input is not answering (`UsbCdc_GetRxSnapshot()`, #1449). |
| UsbReadArmed | 0/1 | 1 while the CDC layer waits for the host's next data. Always 0 when read over USB, because that command is still being served. |
| UsbReadPendingBytes | uint32 | Received bytes the CDC layer holds and has not finished processing. Read over USB, it counts this command's own bytes. |
| UsbReadSubmitFails | uint32 | Read requests the USB stack refused. |
| UsbReadLastResult | int32 | Result of the last read request: 0 = OK, anything else is a `USB_DEVICE_CDC_RESULT` error. |
| UsbReadsCompleted | uint32 | Read requests the USB stack handed back, whatever their status. |
| UsbRxIrpQueued | 0/1 | 1 while the USB driver holds a read for the bulk OUT endpoint. `UsbReadArmed` = 1 with this at 0 means the driver lost the read, or finished it without telling the CDC layer. |
| UsbRxPacketReady | 0/1 | 1 while a received packet waits in the endpoint's hardware buffer (RXPKTRDY). The host cannot send more until it is taken. |
| UsbRxDmaChannels | bit mask | USB-DMA channels copying a packet from that endpoint: bit n is channel n + 1. 0 = none. |
| UsbRxDmaEnabled | bit mask | Of those channels, the ones whose enable bit is still set. The manual does not say the bit clears when a copy ends, so use `UsbRxDmaRemaining` to judge that. |
| UsbRxDmaRemaining | uint32 | Bytes those channels have still to copy. 0 with a channel set means the copy finished but its completion was not handled. |
| UsbRxDmaErrors | uint32 | USB-DMA bus errors on a receive channel. The driver skips such a channel without completing its read. |
| UsbTxDmaErrors | uint32 | The same on a transmit channel. |
| UsbWriteStalled | 0/1 | 1 while the USB write-stall latch is set: a write or flush waited past its timeout, so later waits return at once and new stream data is dropped and counted. Cleared by the stuck transfer's completion or a DTR assert. Readable over TCP while USB is not answering (`UsbCdc_GetWriteStallState()`). |
| UsbWriteInFlight | 0/1 | 1 while a USB transfer is still waiting for its completion; nothing new, a SCPI reply included, goes out on USB until it completes. |
| UsbWriteStallAgeMs | uint32 | Milliseconds since the latch was set, 0 while it is clear. Can read 0 for up to one tick after the latch is set. |
| WifiCirbufProduced | uint32 | Cumulative bytes written INTO the WiFi circular buffer (`wCirbuf.producedBytes`). |
| WifiCirbufConsumed | uint32 | Cumulative bytes read OUT of the WiFi circular buffer (`wCirbuf.consumedBytes`). `Produced − Consumed` is the current backlog. |
| WifiCirbufBufSize | uint32 | Current WiFi circular buffer capacity in bytes (`wCirbuf.buf_size`) — varies with auto-balance. |
| WifiWriteBufferRejectedCalls | uint32 | Write attempts refused because the WiFi circular buffer had no room. |
| WifiWriteBufferRejectedBytes | uint32 | Cumulative bytes refused by those rejected calls. |
| WifiListenState | uint32 | TCP listen-socket state: **0 = closed, 1 = open**. Derived as `serverSocket >= 0`. (`2 = suspect` is reserved for a future watchdog and is never emitted today.) |
| WifiSocketOpenFails | uint32 | `socket()`/`bind()` HIF-send failure inside `OpenSocket`. **Nonzero indicates WINC TCP-table exhaustion.** Written from two tasks, guarded by a critical section at every write site. |
| WifiListenFails | uint32 | `SOCKET_MSG_LISTEN` reported a non-zero status. Single-writer (`SocketEventCallback`). |
| WifiAcceptRefused | uint32 | The one-client policy refused a second connect. **A climbing value indicates zombie-connection churn**, not normal use. Single-writer. |
| WifiIdleClosed | uint32 | TCP console connections closed by the idle timeout ([#663](https://github.com/daqifi/daqifi-nyquist-firmware/issues/663)/[#676](https://github.com/daqifi/daqifi-nyquist-firmware/issues/676)). See `SYSTem:COMMunicate:LAN:IDLEtimeout`. |
| WifiIpConflicts | uint32 | Times the WINC reported that the address it was given is already in use on the network (`M2M_WIFI_RESP_IP_CONFLICT`, [#1324](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1324)). Each event also logs one `LOG_E` (read with `SYSTem:LOG?`). Counts only; the firmware does not re-run DHCP. 0 on a clean network. Cleared by `SYSTem:STReam:STATS:CLEar`. |
| WincZeroGrants | uint32 | Times the WiFi module answered a TX buffer request with address 0, i.e. had no buffer to give ([#1592](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1592)); each such send fails with `M2M_ERR_MEM_ALLOC`. A handful under load is a busy module. Hundreds a second, with almost no real grants among them, is a module whose buffers have leaked: firmware before #1592 could leak one buffer per SPI response lost on the shared bus, until every send failed (mDNS `rc=-9` storms, no TCP) and only `SYSTem:COMMunicate:LAN:APPLY` recovered. Cleared by `SYSTem:STReam:STATS:CLEar`. |
| WincZeroGrantResets | uint32 | Times the firmware reset the WiFi module because, over a 5 s window, at least 100 buffer requests got address 0 and they were at least 95 % of all requests, the latest under 1 s old ([#1592](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1592)). Each also logs one `LOG_E` and sets QUES bit 7. WiFi is down while the module reinitialises and reconnects. 0 on a healthy module. Cleared by `SYSTem:STReam:STATS:CLEar`. |
| WincInitFaultResets | uint32 | Times the firmware reset the WiFi module because a module init failed and left the WINC driver in its error state, which nothing else clears ([#1602](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1602)). Before #1602 WiFi then stayed down until `SYSTem:COMMunicate:LAN:POWer 0`/`1`; `APPLY` did not recover it. Each reset waits longer before its retry than the last (2 s doubling to 60 s), starting from 2 s again once an init succeeds or WiFi is turned off or re-applied; one `LOG_E` per run of failures. 0 on a healthy module. Cleared by `SYSTem:STReam:STATS:CLEar`. |
| WifiStaDisconnects | uint32 | STA link-loss episodes: times the WINC ended an **established** link outside an `APPLY`. A link is established once it holds a DHCP lease. A connect attempt that fails is **not** counted here, however far it got (a wrong passphrase can briefly report connected during the handshake); it has its own `WiFi STA Disconnected` `LOG_E` with a nonzero error code. A failure while an episode is open does not open another. Since boot or `SYSTem:STReam:STATS:CLEar`; **not** zeroed by a stream START. A `STATS:CLEar` while an episode is open **re-counts** it: this reads 1 and `WifiStaReconnectAttempts` its attempts so far, so `WifiStaReconnects` never exceeds this field ([#1580](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1580)). |
| WifiStaReconnectAttempts | uint32 | Connect requests issued while a link-loss episode was open (failed and successful). Same lifetime as `WifiStaDisconnects`. |
| WifiStaReconnects | uint32 | Episodes that ended with the link established again (a new DHCP lease). Each also logs one `LOG_E`, `WiFi STA link restored: re-associated after N attempts, T ms`, visible at the default log level. An episode interrupted by a power-down to standby (`SYSTem:POWer:STATe 0`), a WINC hard reset (including the lost-transfer reset), a reboot, a WiFi firmware update or an `APPLY` is abandoned and **not** counted. Same lifetime as `WifiStaDisconnects`. |
| WifiStaLastReconnectMs | uint32 | Duration of the most recent counted episode, from the disconnect to the new lease, in ms. 0 = none since boot or the last `STATS:CLEar`. |
| WifiAcceptAdopted | uint32 | Accepts where the WINC handed the new connection the socket number the server still held for a connection already gone at the chip. The server forgets the held client and serves the new one instead of refusing it ([#1410](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1410), added by [#1428](https://github.com/daqifi/daqifi-nyquist-firmware/pull/1428)). Received bytes the server has not yet processed when it adopts are **discarded**: nothing on the device can tell whether they came from the old connection or the new one, so a command sent in that window gets no reply. The `SYSTem:LOG?` line `TCP: accept reused held sock=<n>: old client gone, adopting; <k> rx bytes discarded` reports how many. Occasional values are normal after a client vanishes without closing. Single-writer. Cleared by `SYSTem:STReam:STATS:CLEar`. |
| WifiAdoptLatchedAbortSkips | uint32 | Adopted connections (see WifiAcceptAdopted) whose first receive reported `SOCK_ERR_CONN_ABORTED` before any data, taken as the previous connection's undelivered reset and skipped once, with the receive re-armed. It is armed only when that previous connection had no receive outstanding at the WiFi module. Any other reply, and any second error, closes as before. Each count is a client that would previously have been dropped before its first reply ([#1418](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1418)). Cleared by `STATS:CLEar` |
| WifiRecvSessionDiscards | uint32 | RECV completions the WINC driver dropped because their session did not match the socket's current session (a receive armed for a previous connection on a reused socket number). Nonzero is the observable for [#1433](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1433) (added by [#1428](https://github.com/daqifi/daqifi-nyquist-firmware/pull/1428)). Expected 0. Cleared by `SYSTem:STReam:STATS:CLEar`. |

**Steady counters (`*Steady`).** Every `*Steady` field is the **post-grace subset** of the counter it is named after. Drops inside the first `SYSTem:STReam:LOSS:GRACe` seconds of a session (0–60, default 3) increment **only** the total; drops after the grace window expires increment both ([#450](https://github.com/daqifi/daqifi-nyquist-firmware/issues/450)). So **`Steady` is real data loss after the pipeline stabilises, and `Total − Steady` is the startup-window transient.** A nonzero total with a zero `Steady` is a healthy warm-up, not a fault.
| ByteLossPercent | uint32 | `(USB + WiFi + SD dropped) / TotalBytesStreamed * 100` (can exceed 100% with multiple active outputs) |
| WindowLossPercent | uint32 | Sliding-window sample loss percentage (0-100), updated every N samples. Window size = `clamp(freq×2, 20, 10000)` or explicit override via `SYST:STR:LOSS:WINDow`. Threshold for QUES bit 4 configurable via `SYST:STR:LOSS:THREshold` (default 5%). |
| MidStreamRefusals | uint32 | Commands refused by the #1353 mid-stream gate (`-221`) in this session, on either transport. Only the first refusal of a session is logged. Cleared by `SYST:STR:STATS:CLEar` and when a session arms. **A refusal in START's own pre-arm window is refused and logged but not counted**: the arm-time clear zeroes it. |
| UsbRingMinFreeBytes | int32 | The least free space a stream write found in the USB write ring this session (cleared with the SD ring fields: by `SYST:STR:STATS:CLEar` and whenever a session starts), including an add the ring refused for space; `-1` until a stream write has reached the ring. Headroom, not loss: a host read pause the ring rode out shows a low value with `UsbDroppedBytes` 0. SCPI replies on USB share this ring, so space they hold shows up at the next stream write, but replies are not measured themselves: the value freezes when the stream stops, and a reply after STOP (or an `SD:GET`, which may shrink the ring to its idle size) does not change it. A session that never filled the ring reads close to its size (`SYSTem:MEMory:USB:BUFfer?`). The last line of the reply. |
| UsbDroppedBytesSteady | uint32 | Subset of `UsbDroppedBytes` that occurred after the startup-grace window. Configurable via `SYST:STR:LOSS:GRACe` (default 3 s).  Total − Steady = startup-transient drops. See [#450](https://github.com/daqifi/daqifi-nyquist-firmware/issues/450). |
| WifiDroppedBytesSteady | uint32 | Subset of `WifiDroppedBytes` post-grace.  Same semantics as above; useful for distinguishing AP-mode association/encoder ramp loss from real-data loss. |
| SdDroppedBytesSteady | uint32 | Subset of `SdDroppedBytes` post-grace. |
| ReadLoopMaxNs | uint64 | **New in [#251](https://github.com/daqifi/daqifi-nyquist-firmware/issues/251).** Longest single tick of `_Streaming_Deferred_Interrupt_Task`'s per-channel read loop, in nanoseconds — the ADC-side term of the NQ1 streaming cap, isolated for the first time since the read path was rebuilt by #292/#369/#541. **Wall time**: an interrupt that preempts the loop is counted inside it, so this is the worst tick *seen*, not the loop's own worst case. Present only in a `READ_LOOP_PROFILE` build — **the default**, unlike #388's `PB_PROFILE_COUNTERS` below (`-DREAD_LOOP_PROFILE=0` removes both `ReadLoop*` fields and their format strings entirely). |
| ReadLoopMeanNs | uint64 | **New in [#251](https://github.com/daqifi/daqifi-nyquist-firmware/issues/251).** Mean per-tick time of that same loop, in nanoseconds, over every tick that reached it since the last clear (not every tick — a pool-exhausted tick skips the loop). Divide by the enabled channel count for a per-channel figure; compare a T1-only config against a T2-only config to separate the ARDY-direct branch from the LATEST-cache branch. Integer nanoseconds, not microseconds, because a 1-channel loop is under 1 µs — integer µs would print 0 exactly where the T1 sizing question needs a real number. Conversion uses `CORETIMER_FrequencyGet()` at read time (not a hardcoded SYSCLK/2 constant), so it stays correct across the 200/252 MHz builds. Bench-measured (an NQ1 bench board, all 16 acceptance-matrix configs at their live enforced cap): 1925–23191 ns mean depending on channel count/format, 1210–3064 ns/channel, all clean (zero new drops) at cap. Decision this measurement settled: T1-direct and T2-LATEST cost almost the same per channel, and the whole loop is only ~6% of one tick even at 16 channels — a DMA batch read on the T1 branch cannot move the cap meaningfully, so #251 closed that idea rather than opening a follow-on. |

**PB profile counters** (only present when firmware is built with `PB_PROFILE_COUNTERS=1` — see [#388](https://github.com/daqifi/daqifi-nyquist-firmware/issues/388), **default OFF**, unlike `READ_LOOP_PROFILE` above). All cycle fields are raw `_CP0_GET_COUNT()` differences at SYSCLK/2 = 100 MHz — divide by 100 for microseconds, by 1e8 for seconds. Used to identify the bottleneck in PB streaming (encoder vs encoder→circular copy vs circular→DMA copy vs DMA wire time vs DMA idle).

| Field | Type | Description |
| ----- | ---- | ----------- |
| PbEncodeCycles | uint64 | Accumulated time inside `Nanopb_EncodeStreamingFast` |
| PbEncodeMaxCycles | uint32 | Worst-case per-call encoder time |
| PbEncodeBytesOut | uint64 | Total bytes produced by the encoder |
| UsbWriteBufCycles | uint64 | Time inside `UsbCdc_WriteToBuffer` — the encoder → USB circular buffer copy |
| UsbDmaCopyCycles | uint64 | Time inside `CircularBuf_ProcessBytes` — the circular buffer → DMA staging buffer copy |
| UsbDmaPendingCycles | uint64 | Per-DMA-transfer wire time from `USB_DEVICE_CDC_Write()` success to `WRITE_COMPLETE` event. Sums to (total transfers) × (per-transfer wire time). |
| UsbDmaIdleCount | uint32 | USB state-machine iterations where the prior DMA transfer was still pending — the "bus idle window" between completion and next transfer start. High values suggest single-in-flight DMA is the bottleneck. |

**Session lifecycle:** Stats are cleared automatically when a new streaming session starts (`STR:START`). They are preserved after `STR:STOP` so the user can query them. A `LOG_E` summary is automatically written at session end if any data was lost (retrieve via `SYSTem:LOG?`).

**Thread safety:** 64-bit counters use critical sections for atomic updates on 32-bit PIC32MZ. `STATS?` returns an atomic snapshot of all fields. `TimerISRCalls` lives in a separate volatile global written only by the timer ISR (priority 1, no concurrent writers); the snapshot read is taken inside the same critical section, which blocks the timer ISR for coherent 64-bit access.

**Diagnostic logic for `TimerISRCalls`:**
- `TimerISRCalls < freq × duration` → timer is rate-limited (PIC32MZ ~90 kHz hardware ceiling for the streaming ISR + Harmony dispatch)
- `TimerISRCalls == TotalSamples + QueueDropped` → every ISR is fully accounted for between the ISR and the deferred task
- `QueueDroppedSamples > 0` → sample pool exhausted (encoder/output too slow for the rate the timer is firing)
- `UsbDroppedBytes / SdDroppedBytes > 0` → encoder is fine but transport can't keep up

**Per-interface coverage:** WiFi has full pipeline tracking (BytesSent/BytesConfirmed/SendErrors/PartialSends) because the radio transport is non-deterministic. USB and SD only track buffer overflow drops — their transports are deterministic (USB CDC is protocol-ACKed, SD writes are synchronous), so "sent == confirmed" by definition.

### Test Pattern Streaming Mode

Test pattern mode replaces real ADC values with synthetic data for deterministic regression testing and benchmarking. The real ISR timing is preserved — patterns only override the ADC value field.

**SCPI Commands:**
```bash
SYSTem:STReam:TEST:PATtern <pattern>   # Set pattern (0=off, 1-6)
SYSTem:STReam:TEST:PATtern?            # Query current pattern
```

**Pattern Types:**

| Pattern | Name | Value Generated | Use Case |
|---------|------|----------------|----------|
| 0 | Off | Real ADC data | Normal operation |
| 1 | Counter | `(sampleCount + channelId) % (adcMax+1)` | Integrity verification — PC can predict exact values |
| 2 | Midscale | `adcMax / 2` | Consistent encoding size across CSV/JSON/ProtoBuf |
| 3 | Fullscale | `adcMax` | Worst-case ProtoBuf variable-length encoding |
| 4 | Walking | `(sampleCount * (channelId+1)) % (adcMax+1)` | Multi-channel visual verification |
| 5 | Triangle | Ramps 0→adcMax→0, period=2*(adcMax+1) | Realistic waveform, staggered per channel |
| 6 | Sine | 256-sample sine wave, scaled to [0, adcMax] | Realistic signal testing, 45° phase offset per channel |

- `adcMax` = max raw ADC code = Resolution - 1 (4095 for MC12bADC 12-bit, 262143 for AD7609 18-bit)
- Pattern is runtime-only (not persisted to NVM, resets on reboot)
- Sample counter resets at each `STR:START` for deterministic sessions
- All encoding formats and output interfaces work normally with test patterns

### Streaming Throughput Benchmarking

**Response fields** (this reply is distinct from `SYSTem:STReam:STATS?`):

| Field | Type | Description |
|---|---|---|
| SamplesPerSec | uint32 | `TotalSamples × 1000 / DurationMs`. 0 if the measured duration was 0. |
| BytesPerSec | uint32 | `TotalBytes × 1000 / DurationMs`. 0 if the measured duration was 0. |
| TotalBytes | uint64 | Bytes **encoded**, the same counter as `TotalBytesStreamed` in the STATS reply. It can exceed the bytes delivered by the one packet abandoned at STOP; that packet's samples are in `StopDiscardedSamples` ([#1470](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1470)). |
| PoolExhausted | uint32 | ⚠ **Same counter as `PoolExhaustedSamples`** in the STATS reply, under a shorter name. Sample pool depth too shallow for the rate ([#499](https://github.com/daqifi/daqifi-nyquist-firmware/issues/499)). |
| QueueOverflow | uint32 | ⚠ **Same counter as `QueueOverflowSamples`** in the STATS reply, under a shorter name. `streaming_Task` drain too slow ([#499](https://github.com/daqifi/daqifi-nyquist-firmware/issues/499)). |

`QueueDropped` in this reply is the sum of the two above, kept for backward compatibility.

| SCPI Command | Description | Example | Firmware Callback |
| -- | -- | -- | -- |
| SYSTem:STReam:BENCHmark \<0\|1\|2\> | **Diagnostic; present in release builds.** Set benchmark mode. **0=OFF (normal)**: production mode with frequency cap and real ADC. **1=NOCAP**: bypasses frequency cap; real ADC still runs (measures end-to-end including ADC). **2=PIPELINE**: bypasses frequency cap AND skips ADC entirely (encoder operates on synthetic data only — requires a non-zero `STR:TEST:PATtern`, otherwise the streaming task rejects mode 2). Use 1 to characterize realistic ceilings, 2 to isolate encoder + transport from ADC cost. | SYST:STR:BENCH 1 | SCPI_SetBenchmarkMode |
| SYSTem:STReam:BENCHmark? | **Diagnostic; present in release builds.** Query benchmark mode (0=normal, 1=nocap, 2=pipeline) | SYST:STR:BENCH? | SCPI_GetBenchmarkMode |
| BENCHmark? | **NOT IMPLEMENTED.** A bare, namespace-less `BENCHmark?` is registered against the placeholder callback, so it answers `-200 Execution error` and logs `... registered but not implemented` (`SYSTem:LOG?`), rather than `-113`. It is **not** a shorthand for `SYSTem:STReam:BENCHmark?` above — use the full form. | BENCHmark? | SCPI_NotImplemented |
| SYSTem:STReam:THRoughput \<freq\>,\<duration_sec\> | **Diagnostic; present in release builds.** Self-contained benchmark: enables benchmark mode + test pattern 2, streams for duration, stops, returns all stats. Blocks SCPI during execution. ⚠ **Sent over USB with the stream on USB, the run is buffered and nothing is transmitted until it ends** ([#1512](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1512)). The figures are meaningful only while the whole run fits in the 64 KiB USB buffer. Past that, `TotalBytes` stops at about 65.5 KB, so `BytesPerSec` shows how fast the buffer filled, and `QueueDropped` counts samples lost to the full buffer. Example sizes at 1000 Hz, protobuf: 1 channel for 5 s and 16 channels for 1 s fit; 4 channels for 5 s does not. **While an iperf2 run is active ([#1506](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1506)):** refused with `-200` plus a `LOG_E`, whatever the stream interface. During an iperf2 run (a listening server counts) the log says `... an iperf2 run is active. SYST:WIFI:IPERF:STOP first.` A session started in the short window just after a run ends can still lose its WiFi to that run's queued auto-reset (`SYST:WIFI:IPERF:AUTOReset 1`, the default); see [#1511](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1511). This mirrors the existing rule that every `SYST:WIFI:IPERF:*` start is refused while streaming. | SYST:STR:THR 1000,5 | SCPI_RunThroughputBench |

**Benchmark Mode Usage:**
1. Enable test patterns: `SYST:STR:TEST:PATtern 2`
2. Enable benchmark mode: `SYST:STR:BENCHmark 1`
3. Start streaming at desired rate: `SYST:STR:START 11000`
4. Wait, then stop: `SYST:STR:STOP`
5. Check results: `SYST:STR:STATS?`
6. Restore: `SYST:STR:BENCHmark 0`

**Measured Zero-Loss Throughput Ceilings (NQ1, real ADC, sustained — #524 3-run characterization):**

> Fused from three corroborating sweeps; these are the per-interface/format ceilings the firmware frequency cap is fitted to (see `daqifi-python-test-suite` `benchmarks/524_streaming_characterization`). USB/WiFi KB/s is measured wire rate; SD logs to card (throughput is storage-side). WiFi figures are environment-dependent.

> **CSV voltage precision not recorded ([#1750](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1750)).** The CSV runs behind this table did not record their voltage precision (`CONFigure:VOLTage:PRECision`). At the default of 4 decimals the CSV encoder formats each value as a decimal, which costs encoder CPU and makes each row longer, so sustained CSV rates can be lower than shown. The PB rows are binary and not affected.

| Interface | Format | Channels | Max Rate | KB/s |
|-----------|--------|----------|--------:|-----:|
| USB | PB | 1 | 15 kHz | 158 |
| USB | PB | 16 | 7 kHz | 274 |
| USB | CSV | 1 | 15 kHz | 224 |
| USB | CSV | 16 | 2 kHz | 480 |
| WiFi | PB | 1 | 11.25 kHz | 116 |
| WiFi | PB | 16 | 5 kHz | 198 |
| WiFi | CSV | 1 | 9 kHz | 135 |
| WiFi | CSV | 16 | 1.25 kHz | 307 |
| SD | PB | 1 | 9 kHz | — |
| SD | PB | 16 | 5 kHz | — |
| SD | CSV | 1 | 7.5 kHz | — |
| SD | CSV | 16 | 1.5 kHz | — |
| USB+SD | PB | 1 | 8 kHz | 84 |
| USB+SD | CSV | 1 | 8 kHz | 120 |

## Dynamic Memory Management Commands

Buffer sizes and sample pool depth are configurable at runtime to optimize RAM usage for specific streaming scenarios. All settings take effect at the next `STR:START`. Settings are runtime-only (not persisted to NVM, reset on reboot to safe defaults). All setters reject changes while streaming is active.

| SCPI Command | Description | Range | Default | Example | Firmware Callback |
| -- | -- | -- | -- | -- | -- |
| SYSTem:MEMory:SD:BUFfer \<bytes\> | **Set** SD circular buffer size (config intent for next StartStreamData). ⚠ **Setting it, even to 32768, takes the device out of auto layout for every buffer**, not just the SD ring: see "Static layout vs auto layout" below. Prefer leaving it unset; use `SYSTem:MEMory:AUTO` or `SYSTem:MEMory:RESet` to return to auto. | 4096-131072, multiple of 512 (the maximum was 65536 before [#1631](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1631)) | none; auto layout gives a USB+SD recording 32768 and an SD-only recording the idle pool (32768-131072, see below) | SYSTem:MEMory:SD:BUFfer 32768 | SCPI_SetMemSdBuf |
| SYSTem:MEMory:SD:BUFfer? | **Query active** SD circular partition size — what's in use right now | | | SYSTem:MEMory:SD:BUFfer? | SCPI_GetMemSdBuf |
| SYSTem:MEMory:WIFI:BUFfer \<bytes\> | **Set** WiFi circular buffer size (config intent) | 1400-65536 | 14000 | SYSTem:MEMory:WIFI:BUFfer 14000 | SCPI_SetMemWifiBuf |
| SYSTem:MEMory:WIFI:BUFfer? | **Query active** WiFi circular partition size | | | SYSTem:MEMory:WIFI:BUFfer? | SCPI_GetMemWifiBuf |
| SYSTem:MEMory:USB:BUFfer \<bytes\> | **Set** USB circular buffer size (config intent) | 4096-65536 | 16384 | SYSTem:MEMory:USB:BUFfer 16384 | SCPI_SetMemUsbBuf |
| SYSTem:MEMory:USB:BUFfer? | **Query active** USB circular partition size | | | SYSTem:MEMory:USB:BUFfer? | SCPI_GetMemUsbBuf |
| SYSTem:MEMory:ENCoder:BUFfer \<bytes\> | **Set** encoder staging buffer size (config intent). 8 KB optimal for USB; 16 KB helps SD throughput. | 0 (auto) or 1024-65536 | 8192 | SYSTem:MEMory:ENCoder:BUFfer 8192 | SCPI_SetMemEncoderBuf |
| SYSTem:MEMory:ENCoder:BUFfer? | **Query active** encoder partition size | | | SYSTem:MEMory:ENCoder:BUFfer? | SCPI_GetMemEncoderBuf |
| SYSTem:MEMory:SAMPle:POOL \<count\> | Set sample pool depth (0=auto) | 0 or 100-10000 | 1100 (auto) | SYSTem:MEMory:SAMPle:POOL 1000 | SCPI_SetMemSamplePool |
| SYSTem:MEMory:SAMPle:POOL? | Query sample pool depth | | | SYSTem:MEMory:SAMPle:POOL? | SCPI_GetMemSamplePool |
| SYSTem:MEMory:FREE? | Query full memory diagnostics | | | SYSTem:MEMory:FREE? | SCPI_GetMemFree |
| SYSTem:MEMory:AUTO | Auto-balance buffers for active interfaces | | | SYSTem:MEMory:AUTO | SCPI_MemAutoBalance |
| SYSTem:MEMory:RESet | Reset all `SYSTem:MEMory:*` config fields to zero (re-enables auto-balance at next `STR:START`). Rejected while streaming. | | | SYSTem:MEMory:RESet | SCPI_MemReset |
| SYSTem:MEMory:STACk? | Query all task stack high-water marks | | | SYSTem:MEMory:STACk? | SCPI_GetStackStats |

### Static layout vs auto layout

The device sizes its streaming buffers in one of two ways at each `SYSTem:STReam:START` (`PrepareStreamingBuffers` in `SCPIInterface.c`):

- **Auto layout** applies only while **every** `SYSTem:MEMory:*` setting is 0. That is the state after boot, `SYSTem:MEMory:AUTO` or `SYSTem:MEMory:RESet`. Buffers are sized for the stream being started:
  - the SD DMA write buffer gets the SD share of the 124 KB coherent pool (all of it when SD is the only output);
  - the encoder buffer is 16 KB when SD is recording;
  - the SD ring is 32768 when SD records alongside USB. **When SD is the only output** ([#1631](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1631)), it gets the streaming pool left after the other rings and exactly the sample queue's boot-depth slots (1100), rounded down to whole sectors and clamped to 32768-131072: 131072 at 1-5 channels, 114688 at 10, 88576 at 16, and 83968 at 16 with the digital port on. That ring is what rides out a card write pause;
  - outputs that are not in use get minimum-size rings.
- **Static layout** applies once **any one** of `SD:BUFfer`, `WIFI:BUFfer`, `USB:BUFfer`, `ENCoder:BUFfer` or `SAMPle:POOL` is set to a non-zero value. Then **every** region takes a fixed size, whatever the stream uses:
  - the region you set takes your value;
  - every other ring takes its full default (USB 16384, WiFi 14000), even for an output that is not in use;
  - the encoder buffer is 8 KB;
  - the DMA write buffers are fixed: SD 64 KB, USB 16 KB, WiFi 32 KB.

So `SYSTem:MEMory:SD:BUFfer 65536` changes more than the SD ring. It also changes the SD DMA write buffer and the encoder buffer, and it takes pool space from the sample slots. Even `SD:BUFfer 32768` is not the same as the default. A measurement that compares a manual ring size against the default is therefore comparing two layouts; compare two static sizes against each other to isolate the ring. (V: firmware v3.10.0, `isAutoMode` in `PrepareStreamingBuffers`; `Streaming_ComputeAutoBuffers` in `streaming.c`.)

### Set/Get asymmetry — intentional

Per [#494](https://github.com/daqifi/daqifi-nyquist-firmware/pull/495):

- `SYSTem:MEMory:*:BUFfer <bytes>` writes to **config intent** (the
  value the next `SYSTem:STReam:STARt` will use as a request).
- `SYSTem:MEMory:*:BUFfer?` returns the **active partition** size
  that's actually in use right now (after clamping + auto-balance).

These differ when the partition logic clamps or auto-balances:
e.g. set 50000 → next start clamps to 32768 due to pool limits.
The Get reflects what's actually streaming.

The streaming buffer pool is initialized + partitioned at boot, so
the Get queries always return a non-zero active size unless a
partition failure has occurred — `0` from one of these queries is a
diagnostic signal, not a "pre-stream" sentinel.

A separate `SYSTem:MEMory:*:CONFig?` query for the config intent
(to read back what was set without consulting the active partition)
is deferred — file a request if needed.

### Memory Diagnostics Response Fields

`SYSTem:MEMory:FREE?` replies with one `key=value` line per field, each
terminated `\r\n` (`SCPI_GetMemFree`, `SCPIInterface.c`) — not a single
comma-separated line. Fields are listed below in the order the firmware
emits them; new fields are appended at the end (#828 convention), so a
line index is stable across firmware versions.

| Field | Type | Description |
| -- | -- | -- |
| HeapTotal | uint32 | Total FreeRTOS heap size (75000 bytes) |
| HeapFree | uint32 | Currently free heap bytes |
| HeapUsed | uint32 | Currently used heap bytes |
| HeapMinEverFree | uint32 | Lowest heap free since boot (high-water mark) |
| LargestFreeBlock | uint32 | Largest single contiguous free heap block (bytes), from `vPortGetHeapStats`. Distinguishes a genuine leak (total free falling) from fragmentation (total flat, largest block shrinking). A ~4.5 KB allocation needs one contiguous block this size. |
| SmallestFreeBlock | uint32 | Smallest contiguous free heap block (bytes) |
| HeapFreeBlocks | uint32 | Number of free blocks in the heap (1 = unfragmented; rising = fragmenting) |
| CoherentPoolTotal | uint32 | Total DMA-safe coherent pool size (126976 bytes) |
| CoherentPoolFree | uint32 | Free coherent pool bytes |
| SdCircularSize | uint32 | Current SD circular buffer partition size (streaming pool) |
| SamplePoolCount | uint32 | Usable sample pool depth (`AInSampleList_PoolCapacity()`) — the FreeRTOS sample queue's actual depth. |
| SamplePoolPartitioned | uint32 | Depth the streaming pool was partitioned to (`StreamingBufferPool_SampleCount()`), which can exceed `SamplePoolCount` if the sample queue could not grow to match (see `SamplePoolClampedSlots`). Partitioned at boot; `0` is a failed-partition fault, not a pre-stream state (#828). |
| SamplePoolClampedSlots | uint32 | `SamplePoolPartitioned - SamplePoolCount`, floored at 0 — partitioned slots the sample queue could not accept because growing it needed `freeHeap >= needed + 1024` bytes and didn't have them. `0` on a device with heap to spare (#828). |
| SampleElementBytes | uint32 | Bytes per pool element for the currently active channel count (`AInSampleList_PoolElementSize()`). Runtime-sized, not fixed — `sizeof(AInPublicSampleList_t) + channelCount * 4`, e.g. 12 bytes at 1 channel, 72 bytes at 16 (#834). |
| SamplePoolBytes | uint32 | Sample pool data memory: `SamplePoolCount x SampleElementBytes`. Not a fixed per-sample size — see `SampleElementBytes` above, which varies with the active channel count. |
| SampleNextFreeBytes | uint32 | Free-list array memory (count x 2 bytes) |
| SampleQueueBytes | uint32 | FreeRTOS queue overhead (estimated) |
| SamplePoolInUse | uint32 | Samples currently allocated out of the pool (`AInSampleList_PoolInUse()`) (#231). |
| SamplePoolMaxUsed | uint32 | High-water mark of samples allocated since the last reset (`AInSampleList_PoolMaxUsed()`); cleared by `AInSampleList_PoolResetMaxUsed()` (#231). |
| StreamingPoolTotal | uint32 | Total byte size of the static streaming buffer pool (`STATIC_POOL_SIZE`), from `StreamingBufferPool_TotalSize()`. Fixed for the life of a boot; needs no stream or repartition. Appended after `SamplePoolMaxUsed` (#1082). |

### Auto-Balance Algorithm

`SYSTem:MEMory:AUTO` queries the active streaming interface (`SYSTem:STReam:INTerface`) and SD enable state, then allocates default buffer sizes only for enabled interfaces. Remaining streaming pool space goes to the sample pool (clamped 100-10000, `MIN_AIN_SAMPLE_COUNT`-`MAX_AIN_SAMPLE_COUNT`). Also re-partitions the 124KB coherent pool among all three DMA consumers (SD write, USB write, WiFi SPI staging) — inactive interfaces get minimums, active interfaces split remaining space (SD 50%, USB 30%, WiFi 20%; single-active gets everything). Returns nothing; read the result with `SYSTem:MEMory:FREE?`.

## SD Logging Commands
| SCPI Command | Description | Example | Firmware Callback |
| -- | -- | -- | -- |
| SYSTem:STORage:SD:ENAble | Enable (1) or disable (0) SD card. **While SD is enabled, a `START` that would stream over WiFi is refused with `-221`** ([#1529](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1529)), because WiFi and SD share one bus. Send `ENAble 0` before streaming over WiFi. To record from a WiFi client, set `SYSTem:STReam:INTerface 2` after `ENAble 1` and before `START`. `ENAble 0` changes `INTerface` `2` or `3` back to `0`, so set it again after re-enabling. Cannot disable while SD is busy. While an `SD:PROTect` change is still being applied, `ENAble 1` waits up to 2 s and then returns `-200`, so the card is never mounted in the old mode ([#1217](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1217)). | SYSTem:STORage:SD:ENAble 1 | SCPI_StorageSDEnableSet |
| SYSTem:STORage:SD:ENAble? | Query SD card enable status (0=disabled, 1=enabled) | SYSTem:STORage:SD:ENAble? | SCPI_StorageSDEnableGet |
| SYSTem:STORage:SD:FILE | Set filename for SD card logging. **Staged whether or not SD is enabled and whether or not a card is detected** ([#1253](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1253)): it only sets the name the next log opens. Whether the card is there is checked at `SYSTem:STReam:START`, which refuses with `-200` if the file cannot be opened and leaves any previous file untouched. Before #1253 this command refused with `-200` while SD was disabled or no card was detected, and the **previous** session's name stayed staged, so the next log reopened and truncated that file instead of creating the new one. A name longer than 40 bytes is refused with `-224`. A name containing a double quote (`"`) is also refused with `-224` ([#1175](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1175)): FAT forbids `"` in names anyway, and the SCPI text getters double an embedded quote while the setter does not collapse it back, so such a value could never round-trip. <br><br>With an **optional second parameter: the overwrite opt-in, `0` (default) or `1`** ([#1124](https://github.com/daqifi/daqifi-nyquist-firmware/pull/1124)). Without it the device **refuses by default** rather than destroying data: an existing target, or an integrity manifest at that name's manifest name (`<name>.mfst`) that is not this session's, is reported with `-200` and the capture does not start. `,1` authorises overwriting **that one resolved target**; it is consumed when the session arms, it does not survive a later `SD:DIRectory`/`SD:FILE` that moves the target, and a bare `SYSTem:STORage:SD:FILE` (no arguments) **withdraws** it. `SD:FILE "",1` is refused — a grant must name the file it authorises. <br><br>With an **optional third parameter: the default-name mode, `0` (default) or `1`** ([#1426](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1426)). It exists so that sending `SYSTem:STORage:SD:FILE?`'s three-field reply back restores the whole state, including whether the session is still on the default name (below). `1` is accepted **only** with a name of the default sequence (`default.bin`, `default_001.bin`, … `default_063.bin`, exactly as the query reports them), with either overwrite value; anything else is refused with `-224` and **nothing changes**. Accepted, it stages that name and puts the session back on the default name, so the next START walks to the first free one again (or, with overwrite `1`, uses the grant for that one session and walks again after it; this three-field form is the only way to get a `,1,1` reply, since `SD:FILE "",1` is refused: a grant must name its file). A value other than `0`/`1` is `-224`, and a malformed one (`ON`, a quoted `"1"`) is refused with its parse error and also changes nothing; the same holds for the overwrite field. ⚠ **Send the third field only to a device whose `SD:FILE?` reply carried it.** Firmware before #1426 does not take it, and libscpi runs the setter (the name is committed and the session leaves the default name) **before** it refuses the extra parameter with `-108`, so the refusal does not mean nothing changed. <br><br>**On the default name, a new session takes the next free name instead of being refused** ([#1366](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1366)). Until an `SD:FILE` commits a name after boot, `SYSTem:STReam:START` without a `,1` grant logs to the first free name of `default.bin`, `default_001.bin`, … `default_063.bin` (`SD:FILE?`'s third field reports `1` while this applies, [#1426](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1426)): free means no manifest for it, no file of that name in the directory or any of its `P001`… buckets, and none of its rotation-part names (`<stem>-<N><ext>`, or that name plus `.mfst`) present ([#1367](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1367)). The session's rotation parts and manifest follow the chosen name (`default_001-1.bin`, `default_001.bin.mfst`), and `SYSTem:STORage:SD:FILE?` reports it. An explicit `SD:FILE "default.bin"` is a chosen name, so it is refused by default like any other, and `SD:FILE "default.bin",1` overwrites it rather than advancing. If all 64 names are taken, or one cannot be checked, START is refused with `-200` and the reason is in `SYSTem:LOG?` (name the log with `SD:FILE`, or delete old default logs). Not saved to NVM: after a reboot the session is on the default name again. <br><br>**A chosen name whose rotation-part names are taken also advances** ([#1367](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1367)). If `<name>` is free but a part name of it, such as `exp-1.csv` or `exp-1.csv.mfst`, already exists, START without `,1` logs to the first free name of `exp_001.csv` … `exp_063.csv`, and `SYSTem:STORage:SD:FILE?` reports it. Before this, the session opened `exp.csv` and then stopped at its first rotation. The name itself is **never** renamed: if `exp.csv` exists, START is still refused with `-200` as above. If all 64 names are taken, START is refused with `-200`. **Under `,1`, START is refused with `-200` if a rotation-part name belongs to another capture**: the part's data file exists and it has its own manifest (`exp-1.csv.mfst`), which a session never writes for its own parts. A `,1` re-run over the session's own earlier parts still overwrites them. A foreign file with **no** manifest is still overwritten under `,1`, as before. The reason is in `SYSTem:LOG?`. <br><br>**Names refused outright, with `-200`, whether or not `,1` is given** ([#1124](https://github.com/daqifi/daqifi-nyquist-firmware/pull/1124)): a name containing **`~`** (it may be a FAT 8.3 alias of a *different* file, which no text comparison can detect); a name ending in **`.mfst`**, case-insensitively (that is the manifest extension, so such a data file would occupy another session's integrity record); and a name containing **any non-ASCII byte** (outside `0x20`–`0x7E`). <br><br>The non-ASCII rule is not about character support: FatFs folds case by the OEM code page, and on the configured CP437 it stores a **pure-ASCII 8.3 alias** for many accented names — `é.csv` is stored with the alias `E.CSV`, with no `~N` tail — so a later session legitimately asking for `E.csv` resolves to that file through the alias while every textual comparison says the two names differ. 18 of the 128 high CP437 bytes alias this way, covering every accented vowel. Refusing the name at creation is what prevents the alias from existing. These apply to the **write** path only — `SD:GET`, `SD:CRC` and `SD:DELete` can still read and remove such files, by design. The specific reason is in `SYSTem:LOG?`; the error queue carries only `-200`. <br><br>⚠ **One leading `<configured directory>/` prefix is stripped from the operand** ([#747](https://github.com/daqifi/daqifi-nyquist-firmware/issues/747)), so the `<dir>/<name>` form that `SYSTem:STORage:SD:LISt?` prints can be pasted back directly. The strip happens **once**, and it cannot tell a pasted listing path from a genuine subdirectory of the same name: with `SD:DIRectory "DATA"`, the operand `"DATA/DATA/log.csv"` is stored as `"DATA/log.csv"`. See `SYSTem:STORage:SD:FILE?` below for what that means for reading the value back. <br><br>**A leading `/` ([#1387](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1387), [PR #1495](https://github.com/daqifi/daqifi-nyquist-firmware/pull/1495))** is accepted only for a path inside the configured directory: `"/<directory>/<name>"` stages `<name>`, exactly as `"<directory>/<name>"` does. Any other rooted path is refused with `-224` and changes nothing, because the logging target is always under `SYSTem:STORage:SD:DIRectory`; set that to move it. `SYSTem:STORage:SD:FILE?` is unchanged. <br><br>File is opened in overwrite mode (not append). **Rejected with `-200` while a `SYSTem:STORage:SD:BENCHmark` is running** ([#728](https://github.com/daqifi/daqifi-nyquist-firmware/issues/728)): the benchmark owns the logging target for its duration and restores it on exit, so a set accepted mid-run would be silently discarded moments later. Retry after the benchmark completes. Reachable only from a second transport (a benchmark blocks the SCPI task that launched it). | SYSTem:STORage:SD:FILE "data.csv"<br>SYSTem:STORage:SD:FILE "data.csv",1<br>SYSTem:STORage:SD:FILE "default.bin",0,1 | SCPI_StorageSDLoggingSet |
| SYSTem:STORage:SD:FILE? | Query the staged SD logging filename: the name the next log opens ([#1299](https://github.com/daqifi/daqifi-nyquist-firmware/pull/1299), [#1176](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1176)). Returns three fields: the quoted name, the staged overwrite opt-in (`0`/`1`, [#1124](https://github.com/daqifi/daqifi-nyquist-firmware/pull/1124)), and the default-name mode (`0`/`1`, [#1426](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1426)), e.g. `"default.bin",0,1` after boot. The mode is `1` while the session is on the default name ([#1366](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1366)), so the next START walks to the first free default name, and `0` once an `SD:FILE` has committed a chosen name — including an explicit `"default.bin"`. After a session on the default name has started, it reports the name that session chose and stays on the default name, e.g. `"default_001.bin",0,1`. A chosen name that advanced past a taken rotation-part name reports e.g. `"exp_001.csv",0,0` ([#1367](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1367)).  <br><br>**Field count by firmware:** before [#1124](https://github.com/daqifi/daqifi-nyquist-firmware/pull/1124) the reply was the name alone; from #1124 it is name and overwrite; from #1426 all three. A client should accept 1, 2 or 3 fields, never infer the count from a reply that was not terminated (a cut `"x",0` may be `"x",0,1`), and send back **exactly** the fields it read (see the `-108` caveat under `SD:FILE`). <br><br>**`SD:FILE <reply>` restores the current state exactly** — the name, the overwrite opt-in and the default-name mode (while `SD:DIRectory` is unchanged) — so a host can save it, set its own name, and put the original back. Restoring the name alone from a default-mode reply makes it a chosen name, and the next START then refuses the existing file instead of walking past it. The reply is the stored name verbatim, **except** when the stored name itself begins with `<directory>/`, which happens after e.g. `SD:DIRectory "DATA"` then `SD:FILE "DATA/DATA/log.csv"` (stored as `"DATA/log.csv"`, see `SD:FILE` above). Then the reply is `<directory>/<name>` (`"DATA/DATA/log.csv"`; the directory's trailing slashes trimmed), so the setter's single prefix strip removes exactly what the query added. The getter applies the setter's own strip to decide this, so the two cannot disagree. <br><br>While an `SD:BENCHmark` owns the target it reports the benchmark's temporary name (the setter refuses until the benchmark ends). Quote characters cannot be stored in the name ([#1175](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1175)), so a name made only of 7-bit printable characters round-trips through the quoted reply. A name containing a byte `>= 0x80` is still reported verbatim, but the quoted form cannot carry it back (the quoted-string parser accepts only 7-bit ASCII); restore it with the IEEE 488.2 arbitrary-block form `#<n><len><bytes>`. | SYSTem:STORage:SD:FILE? | SCPI_StorageSDLoggingGet |
| SYSTem:STORage:SD:LISt? | List all files on SD card. Returns chunked output to handle large directories: one `<path> <size>` line per file, then a **terminator line** (see below). The path includes the folder, for example `DAQiFi/P001/data.csv`. Pass it on unchanged to `SYSTem:STORage:SD:GET`, `SYSTem:STORage:SD:CRC` and `SYSTem:STORage:SD:DELete` while the working directory is the same. Optional parameter: directory path — it applies to **this call only** and does **not** change the SD working directory ([#799](https://github.com/daqifi/daqifi-nyquist-firmware/issues/799)); use `SYSTem:STORage:SD:DIRectory` to move that. **Returns `-200` and no listing if the card could not be mounted** ([#1474](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1474), [PR #1515](https://github.com/daqifi/daqifi-nyquist-firmware/pull/1515); newer than v3.9.1); earlier firmware answered a blank line with no error. | SYSTem:STORage:SD:LIST?<br>SYSTem:STORage:SD:LIST? "DAQiFi" | SCPI_StorageSDListDir |
| SYSTem:STORage:SD:GET | Retrieve file contents from SD card. Parameters: filename in quotes, resolved against the SD working directory, and an **optional host-chosen tag** (below). Without a tag the reply is the file bytes followed by `__END_OF_FILE__`, exactly as before. <br><br>**Tagged GET ([#1265](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1265))**: `SYSTem:STORage:SD:GET "f.csv",<tag>` gives the host a start and an end it does not have to guess. The reply is `#SDGET <tag>` CRLF, then an IEEE 488.2 definite-length block `#<d><n>` followed by exactly `<n>` bytes (`<d>` is the digit count of `<n>`; `<n>` is the file size measured at open), then an end line written right after the block on every exit path: `__END_OF_FILE__ OK <n>`, or `__END_OF_FILE__ FAILED <reason>`. Skip everything received before `#SDGET <tag>` (echo, prompt, another connection's leftovers); use a fresh tag for each request. <br><br>- **Tag**: a plain decimal `0`..`4294967295` (`0` is a real tag, an optional leading `+` is accepted). Anything else is refused with nothing armed: `-104` for a token that is not a plain decimal (a string, a suffix form such as `5V`/`7abc`, or a `#H`/`#B`/`#Q` form), `-224` for a negative tag, leading zeros or an exponent/fraction (`1e9`, `1.5`), `-222` above 4294967295, `-108` for a third parameter, and libscpi's own error for a token that does not lex. A **malformed parameter list** (a trailing or doubled comma, e.g. `"f.csv",5,` or `"f.csv",`) is refused with `-151` and nothing armed, tagged or not: libscpi collapses such a list to "no parameters", which used to make the handler fall back to the configured default file. A bare `SYSTem:STORage:SD:GET` with nothing after it still reads the default file, as before. <br>- **End line**: `OK <n>` only when exactly `<n>` real file bytes were sent. `FAILED read <k>` a read error or short read, `FAILED size <k>` the file's size changed between open and the end (or it is 1,000,000,000 bytes or more and cannot be framed, `<k>` 0), `FAILED abort <k>` after `SYSTem:STORage:SD:ABORt`, `FAILED open` the file could not be opened (the deferred `-256`/`-257`/`-250` below is latched as well), `FAILED buffer` no usable read buffer. `<k>` is the number of real file bytes sent. <br>- **Padding**: when fewer than `<n>` real bytes were sent the block is zero-padded to `<n>` so the host's blind read still lands on the end line, and the end line says `FAILED`. Padded bytes never yield `OK`. There is no time limit on the padding. <br>- **A failure before any data** (open, buffer, unframeable size) is `#SDGET <tag>` CRLF, the empty block `#10`, then `FAILED <reason>`, in one write. <br>- **`SYSTem:STORage:SD:ABORt` does not stop a tagged transfer early**: the block is padded to `<n>`, the end line says `FAILED abort <k>`, and the host must still read the remaining `<n>-<k>` bytes. <br>- **If the host stops reading** or the connection is lost, the transfer ends with **no end line** (one written into a short block would be read as file data). <br><br>⚠ **Contract: stay quiet from sending a tagged GET until you have read the end line.** The firmware holds no output and queues no verdict, so anything sent meanwhile behaves as on an untagged GET and may land inside the block. Treat a tagged GET that sends no header within your own timeout as failed, **and read `SYSTem:ERRor?`**: a tagged GET starts only after the command line that carried it has ended (its echo and prompt are written first), and a refusal decided at that point goes to the error queue only, with nothing on the wire: `-221` if a stream started in the meantime, `-200` if the issuing connection is gone. <br><br>⚠ **A tagged GET is refused while a USB stream is running**: `-221` "Settings conflict", with no SD activity (over a WiFi stream and while an SD-logging stream owns the SD write mode the existing `-200` refusals come first). A stream started before the GET's command line ends is caught (`-221`, error queue only, see the contract above); one started after the transfer has begun is not. On USB, a refused tagged GET during a stream puts an `**ERROR:` line into the live stream: that is existing behaviour for any SCPI error during a USB stream, not specific to this command. An untagged GET during a stream is unchanged: refused with `-200` over a WiFi stream and while an SD-logging stream owns the SD write mode, otherwise it runs and shares the transport with the stream. <br><br>**Numbered folders ([#689](https://github.com/daqifi/daqifi-nyquist-firmware/issues/689), firmware ≥ v3.8.0):** once the working directory has 64 entries, files and folders counted, the firmware records into `P001`, `P002`, … under it, up to 64 files in each. This applies to new recordings and to further parts of a split one. Ask for such a file with the path `SD:LISt?` prints, for example `"DAQiFi/P001/data.csv"`; `"P001/data.csv"` works too. A bare name does not search these folders: the reply is zero bytes, and from v3.9.0 on `-256` is queued. When `P064` is full as well, `SYSTem:STReam:START` is refused with `-200`, and `SYSTem:LOG?` says that every directory bucket is full: set another directory with `SYSTem:STORage:SD:DIRectory`, or delete files. The `.mfst` manifest (newer than v3.9.1) stays in the working directory. <br><br>**A missing or unopenable file** returns zero bytes followed by the normal `__END_OF_FILE__`, and queues a deferred error ([#914](https://github.com/daqifi/daqifi-nyquist-firmware/issues/914), firmware ≥ v3.9.0; earlier firmware queues nothing): `-256` not found, `-257` bad name, `-250` storage fault. The error goes only to the error queue, never into the stream, so **read `SYSTem:ERRor?` after any zero-byte GET**. An empty file and a missing file look identical on the wire.<br><br>**File operand length (#1386, [PR #1453](https://github.com/daqifi/daqifi-nyquist-firmware/pull/1453)):** after the `<directory>/` prefix is removed, the name may be up to 53 characters, enough for every file the device writes, including split parts `<name>-<N><ext>` and bucketed ones `P###/<name>-<N><ext>`. The usual path rules apply at every length (no `..` or `.` segment, no leading `/` other than the card-root form below, no backslash, no `:`, no control characters); a violation or a longer name is `-224`. Earlier firmware refused anything over 40; `SD:GET` answered that with a bare `-200` and logged nothing.<br><br>**A leading `/` names the file from the card root** ([#1387](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1387), [PR #1495](https://github.com/daqifi/daqifi-nyquist-firmware/pull/1495)): `"/<directory>/<path>"` opens exactly that path, whatever `SYSTem:STORage:SD:DIRectory` is when the command runs. Send this form when the directory may have changed since you listed the file, whether another client changed it or you did: a relative `"A/data.csv"` sent after the directory became `B` resolves to `B/A/data.csv`, a different file. After the `/` the path may be up to 94 characters, and the path rules above still apply: `"/"`, `"//x"` and any `.` or `..` segment are `-224`. Firmware before this refused every leading `/` with `-224`. Two clients should still not manipulate SD files at the same time: the rooted form pins *which* file a command names, but nothing serialises one client's listing, download and delete against another's. | SYSTem:STORage:SD:GET "data.csv"<br>SYSTem:STORage:SD:GET "data.csv",20451 | SCPI_StorageSDGetData |
| SYSTem:STORage:SD:DELete | Delete a file from SD card. Parameter: filename in quotes.<br><br>**File operand length (#1386, [PR #1453](https://github.com/daqifi/daqifi-nyquist-firmware/pull/1453)):** after the `<directory>/` prefix is removed, the name may be up to 53 characters, enough for every file the device writes, including split parts `<name>-<N><ext>` and bucketed ones `P###/<name>-<N><ext>`. The usual path rules apply at every length (no `..` or `.` segment, no leading `/` other than the card-root form below, no backslash, no `:`, no control characters); a violation or a longer name is `-224`. Earlier firmware refused anything over 40.<br><br>**A leading `/` names the file from the card root** ([#1387](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1387), [PR #1495](https://github.com/daqifi/daqifi-nyquist-firmware/pull/1495)): `"/<directory>/<path>"` opens exactly that path, whatever `SYSTem:STORage:SD:DIRectory` is when the command runs. Send this form when the directory may have changed since you listed the file, whether another client changed it or you did: a relative `"A/data.csv"` sent after the directory became `B` resolves to `B/A/data.csv`, a different file. After the `/` the path may be up to 94 characters, and the path rules above still apply: `"/"`, `"//x"` and any `.` or `..` segment are `-224`. Firmware before this refused every leading `/` with `-224`. Two clients should still not manipulate SD files at the same time: the rooted form pins *which* file a command names, but nothing serialises one client's listing, download and delete against another's.<br><br>**A `-200` because the card could not be read means the file was not deleted** ([#1474](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1474), [PR #1515](https://github.com/daqifi/daqifi-nyquist-firmware/pull/1515); newer than v3.9.1). On earlier firmware a momentary card-select failure could answer `-200` while the firmware retried and then deleted the file. The command now waits for the retry and reports its result. If it instead times out (5 s), list the directory before assuming either way. ⚠ **Deletes the file only.** The numbered folders (`P001`, `P002`, ...) that earlier recordings created stay on the card. On such a card, a recording that is split into several files can lose data at **every file change**: about 1.35 s each time with about 20 empty folders, measured at 5000 Hz on one channel as CSV ([#1532](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1532)). The loss is counted in `SdDroppedBytes` (`SYSTem:STReam:STATS?`), but `START` and `STOP` report no error. To get rid of the folders, format the card; to avoid the loss without formatting, name a new directory with `SYSTem:STORage:SD:DIRectory`. | SYSTem:STORage:SD:DEL "old.csv" | SCPI_StorageSDDelete |
| SYSTem:STORage:SD:FORmat | Format SD card (erase all files). **WARNING: Destructive!** Non-blocking — returns immediately. Poll `FORmat?` for progress. Since [#1359](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1359) the card is formatted as **one partition covering the whole card**, sized from its CSD capacity (the `CAPACITY` field of `SD:INFO?`), so a card that arrived with a small partition is restored to its full size; earlier firmware reused the existing partition at its existing size. Any other partitions are removed. The partition table is replaced only after the new filesystem is written, so a format that fails part-way leaves the old table in place. On cards of 1 GiB and up the data area is aligned to 4 MiB. If the card's capacity is unavailable the format is refused before the card is touched (`FORmat?` reports `-1`, reason in `SYSTem:LOG?`). Format time grows with card size (about 13 s for 32 GB and 94 s for 256 GB on the bench), so poll `FORmat?` for progress rather than waiting a fixed time. | SYSTem:STORage:SD:FOR | SCPI_StorageSDFormat |
| SYSTem:STORage:SD:FORmat? | Query format status and progress. Returns: `<status>,<percent>`. Status: 0=idle, 1=in progress, 2=completed OK, -1=failed. Percent: 0-100. Terminal states (2, -1) clear to idle on read. Example: `1,45` = formatting at 45%. | SYSTem:STORage:SD:FOR? | SCPI_StorageSDFormatQuery |
| SYSTem:STORage:SD:BENCHmark | **Diagnostic; present in release builds.** Run write speed benchmark. Parameter: size in KB (1-1024), optional pattern (0=zeros, 1=sequential, 2=random). Waits for file open before timing, waits for full pipeline flush before stopping timer. Measures actual I/O throughput (no artificial delays). **Single-owner ([#728](https://github.com/daqifi/daqifi-nyquist-firmware/issues/728)):** only one benchmark may run at a time — a concurrent invocation from another transport is rejected with `-200` and does **not** disturb the running benchmark or its stored results. **Preserves the logging target:** the benchmark writes to its own `benchmark_XXXX.dat` and restores the `SD:FILE` target on exit, so a subsequent SD stream logs where the user asked. Before #728 it left the target pointing at its own temp file, and the next SD stream silently logged there instead. **Requires an SD-shaped buffer partition ([#738](https://github.com/daqifi/daqifi-nyquist-firmware/issues/738)):** after a non-SD stream, auto-balance shrinks the SD circular buffer and the benchmark fails with `-200` (`SYST:LOG?` shows `CircularBufferToSDWrite overflow`). Issue `SYST:STR:INT 2` then `SYST:MEM:AUTO` first. | SYSTem:STORage:SD:BENCH 1024<br>SYSTem:STORage:SD:BENCH 512,1 | SCPI_StorageSDBenchmark |
| SYSTem:STORage:SD:BENCHmark? | **Diagnostic; present in release builds.** Query benchmark results. Returns CSV: bytes_written,time_ms,speed_bps. Before any benchmark has completed it answers `0,0,0` and queues `-200`. <br><br>**With an optional argument `1`, it also reports the file the run wrote** ([#1336](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1336); [PR #1451](https://github.com/daqifi/daqifi-nyquist-firmware/pull/1451)): `<bytes>,<ms>,<bps>,"<path>",<parts>`. `<path>` is spelled as `SYSTem:STORage:SD:LISt?` prints it (e.g. `DAQiFi/benchmark_1234_5.dat`, or under a `P###` bucket), so it can be passed straight to `SYSTem:STORage:SD:DELete`. `<parts>` is how many files the reply vouches for, and is **always 1 today**: a run that produced more than one file reports `""`,`0` (below). The field is there so a later firmware can report several files without changing the reply's shape. The path is a quoted string per IEEE 488.2: an embedded `"` is doubled. The no-argument reply is **unchanged, byte for byte**: released clients parse it as exactly three fields, which is why the path is opt-in. Any argument other than `1` is `-224`. <br><br>**`""` and `0` whenever the firmware cannot vouch for the file**, never a cut or another file's path: no benchmark has completed (`0,0,0,"",0` with `-200`); the run failed or was refused before its file opened; the file opened was not the run's own scratch file (another session's write satisfied the readiness wait); another write was armed between the run's own arm and the end of its session (for example `SD:ENAble 1` from the other transport cancelled the benchmark before its file opened and a `SYSTem:STReam:START` then logged under the benchmark's name); the run did not end in exactly the one file it first opened (it rotated, or its collision walk skipped a name that already exists, so a first path plus a count could name another capture's file), or its session cannot be tied to the run; or the path, quoted, does not fit the 128-byte reply. With the widest possible numbers the longest path that fits is 88 characters; a default-directory path is about 42. <br><br>**Detecting support:** send `SYSTem:STORage:SD:BENCHmark? 1`. A reply carrying the quoted fourth field means supported. Older firmware answers the three-field reply and then queues `-108` (it runs the query, then refuses the unread argument), or, on firmware that checks parameter counts before running a command, only `-108`. Either way, drain `SYSTem:ERRor?` and treat the device as not supporting the path. | SYSTem:STORage:SD:BENCH?<br>SYSTem:STORage:SD:BENCH? 1 | SCPI_StorageSDBenchmarkQuery |
| SYSTem:STORage:SD:FAILNext | **BENCH/TEST-ONLY, ships in every build — no production client should ever send this.** **Value 4 ([#1437](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1437)):** arms a one-shot HOLD of the next ROTATION open of a logging session. When MAXSize next closes a part and the new part's file has opened, the SD task waits before writing that part's header, for up to 10 s, and stops waiting as soon as the session is no longer writing. It exists so a `SYSTem:STReam:STOP` can be landed inside a rotation open on purpose: send STOP while the hold is running. The SD task is only waiting, so it holds no claim on the SPI bus and WiFi keeps running (`SYSTem:DIAGnostic:SPIBus:STATs?` shows no exclusive hold). The first file of a session is not a rotation and is never held, and an open that failed is not held either. Same rails as values 1 and 2 (one-shot, USB-only to arm, reset-scrubbed, `LOG_E` on arm and when the hold starts and ends, the end line saying `teardown` or `timeout`); arm it before `SYSTem:STReam:START`. Value 3 is a different arm ([#1422](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1422), below). **Value 3 ([#1422](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1422)):** arms a one-shot CARD DROP in the next LIVE logging session. Once that session has written 64 KiB to the card, the SD driver drops the card, exactly as a card pulled from its socket would be seen, and reports it detached for 1.5 s before detecting it again. It tests that logging survives a card briefly going away: the remount waits for the card to come back. Arm it BEFORE `SYSTem:STReam:START`; the stream-session gate refuses `FAILNext` while a session runs. The driver only drops the card at a moment when it is idle, so a fast session can end before the drop happens; the drop is then cancelled and a log line says so, and it cannot hit the next session ([#1518](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1518)). Older firmware left it pending. Same rails as values 1 and 2 (one-shot, USB-only to arm, reset-scrubbed, `LOG_E` on arm, disarm and fire). The drop is real as far as the firmware can tell, so it also exercises everything a real drop does, including the pre-existing loss of the last few KB written before it ([#1445](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1445)). **Value 2 ([#1031](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1031)):** arms a separate one-shot that fails the next write of a LIVE logging session (the ordinary write or a rotation drain) — the path that used to truncate the log and, since #1031, continues the session in its next file part (`<base>-N`) with the stranded bytes counted in `SdDroppedBytes`. Same rails as value 1 (one-shot, USB-only to arm, reset-scrubbed, logged); each value leaves exactly one arm outstanding and 0 disarms both. Note that the truncation described below for value 1's gate no longer happens on firmware with #1031; the gate itself is unchanged. Arms (1) or disarms (0) a ONE-SHOT fault injector: ONE real SD write, issued during the NEXT teardown drain, is forced to fail and return `-1`, the same value `SYS_FS_FileWrite` returns on a genuine transient failure. **Gated on the manager already being in `UNMOUNT_DISK`** — an ordinary mid-file write or a rotation-splitting drain write can never take the arm, because either one failing would trigger a pre-existing (not introduced by this hook) `ERROR → UNMOUNT_DISK → INIT → OPEN_FILE(WRITE_PLUS)` remount that truncates the current log file, destroying already-recorded data. An adversarial audit on PR #1013 caught an earlier revision of this hook (and of this row) understating that as "ends the session, bounded and recoverable" — it is not; only the two call sites that run inside a teardown already in progress are safe, and the gate restricts the arm to exactly those. Practical consequence: arm any time, including mid-stream (ordinary writes will not take it), then stop the session — an unmount drain consumes it. Exists because the SD write/teardown failure-accounting paths ([#825](https://github.com/daqifi/daqifi-nyquist-firmware/issues/825)/[#838](https://github.com/daqifi/daqifi-nyquist-firmware/issues/838)/[#915](https://github.com/daqifi/daqifi-nyquist-firmware/issues/915)/[#979](https://github.com/daqifi/daqifi-nyquist-firmware/issues/979)) could not otherwise be regression-tested without running the bench card out of space ([#981](https://github.com/daqifi/daqifi-nyquist-firmware/issues/981)). Same category as `SYSTem:STReam:BENCHmark`/`SYSTem:STReam:TEST:PATtern`/`SYSTem:STORage:SD:BENCHmark`: ships in the release binary, not compile-gated (no release/bench build-variant distinction exists to hook into), documented bench-use-only instead. **Accepted coverage gap:** the rotation drains' own #825/#838 accounting is no longer exercisable by this hook (the only way to reach those two call sites is the same truncating teardown the gate exists to prevent) — stays source-review-only. One-shot: cleared the instant a qualifying write consumes it. Reset-scrubbed: any `SYST:REBoot` or power cycle clears an outstanding arm (retained-RAM is not zeroed on reset — [#409](https://github.com/daqifi/daqifi-nyquist-firmware/issues/409)). Logs `LOG_E` on arm, disarm, and every time it fires, so `SYST:LOG?` never reads as a genuine card fault. **Arming is USB-ONLY.** Sent over the WiFi/TCP SCPI transport it is refused with `-200 Execution error` and logs the refusal; the arm is unchanged. SCPI over TCP has no authentication for any command, so the restriction is not about closing an otherwise-closed surface — it is that this command's purpose is to make a write fail, and arming it should cost physical presence at the bench. Implemented with #598's existing transport predicate, not a new gate. The **query** below is deliberately NOT restricted. | SYSTem:STORage:SD:FAILNext 1<br>SYSTem:STORage:SD:FAILNext 2<br>SYSTem:STORage:SD:FAILNext 3<br>SYSTem:STORage:SD:FAILNext 4<br>SYSTem:STORage:SD:FAILNext 0 | SCPI_StorageSDFailNextSet |
| SYSTem:STORage:SD:FAILNext? | **Diagnostic; present in release builds.** Query whether a `FAILNext` arm is still outstanding: 4 = the rotation-open hold (`FAILNext 4`, [#1437](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1437)) is outstanding, 3 = the card-drop arm (`FAILNext 3`) is outstanding, 2 = the live-session arm (`FAILNext 2`) is outstanding, 1 = armed (no write has consumed it yet), 0 = disarmed or already consumed by a write. BENCH/TEST-ONLY, see `FAILNext` above. **Reachable over BOTH transports, unlike the arm** — it is read-only and answers "is a fault injector armed on this device", which is health visibility a remote operator should have. Restricting it would hide the hazard rather than the arm. | SYSTem:STORage:SD:FAILNext? | SCPI_StorageSDFailNextGet |
| SYSTem:STORage:SD:MAXSize | Set maximum file size in bytes before auto-split. Prevents FAT32 4GB limit issues. Range: 1000 bytes to 4GB, or 0 for filesystem maximum. Default: 3.9GB (FAT32-safe). Setting 0 uses safe 3.9GB limit. Files split sequentially, **not** zero-padded: data.csv → data-1.csv, data-2.csv, etc. (`sd_card_manager.c` `generateFilename` formats `"%s/%s-%u%s"`). ⚠ **Deleted files leave their numbered folders (`P001`, `P002`, ...) on the card.** On such a card, a recording that is split into several files can lose data at **every file change**: about 1.35 s each time with about 20 empty folders, measured at 5000 Hz on one channel as CSV ([#1532](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1532)). The loss is counted in `SdDroppedBytes` (`SYSTem:STReam:STATS?`), but `START` and `STOP` report no error. Format the card before a split recording, name a new directory with `SYSTem:STORage:SD:DIRectory` (no loss in the same test), or use a larger `MAXSize` so that files change less often. | SYSTem:STORage:SD:MAXSize 2000000000<br>SYSTem:STORage:SD:MAXSize 0 | SCPI_StorageSDMaxSizeSet |
| SYSTem:STORage:SD:MAXSize? | Query current maximum file size setting. Returns bytes. ⚠ **It never reads `0`.** `SYSTem:STORage:SD:MAXSize 0` stores the FAT32-safe maximum, and that is also the boot default, so both read back as `4190109695` (4 GiB − 1 − 100 MiB, `SD_CARD_MANAGER_FAT32_SAFE_MAX_FILE_SIZE`). A client checking that `0` took effect must accept that value, not `0`; a client saving and restoring the setting can send the value back as read. | SYSTem:STORage:SD:MAXSize? | SCPI_StorageSDMaxSizeGet |
| SYSTem:STORage:SD:DIRectory | Set the SD working directory — the folder logging writes into, and the folder `SD:GET`, `SD:DELete` and `SD:CRC` resolve a bare filename against. Parameter: path in quotes, max 31 characters. A path that is too long, or that fails path validation, is rejected with `-224 "Illegal parameter value"` and **leaves the current directory unchanged**. A path containing a double quote (`"`) is refused the same way, with `-224` ([#1175](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1175)): the getter doubles an embedded quote and the setter would not collapse it back, so the value could never round-trip (FAT forbids `"` in names anyway). ⚠ `from #1124`, NOT on current `main`: a path containing **`~`**, or **any non-ASCII byte** (outside `0x20`–`0x7E`), is refused with `-200` ([#1124](https://github.com/daqifi/daqifi-nyquist-firmware/pull/1124)). A `~` may be a FAT 8.3 alias of a different directory, and every integrity-record comparison is textual, so a session configured by alias both fails to match existing records and writes records a later long-named session cannot match. A non-ASCII component is refused for the converse reason: FatFs folds case by the OEM code page and stores a **pure-ASCII** 8.3 alias for many accented names, so a later ASCII-named session resolves to the same directory through that alias. Use long, ASCII names. The refusal is re-applied when logging opens a file, so an NVM-restored configuration cannot bypass it. Does not create the directory and does not check that it exists. **Refused with `-200` while an SD operation owns the card** (including an active logging session) — the directory is re-read at every file open, so changing it mid-session would put the next rotated part in a different folder from the part before it; set it before starting. Runtime-only — reverts to `DAQiFi` on reboot. ([#799](https://github.com/daqifi/daqifi-nyquist-firmware/issues/799)) | SYSTem:STORage:SD:DIRectory "DAQiFi" | SCPI_StorageSDDirectorySet |
| SYSTem:STORage:SD:DIRectory? | Query the SD working directory. Returns the bare path, e.g. `DAQiFi`. Use this to check where a bare-filename `SD:GET`/`SD:DELete` will resolve. Since #799 part 3 a `SD:LISt? "<dir>"` no longer disturbs it, so no save/restore around a listing is needed. ([#799](https://github.com/daqifi/daqifi-nyquist-firmware/issues/799)) | SYSTem:STORage:SD:DIRectory? | SCPI_StorageSDDirectoryGet |
| SYSTem:STORage:SD:SPACe? | Query SD card free and total space. Returns two values: free bytes, total bytes. Routes through SD card manager state machine (works even when SD is disabled). Returns `-200` while an `SD:PROTect` change is still being applied ([#1217](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1217)). A momentary card-select failure is retried before it answers, instead of returning `-200` at once ([#1474](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1474), [PR #1515](https://github.com/daqifi/daqifi-nyquist-firmware/pull/1515); newer than v3.9.1). | SYSTem:STORage:SD:SPACe? | SCPI_StorageSDSpaceGet |
| SYSTem:STORage:SD:CRC | Start a CRC32 over a file on the card. Takes the filename; the `<directory>/<name>` form that `SD:LISt?` prints is also accepted. Requires the SD card enabled and present, and is rejected while the SD manager is busy. The CRC runs in the background — poll `SD:CRC?` for the result.<br><br>**File operand length (#1386, [PR #1453](https://github.com/daqifi/daqifi-nyquist-firmware/pull/1453)):** after the `<directory>/` prefix is removed, the name may be up to 53 characters, enough for every file the device writes, including split parts `<name>-<N><ext>` and bucketed ones `P###/<name>-<N><ext>`. The usual path rules apply at every length (no `..` or `.` segment, no leading `/` other than the card-root form below, no backslash, no `:`, no control characters); a violation or a longer name is `-224`. Earlier firmware refused anything over 40.<br><br>**A leading `/` names the file from the card root** ([#1387](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1387), [PR #1495](https://github.com/daqifi/daqifi-nyquist-firmware/pull/1495)): `"/<directory>/<path>"` opens exactly that path, whatever `SYSTem:STORage:SD:DIRectory` is when the command runs. Send this form when the directory may have changed since you listed the file, whether another client changed it or you did: a relative `"A/data.csv"` sent after the directory became `B` resolves to `B/A/data.csv`, a different file. After the `/` the path may be up to 94 characters, and the path rules above still apply: `"/"`, `"//x"` and any `.` or `..` segment are `-224`. Firmware before this refused every leading `/` with `-224`. Two clients should still not manipulate SD files at the same time: the rooted form pins *which* file a command names, but nothing serialises one client's listing, download and delete against another's. | SYSTem:STORage:SD:CRC "log.csv" | SCPI_StorageSDCrcStart |
| SYSTem:STORage:SD:CRC? | Poll the CRC32 result. Returns `0x<CRC32>,<bytes>` when finished, the literal `BUSY` while still running, and `-151 Data corrupt` if no result is available (no CRC was started, or it failed). Poll until it stops returning `BUSY`. | SYSTem:STORage:SD:CRC? | SCPI_StorageSDCrcGet |
| SYSTem:STORage:SD:MINFree | Set the minimum free space, in bytes, that must remain on the card for a logging session to start. Checked at `SYST:STR:START`, not continuously. Config-only: it deliberately does **not** bounce the SD state machine, so setting it during an active session cannot truncate the open file. | SYSTem:STORage:SD:MINFree 10000000 | SCPI_StorageSDMinFreeSet |
| SYSTem:STORage:SD:MINFree? | Query the minimum-free-space threshold in bytes. | SYSTem:STORage:SD:MINFree? | SCPI_StorageSDMinFreeGet |

### SD:LISt? terminator ([#794](https://github.com/daqifi/daqifi-nyquist-firmware/issues/794), firmware ≥ the release containing PR #796)

A listing ends with one marker line, so a host can tell a finished reply from a truncated one:

| Terminator | Meaning |
|---|---|
| `__END_OF_LIST__ OK` | The walk covered the whole tree and emitted every entry. |
| `__END_OF_LIST__ INCOMPLETE` | The walk finished but skipped entries — the 16-level depth cap, a subdirectory it could not read or open, a path/entry that did not fit the buffer, or **an entry whose name FAT could not have stored** ([#795](https://github.com/daqifi/daqifi-nyquist-firmware/issues/795)). The files listed are real; the list is not all of them. |
| `__END_OF_LIST__ FAILED` | Nothing could be listed — the directory would not open, or the path was too long. An empty result here means "I could not look", not "there is nothing there". |
| *(no marker at all)* | If the reply has no entries and only a `-200` error, nothing was listed, usually because the card could not be mounted ([#1474](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1474), [PR #1515](https://github.com/daqifi/daqifi-nyquist-firmware/pull/1515); newer than v3.9.1). Otherwise the reply is **incomplete**. Either the firmware predates #796, or the listing was aborted because the peer stopped draining ([#754](https://github.com/daqifi/daqifi-nyquist-firmware/issues/754)) — that path deliberately sends no marker, because each further chunk costs ~10 s of transfer retries against a peer that is not reading. |

Clients should read to the marker rather than to a quiet gap or their own timeout. Measured on the bench: a marker-gated read of a one-file listing returns in **0.0 s** on firmware carrying the change and waits out its **full 45 s deadline** on firmware without it.

**In a compound line, the marker stays on its own line** ([#1400](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1400), firmware ≥ the release containing PR [#1454](https://github.com/daqifi/daqifi-nyquist-firmware/pull/1454)). When `SD:LISt?` is followed by another query on the same line, the `;` that separates their replies now starts a new line instead of landing on the marker:

```
SYSTem:STORage:SD:LISt?;*OPC?
  -> DAQiFi/a.csv 49
     __END_OF_LIST__ OK
     ;1
```

Earlier firmware sent `__END_OF_LIST__ OK;1`, which a whole-line marker match never sees, so a client that reads to the marker would wait out its own timeout. A lone `SD:LISt?` is byte-identical before and after. `SD:LISt?` is the only command whose reply is marked this way; the framing after every other command is unchanged.

**Caveats.** A directory that is *not on the card* currently answers `__END_OF_LIST__ OK` with **zero entries** rather than `FAILED`, so "empty" and "missing" still look alike — [#797](https://github.com/daqifi/daqifi-nyquist-firmware/issues/797). `FAILED` is reached only when the directory open genuinely fails (a path too long, an I/O error). Separately, a listing has been observed **fabricating** entries after heavy SD activity — paths containing raw newlines, sizes that decode to ASCII — while `SPACe?` reported the card nearly empty ([#795](https://github.com/daqifi/daqifi-nyquist-firmware/issues/795)); the cheap detector is that `SPACe?` and `LISt?` disagree. **Since PR #817 the firmware no longer emits such entries**: a name containing a byte FAT cannot store (anything `< 0x20`, DEL, or one of `" * / : < > ? \ |`) is dropped from the reply and the terminator becomes `INCOMPLETE`, so a client sees an explicit partial answer instead of files that do not exist. Bytes `>= 0x80` are legal in a long file name and are **not** filtered. The first dropped name is written to the log with its raw bytes in hex — retrieve it with `SYST:LOG?` and attach it to #795, since those bytes are what distinguishes a bad sector read from a damaged on-card directory. The underlying corruption is **not** fixed and its cause is still open; this only stops it reaching the host silently.

**The directory argument is per-call.** `SYSTem:STORage:SD:LISt? "<dir>"` lists that directory and leaves the SD working directory alone. Before [#799](https://github.com/daqifi/daqifi-nyquist-firmware/issues/799) part 3 it copied the operand into that setting and left it there, so an ordinary browse silently changed where the next log was written and what a bare filename meant to `SD:GET`, `SD:DELete` and `SD:CRC` — a listing could retarget a later delete. The save/restore dance that used to be required here is gone.

To move the working directory, ask for it:

```
SYSTem:STORage:SD:DIRectory?          -> DAQiFi          // where bare filenames resolve
SYSTem:STORage:SD:LISt? "OTHER"       -> ...             // browse OTHER; setting unchanged
SYSTem:STORage:SD:DIRectory?          -> DAQiFi          // still DAQiFi
SYSTem:STORage:SD:DIRectory "OTHER"                      // move it deliberately
```

⚠️ **A listing path does not round-trip into `SD:GET` by itself.** `SD:GET` strips the *working* directory from its operand, so `LISt? "OTHER"` then `GET "OTHER/f.csv"` used to work only because the listing had quietly set the working directory to `OTHER`. Now it must be set explicitly first:

```
SYSTem:STORage:SD:DIRectory "OTHER"
SYSTem:STORage:SD:LISt?
SYSTem:STORage:SD:GET "OTHER/f.csv"
```

**Or name the file from the card root** ([#1387](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1387), [PR #1495](https://github.com/daqifi/daqifi-nyquist-firmware/pull/1495)): `SYSTem:STORage:SD:GET "/OTHER/f.csv"` fetches it with any working directory, and so do `SD:CRC` and `SD:DELete`. A leading `/` is the only operand form that does not depend on the directory configured when the command runs.

Listing the working directory itself is unaffected. This interacts with [#725](https://github.com/daqifi/daqifi-nyquist-firmware/issues/725), which tracked the silent-empty-transfer half of the same round-trip problem (closed by [PR #784](https://github.com/daqifi/daqifi-nyquist-firmware/pull/784)).

`daqifi-core` understands the marker from [PR #550](https://github.com/daqifi/daqifi-core/pull/550) onward (`SdCardListingStatus`, `SdCardFileListParser.GetListingStatus`). Older clients that parse every non-error line as a filename will show the marker as a phantom file — which is why that client change lands with the firmware.
| SCPI Command | Description | Example | Firmware Callback |
| -- | -- | -- | -- |
| SYSTem:STORage:SD:ABORt | Abort an in-progress SD file transfer (GET). Closes the file cleanly. No-op if no transfer is active. | SYST:STOR:SD:ABOR | SCPI_StorageSDAbort |
| SYSTem:STORage:SD:PROTect | Select how SD writes are protected ([#1217](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1217)). **1 (protected):** CRC checking on, and every block written as its own single-block write (CMD24). A block the card captured from bus traffic fails its CRC and is refused, and an abandoned write is resynced; the refused chunk is counted in `SdDroppedBytes` and logging continues. About 0.41 MB/s raw write throughput on the bench SanDisk card. **0 (default, fast):** CRC off and multi-block writes (CMD25), as before #1217. About 1.2 MB/s, but a stray block is programmed over its target sector, which can be file data or the FAT. Multi-block writes are not used with CRC on because a CRC-rejected block inside one left the bench card unresponsive until power-cycled. Only while SD is disabled and idle (`SD:ENAble 0`), else `-221`; the card is re-initialised to apply it. The command takes the SD manager, so a concurrent SD command on another transport either makes it return `-221` or waits for it. It returns only once the driver has dropped the card for that re-init (about 0.6 s on the bench), so an `SD:ENAble 1` sent right after it mounts in the new mode. If the SD task is not running the driver (standby, or WiFi streaming owns the SPI bus) it returns `-200` after 2 s; the setting stands and applies when the SD task next runs. Values other than 0 or 1 are `-224`. Runtime only: resets to 0 at boot, like the other SD settings. Protected mode is opt-in because it starves a WiFi control session during SD logging ([#1234](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1234)). `SD:INFO?`'s CRC field shows the mode the card actually runs with. | SYST:STOR:SD:PROT 0 | SCPI_StorageSDProtectSet |
| SYSTem:STORage:SD:PROTect? | Query the SD write protection mode: 1 = protected (CRC on, single-block writes), 0 = fast. | SYST:STOR:SD:PROT? | SCPI_StorageSDProtectGet |
| SYSTem:STORage:SD:INFO? | Query SD card identification (CID register). Returns comma-separated fields: MID (manufacturer ID), OID (OEM string), PNM (product name), PRV (product revision M.N), PSN (serial number), MDT (manufacturing date YYYY/MM), then **CAPACITY** ([#1359](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1359)): the card's physical capacity in bytes, from its CSD register (0 if unavailable). This is the whole card; `SD:SPACe?` reports the mounted volume, which is only as large as its partition. Then two driver fields from [#1217](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1217): **CRC** (1 = the card runs with CRC checking (CMD59) on this mount, so a block it captures from bus traffic fails its CRC16 and is not programmed; 0 = checking is off, either because `SD:PROTect` is 0 or because the card is not yet initialised) and **RESYNCS** (abandoned writes the driver has resynced since boot, i.e. how often that protection fired; non-zero in the field is worth reporting). **CRC and RESYNCS are always the LAST two fields** ([#1419](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1419)): daqifi-core reads them from the end of the line, because OID and PNM are the card's own text and may contain a comma, so a future field goes before CRC, never after RESYNCS. (Unreleased firmware between #1360 and #1419 sent CAPACITY last; no release carried that order.) Order: `MID,"OID","PNM",PRV,PSN,MDT,CAPACITY,CRC,RESYNCS`. Example: `3,"SD","SP32G",8.0,1234567890,2025-03,31914983424,1,0`. When the media layer reports no card it answers `No SD Card Detected` and pushes `-200`, the same as `SD:SPACe?`/`SD:LISt?` ([#1271](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1271); before that fix it returned a plausible-looking CID line from a stale or zeroed buffer). While WiFi owns the SPI bus or the SD task is suspended the presence check is skipped (its cache would be stale) and the last-read CID is returned. Returns SCPI error if the CID is unavailable. | SYST:STOR:SD:INFO? | SCPI_StorageSDInfo |

**SD Card INFO Response Example:**
```
3,"SD","SP32G",8.0,1234567890,2025-03,0,0,31914983424
```
Fields: MID=3 (SanDisk), OID="SD", Product="SP32G", Revision=8.0, Serial=1234567890 (placeholder), Date=2025/March, CRC=0, RESYNCS=0, CAPACITY=31914983424 bytes (a 32 GB card)

**SD Card Logging Example:**
```
SYSTem:POWer:STATe 1
SYSTem:STORage:SD:ENAble 1
SYSTem:STORage:SD:FILE "test.csv"
SYSTem:STReam:INTerface 2      // Set output to SD card
SYSTem:STReam:FORmat 2          // CSV format
CONFigure:ADC:CHANnel 0,1
SYSTem:STReam:START 100
// Data logs to SD card
SYSTem:STReam:STOP
SYSTem:STORage:SD:LISt?         // File appears in listing
SYSTem:STORage:SD:GET "test.csv"
SYSTem:STORage:SD:DELete "test.csv"
```

## FreeRTOS Commands
| SCPI Command | Description | Example | Firmware Callback |
| -- | -- | -- | -- |
| SYSTem:OS:Stats? | **NOT IMPLEMENTED — returns `-113 Undefined header`.** Not implemented. For task stack headroom use `SYSTem:MEMory:STACk?`. (Original description: Get FreeRTOS task runtime statistics showing CPU usage per task) | SYSTem:OS:Stats? | SCPI_GetOSStats |

## Common Usage Examples

### Basic Power Control
```
# Power up the device
SYSTem:POWer:STATe 1

# Check power state
SYSTem:POWer:STATe?

# Get system info
SYSTem:INFo?

# Power down
SYSTem:POWer:STATe 0
```

### WiFi Configuration
```
# Configure WiFi to connect to a network
SYSTem:COMMunicate:LAN:SSID "MyNetwork"
SYSTem:COMMunicate:LAN:SECurity 3
SYSTem:COMMunicate:LAN:PASs "MyPassword123"
SYSTem:COMMunicate:LAN:NETType 1
SYSTem:COMMunicate:LAN:APPLY

# Save settings to NVM
SYSTem:COMMunicate:LAN:SAVE

# Configure as Access Point
SYSTem:COMMunicate:LAN:NETType 4
SYSTem:COMMunicate:LAN:SSID "DAQiFi-AP"
SYSTem:COMMunicate:LAN:SECurity 0
SYSTem:COMMunicate:LAN:APPLY
```

### ADC Data Acquisition
```
# Enable channel 0
ENAble:VOLTage:DC 0,1

# Set the AD7609 module range to +/-10V (module-wide, not per-channel)
CONFigure:ADC:RANGe 1

# Read single voltage
MEASure:VOLTage:DC? 0

# Start streaming at 100Hz
SYSTem:STReam:START 100

# Stop streaming
SYSTem:STReam:STOP
```

### Digital I/O Control
```
# Enable DIO port
DIO:PORt:ENAble 1

# Set as output
DIO:PORt:DIRection 0,1

# Set high
DIO:PORt:STATe 0,1

# Read state
DIO:PORt:STATe? 0
```

### PWM Output
```
# Enable PWM channel 0
PWM:CHannel:ENable 0,1

# Set 1kHz frequency
PWM:CHannel:FREQuency 0,1000

# Set 50% duty cycle
PWM:CHannel:DUTY 0,50
```

### SD Card Logging
```
# Power up
SYSTem:POWer:STATe 1

# Enable SD card and set filename
SYSTem:STORage:SD:ENAble 1
SYSTem:STORage:SD:FILE "data.csv"

# Set streaming to SD interface and CSV format
SYSTem:STReam:INTerface 2
SYSTem:STReam:FORmat 2

# Enable ADC channel(s)
CONFigure:ADC:CHANnel 0,1

# Start logging at 100 Hz
SYSTem:STReam:START 100

# Stop and retrieve data
SYSTem:STReam:STOP
SYSTem:STORage:SD:LISt?
SYSTem:STORage:SD:GET "data.csv"
```

**Note:** WiFi does not need to be disabled for SD logging. However, WiFi *streaming* (`SYSTem:STReam:INTerface 1`, or `0` with a `START` sent over WiFi) cannot be used simultaneously with SD logging due to shared SPI bus: `START` is refused with `-221` while SD is enabled ([#1529](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1529)). WiFi firmware update is also blocked while SD is busy.

 


## SPI Bus Diagnostics (v3.6.4+, #589/#594/#597)

The SD card and WiFi module share SPI4. These queries diagnose bus-level faults (e.g. an SPI-mode-incompatible card - see the SD-Card-Compatibility page):

| Command | Response | Description | Example |
|---------|----------|-------------|---------|
| `SYSTem:DIAGnostic:SPIBus?` | `CLEAR\|JAMMED\|BUSY\|INDETERMINATE[,QUARANTINED][,SUSPENDED]` | Passive + active bus probe: pull-up sampling of MISO with both chip-selects deasserted, then clocked probes (bare 0xFF and an unselected SD CMD0 frame). `QUARANTINED` = the SD subsystem is suspended after a confirmed jam (clear it with `SYST:STOR:SD:ENAble 1`). `SUSPENDED` (#589) = the SD task is parked because WiFi streaming, a WiFi firmware update, or the quarantine owns SPI4; **every SD command is refused with `-200` until the owner releases the bus**, and `SYST:LOG?` names the reason. It clears by itself on `SYST:STReam:STOP` — no re-enable or remount needed. | - |
| `SYSTem:DIAGnostic:SPIBus:CROSScs?` | `CLEAR\|RESPONSE\|BUSY\|INDETERMINATE` | **Diagnostic; present in release builds.** Clock burst with the WiFi module's CS manually asserted - detects a card that reacts to the co-tenant's chip select. Run only while WiFi is already failing. | - |
| `SYSTem:DIAGnostic:SPIBus:MISOFight?` | mismatch count (0-64), `4294967295` = bus busy | **Diagnostic; present in release builds.** Drives MISO as a GPIO through 0/1 patterns and counts read-back fights - detects a device clamping an actively-driven net. | - |
| `SYSTem:DIAGnostic:SPIBus:STATs?` | `RejStale=N,RejExclusive=N,RejLock=N,RejQueueFull=N,ExclusiveHeld=0\|1,ExclusiveDepth=N,ExclusiveHolder=HHHHHHHH,SdHoldsBus=0\|1,SdBusRecoveries=N,SdBusHoldMaxMs=N,WincRspErr=N,WincAddExhTx=N,WincAddExhRx=N,WincAddExhLastMs=N,WincAddExhMs=t;t;...,WincAddRetryMax=N,SdLongHolds=N,SdLongHoldMaxMs=N,SdLongHoldsMs=s/d;s/d;...,SdLockHeldForMs=N,NowMs=N,SdAbortDrains=N,SdAbortDrainTimeouts=N,SdAbortDequeued=N,SdAbortRefused=N,SdAbortLateLandings=N` | **Optional `1` (#1657): `SYSTem:DIAGnostic:SPIBus:STATs? 1` returns instead the SD card-detect poll counters alone, `SdDetPolls=N,SdDetFails=N,SdDetFailR1=N,SdDetFailNoReply=N,SdDetFailCmd=N,SdDetFailCid=N,SdDetFailReleased=N,SdDetPollsAfterOther=N,SdDetFailsAfterOther=N,SdDetPollsLastBit0=N,SdDetFailsLastBit0=N,SdDetPollsUncaptured=N,SdCsTrailTimeouts=N,SdDetLast=K/HH;...,SdWrAbortR1=HH;...` (fields below); absent or `0` is the reply described here, unchanged. Any other value is `-224`. They are a separate view because appended here they would not fit the smallest WiFi write ring, and each TCP write is all or nothing.** Rejection counters plus (v3.8.1+, #925) the live exclusive-lock state, (#930) the longest idle SD hold seen since boot, (#1262) WiFi command-response errors, (#1234) WiFi transfers that gave up waiting for the bus, with SD lock holds of 50 ms or more, so a WiFi stall can be lined up against the SD hold behind it, and (#1337) SD transfers the SD driver's watchdog gave up on. See the field table below. | `SYSTem:DIAGnostic:SPIBus:STATs?`<br>`SYSTem:DIAGnostic:SPIBus:STATs? 1` |

### `SYSTem:DIAGnostic:SPIBus:STATs?` response fields

| Field | Since | Meaning |
|---|---|---|
| `RejStale` | #597 | Transfers rejected because the client handle was stale. |
| `RejExclusive` | #597 | Transfers rejected because ANOTHER client held the exclusive lock. |
| `RejLock` | #597 | Transfers rejected because the driver resource lock could not be taken. |
| `RejQueueFull` | #597 | Transfers rejected because the transfer queue was full. |
| `ExclusiveHeld` | #925 | `1` while some client holds the shared SPI4 (DRV_SPI instance 0) exclusive lock. |
| `ExclusiveDepth` | #925 | Recursive acquire count. `DRV_SPI_ExclusiveUse` is re-entrant for the same handle, so a value above 1 is a nested (or ratcheted) hold. |
| `ExclusiveHolder` | #925 | The holding client's `DRV_HANDLE`, hex, when `ExclusiveHeld=1`; `ffffffff` (`DRV_HANDLE_INVALID`) whenever it is 0, including before the bus has ever been locked. Decodes as `token<<16 \| drvIndex<<8 \| clientIndex`, so `...0001` is the SD-card client and `...0000` the WINC. |
| `SdHoldsBus` | #925 | `1` if the SD client specifically is the holder. |
| `SdBusRecoveries` | #925 | Times the SD task's leak watchdog has force-unwound a stuck lock since boot. **`0` on a healthy device**; non-zero means the bus was found held with no SD operation armed and had to be recovered — look for a leaking acquire, and check `SYST:LOG?` for `[SD] SPI bus held with nothing armed`. |
| `SdBusHoldMaxMs` | #930 | Longest time, in ms, the SD client has been seen holding the shared SPI4 lock with no SD operation armed, since boot. That is the span the #925 leak watchdog times against `SD_BUS_LEAK_DWELL_MS` (15000 ms), so it shows how close a legitimate hold (a slow card's media init) comes to tripping the watchdog. Sampled every 100 ms (`SD_BUS_LEAK_POLL_MS`), so accurate to about &plusmn;100 ms. Reset only by a reboot; `0` means no such hold has been seen. |
| `WincRspErr` | #1262 | WiFi (WINC1500) SPI command responses whose state byte was not `0x00`, since boot. The WINC driver retries these silently, so this is the only place they show. **`0` on a healthy device.** A count that grows while SD logging and WiFi traffic share the bus means a device on the shared SPI4 bus was still driving MISO when the WiFi transfer started: before #1262 the SD card did this after every SD bus phase that did not hold chip select, and a worse instance of the same corruption dropped whole WiFi messages ("WiFi: dropped unreadable WINC message" in `SYSTem:LOG?`). Added as the last field, so parsers that read fields by name are unaffected. |
| `WincAddExhTx`, `WincAddExhRx` | #1234 | WiFi (WINC1500) sends / receives that gave up after the driver's whole add-retry budget (100 retries, about 100 ms) because another client, in practice the SD card, held the shared bus. Since boot. Each give-up fails one WiFi bus operation, which the WiFi stack then has to recover from. **`0` on a healthy device.** |
| `WincAddExhLastMs` | #1234 | Time of the latest give-up, in ms since boot (see `NowMs`). `0` if there has been none. |
| `WincAddExhMs` | #1234 | The last 16 give-up times, ms since boot, oldest first, separated by `;`. Empty if none. Holds `min(WincAddExhTx + WincAddExhRx, 16)` entries. |
| `WincAddRetryMax` | #1234 | The most retries a WiFi bus operation needed and still succeeded, since boot (`0`..`100`). A value near 100 is a near miss: the bus was held almost long enough to make the operation give up. |
| `SdLongHolds` | #1234 | Times the shared bus's exclusive lock (held by the SD card) was held for 50 ms or more, half the WiFi retry budget, since boot. Timed at the lock itself, to 1 ms. |
| `SdLongHoldMaxMs` | #1234 | The longest of those holds, in ms. `0` if none. Unlike `SdBusHoldMaxMs` this covers holds during SD operations too, at 1 ms resolution. |
| `SdLongHoldsMs` | #1234 | The last 16 such holds as `start/duration` in ms (start is ms since boot), oldest first, separated by `;`. Empty if none. |
| `SdLockHeldForMs` | #1234 | How long the lock has been held right now, in ms; `0` when it is free. |
| `NowMs` | #1234 | Device time, ms since boot, sampled with the fields above, so a host can map the other times to its own clock (read it before and after a test). |
| `SdAbortDrains` | #1337 | SD transfers that were already running on the bus when the SD driver's watchdog gave up on them, so the driver held still (up to 100 ms) for them to finish before reporting the failure. Since boot. A running transfer cannot be stopped, and until it finishes its DMA can still write into a buffer the driver would otherwise reuse. **`0` on a healthy device**: every SD abort counter counts a transfer the watchdog gave up on. |
| `SdAbortDrainTimeouts` | #1337 | Of those, the ones still running after the 100 ms hold. While one is pending, every SD request fails at once without touching the bus, until it finishes. Each episode logs once in `SYSTem:LOG?`: "SD: aborted transfer still running after 100 ms; failing SD requests until it ends (#1337)". **`0` on a healthy device.** |
| `SdAbortDequeued` | #1337 | Aborted SD transfers that had not started yet (queued behind another bus client, in practice the WiFi module) and were removed from the queue, so they never reach the card. Before #1337 they were clocked to the card later, unsupervised. **`0` on a healthy device.** |
| `SdAbortRefused` | #1337 | SD bus submits and requests refused because an aborted transfer was still pending, or because one finished after the request's buffer may already have been filled. Each refused request fails with an error rather than risk writing a buffer the late transfer overwrote. **`0` on a healthy device.** |
| `SdAbortLateLandings` | #1337 | Aborted SD transfers that finished after the driver gave up on them. **`0` on a healthy device.** |
| `SdDetPolls` | #1657 | **`STATs? 1` only.** Attached-card checks (CMD10, about one a second while a card is mounted) that reached an outcome. A check still in flight when the bus is taken back from the SD driver (its hold watchdog, or a suspend) counts as failed, as kind `A` (`SdDetFailReleased`), since detection then restarts and reports the card removed. |
| `SdDetFails` | #1657 | Checks that reported the card removed, so the volume is dropped and mounted again. Always the sum of the five kind counts below. **`0` on a healthy device.** |
| `SdDetFailR1` | #1657 | Kind `R`: CMD10 answered with a nonzero R1. |
| `SdDetFailNoReply` | #1657 | Kind `F`: every R1 byte read was `0xFF`; nothing answered. |
| `SdDetFailCmd` | #1657 | CMD10 did not complete. Kind `X`: it failed before any R1 (a transfer refused or failed, an aborted transfer pending, or rarely a resync that could not start its timer). `T`: its R1 arrived, then a later transfer failed. `W`: a write was in doubt, so a resync ran in its place, and it failed. |
| `SdDetFailCid` | #1657 | Kind `C`: the CID read could not start, failed, or did not match the CID read at mount. |
| `SdDetFailReleased` | #1657 | Kind `A`: the bus was taken back from the SD driver mid-check. Its command is not judged. |
| `SdDetPollsAfterOther`, `SdDetFailsAfterOther` | #1657 | Checks (and failed checks) whose first SD transfer came right after another SPI client's transfer, in practice the WiFi module's. |
| `SdDetPollsLastBit0`, `SdDetFailsLastBit0` | #1657 | Checks (and failed checks) whose first SD transfer followed a transfer whose last byte ended in a 0 bit. |
| `SdDetPollsUncaptured` | #1657 | Checks that never started a transfer of their own (every submit refused), so they are in neither split. `0` on a healthy device. |
| `SdCsTrailTimeouts` | #1262 | **`STATs? 1` only.** The chip-select release clock after an unlock timed out. |
| `SdDetLast` | #1657 | The last 8 failed checks, oldest first, as `kind/R1` joined by `;` (kinds as above; R1 `FF` for `F`, `00` for `C`, `X`, `W` and `A`). Empty when none failed. |
| `SdWrAbortR1` | #1657 | The R1 (hex) of the last 8 writes the card refused with a nonzero R1, oldest first, joined by `;`. Empty when none. |

**Time fields wrap.** Every `...Ms` time above (`WincAddExhLastMs`, `WincAddExhMs`, the starts in `SdLongHoldsMs`, `NowMs`) is milliseconds since boot from the 32-bit system tick, so it wraps to 0 every 2^32 ms, about **49.7 days** of uptime. Compare times by their age, `(NowMs - t) mod 2^32`, not by size. The #1234 fields are appended after `WincRspErr`, and the #1337 fields after `NowMs`, so parsers that read fields by name are unaffected. The five #1337 counters are since boot and never reset; compare a before/after pair to judge one session.

**Do not use `RejExclusive` as a leak detector.** It counts rejections, so it
moves only when some *other* client happens to attempt a transfer while the
lock is held. With the WiFi module quiet, a permanently leaked lock leaves it
at exactly `0` — indistinguishable from a healthy bus (measured on an NQ1,
2026-09-08). With WiFi up it climbs during ordinary, correctly released
contention. `ExclusiveHeld` / `SdHoldsBus` report the state itself and are the
fields to assert on.

Related: automatic jam handling (probe -> release ritual -> SD quarantine + QUES bit 13) runs when WiFi initialization fails persistently; `SYST:LOG?` carries the verdicts, including the definitive "card IS present" advisory when an attached card coincides with an unreachable WiFi module.

### WIFI:FINd? reason values

`SYSTem:STReam:WIFI:FINd?` returns exactly one of these as its third field. The
token says what ENDED the sweep, never why an individual arm was withheld — for
that, read `SYSTem:LOG?`. It names the cause whenever an arm was refused.

**Every** refusal path now writes a log line. It did not always: a step that
armed but never reached the Running state — because a stop from the other
transport landed between the arm and `Streaming_UpdateState()` — wrote nothing
at all, so the sweep answered `START_REFUSED` with an **empty** log while the
documentation told clients to read it. That was
[#938](https://github.com/daqifi/daqifi-nyquist-firmware/issues/938), fixed by
giving the finder the same stop-race guard `SYST:STR:START` got in
#861/#883 — pinned at SWEEP scope rather than per step, so a stop that begins and ends
between two steps is not lost — and by logging the not-running case explicitly. On firmware without
that fix, a `START_REFUSED` with an empty log is that path.

| Value | Meaning |
|-------|---------|
| `START_REFUSED` | The sweep's **first** step never ran, so nothing at all was measured. Its arm was withheld for one of **four** causes, and `SYSTem:LOG?` names which: a streaming config change was in flight ([#847](https://github.com/daqifi/daqifi-nyquist-firmware/pull/847)); the enabled-channel set moved after the sweep built its mapping ([#868](https://github.com/daqifi/daqifi-nyquist-firmware/pull/868)); no ADC channel was enabled by the time it armed ([#891](https://github.com/daqifi/daqifi-nyquist-firmware/pull/891)); or **a stop from the other transport landed at any point after the sweep began** ([#938](https://github.com/daqifi/daqifi-nyquist-firmware/issues/938)). The sweep pins the stop state ONCE, when it starts, and every step compares against that instant — so this cause covers a stop already in flight when the sweep began, a stop issued and completed while the sweep was running (including entirely inside the gap between two steps, where nothing overlaps an arm at all), and a stop landing between an arm and `Streaming_UpdateState()` so the step armed and was never allowed to run. The log line distinguishes them: *"a stop is still in flight on the other transport"* versus *"a stop was issued and completed after this sweep began"* versus *"armed but never ran"*. The fourth cause is new; before it, that path wrote no log line at all and was the one case where none of the other three appeared in the log. The reply is always `0,0,START_REFUSED,0,0`. Added in [#895](https://github.com/daqifi/daqifi-nyquist-firmware/issues/895); before that this case was indistinguishable from `START_FAIL`. Retry once the device is quiescent. |
| `START_FAIL` | At least one step **was** measured, then a later step's arm was withheld for one of the same causes. The sweep aborted part-way, so any non-zero fields describe a **partial** sweep and must not be read as a completed result. |
| `NO_LINK` | Steps ran, but not one was clean — nothing was sustainable, not even the start frequency. A sweep in which every step was dry answers `NO_SAMPLES` instead ([#1339](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1339)). |
| `NO_SAMPLES` | Every measured step delivered nothing and its scans were not completing: no arm was refused, no step was clean, and every step streamed zero samples with at least one stale scan tick and no queue drop. A sweep with any other step (a step that streamed a sample, a lossy step, or a zero-sample step without that evidence) answers `NO_LINK`. Added with [#1339](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1339); the reply has the same five fields, and the other tokens are unchanged. |
| `LINK_STALLED` | Only for a sweep issued over TCP. Stream data was handed to the WiFi module and, for 10 s, not one byte of it was confirmed as sent: the client has stopped reading, or has left without the device being told. The sweep ends and its measurement is discarded; `SYSTem:LOG?` records it. A slow client that keeps confirming bytes is not affected. While the link is still stalled the reply itself may not fit in the send buffer; it is then dropped whole after about 1 s, never cut short, so a client that resumes reading may see no reply. Added with [#1492](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1492); the reply has the same five fields, and the other tokens are unchanged. |
| `NO_CLEAN_SOAK` | A ceiling was found, but the soak stage walked all the way down to the floor without a fully clean soak — the link is unstable. |
| `BENCH_CAP` | The soak-confirmed rate was clean and was then clamped down to the bench-fitted WiFi wire ceiling. The `recommended` pair is the clamped value. |
| `LINK_SATURATED` | Normal success: a confirmed saturation ceiling plus a clean soak below it. |
| `HIT_MAX` | The climb reached the `maxHz` backstop without ever saturating — the real ceiling is at or above the reported rate. |
