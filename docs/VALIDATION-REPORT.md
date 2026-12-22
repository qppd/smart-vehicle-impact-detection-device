# Validation Report

## IoT-Based Vehicle Impact Detection System — Phase 2

**Report date:** 2026-12-22
**Scope:** Phase 2 completion audit across documentation and firmware (VC-02-Kit UART1 voice integration)
**Firmware audited:** `FIRMWARE.md` §8.1 — Phase 2 Firmware v2.1

---

### 11.1 Overall Status

| Item | Status | Notes |
|------|--------|-------|
| Phase 1 baseline documentation | Complete | Power, MPU6050, SIM808, LEDs, buzzer, enclosure |
| Phase 2 documentation integration | Complete | Push button, **Ai-Thinker VC-02-Kit UART1 voice cancel**, battery monitor, runtime config applied across all docs |
| VC-02-Kit integration documentation | Complete (design) | Shopee link + datasheet-based specs in BOM item 22; UART1 GPIO32/33 wiring; 5 V >500 mA supply + 100 nF decoupling; EN/custom firmware and frame protocol notes; test/troubleshooting updates |
| Firmware v2.1 compile check | **PASS (compile only)** | PlatformIO `espressif32` / `esp32dev` / `arduino` — see §11.3 |
| Offline design checks | **PASS** | See §11.4 |
| Hardware electrical tests | **NOT TESTED** | TESTING.md §9.2 (E1–E15) |
| Hardware module/integrated tests | **NOT TESTED** | TESTING.md §9.3–9.4c (includes P1–P9) |
| Failure-mode tests | **NOT TESTED** | TESTING.md §9.4b (F1–F17) |
| Physical calibration / vehicle testing | **NOT TESTED** | TESTING.md §9.5 |

> **Honesty statement:** no claim in this repository is a measured hardware result.
> The only executed validation is software compilation plus document/logic review.
> Every hardware test must be run and recorded in TESTING.md before being
> presented as working.

---

### 11.2 Phase 2 Requirements Traceability

