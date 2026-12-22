# Validation Report
## IoT-Based Vehicle Impact Detection System — Phase 2

**Report date:** 2026-12-22
**Scope:** Phase 2 completion audit across documentation and firmware
**Firmware audited:** `FIRMWARE.md` §8.1 — Phase 2 Firmware v2.0

---

### 11.1 Overall Status

| Item | Status | Notes |
|------|--------|-------|
| Phase 1 baseline documentation | Complete | Power, MPU6050, SIM808, LEDs, buzzer, enclosure |
| Phase 2 documentation integration | Complete | Push button, voice cancel, battery monitor, runtime config applied across all docs |
| Firmware v2.0 compile check | **PASS (compile only)** | PlatformIO `espressif32` / `esp32dev` / `arduino` — see §11.3 |
| Offline design checks | **PASS** | See §11.4 |
| Hardware electrical tests | **NOT TESTED** | TESTING.md §9.2 |
| Hardware module/integrated tests | **NOT TESTED** | TESTING.md §9.3–9.4c |
| Failure-mode tests | **NOT TESTED** | TESTING.md §9.4b |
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
| Voice recognition/cancellation | I²C address 0x30, probed at boot, polled every 100 ms in confirmation window; cancel ID `0x01` at register `0x00`; non-fatal if absent | BOM item 22, SETUP §1.3/§1.7/Step 14, WIRING §6.2/§6.10, STACKS §7.13, FIRMWARE §8.4, TESTING P3/P4/F13/F14 | Implemented (generic adapter) — protocol must be verified against actual module; NOT TESTED |
| Battery voltage monitoring | 100 kΩ/100 kΩ divider + 100 nF on switched rail → GPIO34 ADC1_CH6; 1 s sample, 8-reading average; low warning below 3.60 V every ≤60 s | BOM items 23–24, SETUP §1.3/§1.12/Step 15, WIRING §6.2/§6.5/§6.10, STACKS §7.13, TESTING P5/P6/F15 | Implemented (firmware/design) — accuracy NOT TESTED |
| Runtime SMS/threshold config | USB serial console at 115200 baud: `HELP`, `STATUS`, `SETPHONE`, `CLEARPHONE`, `SETTHRESH`; validation; `Preferences` NVS namespace `vidcfg` keys `phone`/`thresh` | SETUP §1.10, SYSTEM-ARCHITECTURE §3.5, STACKS §7.13, FIRMWARE §8.4, TESTING P7/F16/F17 | Implemented (firmware/design) — NOT TESTED |
| Cancellation safety behavior | Either input cancels: red LED/buzzer off, green LED on, no SMS, fresh 3 s cooldown; inputs ignored after 15 s | FIRMWARE `handleConfirmationWindow()`/`cancelAlert()`, SETUP §1.7, FLOWCHART §5.6, TESTING P8/P9 | Implemented (firmware/design) — NOT TESTED |
| SMS recipient not hard-coded | Default empty; runtime `SETPHONE` saved to NVS; validation `+` + 8–15 digits; masked in logs/status | SYSTEM-ARCHITECTURE §3.5, STACKS §7.10, FIRMWARE §8.4 | Implemented (firmware/design) — NOT TESTED |
| Missing/invalid EMS number handling | `handleSmsSending()` logs skip message and still enters EMERGENCY without sending AT+CMGS | FLOWCHART §5.5, STACKS §7.10, TESTING F9/F16 | Implemented (firmware/design) — NOT TESTED |
| Documentation index consistency | `VALIDATION-REPORT.md` created (previously listed in README index but missing); all 11 docs updated for Phase 2 | README index | Complete |

---

### 11.3 Firmware Compile Validation

**Method:** code extracted from `FIRMWARE.md` §8.1 code block and compiled in a
temporary PlatformIO project (the repository intentionally keeps firmware embedded
in documentation only, matching the existing project layout).

**Toolchain observed:**

