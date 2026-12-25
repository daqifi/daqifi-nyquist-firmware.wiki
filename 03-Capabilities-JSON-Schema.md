# Capabilities JSON Schema

The `CONFigure:CAPabilities:JSON?` SCPI query returns a single-shot, machine-readable description of what the connected device can do — channels, ranges, streaming limits, transports, power, storage. It is intended for client tools that need to discover device capabilities at connect time without a long sequence of individual SCPI queries.

The full schema is **JSON-only** and is exposed only over SCPI (USB CDC or WiFi TCP). There is no protobuf equivalent today.

- **Command:** `CONFigure:CAPabilities:JSON?`
- **Short form:** `CONF:CAP:JSON?`
- **Response:** single-line JSON document (~5 KB on NQ1, scales with channel count)
- **Schema version:** `2`
- **Schema URI:** `https://daqifi.com/schemas/capability/v1`

The schema is versioned via two top-level fields the client should always read first:

| Field | Type | Meaning |
| -- | -- | -- |
| `schema_version` | uint | Integer revision. Bumped on any breaking change. Currently `2`. |
| `schema_uri` | string | URI for the published schema. Stable identifier, may be used for offline schema lookup. |
| `extensions` | object | Reserved for non-standard top-level fields. Always present, often empty. |

## Top-level structure

```jsonc
{
  "schema_version": 2,
  "schema_uri": "https://daqifi.com/schemas/capability/v1",
  "extensions": {},
  "identity":  { ... },
  "channels":  [ ... ],
  "streaming": { ... },
  "storage":   { ... },
  "power":     { ... },
  "transports":{ ... },
  "triggers":  { ... }
}
```

Every section also has its own `extensions: {}` object — clients should ignore unknown keys inside `extensions` rather than fail.

## `identity`

Static device identification. Read once at connect; cache — **except `cal`**, which is live calibration state and must be re-read (see the warnings under the table).

| Field | Type | Notes |
| -- | -- | -- |
| `vendor` | string | Always `"DAQiFi"`. |
| `model` | string | Always `"Nyquist"` for this firmware family. |
| `variant` | string | Hardware variant: `"NQ1"`, `"NQ2"`, or `"NQ3"`. |
| `serial` | string | 16-character hex serial. Stable across firmware updates. |
| `firmware_rev` | string | Semantic version of running firmware (e.g. `"3.4.6b1"`). |
| `firmware_crc32` | string | **#833.** CRC32 of the program image as 8 uppercase hex digits (e.g. `"60A250F0"`), identifying the exact BUILD rather than the release. `firmware_rev` is a release string, so every build between two releases reports the same value — this does not. The reserved settings region is excluded, so saving a setting does not change it, and the value is stable across reboots. Absent on firmware older than #833. It answers *same build or different?*, not *which commit?* |
| `hardware_rev` | string | Board hardware revision (e.g. `"2.0.0"`). |
| `usb.vid` | uint | USB Vendor ID, decimal. |
| `usb.pid` | uint | USB Product ID, decimal. |
| `usb.class` | string | `"CDC"` (only USB device class supported). |
| `cal.factory_present` | bool | **#908.** Is the factory-calibration NVM **slot populated**? True from boot's factory-cal load, or as soon as a `CONF:ADC:SAVEFcal` succeeds (no reboot needed). Before #908 the firmware re-stamped identity values into that slot on a failed load, after which nothing on the device could tell "never calibrated" from "calibration was erased"; this field tracks the slot instead. Absent on firmware older than #908. |
| `cal.factory_slot` | string | **#1185.** The factory-calibration page's **own state**, which `factory_present` cannot give (it is `false` for both an erased page and a damaged one): `"blank"` = every byte erased (never calibrated; normal on a new or just-flashed unit), `"valid"` = the stored record passes validation, `"invalid"` = the page holds data that **fails** validation (stored calibration is damaged; readings use identity until `SAVEFcal`), `"unknown"` = not probed since boot (should not be seen on a running unit). Re-derived from the page at boot and after every `SAVEFcal`/`LOADFcal`, so it follows the page. `"valid"` always comes with `factory_present:true`; `"blank"` and `"invalid"` always with `false`. |
| `cal.source` | string | **#908.** Which coefficients are **actually in effect**: `"factory"`, `"user"`, `"none"` or `"unknown"`. ⚠ **NOT cacheable — see the note below the table.** `"none"` means every channel's live CalM/CalB are exactly 1.0/0.0, so readings are unscaled, *whichever* bank is selected — this is the honest answer for a factory bank that loaded fine and contains identity. `"user"`/`"factory"` mean non-identity coefficients from that bank (`CONF:ADC:USECal` selects). `"unknown"` means the device could not read its own calibration state coherently because a bank load was in flight; **re-query it — it does not mean `"none"` and is not an error.** Absent on firmware older than #908. |
| `cal.cal_channel_ids` | uint[] | **#1272.** Every channel ID the calibration commands (`CONF:ADC:CHANCALM`/`CHANCALB` and their queries, `SAVEcal`/`SAVEFcal`/`LOADcal`/`LOADFcal`) accept and store, in board-config order: the public inputs AND the internal monitoring channels 248-255, which `channels[]` deliberately omits. NQ1: 0-15 + 248-255 (24); NQ3: 0-7 + 248-255 (16). (Monitoring IDs appear in board-config order, which lists 255 before 254.) A backup/restore client iterates this list instead of hard-coding a per-variant table. Static per board variant (unlike the rest of `cal`). Additive key: `schema_version` unchanged. |