| Requirement | Implementation | Documentation | Status |
|-------------|----------------|---------------|--------|
| Push-button cancellation during 15 s window | GPIO4 `INPUT_PULLUP`, active LOW, 50 ms debounce in `buttonPressedEvent()`; cancels via `cancelAlert()` | SETUP §1.3/§1.7/Step 13, WIRING §6.2/§6.5/§6.10, STACKS §7.13, FIRMWARE §8.1/§8.4, TESTING P1/P2/F12 | Implemented (firmware/design) — NOT TESTED |
| VC-02 voice recognition/cancellation | **Ai-Thinker VC-02-Kit** on **UART1** (`voiceSerial`, 115200 8N1, RX GPIO32 / optional TX GPIO33); fixed 5-byte frame `5A <cmd> 00 00 <xor>`; cancel command ID `0x01` (`5A 01 00 00 5B`); polled every 100 ms only in confirmation window; stale RX flushed on window entry; bad checksum/other IDs ignored with `0x5A` resync; **no boot presence probe**; absent/off module is non-fatal | BOM item 22 (Shopee link + datasheet specs), SETUP §1.2/§1.3/§1.7/Step 14, WIRING §6.2/§6.3/§6.4/§6.5/§6.7/§6.8/§6.10, STACKS §7.13, FIRMWARE §8.4, TESTING E14/E15/P3/P4/F13/F14, TROUBLESHOOTING §10.9 | Implemented (firmware/design; **requires EN/custom VC-02 firmware and cancel keyword mapped to `0x01`**) — NOT TESTED |
| VC-02-Kit power/decoupling | VC-02 VCC (pin 1 or 10) from boosted 5 V rail, **4.5–5.3 V**, supply **>500 mA**; GND pins 5/9/11 common with ESP32; 100 nF at VCC–GND + optional 100–470 µF bulk; never from ESP32 3.3 V pin; 5 V-level I²C pins unconnected | BOM items 8/22/24, SETUP §1.12/Step 4/Step 14, WIRING §6.4/§6.5/§6.7/§6.8/§6.10, SYSTEM-ARCHITECTURE power section, TESTING E14/E15/P13/F13 | Documented (datasheet-based) — regulator margin/ripple **NOT TESTED** |
| Battery voltage monitoring | 100 kΩ/100 kΩ divider + 100 nF on switched rail → GPIO34 ADC1_CH6; 1 s sample, 8-reading average; low warning below 3.60 V every ≤60 s | BOM items 23–24, SETUP §1.3/§1.12/Step 15, WIRING §6.2/§6.5/§6.10, STACKS §7.13, TESTING P5/P6/F15 | Implemented (firmware/design) — accuracy NOT TESTED |
| Runtime SMS/threshold config | USB serial console at 115200 baud: `HELP`, `STATUS`, `SETPHONE`, `CLEARPHONE`, `SETTHRESH`; validation; `Preferences` NVS namespace `vidcfg` keys `phone`/`thresh` | SETUP §1.10, SYSTEM-ARCHITECTURE §3.5, STACKS §7.13, FIRMWARE §8.4, TESTING P7/F16/F17 | Implemented (firmware/design) — NOT TESTED |
| Cancellation safety behavior | Either input cancels: red LED/buzzer off, green LED on, no SMS, fresh 3 s cooldown; inputs ignored after 15 s; cancel keywords/frames only accepted during window | FIRMWARE `handleConfirmationWindow()`/`cancelAlert()`, SETUP §1.7, FLOWCHART §5.6, TESTING P8/P9 | Implemented (firmware/design) — NOT TESTED |
| SMS recipient not hard-coded | Default empty; runtime `SETPHONE` saved to NVS; validation `+` + 8–15 digits; masked in logs/status | SYSTEM-ARCHITECTURE §3.5, STACKS §7.10, FIRMWARE §8.4 | Implemented (firmware/design) — NOT TESTED |
| Missing/invalid EMS number handling | `handleSmsSending()` logs skip message and still enters EMERGENCY without sending AT+CMGS | FLOWCHART §5.5, STACKS §7.10, TESTING F9/F16 | Implemented (firmware/design) — NOT TESTED |
| Documentation index consistency | All 11 docs updated for Phase 2 v2.1 and VC-02-Kit; `VALIDATION-REPORT.md` updated to match | README index | Complete |

---

### 11.3 Firmware Compile Validation

**Method:** code from `FIRMWARE.md` §8.1 was compiled in a temporary PlatformIO
project (the repository intentionally keeps firmware embedded in documentation
only, matching the existing project layout). Final verification extracts the
`cpp` block from `FIRMWARE.md` and builds that exact content.

**Toolchain observed:**

```text
PlatformIO platform espressif32 @ 7.1.3
Framework framework-arduinoespressif32 @ 4.20017.260907+sha.dcc1105b
Toolchain toolchain-xtensa-esp32 @ 8.4.0+2021r2-patch5
Board: esp32dev (ESP32 Dev Module, 240 MHz, 4 MB flash)
Environment:
  [env:esp32dev]
  platform = espressif32
  board = esp32dev
  framework = arduino
  monitor_speed = 115200
```

**Result: Build SUCCESS.**

- No compile errors or warnings surfaced in the build output.
- Linked libraries: `Preferences @ 2.0.0`, `Wire @ 2.0.0` (built-in to the
  ESP32 Arduino core; no external libraries required). `HardwareSerial` for
  UART1/UART2 is also part of the core.
- Memory usage reported by PlatformIO:

| Metric | Value |
|--------|-------|
| RAM | 22,452 bytes / 327,680 bytes (6.9%) |
| Flash | 326,201 bytes / 1,310,720 bytes (24.9%) |
| ELF `text` | 241,953 bytes |
| ELF `data` | 84,504 bytes |
| ELF `bss` | 5,713 bytes |

**Scope note:** a successful compile verifies syntax, type correctness, library
availability, and linkage only. It does **not** validate UART/I²C/ADC/GSM/GPS
behavior on hardware, nor that the VC-02 firmware/language/keyword configuration
is correct. Those require the hardware tests in TESTING.md.

---

### 11.4 Offline Design Checks

