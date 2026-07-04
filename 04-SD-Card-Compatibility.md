# SD Card Compatibility

The Nyquist talks to the SD card in **SPI mode** on a bus shared with the WINC1500 WiFi module. SPI mode is a legacy fallback for modern high-performance SD cards — controller quality in that mode varies enormously by brand, and a card that is flawless in a PC reader (native 4-bit mode) can misbehave badly in SPI mode.

## Symptoms of an incompatible / misbehaving card

Any of the following, **cured by removing the card**:

- **WiFi dead or flaky while the card is inserted** — the device log (`SYST:LOG?`) shows `WiFi driver not ready (status=-1), retrying...`; WiFi module firmware reads `0.0.0`; WiFi-module updates fail with bogus chip IDs (e.g. `0x00050000`). A misbehaving card can electrically disturb the shared SPI bus during the WiFi module's own transfers — by mere presence, even when the SD subsystem never touches it.
- **Writes fail after the first ~32 KB** (one FAT32 cluster on a 64 GB volume) while directory listing and reads work; file deletes hang and time out (`[SD] WaitForCompletion timeout`). Signature of a card whose SPI-mode write path enters multi-second busy states after the first burst.
- Progressive throughput collapse during long logging sessions on a heavily-used card (distinct issue — fixed by reformatting; see the periodic-reformat recommendation in the release notes).

Firmware ≥ v3.6.3 logs an advisory when WiFi is unreachable but the bus probes read clean: *"if an SD card is inserted, try removing it."* Take it literally — it is the single highest-yield troubleshooting step.

## Bench findings (2026-07-03/04, Nq1)

| Card | Result |
|---|---|
| Amazon Basics microSDXC **A2** 64 GB V30 | **Incompatible.** WiFi wedged 8/9 boots with card present (including with all SD traffic disabled in a test build — presence alone disturbs the WINC's transfers). Writes die at the first cluster boundary; deletes hang. Identical behavior across three firmware vintages (pre/post #487 clocks, pre/post #567), with spec-max busy timeouts, and with FSInfo distrust — not a firmware-settings issue. The same card writes 2 GB at 26 MB/s in a PC reader (native 4-bit mode): the card is healthy; its SPI-mode implementation is not. Note: this unit is believed to have passed a device read/write benchmark in the past — treat the model as unreliable for SPI-mode hosts regardless of any single passing test. |
| SDHC-class bench cards (≤32 GB, multiple brands) | Clean — including gigabyte-scale overnight logging and 6/6-boot WiFi coexistence checks. |

## Recommendations

- Prefer **SDHC (≤32 GB) cards from major brands** (SanDisk, Samsung, Kingston industrial lines). These are the classes our overnight characterization runs on.
- **Avoid A2/A1 "Application Performance" class cards** — their controllers are optimized (and validated) for native-mode command queuing and caching; SPI-mode behavior is an afterthought industry-wide.
- 64 GB+ (SDXC) cards must be **FAT32-formatted** (the firmware does not mount exFAT). The in-device format (`SYST:STOR:SD:FORmat`) produces a correct layout.
- Reformat cards periodically for long logging deployments (write performance on a well-used FAT32 card degrades measurably — bench-verified).
- If WiFi misbehaves in the field, **eject the SD card first** — before any other diagnosis, including WiFi-module reflashing.

## Root-cause background

The SD card and WiFi module share SPI4 (the card has no power switch — VDD is hardwired, so firmware cannot power-cycle a misbehaving card; a VDD load switch is proposed for a future hardware revision). A card whose SPI-mode state machine reacts to bus traffic it should ignore corrupts the WiFi module's transfers in ways that are invisible to idle-bus probes and identical in symptom to a dead WiFi module. Full investigation record: firmware issues #587, #589, #590, #592, #594 and hardware-design #1.