⚠ **`cal` is the one part of `identity` that is NOT static, so do not cache it with the rest.** Every other field here is fixed for the firmware revision; `cal.factory_present` changes on a successful `SAVEFcal`, and `cal.source` changes whenever `CONF:ADC:USECal` is set or a bank is loaded (`LOADcal`/`LOADFcal`), and may transiently read `"unknown"`. Re-read `identity.cal` whenever calibration state matters, and treat `"unknown"` as "ask again" rather than as a value.

⚠ **`factory_present` and `source` answer DIFFERENT questions and are independent.** `factory_present` is about the NVM slot; `source` is about the live runtime array. A populated factory slot with `USECal 1` reports `factory_present:true, source:"user"`, and a populated factory slot that *contains* identity reports `factory_present:true, source:"none"`. Only one implication holds: `source:"factory"` requires `factory_present:true`, because factory coefficients cannot be in effect from a slot that is not populated. Do not assert the reverse — a client that requires the two to agree will report correct devices as broken.

## `channels`

Array. Each element is either an analog input or a digital I/O channel. The element shape depends on `kind`. **`id` is scoped per-`kind`, not global** — there is an `id:0` analog-input AND an `id:0` digital-io. Clients should index on `(kind, id)`, not `id` alone.

### Analog input (`kind: "analog-input"`)

```jsonc
{
  "id": 0,
  "kind": "analog-input",
  "signal_type": "voltage",
  "unit": "V",
  "resolution_bits": 12,
  "simultaneous": false,
  "differential": false,
  "ranges": [{ "min": 0.000, "max": 5.000 }],
  "calibration": {
    "model": "linear",
    "user_override_supported": true,
    "slope": 1,
    "intercept": 0
  },
  "extensions": {}
}
```