| Check | Result | Evidence / Reasoning |
|-------|--------|----------------------|
| Bus/address separation | PASS | MPU6050 = **only I²C device** at 0x68 on GPIO21/22; VC-02 is **not on I²C** (Ai-Thinker FAQ: use UART, I²C development unsupported). VC-02 5 V-level `SDA_5V`/`SCL_5V` pins (19/18) must remain unconnected |
| UART pin conflict | PASS | SIM808 on UART2 GPIO16/17; VC-02 on UART1 remapped to **RX GPIO32 / TX GPIO33** (default UART1 GPIO9/10 avoided); UART0 USB serial separate for console/programming. Different peripherals; pins are not shared |
| Pin capability | PASS | GPIO4 input + internal pull-up; GPIO34 input-only ADC1_CH6 (used only as ADC); GPIO32/33 support UART1 RX/TX via GPIO matrix and are not boot-strapping pins; no strapping pins used (strapping: GPIO0/2/5/12/15) |
| Cancel inputs ignored outside window | PASS (code review) | `buttonPressedEvent()` and `readVoiceCommand()` are only called from `handleConfirmationWindow()`; `flushVoiceInput()` runs on window entry to discard stale bytes/frames |
| Cancel returns to monitoring cleanly | PASS (code review) | `setState()` exit actions drive red LED + buzzer inactive; `STATE_MONITORING` entry drives green LED on; `cancelAlert()` resets cooldown counter/time |
| VC-02 frame/checksum parser bounds | PASS (code review) | Fixed 5-byte buffer; accepts only start `0x5A`, reserved bytes `0x00 0x00`, and XOR of first four bytes equal to byte 4; returns command ID; bad checksum/other IDs ignored; resyncs on next `0x5A`; wake-word ID `0x00` ignored |
| VC-02 absent/off fail-safe | PASS (code review) | UART has **no boot presence probe**; `initVoiceModule()` only initializes UART1 and logs readiness. Absent/off/muted module sends no bytes; `readVoiceCommand()` returns 0 without blocking; no state change; push-button cancel unaffected |
| VC-02 power/decoupling design | PASS (design review; rail NOT TESTED) | VCC restricted to boosted 5 V rail (4.5–5.3 V, >500 mA capability), never ESP32 3.3 V pin; 100 nF at VCC–GND plus optional 100–470 µF bulk; UART IO is 3.3 V logic. Actual loaded rail and ripple must be measured (E14/P13) |
| Battery ADC voltage limit | PASS (calculation) | 100 kΩ/100 kΩ divider: 4.2 V pack → 2.1 V at GPIO34, below 3.3 V pin limit and within 11 dB attenuation range; 100 nF filter specified |
| Low-battery threshold consistency | PASS | Warning below 3.60 V matches documented XL6009E1/SIM808 operating floor (~3.6 V); repeated at most every 60 s |
| SMS length (GPS fix) | PASS (calculation) | 121 characters for a sample 6-decimal lat/lon with `+`/`-`-free Philippines coordinates; under 160 limit with 39 chars margin |
| SMS length (no fix) | PASS (calculation) | 111 characters; under 160 limit |
| Phone validation | PASS (code review) | Requires `+`, 8–15 digits, length 9–16; stored in 24-byte buffer; masked in output |
| Threshold validation | PASS (code review) | `SETTHRESH` accepts 0.5–12.0 g; persisted to NVS; out-of-range stored value reverts to default on boot |
| NVS persistence scope | PASS (code review) | `Preferences` namespace `vidcfg`; phone and threshold saved on command, loaded on boot |
| Serial buffer bounds | PASS (code review) | 64-byte line buffer, overlong lines truncated safely, null-terminated before use |
| Countdown/state timing | PASS (code review) | Window timeout uses `millis()`; VC-02 UART parser polled every 100 ms during window only; button debounce and battery warning use `millis()`; blocking `delay()` remains only in existing AT/beep/SMS retry paths (documented) |
| Documentation cross-references | PASS | Docs updated to Phase 2 v2.1 naming, VC-02 UART1 GPIO32/33 pin map, 5 V power/decoupling, frame `5A <cmd> 00 00 <xor>` / cancel `0x01`, serial commands, BOM items 21–24, tests E1–E15 / P1–P9 / F12–F17 |
| Mermaid diagrams | Not machine-validated | Diagrams syntactically reviewed manually against prior working patterns; GitHub/Mermaid renderer not run in this environment |

