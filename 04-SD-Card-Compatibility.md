# SD Card Compatibility

The Nyquist talks to the SD card in **SPI mode** on a bus shared with the WINC1500 WiFi module. SPI mode is a legacy fallback for modern high-performance SD cards — controller quality in that mode varies enormously by brand, and a card that is flawless in a PC reader (native 4-bit mode) can misbehave badly in SPI mode.

## Choosing a microSD card for logging

**For logging at the highest supported rates, use a name-brand microSD card (SanDisk, Samsung or Kingston) from an authorized seller.** Cards rated A1 or A2 are preferred.

**Why the brand matters more than the speed rating.** Any Class 10 card can sustain more than the device writes over its SD link. What causes trouble is a card that pauses during writes. When a card stalls for more than about 100 ms, the device's logging buffer fills and samples are skipped. No speed rating guarantees short pauses, so we list cards we have tested.

**Avoid unbranded, relabelled or unusually cheap cards.** Counterfeit cards can claim more capacity than they hold, and any card that pauses for long during writes can drop data at high rates. If a card's capacity seems too good for its price, check it on a PC with a capacity tester (H2testw on Windows, f3 on macOS/Linux) before relying on it.

**A note on high-endurance cards.** High-endurance (dash-cam or surveillance) cards are built for long continuous video writes. In our testing, one SanDisk High Endurance 64 GB card paused for up to about 165 ms during writes, in two different units, and dropped data at 8 channels, 1000 Hz, where other cards in the same units did not. We have tested only this one card, so this may not apply to every high-endurance card. If you use one for high-rate logging, check `SdDroppedBytes` after a test run.

**Card size and format.**
- The device reads FAT32 (and FAT16) cards. It does not read exFAT.
- Cards of 64 GB and larger usually ship exFAT. Format them in the device with `SYSTem:STORage:SD:FORmat`, or as FAT32 on a PC.
- Formatting in the device erases the whole card, including any other partitions.

**Checking for lost data.**
- After a logging session, `SYSTem:STReam:STATS?` reports `SdDroppedBytes`. A value above 0 means samples were skipped because the card could not keep up.
- If it happens repeatedly at rates within the published limits, try a different card.

**Tested cards**

| Card | Result |
|---|---|
| SanDisk 32 GB microSDHC (2025) | No data lost in a 30-minute run at 8 channels, 1000 Hz, CSV |
| SanDisk Extreme PRO A2 (2023) | No data lost in the same test; long-term bench card |
| Samsung 256 GB A2 V30 | No data lost in the same test; formatted to full size in the device |
| SanDisk High Endurance 64 GB (2021) | Dropped data in the same test in two units (write pauses up to ~165 ms); one card tested, see the note above |
| Amazon Basics 64 GB A2 V30 (ASIN B08TJTB8XS) | Incompatible: its presence disrupts Wi-Fi (see below) |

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

## Root cause — solved (2026-07-05, logic-analyzer proof)

The mechanism was pinned down with a Saleae analog capture of the shared MISO node during a WINC init exchange with the incompatible card inserted:

- Idle: the node reads a clean 3.2-3.3 V.
- During WINC response bits: a hard plateau at **~1.5 V — mid-rail** — for exactly the duty cycle of the WINC's answer bits.

**The card's DAT0 (DO) output driver never tri-states.** From power-up it actively drives the line high regardless of chip-select state (asserting its CS does not release it; spec-compliant cards only drive DO during response windows). On this board each slave's data-out joins the PIC's MISO input through a 62 Ω series resistor, so when the WINC answers, the two push-pull drivers form a divider: the WINC's reply is crushed to ~1.5 V, inside the PIC input's Schmitt dead zone, which therefore keeps reading high (0xFF). The WiFi module was answering perfectly the whole time — its answers simply never arrived.

This explains every symptom: presence-only interference (no SD traffic needed), all idle/active bus probes reading clean (a driven-high and a pulled-up line are indistinguishable at the node, and the 62 Ω isolation hides the fight from GPIO read-back tests), the card's own SD operation being flawless (when legitimately selected it drives data correctly; the WINC tri-states honestly), perfect behavior in PC readers (4-bit mode, no shared bus), and occasional clean boots (the defective driver occasionally powers up tri-stated).

**No firmware change can fix this** — one cannot release another chip's stuck output driver. The definitive hardware mitigations are tracked in daqifi-nyquist-hardware-design#1 (bus isolator on the card's DO, or a VDD load switch enabling detect-and-disable). Firmware ships detection + advisory (see above).

## Original investigation background

The SD card and WiFi module share SPI4 (the card has no power switch — VDD is hardwired, so firmware cannot power-cycle a misbehaving card; a VDD load switch is proposed for a future hardware revision). A card whose SPI-mode state machine reacts to bus traffic it should ignore corrupts the WiFi module's transfers in ways that are invisible to idle-bus probes and identical in symptom to a dead WiFi module. Full investigation record: firmware issues #587, #589, #590, #592, #594 and hardware-design #1.


## Confirmed incompatible model: Amazon Basics microSDXC (ASIN B08TJTB8XS)

**2026-07-06 — model-wide, not a defective unit.** Two separate cards of this
model were each tested in two different Nyquist units under the strict
protocol (card inserted → reboot → WiFi association check → `SYST:LOG?`):

| Card | Unit | WiFi | SD logging | Advisory fired |
|---|---|---|---|---|
| Unit A | Board 1 | **killed** | clean (zero drops) | yes |
| Unit A | Board 2 | **killed** | clean (13.7k samples, 0 drops) | yes |
| Unit B (same model) | Board 2 | **killed** | clean (13.7k samples, 0 drops) | yes |
| *(negative control: empty slot)* | Board 2 | associates normally | — | no |

Key traps this model teaches:

1. **It is a perfectly good storage device.** Logging to it is flawless at
   rated speeds — nothing about normal SD usage looks wrong. The only symptom
   is WiFi never associating.
2. **Hot-insert testing produces false NEGATIVES.** Inserted after WiFi is
   already up, the bus probes read CLEAR and nothing obvious fails — the
   interference is transfer-speed-level (probe-invisible) and the fatal
   window is the WiFi module's cold init. Always test with the strict
   reboot protocol above.
3. Brand alone decides nothing: a *different* Amazon Basics model
   (64 GB microSDXC UHS-I A2 V30) tested clean on the same benches
   (2026-07-04) and remains on the compatible list.

Firmware v3.7.0+ detects the condition at boot and logs:
`WiFi unreachable and an SD card IS present on the shared bus - the card is
likely bus-incompatible; remove it`.