| Field | Type | Notes |
| -- | -- | -- |
| `id` | uint | Channel index within the analog-input kind (0..N-1). |
| `signal_type` | string | `"voltage"` for normal channels; `"temperature"` for the on-die monitor channel. |
| `unit` | string | `"V"` for voltage, `"Cel"` for temperature. |
| `resolution_bits` | uint | ADC resolution — 12 on NQ1 (MC12b), 18 on NQ2/NQ3 (AD7609). |
| `simultaneous` | bool | `true` = channel has its own dedicated SAR ADC and converts in lockstep with other simultaneous channels (zero inter-channel skew). `false` = channel is on the shared mux / scan ADC. |
| `differential` | bool | `true` = channel terminal supports true differential measurement (single hardware pair → one reading). On NQ1 hardware revision 2.0.0 this is `false` for every channel — the board routing does not present a working differential path. AD7609-based variants (NQ2/NQ3) currently also report `false`; populating this correctly per board wiring is a known follow-up (the AD7609 silicon is true-differential, but the board may wire it single-ended, so per-channel validation is required). Clients should always read this flag rather than infer it from the variant name. |
| `ranges[]` | array of `{min, max}` | Voltage range at the input terminal in volts. NQ1 (MC12b): single-ended unipolar `[0, 5]`. AD7609 variants: bipolar `[-5, 5]` or `[-10, 10]` per `AD7609.Range10V`. |
| `calibration.model` | string | Always `"linear"` today. |
| `calibration.user_override_supported` | bool | Whether `CONFigure:ADC:CHANCALM` / `CHANCALB` can override factory cal. |
| `calibration.slope` | float \| null | `m` in `volts = m·counts + b`. **May be `null`** — see below. |
| `calibration.intercept` | float \| null | `b` in `volts = m·counts + b`. **May be `null`** — see below. |