---

### 11.5 Remaining Issues, Assumptions & Limitations

| # | Issue / Assumption | Impact | Mitigation / Next Step |
|---|--------------------|--------|------------------------|
| 1 | VC-02-Kit firmware/language not supplied ready-to-use | Shopee `CN` variant ships **Chinese factory firmware**; English/custom keywords (including cancel) must be flashed via Ai-Thinker's voice platform/update tool (Linux SDK build → `uni_app_release_update.bin` → `UniOneUpdateTool.exe`), **not Arduino IDE**; no Tagalog support; a wake word is normally required before the command word | Flash Standard EN or custom English firmware; configure wake word + cancel keyword to command ID `0x01`; verify raw frame `5A 01 00 00 5B` on a 3.3 V USB-TTL adapter before integration; kit includes microphone and 8 Ω 2 W speaker (plug-and-play); microphone on MIC+/MIC− is required; speaker on SPK+/SPK− is optional spoken-prompt output only |
| 2 | BOM 21/23/24 vendor links and remaining part sourcing | BOM item 22 has the Shopee VC-02-Kit link, which includes microphone and speaker (plug-and-play); push button, resistors, and capacitors must be sourced locally / verified | Source equivalents: momentary NO push button, 2× 100 kΩ 1% resistors, 3× 100 nF capacitors (GPIO34 filter, VC-02 VCC decoupling, optional SW2 debounce); kit includes microphone and 8 Ω 2 W speaker |
| 3 | CirKit circuit file/diagram covers Phase 1 baseline only | Builders using only the circuit file will miss Phase 2 wiring | WIRING.md §6.2/§6.5/§6.10 and SETUP Steps 13–15 contain the complete Phase 2 additions; circuit file not modified |
| 4 | No hardware tests executed | All functional, timing, SMS, GPS, cancel, battery, power-rail and failure-mode behavior is unverified on hardware | Run TESTING.md **E1–E15**, T1–T12, P1–P9, F1–F17 and record actual observations |
| 5 | Battery ADC accuracy not measured | ESP32 ADC and resistor tolerance may cause reading offset | Compare `[BAT]`/`STATUS` against multimeter (TESTING P5); adjust `BATTERY_DIVIDER_RATIO` or add calibration factor if needed |
| 6 | Current draw / battery life not measured | VC-02-Kit datasheet draw is ~56 mA standby, ~115 mA average / 232 mA max active at 5 V with mic/speaker (hibernation 0.6–0.7 mA, but voice wake does not work from hibernation); total pack current remains unknown | Measure 5 V rail voltage/current under combined ESP32 + VC-02 load (E14/P13) and record; battery life remains NOT TESTED; size battery/boost accordingly |
| 7 | No low-battery shutdown/deep sleep | Device relies on user recharging; below ~3.6 V operation is out of guaranteed range | Warning only by design; observe F10 behavior; future enhancement |
| 8 | Blocking `delay()` in AT/beep/SMS retry paths remains | During blocking waits, button/voice/battery polling does not run | Documented Phase 1/2 limitation; cancellation window itself is millis()-based and polls button + VC-02 UART (except ≤50 ms buzzer chirp delay) |
| 9 | No explicit watchdog configuration | ESP32 Arduino core defaults only | Documented limitation; consider enabling task WDT in future |
| 10 | One alert sequence per power cycle; EMERGENCY requires power cycle reset | Push button/VC-02 voice only cancel during the 15 s window | Documented behavior; reset via SW1 |
| 11 | Mermaid diagrams not rendered/validated by tool | A malformed diagram could fail to render in a viewer | Preview docs in GitHub/VS Code Mermaid preview before publishing |
| 12 | Firmware not stored as compilable project in repo | Future maintainers must copy from FIRMWARE.md | Existing project convention; compile procedure documented in §11.6 |
| 13 | 5 V boost rail margin/ripple not measured with VC-02 fitted | Shared boost feeds ESP32 VIN + VC-02-Kit (>500 mA supply requirement; keep DC-DC ripple ≤50 mV). Brownout/voice resets possible if margin or decoupling is inadequate | Measure Boost VOUT+ under combined load (must stay 4.5–5.3 V for VC-02), confirm converter current rating >500 mA plus ESP32 margin, fit 100 nF at VC-02 VCC/GND and bulk if leads are long (E14/P13) |
| 14 | VC-02 recognition in vehicle noise unverified; microphone placement unconfirmed | Manufacturer claims >98% recognition / <100 ms response, but vehicle engine/road noise, microphone opening, speaker/buzzer interference and English keyword performance are untested | Test P3/F13/F14 with engine/road noise; mount the kit-supplied microphone at the front-panel acoustic opening away from buzzer/boost and plug it into MIC+/MIC−; optional kit speaker only for prompt playback |
| 15 | UART presence cannot be probed | Unlike the earlier I²C placeholder, firmware cannot detect an absent VC-02 at boot; absence only manifests as no cancel frames (`STATUS` shows UART config, not presence) | Documented fail-safe: push button remains guaranteed cancel input; boot log prints UART-ready + no-probe notice; verify VC-02 with raw USB-TTL frame check and P3/P4/F13/F14 tests |

