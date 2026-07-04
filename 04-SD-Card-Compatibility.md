# SD Card Compatibility

The Nyquist talks to the SD card in **SPI mode** on a bus shared with the WINC1500 WiFi module. SPI mode is a legacy fallback for modern high-performance SD cards — controller quality in that mode varies enormously by brand, and a card that is flawless in a PC reader (native 4-bit mode) can misbehave badly in SPI mode.

## Symptoms of an incompatible / misbehaving card

Any of the following, **cured by removing the card**:

- **WiFi dead or flaky while the card is inserted** — the device log (`SYST:LOG?`) shows `WiFi driver not ready (status=-1), retrying...`; WiFi module firmware reads `0.0.0`; WiFi-module updates fail with bogus chip IDs (e.g. `0x00050000`). A misbehaving card can electrically disturb the shared SPI bus during the WiFi module's own transfers — by mere presence, even when the SD subsystem never touches it.
- **File deletes hang and time out** (`[SD] WaitForCompletion timeout`) while directory listing and reads work — signature of a card whose SPI-mode operations stall indefinitely. ⚠️ Note: firmware **before the #594 benchmark fix** reported `SD:BENCH - Write failed at 32768/...` on *every* card — that was a firmware bug in the benchmark command (producer aborted on a momentarily-full buffer), **not** a card symptom. Retest write health with post-fix firmware (`SYST:STOR:SD:BENCHmark`) before condemning a card for write failures.
- Progressive throughput collapse during long logging sessions on a heavily-used card (distinct issue — fixed by reformatting; see the periodic-reformat recommendation in the release notes).

Firmware ≥ v3.6.3 logs an advisory when WiFi is unreachable but the bus probes read clean: *"if an SD card is inserted, try removing it."* Take it literally — it is the single highest-yield troubleshooting step.

## Bench findings (2026-07-03/04, Nq1)

| Card | Result |
|---|---|
| Amazon Basics microSDXC **A2** 64 GB V30 | **Incompatible.** WiFi wedged 8/9 boots with card present (including with all SD traffic disabled in a test build — presence alone disturbs the WINC's transfers). **Final characterization (retested 2026-07-04 on post-#594-fix firmware): the card is a fully functional SD store that is lethal to the shared-bus WiFi module by mere presence.** As storage: benchmarks pass at 1.07 MB/s, deletes work, and a 5 kHz streaming soak wrote 760k samples with zero drops — all *while WiFi churned dead beside it*. The earlier "writes die at 32 KB" and "deletes hang" claims are **fully retracted** (both were artifacts of the pre-fix benchmark bug and its aftermath). What stands, beyond doubt: **WiFi wedges 12/12 boots with this card inserted** (including with all SD traffic disabled in an isolation build — presence alone corrupts the WINC's transfers), and recovers instantly on removal. Verdict unchanged — incompatible — but for exactly one reason: bus coexistence, not storage function. |
| SDHC-class bench cards (≤32 GB, multiple brands) | Clean — including gigabyte-scale overnight logging and 6/6-boot WiFi coexistence checks. |

## Recommendations

- Prefer **SDHC (≤32 GB) cards from major brands** (SanDisk, Samsung, Kingston industrial lines). These are the classes our overnight characterization runs on.
- **Avoid A2/A1 "Application Performance" class cards** — their controllers are optimized (and validated) for native-mode command queuing and caching; SPI-mode behavior is an afterthought industry-wide.
- 64 GB+ (SDXC) cards must be **FAT32-formatted** (the firmware does not mount exFAT). The in-device format (`SYST:STOR:SD:FORmat`) produces a correct layout.
- Reformat cards periodically for long logging deployments (write performance on a well-used FAT32 card degrades measurably — bench-verified).
- If WiFi misbehaves in the field, **eject the SD card first** — before any other diagnosis, including WiFi-module reflashing.

## Root-cause background

The SD card and WiFi module share SPI4 (the card has no power switch — VDD is hardwired, so firmware cannot power-cycle a misbehaving card; a VDD load switch is proposed for a future hardware revision). A card whose SPI-mode state machine reacts to bus traffic it should ignore corrupts the WiFi module's transfers in ways that are invisible to idle-bus probes and identical in symptom to a dead WiFi module. Full investigation record: firmware issues #587, #589, #590, #592, #594 and hardware-design #1.