**These two fields can be `null`, and a client must handle it (#1144).** `CONFigure:ADC:CHANCALM` / `CHANCALB` accept any double, including one that overflows to infinity (`1e400` is accepted and stored as `inf`; `chanCALM?` reads back `inf`). A non-finite coefficient has no JSON spelling at all — `inf` and `nan` are not JSON — so the device emits `null` rather than a token no parser accepts. A `null` here means *"this device holds a coefficient that cannot be represented in JSON"*, not "unknown" and not "zero"; the raw→volts transform is not computable from the document in that state, and a client should say so rather than substitute a default.

Before #1144 the device emitted the bare token and the **entire document failed to parse**, so no client ever successfully read one of these. That is why this is not a breaking change and `schema_version` is unchanged: there is no prior client behaviour to preserve. It is, however, a case a strict schema validator must now permit.

**Numeric spelling changed with the same fix.** These were printed with a fixed six *fractional* digits (`1.000000`); they are now printed at full double round-trip precision, so the same value may appear as `1`, `1.0023`, or `1.2345678901234567e-8`. JSON has no distinction between `1` and `1.000000`, so any parser is unaffected — only a client doing string comparison on the raw text would notice, and that was already unreliable across boards. The change was needed because six *significant* digits (the first attempt) silently degraded coefficients ≥ 1: `123.456789` would have been advertised as `123.457`.

The pair `(slope, intercept)` is the authoritative raw→volts conversion; `ranges` is informational. If a client computes voltages itself, it should use slope/intercept and treat `ranges` as a hint for plotting axes.

### Digital I/O (`kind: "digital-io"`)

```jsonc
{
  "id": 0,
  "kind": "digital-io",
  "features": {
    "input": true,
    "output": true,
    "pwm": { "min_freq_hz": 6, "max_freq_hz": 50000, "resolution_bits": 16 }
  },
  "extensions": {}
}
```

| Field | Type | Notes |
| -- | -- | -- |
| `id` | uint | Channel index within the digital-io kind. The DAQiFi firmware invariant is that DIO array index == user-facing channel number. |
| `features.input` | bool | Channel can be configured as input. |
| `features.output` | bool | Channel can be configured as output. |
| `features.pwm` | object \| absent | Present only on PWM-capable channels. On NQ1: channels 0, 3, 4, 5, 6, 7. |
| `features.pwm.min_freq_hz` | uint | Lowest PWM frequency the channel can produce: the floor `PWM:CHannel:FREQuency` enforces, derived from the PWM timer clock (16-bit period at /256; 6 Hz at 100 MHz). Firmware before #902 reported a fixed `1` and silently truncated anything below ~6 Hz. |
| `features.pwm.max_freq_hz` | uint | Highest PWM frequency. |
| `features.pwm.resolution_bits` | uint | Duty-cycle resolution. |

## `streaming`

Describes the streaming-data subsystem (the protobuf / CSV / JSON sample stream invoked via `SYSTem:STReam:START` — legacy alias `SYSTem:StartStreamData` also accepted).

```jsonc
{
  "encodings": ["pb", "csv", "json"],
  "transports": ["usb", "wifi", "sd"],
  "sample_rate_range_hz": { "min": 1, "max": 13000 },
  "conservative_envelope_hz": 500,
  "current_max_rate_hz": 0,
  "cap_terms": {
    "adc_additive_hz": 0,
    "transport_hz": 0,
    "scan_bound_hz": 0,
    "sd_additive_hz": 0
  },
  "rate_model": {
    "formula": "min(absolute_max_hz, type1_aggregate_max_hz/simultaneous_count, per_tick_budget_hz/(per_tick_overhead+total_count))",
    "absolute_max_hz": 13000,
    "type1_aggregate_max_hz": 55000,
    "per_tick_budget_hz": 110000,
    "per_tick_overhead": 6
  },
  "rate_validation": "error",
  "timing": {
    "timestamp_hz": 42000000,
    "stream_timer_hz": 10500000,
    "timestamp_ticks_per_sample": 9336,
    "actual_rate_millihz": 4498714
  },
  "buffer_ranges_bytes": {
    "usb":         { "min": 4096, "max": 65536, "default": 16384 },
    "wifi":        { "min": 1400, "max": 65536, "default": 14000 },
    "sd":          { "min": 4096, "max": 131072, "default": 32768 },
    "encoder":     { "min": 1024, "max": 65536, "default":  8192 },
    "sample_pool": { "min":  100, "max": 10000, "default":  1100 }
  },
  "test_patterns": [0, 1, 2, 3, 4, 5, 6],
  "extensions": {}
}
```

| Field | Type | Notes |
| -- | -- | -- |
| `encodings[]` | string array | Which sample-frame encodings the device can emit. Selected via `SYSTem:STReam:FORmat`. |
| `transports[]` | string array | Which output transports are wired up on this hardware (USB CDC, WiFi TCP, SD card). |
| `sample_rate_range_hz.min` | uint | Lowest accepted streaming frequency. |
| `sample_rate_range_hz.max` | uint | Highest accepted frequency before rate-model capping kicks in. |
| `conservative_envelope_hz` | uint | A frequency the client can request *without checking the rate model* and expect zero drops across all variants and channel configs. NQ1: 500 Hz. Treat as the "always works" floor for product UI. |
| `current_max_rate_hz` | uint | Live cap given the currently enabled channel set. `0` if nothing enabled (idle). Recompute by re-querying capabilities after changing the channel mask. |
| `cap_terms` | object | The individual bounds `current_max_rate_hz` is the `min()` of, so a client can see **which** term is binding instead of re-deriving them from firmware. Added in [#921](https://github.com/daqifi/daqifi-nyquist-firmware/issues/921). See "cap_terms" below. |
| `rate_model` | object | Closed-form formula and constants the client can use to predict the cap *without* round-tripping a live query for every UI scrub. See "rate_model" section below. |
| `rate_validation` | string | `"error"` (since #524) — if the client requests above the cap, the firmware **rejects** the request with SCPI error `-222` plus a `LOG_E` detail line stating the achievable max; it never silently changes the rate. Pre-validate against `current_max_rate_hz`. |
| `timing` | object | The streaming timebase — everything needed to interpret sample timestamps and to know the rate the hardware *actually* runs. Added in [#730](https://github.com/daqifi/daqifi-nyquist-firmware/issues/730). See "timing" below. |
| `buffer_ranges_bytes` | object | Allowed [min, max, default] for each tunable buffer. Used by the `SYSTem:MEMory:*:BUFfer` knobs. |
| `test_patterns[]` | uint array | Pattern IDs accepted by `SYSTem:STReam:TEST:PATtern`. `0` = real ADC data, `1`-`6` = synthetic patterns for regression testing. |

### `cap_terms`

Added in [#921](https://github.com/daqifi/daqifi-nyquist-firmware/issues/921).

`current_max_rate_hz` is a `min()` over several independently-derived bounds.
Publishing only the composite meant a client could see *that* it was capped but
not *why*, and anything trying to escalate a rate safely (a cap re-fit campaign,
an adaptive-rate client) had to re-derive the terms by hand from the firmware
source. These keys expose each term.

| Field | Type | Meaning |
|---|---|---|
| `adc_additive_hz` | uint | The ADC-class term. On NQ1 this is the freeze-aware additive model (`Streaming_AdcAdditiveCap_NQ1`). On NQ2/NQ3, which have no MODULE7 scan and still use the legacy envelope, this key carries that legacy term instead — the same *position* in the `min()`, a different law. Always applies, so never `0`. |
| `transport_hz` | uint | The per-interface, per-format transport term (`Streaming_TransportMaxFreq`), computed for the interface the client will actually stream on. For a USB stream that also logs to SD (`SYSTem:STORage:SD:ENAble 1` with a file name), it is the USB+SD transport term, since [#1628](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1628): that session is the USB+SD workload, so both spellings report one cap. Always applies, so never `0`. |
| `scan_bound_hz` | uint | The MODULE7 scan-retrigger bound, or `0` when no scan is armed. A scan is armed when any user Type-2 channel is enabled **or** `CONFigure:ADC:OBDiag` is on (monitoring channels ride the same scan). On NQ1 this is the FRM-documented limit from [#539](https://github.com/daqifi/daqifi-nyquist-firmware/issues/539) — retriggering a scan already in progress is documented-undefined (FRM DS60001344E §22.3.2). This is the one term that is a **hardware safety bound** rather than a fitted throughput envelope. |
| `sd_additive_hz` | uint | The SD writer-vs-scan term ([#574](https://github.com/daqifi/daqifi-nyquist-firmware/issues/574)). Non-zero only on NQ1, for a session with at least one analog channel that writes the SD log: the SD interface, or, since [#1628](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1628), USB or USB+SD with SD logging on. `0` otherwise, including a session whose only input is the digital port: a known, unmeasured gap ([#1653](https://github.com/daqifi/daqifi-nyquist-firmware/issues/1653)). For USB and USB+SD this bound is the SD-only measurement carried over by argument (same writer task, plus the USB stream's load), not a USB+SD measurement. |

**Two rules a client can rely on.**

1. **`0` means "does not apply to this configuration", never "a cap of 0 Hz".**
   Every producer of these values is floored at 1 Hz inside the firmware, so a
   genuine term can never *be* `0`. Take `min()` over the non-zero fields; no
   separate applicability flag is needed.

2. **`min(non-zero terms) == current_max_rate_hz`, always.** This holds by
   construction rather than by agreement: the composite is folded from these
   very values inside a single computation that reads the streaming encoding
   once for all of them. A term therefore cannot describe a different
   configuration than the enforced cap does.

When no channels are enabled, `current_max_rate_hz` is `0` and every term is
`0` too — there is no rate, so there is no binding term.

These are **additive** keys: `schema_version` is unchanged, and older clients
ignore them. Read the blob with a chunk-aware JSON reader — it is roughly 2 KB
and arrives in several pieces, so a naive read that stops at the first quiet gap
returns truncated JSON.

### `timing`

The streaming timebase. Present since [#730](https://github.com/daqifi/daqifi-nyquist-firmware/issues/730); the same four values are also emitted by `SYSTem:SYSInfoPB?` (protobuf fields 16, 70, 71, 72) for clients that prefer the PB route.

| Field | Type | Notes |
| -- | -- | -- |
| `timestamp_hz` | uint | Frequency of the counter that sample timestamps are expressed in (PB `msg_time_stamp`, CSV column 0, JSON `"ts"`). NQ1 @252 MHz: 42,000,000. Also reported as PB `timestamp_freq` (field 16), the CSV header tick rate, and the JSON meta `tick_hz`. The unit of the analog values is declared separately (firmware with #1179): CSV header line `# Units: V` (decimal volts), `# Units: mV` (integer millivolts, voltage precision 0) or `# Units: raw` (raw ADC codes, `CONFigure:ADC:USECal 2`; raw wins over precision), and the JSON meta key `"units"` with the same three values. |
| `stream_timer_hz` | uint | Frequency of the timer that generates the acquisition trigger. NQ1 @252 MHz: 10,500,000. Divide `timestamp_hz` by this for the prescale ratio (**4** — a *prescaler* ratio, so it is the same at 200 MHz and 252 MHz). |
| `timestamp_ticks_per_sample` | uint | Exact number of timestamp ticks between consecutive samples at the currently configured rate. `0` until a rate is configured. This is the device's own value, not a client re-derivation — consecutive `msg_time_stamp` values differ by exactly this (or an integer multiple of it, when a sample was dropped). |
| `actual_rate_millihz` | uint | The rate the hardware **actually** runs, in millihertz. `0` until a rate is configured. |

**Why `actual_rate_millihz` exists.** The trigger period is an integer register, so achievable rates are quantized to `stream_timer_hz / N`. Requesting 4500 Hz gives `N = ceil(10.5e6/4500) = 2334` → **4498.714 Hz**, while `SYSTem:STReam:START` and the runtime config still report the *requested* 4500. That is ~286 ppm, or ~1 s/hour for a client computing time from the requested rate. The gap widens with rate (bound: `error ≲ rate / stream_timer_hz`, so ~1400 ppm at 15 kHz), and it roughly tripled at the 252 MHz clock bump ([#487](https://github.com/daqifi/daqifi-nyquist-firmware/issues/487)) because PBCLK3 moved from ÷2 to ÷3 and the stream timer slowed from 12.5 to 10.5 MHz.

**Client guidance.** Timestamps are ground truth; the requested rate is not.

- To convert a sample to wall time, use its timestamp: `t = msg_time_stamp / timestamp_hz`. This is exact regardless of quantization.
- Do **not** compute `t = sample_index / requested_rate` — that is the ~300 ppm error above.
- If you need a nominal rate for display or for sizing buffers, use `actual_rate_millihz / 1000`, not the value you requested.
- To predict the timestamp of tick *N* of a session: `base + N * timestamp_ticks_per_sample`. That is precisely how the firmware generates them since [#722](https://github.com/daqifi/daqifi-nyquist-firmware/pull/722).
- Never hardcode 42 MHz or a ratio of 4 — read them. Both change with the clock configuration, and `stream_timer_hz` exists so you never have to assume one.

### `rate_model`

The firmware caps the requested streaming frequency using a closed-form formula. The client can predict the cap without asking the device by evaluating:

```
max_hz = min(
    absolute_max_hz,
    type1_aggregate_max_hz / simultaneous_count,
    per_tick_budget_hz / (per_tick_overhead + total_count)
)
```

where:
- `simultaneous_count` = number of enabled channels with `simultaneous: true`
- `total_count` = number of all enabled channels (analog + digital input streams the user has armed)

The constants (`absolute_max_hz`, `type1_aggregate_max_hz`, `per_tick_budget_hz`, `per_tick_overhead`) are emitted alongside the formula so the client doesn't have to hardcode device-specific values. They were measured against real hardware (per-board characterization sweeps in `firmware/src/HAL/`) and may be retuned in future firmware revisions.

If the client wants the truthful current cap rather than recomputing it, read `current_max_rate_hz` (live, no recompute needed).

## `storage`

```jsonc
{
  "sd_supported": true,
  "filesystems": ["FAT32"],
  "max_file_size_bytes": 4190109695,
  "extensions": {}
}
```

| Field | Type | Notes |
| -- | -- | -- |
| `sd_supported` | bool | Whether the SD card slot is wired up and usable. |
| `filesystems[]` | string array | FAT32 only today. |
| `max_file_size_bytes` | uint64 | Effective per-file maximum. The streaming engine auto-rolls over after this size. |

## `power`

```jsonc
{
  "sources": ["usb", "external", "battery"],
  "battery_present": true,
  "external_power_supported": true,
  "otg_output_supported": true,
  "extensions": {}
}
```

| Field | Type | Notes |
| -- | -- | -- |
| `sources[]` | string array | Power sources the device CAN run from. Not a live status — for the live source, query the BQ24297 status registers. |
| `battery_present` | bool | True if a battery is wired (NQ1 has it; some test fixtures don't). |
| `external_power_supported` | bool | True if the board accepts external 5V via the auxiliary jack. |
| `otg_output_supported` | bool | True if the board can act as a USB OTG host (provide 5V on the data port). |

## `transports`

Per-transport availability and configuration constants.

```jsonc
{
  "usb":   { "supported": true, "extensions": {} },
  "wifi": {
    "supported": true,
    "bands": ["2.4GHz"],
    "modes": ["sta", "ap"],
    "security": ["open", "wpa", "wpa2"],
    "tcp_command_port": 9760,
    "udp_announce_port": 30303,
    "extensions": {}
  },
  "ethernet":     { "supported": false, "extensions": {} },
  "serial_debug": { "supported": true, "baud": 921600, "extensions": {} }
}
```

| Field | Type | Notes |
| -- | -- | -- |
| `usb.supported` | bool | Always `true` on the current product family. |
| `wifi.supported` | bool | Whether the WINC1500 module is populated and functioning. |
| `wifi.bands[]` | string array | `["2.4GHz"]` only — WINC1500 doesn't do 5 GHz. |
| `wifi.modes[]` | string array | Supported WiFi modes. `"sta"` = station, `"ap"` = soft-AP. |
| `wifi.security[]` | string array | WPA-Enterprise is not supported. |
| `wifi.tcp_command_port` | uint | Default port the device listens on for SCPI-over-TCP when associated. |
| `wifi.udp_announce_port` | uint | Port the discovery announcement is sent to. |
| `ethernet.supported` | bool | Always `false` today; reserved for future variants. |
| `serial_debug.supported` | bool | Whether the ICSP UART debug port is exposed. |
| `serial_debug.baud` | uint | UART baud rate when enabled. |

## `triggers`

```jsonc
{
  "hardware_inputs": [],
  "software": true,
  "extensions": {}
}
```

| Field | Type | Notes |
| -- | -- | -- |
| `hardware_inputs[]` | array | Hardware trigger pin descriptors. Empty `[]` on NQ1 (no dedicated trigger pin). NQ3 may populate this in future revisions. |
| `software` | bool | Whether software-triggered streaming start (`SYSTem:STReam:START`) is supported. Always `true` today. |

## Versioning

`schema_version` will be bumped on any **breaking** change — for example, removing a field, renaming a field, changing a field's semantic meaning, or changing a value type. New fields can appear without bumping the version; clients must tolerate unknown fields and must not error on them.

The `extensions: {}` object at every level is reserved for non-standard fields. Clients should treat the contents as opaque and forward them through unchanged when re-serializing.

If a future firmware version needs to ship two schema variants in parallel (e.g. for backwards compatibility during a migration), the URI in `schema_uri` will distinguish them.

## Client integration patterns

**Discovery on connect.** The recommended pattern is to issue `CONFigure:CAPabilities:JSON?` once on first connect, parse the result, and cache the relevant pieces. Re-issue only after a firmware update or after the application detects the device serial number has changed.

**Live values that change.** Two fields explicitly track current state and should be re-queried on demand rather than cached:

- `streaming.current_max_rate_hz` — changes whenever channels are enabled/disabled.
- `calibration.slope` / `calibration.intercept` — change when user calibration is updated via `CONFigure:ADC:CHANCALM` / `CHANCALB`.

For everything else (identity, channel topology, transports, capabilities), the values are stable for the firmware revision and can be cached for the lifetime of the connection — **with one exception: `identity.cal`** (#908), which reflects live calibration state. `cal.factory_present` changes on a successful `CONF:ADC:SAVEFcal`, and `cal.source` changes with `CONF:ADC:USECal` and with `LOADcal`/`LOADFcal`, and may transiently read `"unknown"`. Caching it would pin a client to a stale provenance — or worse, to an `"unknown"` that only ever meant "ask again".

**`(kind, id)` keying.** Always key lookups on the tuple `(kind, id)`, not `id` alone. Both analog-input and digital-io start counting from 0.

**Forward compatibility.** Treat unknown fields as opaque, unknown keys in `extensions` as opaque, and never error on them. Clients that need strict schema enforcement should pin to a specific `schema_version` and reject anything else.

**Range vs calibration.** When converting raw ADC counts to volts, use `calibration.slope` and `calibration.intercept`. The `ranges[]` field is a hint about the terminal voltage range for UI plotting; it does not encode the raw→volts transform on its own.

**Differential availability.** `differential: true` means the **hardware path is wired and validated** for differential measurement on that channel. On NQ1 hardware revision 2.0.0 this is `false` for every analog channel. AD7609-based variants (NQ2/NQ3) report `true` on differential-wired channels. Clients should always read this flag rather than infer it from the variant name.

## Wire format

The response is a single line of JSON terminated by `\r\n`. There are no leading or trailing whitespace characters and no pretty-printing. Pretty-print after parsing if needed for human display.

The full response on NQ1 is approximately 5 KB. WiFi TCP transport is fine; USB CDC is fine. The firmware emits the JSON in chunks via `scpi_printf` with a 192-byte buffer per chunk, but the wire response is a single concatenated line.

## Example response

NQ1 hardware revision 2.0.0 with default channel configuration:

```json
{"schema_version":2,"schema_uri":"https://daqifi.com/schemas/capability/v1","extensions":{},"identity":{"vendor":"DAQiFi","model":"Nyquist","variant":"NQ1","serial":"XXXXXXXXXXXXXXXX","firmware_rev":"3.4.6b1","hardware_rev":"2.0.0","usb":{"vid":1240,"pid":63380,"class":"CDC"},"cal":{"factory_present":true,"source":"none","cal_channel_ids":[0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,248,249,250,251,252,253,255,254]}},"channels":[{"id":0,"kind":"analog-input","signal_type":"voltage","unit":"V","resolution_bits":12,"simultaneous":false,"differential":false,"ranges":[{"min":0.000,"max":5.000}],"calibration":{"model":"linear","user_override_supported":true,"slope":1.000000,"intercept":0.000000},"extensions":{}}, ... ]}
```

(Truncated — the full response is ~5 KB and contains 16 analog-input + 16 digital-io entries plus the streaming/storage/power/transports/triggers sections.)

## Related SCPI commands

- `*IDN?` — short-form identity (less detailed than `identity{}` here).
- `SYSTem:INFo?` — verbose human-readable device info dump.
- `CONFigure:ADC:CHANnel` — enable/disable a channel; affects `streaming.current_max_rate_hz`.
- `CONFigure:ADC:CHANCALM` / `CHANCALB` — change per-channel calibration; affects `calibration.slope`/`intercept`.
- `SYSTem:STReam:STATS?` — runtime streaming statistics.

## Implementation references

- Firmware module: `firmware/src/services/Capabilities.c` / `.h`
- SCPI handler: `SCPI_CapabilitiesJsonGet` in `firmware/src/services/SCPI/SCPIInterface.c`
- Schema design history: GitHub PR #343, issue #327, issue #344 (rate_model phase 1+2)