---

### 11.6 Build & Verification Procedure

1. Copy the `cpp` code block from `FIRMWARE.md` §8.1 into `src/main.cpp`
   (Arduino IDE: `.ino` with same content).
2. Use Arduino IDE with ESP32 board package or PlatformIO environment:
   ```ini
   [env:esp32dev]
   platform = espressif32
   board = esp32dev
   framework = arduino
   monitor_speed = 115200
   ```
3. Build (PlatformIO: `pio run`; Arduino IDE: Verify). No external libraries needed.
4. Upload to ESP32 Dev Module (upload speed 921600; PlatformIO default works).
   Disconnect ESP32 GPIO33 from VC-02 RX1 if that optional wire is fitted before
   using the VC-02 kit's USB port.
5. Open serial monitor at 115200 baud, line ending **Newline**. Confirm banner
   `Phase 2 Firmware v2.1` and boot lines:
   `[BOOT] Voice UART ready: VC-02 on UART1 115200 8N1 (RX GPIO32 / TX GPIO33)`
   and `[BOOT] Voice presence is not probed over UART — button cancel always active`.
6. Flash the VC-02-Kit with Ai-Thinker Standard EN or custom English firmware
   (the `CN` listing ships Chinese firmware) using the Ai-Thinker voice
   platform/update tool, configure wake word + cancel keyword command ID `0x01`,
   and verify `5A 01 00 00 5B` on a **3.3 V** USB-TTL adapter at 115200 on TX1/GND.
7. With VC-02 connected to the boosted 5 V rail (pin 1/10 VCC, pins 5/9/11 GND),
   measure VCC under load: **4.5–5.3 V**, supply capability >500 mA; confirm
   100 nF at VCC–GND and that `SDA_5V`/`SCL_5V` are not connected to the ESP32.
8. Configure recipient: `SETPHONE +63XXXXXXXXXX`; verify `STATUS` shows masked
   number, expected threshold, and voice UART configuration.
9. Run electrical/module checks in `TESTING.md` §9.2–9.3 (**E1–E15**), then
   integrated tests T1–T12 and P1–P9, and failure-mode tests F1–F17; record every
   actual result.

---

### 11.7 Phase 2 Documentation Change Summary (v2.1 — VC-02-Kit Update)

- **README.md** — Phase 2 status and feature summary updated to **v2.1**;
  cancellation is push button or **Ai-Thinker VC-02-Kit on UART1** (GPIO32 RX /
  optional GPIO33 TX); safety notes for 5 V supply (>500 mA), 3.3 V UART logic,
  100 nF decoupling, EN/custom firmware, and no boot presence probe; index links
  updated.
- **BOM.md** — item 8 boost converter now feeds ESP32 VIN + VC-02 5 V rail with
  ripple/current note; item 22 replaced with **Ai-Thinker VC-02-Kit** linked to
  the Shopee PH listing and detailed datasheet specs; item 24 increased to 3×
  100 nF; detailed VC-02-Kit section (power, UART1 protocol/frame, EN firmware,
  microphone/speaker, fail-safe); verification table and out-of-scope wording
  updated.