```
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
- Linked libraries: `Preferences @ 2.0.0`, `Wire @ 2.0.0` (both built-in to the
  ESP32 Arduino core; no external libraries required).
- Memory usage reported by PlatformIO:

| Metric | Value |
|--------|-------|
| RAM | 22,364 bytes / 327,680 bytes (6.8%) |
| Flash | 325,941 bytes / 1,310,720 bytes (24.9%) |
| ELF `text` | 241,801 bytes |
| ELF `data` | 84,396 bytes |
| ELF `bss` | 5,625 bytes |

**Scope note:** a successful compile verifies syntax, type correctness, library
availability, and linkage only. It does **not** validate I²C/UART/ADC/GSM/GPS
behavior on hardware.

---

### 11.4 Offline Design Checks

| Check | Result | Evidence / Reasoning |
|-------|--------|----------------------|
| I²C address conflict | PASS | MPU6050 = 0x68, voice module = 0x30 (7-bit) — distinct; both on GPIO21/22 |
| UART pin conflict | PASS | SIM808 on UART2 GPIO16/17; USB serial (UART0) separate for console/programming |
| Pin capability | PASS | GPIO4 supports input + internal pull-up; GPIO34 is input-only ADC1_CH6 (used only as ADC input); no strapping pins used (strapping: GPIO0/2/5/12/15) |
| Cancel inputs ignored outside window | PASS (code review) | `buttonPressedEvent()` and `readVoiceCommand()` are only called from `handleConfirmationWindow()` |
| Cancel returns to monitoring cleanly | PASS (code review) | `setState()` exit actions drive red LED + buzzer inactive; `STATE_MONITORING` entry drives green LED on; `cancelAlert()` resets cooldown counter/time |
| Voice module absent fail-safe | PASS (code review) | Boot probe sets `voiceModulePresent`; absent module logs warning and skips polling; no state change/blocking |
| Battery ADC voltage limit | PASS (calculation) | 100 kΩ/100 kΩ divider: 4.2 V pack → 2.1 V at GPIO34, below 3.3 V pin limit and within 11 dB attenuation range; 100 nF filter specified |
| Low-battery threshold consistency | PASS | Warning below 3.60 V matches documented XL6009E1/SIM808 operating floor (~3.6 V); repeated at most every 60 s |
| SMS length (GPS fix) | PASS (calculation) | 121 characters for a sample 6-decimal lat/lon with `+`/`-`-free Philippines coordinates; under 160 limit with 39 chars margin |
| SMS length (no fix) | PASS (calculation) | 111 characters; under 160 limit |
| Phone validation | PASS (code review) | Requires `+`, 8–15 digits, length 9–16; stored in 24-byte buffer; masked in output |
| Threshold validation | PASS (code review) | `SETTHRESH` accepts 0.5–12.0 g; persisted to NVS; out-of-range stored value reverts to default on boot |
| NVS persistence scope | PASS (code review) | `Preferences` namespace `vidcfg`; phone and threshold saved on command, loaded on boot |
| Serial buffer bounds | PASS (code review) | 64-byte line buffer, overlong lines truncated safely, null-terminated before use |
| Countdown/state timing | PASS (code review) | Window timeout uses `millis()`; button debounce and battery warning use `millis()`; blocking `delay()` remains only in existing AT/beep/SMS retry paths (documented) |
| Documentation cross-references | PASS | All docs updated to Phase 2 naming, pin map, serial commands, BOM items 21–24, tests P1–P9 / F12–F17 |
| Mermaid diagrams | Not machine-validated | Diagrams syntactically reviewed manually against prior working patterns; GitHub/Mermaid renderer not run in this environment |

---

### 11.5 Remaining Issues, Assumptions & Limitations

| # | Issue / Assumption | Impact | Mitigation / Next Step |
|---|--------------------|--------|------------------------|
| 1 | Voice module exact model/protocol not supplied | Firmware assumes generic I²C register read: write `0x00`, read 1 byte, cancel = `0x01` | Confirm purchased module datasheet; adapt `VOICE_I2C_ADDR`, `VOICE_REG_RESULT`, `VOICE_CMD_CANCEL`, or `readVoiceCommand()`; train keyword to return `0x01` |
| 2 | Voice module, push button, divider parts (BOM 21–24) have no Lazada links | Sourcing must be done locally / verified | Source equivalents: 3.3 V-compatible I²C voice module at 0x30, momentary NO push button, 2× 100 kΩ 1% resistors, 2× 100 nF capacitors |
| 3 | CirKit circuit file/diagram covers Phase 1 baseline only | Builders using only circuit file will miss Phase 2 wiring | WIRING.md §6.2/§6.5/§6.10 and SETUP Steps 13–15 contain the complete Phase 2 additions; circuit file not modified |
| 4 | No hardware tests executed | All functional, timing, SMS, GPS, cancel, battery, and failure-mode behavior is unverified on hardware | Run TESTING.md E1–E13, T1–T12, P1–P9, F1–F17 and record actual observations |
| 5 | Battery ADC accuracy not measured | ESP32 ADC and resistor tolerance may cause reading offset | Compare `[BAT]`/`STATUS` against multimeter (TESTING P5); adjust `BATTERY_DIVIDER_RATIO` or add calibration factor if needed |
| 6 | Battery current draw / life not measured | Runtime estimate remains unknown | Run TESTING T11 |
| 7 | No low-battery shutdown/deep sleep | Device relies on user recharging; below ~3.6 V operation is out of guaranteed range | Warning only by design; observe F10 behavior; future enhancement |
| 8 | Blocking `delay()` in AT/beep/SMS retry paths remains | During blocking waits, button/voice/battery polling does not run | Documented Phase 1/2 limitation; cancellation window itself is millis()-based and polls inputs continuously (except ≤50 ms buzzer chirp delay) |
| 9 | No explicit watchdog configuration | ESP32 Arduino core defaults only | Documented limitation; consider enabling task WDT in future |
| 10 | One alert sequence per power cycle; EMERGENCY requires power cycle reset | Push button/voice only cancel during the 15 s window | Documented behavior; reset via SW1 |
| 11 | Mermaid diagrams not rendered/validated by tool | A malformed diagram could fail to render in a viewer | Preview docs in GitHub/VS Code Mermaid preview before publishing |
| 12 | Firmware not stored as compilable project in repo | Future maintainers must copy from FIRMWARE.md | Existing project convention; compile procedure documented in §11.6 |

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
5. Open serial monitor at 115200 baud, line ending **Newline**.
6. Configure recipient: `SETPHONE +63XXXXXXXXXX`; verify `STATUS` shows masked
   number and expected threshold.
7. Run electrical/module checks in `TESTING.md` §9.2–9.3, then integrated tests
   T1–T12 and P1–P9; record every actual result.

---

### 11.7 Phase 2 Documentation Change Summary

- **README.md** — Phase 2 status, flow with cancellation, feature summary,
  out-of-scope list, safety notes, hardware test status note.
- **BOM.md** — fixed row-1 table typo; added items 21–24 and specifications;
  updated verification list and out-of-scope section.
- **SETUP.md** — Phase 2 feature tables, flow, cancellation mechanism, SMS
  runtime config, battery monitor power note, assembly Steps 13–15, enclosure
  layout/cutouts/checklist updates, rewritten Chapter 1–3 demo guide for Phase 2,
  expanded final build checklists (H17–H20, P11–P12, W25–W34, S18–S24, P1–P9,
  D11, quick reference).
- **SYSTEM-ARCHITECTURE.md** — Phase 2 blocks, data flow, state machine cancel
  transition, communication interfaces, serial console command table, timing,
  fault tolerance, power management divider, integrated feature table.
- **BLOCK-DIAGRAM.md** — Phase 2 blocks in system/power/signal/communication/
  enclosure diagrams; cancellation logic diagram.
- **FLOWCHART.md** — integrated cancellation branch in core flow/state machine,
  cancellation sub-flow, battery/config sub-flows, updated timing.
- **WIRING.md** — Phase 2 note for circuit file; updated pin diagram/table;
  Phase 2 connection tables (BTN/V/BM) and detailed wiring figures; pre-power
  checks; voltage compatibility.
- **STACKS.md** — v2.0 overview/config/architecture/stack; Phase 2 module
  descriptions and code excerpts; serial console/NVS; build/troubleshooting/
  summary updates.
- **FIRMWARE.md** — complete Phase 2 v2.0 code (compile-verified) and
  implementation notes replacing the old deferred Phase 2 snippet.
- **TESTING.md** — Phase 2 module tests, integrated P1–P9, failure modes
  F12–F17, calibration/runtime threshold note, updated status legend/log/summary.
- **TROUBLESHOOTING.md** — expanded Phase 2 troubleshooting section, serial
  boot output, common mistakes, diagnostic checklist, battery/SMS/console rows.
- **VALIDATION-REPORT.md** — this report (created to match README index).

---

*End of Validation Report*
