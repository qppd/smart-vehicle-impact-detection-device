# IoT-Based Vehicle Impact Detection System

## Complete Documentation

**Project:** Development of an IoT-Based Vehicle Impact Detection System with GPS Location Tracking and Automated EMS Notification at Taytay, Rizal

**Phase:** Phase 2 — Complete Prototype (impact detection → countdown with button/voice cancellation → GPS → SMS, plus battery monitoring and runtime configuration)

---

## Documentation Index

| # | File | Purpose |
|---|------|---------|
| 1 | `SETUP.md` | Project setup, requirements, assembly, enclosure, chapter 1–3 guide |
| 2 | `BOM.md` | Bill of materials with Lazada/Shopee links (VC-02 voice kit link included) |
| 3 | `SYSTEM-ARCHITECTURE.md` | High-level system design, data flow, power architecture |
| 4 | `BLOCK-DIAGRAM.md` | System block diagrams |
| 5 | `FLOWCHART.md` | System flowchart, state machine |
| 6 | `WIRING.md` | Pin assignments, complete wiring guide |
| 7 | `STACKS.md` | Software stack, firmware architecture, sensor/GPS/SMS guides |
| 8 | `FIRMWARE.md` | Complete ESP32 firmware code (Phase 2, v2.1, VC-02 UART voice) |
| 9 | `TESTING.md` | Testing, calibration, validation, checklist |
| 10 | `TROUBLESHOOTING.md` | Common failures & fixes |
| 11 | `VALIDATION-REPORT.md` | Full audit report: status, validation results, remaining issues, build procedure |

---

## Quick Reference: System Flow

```text
POWER ON → INIT → CHECK MPU6050 → CHECK SIM808 → POWER GPS → NORMAL MONITORING (GREEN LED)
  → MPU6050 loop (+ battery monitor)
    → IMPACT DETECTED → RED LED ON → BUZZER WARNING → 15 s CONFIRMATION WINDOW
      → CANCELLED (push button OR voice command)? → Reset to monitoring (GREEN LED)
      → NOT CANCELLED → GPS ACQUISITION → FORMAT SMS → SEND SMS → EMERGENCY STATE
```

Battery voltage (GPIO34 divider) is sampled every second; low battery warns on serial
below 3.60 V. Runtime settings are configured over the USB serial console
(`SETPHONE`, `SETTHRESH`, `STATUS`, `HELP`) and stored in ESP32 NVS.

---

## Phase 1 vs Phase 2

**Phase 1 (baseline):** Impact detection → warning → countdown → GPS → SMS.

**Phase 2 (implemented in firmware v2.1 / design — hardware not yet tested):**
- Push-button cancellation during the 15 s confirmation window (GPIO4, active LOW, 50 ms debounce)
- Voice cancellation during the confirmation window using an **Ai-Thinker VC-02-Kit** offline voice module over UART1 (VC-02 TX1 → ESP32 GPIO32; GPIO33 TX optional; 115200 8N1, 3.3 V logic; 5 V supply >500 mA). The listing's `CN` kit needs English/custom firmware flashed for English keywords; cancel frame `5A 01 00 00 5B`. Kit includes microphone and 8 Ω 2 W speaker (plug-and-play); microphone required, speaker only for spoken prompts
- Battery voltage monitoring (100 kΩ / 100 kΩ divider on switched rail → GPIO34 ADC1_CH6, 100 nF filter)
- Runtime configuration over USB serial console with NVS persistence (`SETPHONE`, `CLEARPHONE`, `SETTHRESH`, `STATUS`, `HELP`)
- Voice module is optional/fail-safe: UART has no presence probe; if the VC-02 is absent, off, or sends no frames, the push button still cancels. Stale voice frames are flushed when the window opens; inputs are ignored after 15 s

**Out of scope (not included):** LCD/OLED display, Raspberry Pi / Arduino Mega, ADXL345, Telegram bot, Wi-Fi cloud dashboard, mobile/web application, database/external server, external audio/PA system, spoken emergency prompts.

> **Hardware test status:** all hardware tests in `TESTING.md` remain **NOT TESTED**.
> Firmware v2.1 has been **compile-verified** with PlatformIO (ESP32 Arduino framework),
> but no physical measurements, SMS delivery, or cancellation tests have been run yet.
> See `VALIDATION-REPORT.md` for the full audit.

---

## Safety Notes

- Li-Po batteries: verify matched pairs before paralleling
- Boost converter: measure output (5.0 V) before connecting ESP32 or VC-02
- SIM808: transmit current bursts up to ~2 A — ensure power path can handle it
- SIM808: install 1000µF 25V capacitor at power input to smooth voltage drops during TX bursts
- TP4056: charger only, NOT a 5 V regulator
- Battery monitor divider: GPIO34 is input-only and 3.3 V max — verify ≤ 2.1 V at GPIO34 with a 4.2 V pack before connecting
- VC-02-Kit: power from the **5 V rail** (4.5–5.3 V, supply capability >500 mA, not the ESP32 3.3 V pin); IO is 3.3 V logic only (TX1/RX1 direct to ESP32; never connect `SDA_5V`/`SCL_5V` to ESP32); add 100 nF decoupling at VCC/GND; ~56 mA standby at 5 V (voice wake does not work from hibernation)
- Push button: GPIO4 uses the internal pull-up, switch to GND (active LOW); add the optional 100 nF debounce capacitor if long leads pick up noise