- **SETUP.md** — feature/requirements tables, cancellation mechanism, power
  architecture, checklists, and Step 14 rewritten for VC-02-Kit UART1 + 5 V
  supply + 100 nF decoupling + EN/custom firmware + frame verification; Step 4
  boost notes cover shared 5 V load; enclosure layout/cutouts/checklists updated
  for 42.2 × 35.6 mm kit, microphone opening, and USB flashing access; Chapter
  1–3 demo guide/FAQ/limitations updated; final checklists updated
  (H8/H18/H20, P4/P13, W28–W31/W35, S2/S19, M16, P3/P4, quick reference;
  references E1–E15, P11–P13, W25–W35).
- **SYSTEM-ARCHITECTURE.md** — system/power/signal diagrams, interface split
  (MPU6050-only I²C; VC-02 on UART1), architecture notes, fault tolerance,
  timing, power management, and Phase 2 feature table updated for VC-02-Kit.
- **BLOCK-DIAGRAM.md** — VC-02 voice blocks and UART1 GPIO32/33 edges, 5 V
  supply/decoupling notes, frame protocol, and power subgraphs updated.
- **FLOWCHART.md** — boot/init voice block replaces I²C probe; cancellation
  flow now shows stale RX flush, 100 ms UART poll, 5-byte frame/checksum check,
  cancel ID `0x01`, wake-word/other ID ignore, resync on `0x5A`, and button
  fail-safe; timing/notes updated.
- **WIRING.md** — Phase 2 notes and pin diagram/table updated for VC-02-Kit
  UART1 (GPIO32 RX / optional GPIO33 TX) and 5 V power; UART selection section
  documents remapping UART1 away from GPIO9/10; power/connection tables add
  VC-02 VCC/GND/decoupling (P14, V1–V5); wire gauge adds boost→VC-02 branch;
  voltage compatibility adds VC-02 5 V/3.3 V logic rows; pre-power checks add
  VC-02 VCC/levels; §6.10 voice subsection rewritten with VC-02 wiring diagram,
  power, UART, frame, firmware, and bench-check guidance.
- **STACKS.md** — overview/architecture/defines/config/timing updated to v2.1;
  UART1 `HardwareSerial voiceSerial` added; §7.13 VC-02 excerpt (`initVoiceModule`,
  `flushVoiceInput`, `readVoiceCommand`) and module table updated; build,
  troubleshooting, and summary updated.
- **FIRMWARE.md** — regenerated **Phase 2 Firmware v2.1** (compile-verified)
  using VC-02 UART1 parser/defines, flush-on-window-entry behavior, no boot
  presence probe; §8.4 notes cover UART1 wiring/power/decoupling, frame protocol,
  EN/custom firmware requirement, microphone/speaker, and fail-safe behavior.
- **TESTING.md** — v2.1 status; added E14/E15 VC-02 power/UART level checks;
  voice module test rewritten for VC-02 UART1/frame/firmware checks; F13/F14
  failure modes updated for absent/powered-off/silent UART and malformed frames;
  P3/P4 rewritten for VC-02 (including wake-word-only, stale-frame flush, no
  presence probe); final checklist updated; all hardware results remain
  **NOT TESTED**.
- **TROUBLESHOOTING.md** — serial boot output updated to v2.1 exact VC-02 logs;
  VC-02 power/decoupling and MPU6050 rows updated; common mistakes M13/M14
  rewritten for 5 V supply/UART1/EN firmware/cancel ID; diagnostic checklist and
  §10.9 section rewritten for VC-02 power, UART1 wiring, frame verification,
  EN/custom firmware, microphone, no presence probe, and shared-I²C removal;
  banner reference updated to v2.1.
- **VALIDATION-REPORT.md** — this report updated for v2.1/VC-02-Kit: compile
  stats (RAM 22,452 B / Flash 326,201 B), traceability, offline design checks,
  assumptions/limitations, build/verification procedure, and change summary.

---

*End of Validation Report*
