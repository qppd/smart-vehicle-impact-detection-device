# Testing & Validation

## IoT-Based Vehicle Impact Detection System

---

### 9.1 Testing Philosophy

1. **Electrical tests** (before assembly)
2. **Module tests** (each subsystem individually, including Phase 2 inputs)
3. **Integrated tests** (full system function)
4. **Calibration** (tune thresholds using real data)
5. **Environmental tests** (if needed)

**STATUS LEGEND — use these exact labels:**

| Label | Meaning |
|-------|---------|
| `PASS` | Test executed and result observed = expected |
| `FAIL` | Test executed and result ≠ expected |
| `NOT TESTED` | Procedure exists, never executed |
| `BLOCKED` | Cannot be executed until a listed prerequisite is met |

> **CURRENT STATUS: EVERY test in this file is `NOT TESTED`.** No result may be
> recorded as PASS until it has actually been run on hardware and the observed
> result written in the *Actual Result* column. Never pre-fill results. Firmware
> v2.1 is compile-verified only (`VALIDATION-REPORT.md`); compilation is not a
> hardware test result.

---

### 9.2 Electrical Tests (Before Assembly)

```mermaid
flowchart TD
    START["🔍 START"]
    START --> E1["E1: Visual inspection"]
    E1 --> E2["E2: Battery voltage 3.5-4.2V"]
    E2 --> E3["E3: Cell match <0.1V"]
    E3 --> E4["E4: Boost input = battery"]
    E4 --> E5["E5: Boost output 5.0V"]
    E5 --> E6["E6: ESP32 VIN 5.0V"]
    E6 --> E7["E7: SIM808 = battery"]
    E7 --> E8["E8: TP4056 output"]
    E8 --> E9["E9: Ground <0.1Ω"]
    E9 --> E10["E10: Polarity correct"]
    E10 --> E11["E11: Switch function"]
    E11 --> E12["E12: Battery divider midpoint ≤2.1V"]
    E12 --> E13["E13: Button GPIO4 idle HIGH / pressed LOW"]
    E13 --> E14["E14: VC-02 VCC = 4.5–5.3V (5V rail), 100 nF at VCC–GND"]
    E14 --> E15["E15: VC-02 TX1 (pin 12) idle ≈3.3V; GND common; 5V I²C pins unconnected"]
    E15 --> ALLPASS["PASS ALL PASS"]
    E11 --> FAIL["FAIL FAIL → Fix"]
    FAIL --> E1
```

| Test # | Description | Expected Result | Pass/Fail |
|--------|-------------|-----------------|-----------|
| E1 | Visual inspection of all components | No damage, no shorts | ☐ |
| E2 | Battery voltage (each cell) | 3.5–4.2V | ☐ |
| E3 | Battery voltage match | <0.1V difference | ☐ |
| E4 | Boost converter input (no load) | = battery voltage | ☐ |
| E5 | Boost converter output (adjusted) | 5.0V ±0.1V | ☐ |
| E6 | ESP32 VIN (with ESP32 connected) | 5.0V (under load) | ☐ |
| E7 | SIM808 voltage at BAT | = battery voltage | ☐ |
| E8 | TP4056 output (during charging) | ~4.2V, ~1A | ☐ |
| E9 | Ground continuity (all GND points) | <0.1Ω | ☐ |
| E10 | Polarity check | Correct (+/–) on all connections | ☐ |
| E11 | Switch function | Open = off, Closed = on | ☐ |
| E12 | Battery divider midpoint (GPIO34 to GND at 4.2 V pack max) | ≤ 2.1 V; R1 ≈ R2 ≈ 100 kΩ | ☐ |
| E13 | Cancel button GPIO4 level | Idle ≈ 3.3 V (internal pull-up); pressed ≈ 0 V | ☐ |
| E14 | VC-02-Kit VCC (pin 1 or 10) to GND | 4.5–5.3 V from boosted 5 V rail (not ESP32 3.3 V pin); 100 nF fitted at VCC–GND; supply capable of >500 mA; DC-DC ripple ≤50 mV under load (oscilloscope if available) | ☐ |
| E15 | VC-02 UART levels/GND | TX1 (pin 12) idle ≈3.3 V; ESP32 GND ↔ VC-02 GND continuity <0.1 Ω; SDA_5V/SCL_5V (pins 19/18) NOT connected to ESP32 | ☐ |

---

### 9.3 Module Tests

#### ESP32 Module Test

```mermaid
flowchart LR
    UPLOAD["Upload blink sketch"] --> GREEN["Green LED blinks?"]
    GREEN -->|NO| CHECK_GREEN["Check GPIO18 wiring"]
    GREEN -->|YES| RED["Red LED blinks?"]
    RED -->|NO| CHECK_RED["Check GPIO19 wiring"]
    RED -->|YES| BUZZ["Buzzer beeps?"]
    BUZZ -->|NO| CHECK_BUZZ["Check GPIO25 wiring"]
    BUZZ -->|YES| SERIAL["Serial monitor prints?"]
    SERIAL -->|NO| CHECK_SERIAL["Check USB-UART"]
    SERIAL -->|YES| ESP32_OK["PASS ESP32 OK"]
```

- Upload blink sketch to all configured GPIOs
- Green/red LEDs blink → OK
- Buzzer beeps → OK
- Serial monitor prints → OK

#### MPU6050 Module Test

```mermaid
flowchart LR
    SCAN["I²C Scanner"] --> WHO["WHO_AM_I = 0x68?"]
    WHO -->|NO| CHECK_I2C["Check SDA/SCL/pull-ups"]
    WHO -->|YES| DATA["Read accel values"]
    DATA --> MOVE["Move sensor"]
    MOVE --> CHANGES["Values change?"]
    CHANGES -->|NO| CHECK_MPU["Check wiring/power"]
    CHANGES -->|YES| REST["At rest ~1g on Z?"]
    REST -->|NO| CALIB["Calibrate bias"]
    REST -->|YES| MPU6050_OK["PASS MPU6050 OK"]
```

- Upload I²C scanner + accelerometer read sketch
- WHO_AM_I returns 0x68
- Serial monitor shows x/y/z acceleration values
- Values change with sensor movement
- At rest, one axis reads ~1g (gravity)

#### SIM808 GSM Module Test

```mermaid
flowchart LR
    AT["AT → OK"] --> CPIN["AT+CPIN? → READY"]
    CPIN --> CREG["AT+CREG? → registered"]
    CREG --> CSQ["AT+CSQ → signal strength"]
    CSQ --> SIM808_OK["PASS SIM808 OK"]
```

- Send AT commands: `AT` → `OK`, `AT+CPIN?` → `READY`, `AT+CREG?` → registered
- `AT+CSQ` → signal strength

#### SIM808 SMS Test

```mermaid
flowchart LR
    CMGF["AT+CMGF=1"] --> CMGS["AT+CMGS='+your_number'"]
    CMGS --> MSG["Type 'Test' + Ctrl+Z"]
    MSG --> CHECK["Check phone for SMS"]
    CHECK -->|NO| FIX["Check network/SIM"]
    CHECK -->|YES| SMS_OK["PASS SMS OK"]
```

- `AT+CMGF=1` → OK
- `AT+CMGS="+your_number"` → `>`
- Type "Test" + Ctrl+Z (0x1A)
- Check phone for "Test" SMS

#### SIM808 GPS Module Test

```mermaid
flowchart LR
    PWR["AT+CGNSPWR=1"] --> WAIT["Wait 30s cold start"]
    WAIT --> INF["AT+CGNSINF"]
    INF --> FIX{"Fix status = 1?"}
    FIX -->|NO| ANT["Check antenna/sky view"]
    FIX -->|YES| GPS_OK["PASS GPS OK"]
```

- `AT+CGNSPWR=1` → OK
- Wait 30s (cold start)
- `AT+CGNSINF` → check fix status, latitude, longitude

#### Phase 2 Module Tests — Push Button (SW2 / GPIO4)

```mermaid
flowchart LR
    IDLE["Power on, button released<br/>measure GPIO4 ≈ 3.3V"] --> PRESS["Press SW2<br/>measure GPIO4 ≈ 0V"]
    PRESS --> SERIAL["Serial: press during countdown<br/>[CONFIRMATION] Cancelled by push button"]
    SERIAL --> RESET["Red LED OFF, buzzer OFF,<br/>green LED ON, no SMS"]
    RESET --> BUTTON_OK["PASS PUSH BUTTON OK"]
```

- Continuity: SW2 open when released, closed when pressed
- GPIO4 idle HIGH (internal pull-up), pressed LOW
- Optional 100 nF fitted across switch if long leads

#### Phase 2 Module Tests — VC-02-Kit Voice Module (UART1)

```mermaid
flowchart LR
    PWR["VC-02 VCC pin 1/10 = 4.5–5.3V<br/>100 nF at VCC–GND; common GND"] --> FW["Flash EN/custom firmware<br/>wake word + cancel keyword = cmd 0x01"]
    FW --> FRAME["3.3V USB-TTL on TX1 pin 12, 115200 8N1:<br/>wake 5A 00 00 00 5A; cancel 5A 01 00 00 5B"]
    FRAME --> WIRE["TX1 pin 12 → ESP32 GPIO32;<br/>boot log: Voice UART ready"]
    WIRE --> SAY["During countdown: wake word + cancel keyword"]
    SAY --> LOG["Serial: [CONFIRMATION] Cancelled by voice command"]
    LOG --> VOICE_OK["PASS VOICE OK"]
```

- **Power:** VC-02-Kit VCC (pin 1 or 10) must be **4.5–5.3 V** from the boosted
  5 V rail with **>500 mA** capability; GND (pins 5/9/11) common with ESP32; 100 nF
  (item 24) at VCC–GND. Never power from the ESP32 3.3 V pin. Check 5 V rail
  stays in range while VC-02 and ESP32 operate together (datasheet draw ~56 mA
  standby, ~115 mA avg / 232 mA max active with mic/speaker).
- **UART/wiring:** UART1 **115200 8N1**, **3.3 V logic**; VC-02 **TX1 (pin 12) →
  ESP32 GPIO32 (UART1 RX)**; ESP32 GPIO33 (UART1 TX) → VC-02 RX1 (pin 13) is
  optional/unused — disconnect before USB flashing if fitted. Never connect
  VC-02 I²C pins, especially `SDA_5V`/`SCL_5V` (pins 19/18). MPU6050 remains the
  only I²C device (0x68) on GPIO21/22.
- **Voice firmware:** the Shopee `CN` variant ships with Chinese factory firmware.
  Flash Ai-Thinker Standard EN or custom English firmware via the Ai-Thinker
  voice platform/update tool (not Arduino IDE; no Tagalog). Configure wake word +
  cancel keyword with **command ID `0x01`**. Frame format: `5A <cmd> 00 00 <xor>`
  → wake `5A 00 00 00 5A`, cancel `5A 01 00 00 5B`. Verify raw TX1 frames with a
  **3.3 V** USB-TTL adapter at 115200.
- **Boot/fail-safe:** UART has no presence probe. Boot log must show
  `[BOOT] Voice UART ready: VC-02 on UART1 115200 8N1 (RX GPIO32 / TX GPIO33)`
  and `[BOOT] Voice presence is not probed over UART — button cancel always
  active`; `STATUS` shows UART configuration, not presence. An absent/off/muted
  module simply sends no frames.
- **Audio:** the kit includes a microphone and 8 Ω 2 W speaker (plug-and-play to
  the VC-02 board). Microphone required on MIC+/MIC−; speaker on SPK+/SPK− only
  for spoken prompts (not used by the alert).
  Recognition rate in vehicle noise is manufacturer-claimed (>98%/<100 ms) and
  **not verified here** — test with engine/road noise and keep the mic away from
  the buzzer/boost converter.

#### Phase 2 Module Tests — Battery Monitor (GPIO34)

```mermaid
flowchart LR
    OFF["Power OFF: measure R1 ≈ R2 ≈ 100 kΩ<br/>no short GPIO34–3.3V/GND"] --> ON["Power ON: measure GPIO34 = Vpack / 2"]
    ON --> BOOT["Boot log: [BAT] Pack voltage: x.xx V"]
    BOOT --> CMP["Compare with multimeter at battery rails"]
    CMP --> BAT_OK["PASS BATTERY MONITOR OK"]
```

- Confirm divider taps the **switched rail after SW1**
- Confirm 100 nF from GPIO34 to GND near ESP32
- Compare `STATUS` / boot log against multimeter; record error

---

### 9.4 Integrated Tests

```mermaid
flowchart TD
    POWER_ON["Power on"] --> MONITOR["🟢 Green LED ON"]
    MONITOR --> TAP["Tap/shake device"]
    TAP --> RED_ON["🔴 Red LED ON"]
    RED_ON --> COUNT["15s countdown"]
    COUNT --> CANCEL{"Cancel pressed or valid VC-02 cancel frame?"}
    CANCEL -->|YES| BACK["🟢 Reset to monitoring<br/>no SMS, fresh 3s cooldown"]
    CANCEL -->|NO| GPS["📡 GPS acquisition"]
    GPS --> SMS["📤 SMS sent"]
    SMS --> RECIPIENT["📱 Recipient receives SMS"]
    RECIPIENT --> FORMAT{"Format correct?"}
    FORMAT -->|NO| FIX_SMS["Fix SMS template"]
    FORMAT -->|YES| T1["PASS T1: Normal monitoring"]
    T1 --> T2["T2: Impact detection"]
    T2 --> T3["T3: 15s countdown"]
    T3 --> T4["T4: GPS acquisition"]
    T4 --> T5["T5: Emergency SMS"]
    T5 --> T6["T6: GPS unavailable"]
    T6 --> T7["T7: Hard braking"]
    T7 --> T8["T8: Speed bumps"]
    T8 --> T9["T9: Potholes"]
    T9 --> T10["T10: Power cycle reset"]
    T10 --> T11["T11: Repeated impacts"]
    T11 --> T12["T12: False positive driving"]
    BACK --> P1["P1–P9: Phase 2 tests"]
```

| Test # | Description | Steps | Expected | Pass/Fail |
|--------|-------------|-------|----------|-----------|
| T1 | Normal monitoring | Power on, observe LEDs | Green ON, Red OFF | ☐ |
| T2 | Impact detection | Tap/shake device | Red ON, buzzer | ☐ |
| T3 | 15s countdown | Watch serial timer | `[CONFIRM] 14 s remaining` … `0 s remaining`, 15 s total | ☐ |
| T4 | GPS acquisition | Go outside, clear sky | Fix acquired | ☐ |
| T5 | Emergency SMS | Check recipient phone | SMS received | ☐ |
| T6 | GPS unavailable | Indoors, trigger impact | SMS contains "GPS unavailable (no fix)" | ☐ |
| T7 | Hard braking | Drive hard brake at 50km/h | No trigger | ☐ |
| T8 | Speed bumps | Drive over bumps | No trigger | ☐ |
| T9 | Potholes | Drive over potholes | No trigger | ☐ |
| T10 | Power cycle reset | Off/on after emergency | Back to monitoring | ☐ |
| T11 | Repeated impacts | Trigger twice quickly | Only one SMS | ☐ |
| T12 | False positive driving | 10km normal driving | 0-1 triggers | ☐ |

Note: T3/T5/T11 above assume **no cancellation** is applied during the
confirmation window; cancel behavior is tested separately in P1–P9.

---

### 9.4b Failure-Mode Tests

All rows below are **`NOT TESTED`** until executed. Each test must record the
observed serial output / measurement.

| Test # | Objective | Setup | Procedure | Expected Result (from firmware) | Actual Result | Pass/Fail | Notes |
|--------|-----------|-------|-----------|-------------------------------|---------------|-----------|-------|
| F1 | MPU6050 disconnected is detected | Bench, device assembled | Power on with MPU6050 SDA unplugged | Serial `[BOOT] MPU6050 FAILED`, state ERROR, red LED fast-blinks, no monitoring | NOT TESTED | ☐ | |
| F2 | SIM / SIM808 fault at boot | Bench | Power on with SIM removed (or SIM808 UART unplugged) | Serial `[SIM808] SIM not ready` (or AT timeout) → ERROR state. **Documented consequence: does not start monitoring without a working SIM/SIM808** | NOT TESTED | ☐ | Design limitation — record behaviour |
| F3 | No GSM network | Device inside a metal box (or no-signal area) | Boot normally, wait for monitoring, trigger an impact | Boot logs CREG warning but continues; after alert, SMS fails 3× then firmware still enters EMERGENCY | NOT TESTED | ☐ | |
| F4 | UART failure (RX/TX swapped or GND open) | Bench | Boot with SIM808 TX/RX reversed, or without the ESP32 GND ↔ SIM808 GND wire | AT timeouts at boot → ERROR state; serial shows `[AT] << TIMEOUT` | NOT TESTED | ☐ | |
| F5 | GPS unavailable during alert | Indoors, no sky view | Trigger impact indoors | After 30 s GPS timeout, SMS contains `Location: GPS unavailable (no fix)` | NOT TESTED | ☐ | Test T6 covers the same path |
| F6 | Power interruption mid-alert | Bench | Remove power during the 15 s countdown and again during GPS acquisition | Device powers off; on power-on it reboots cleanly to MONITORING; no guaranteed SMS (documented) | NOT TESTED | ☐ | |
| F7 | Sustained vibration / rough road | Vehicle, calibrated device | Drive 10+ min on rough road / washboard surface | No alert (dynamic magnitude stays below threshold) | NOT TESTED | ☐ | Relates to T12 |
| F8 | Repeated impacts during the window | Bench | Trigger a second impact while the 15 s window is counting | Countdown is NOT restarted, only one alert sequence and one SMS per power cycle | NOT TESTED | ☐ | |
| F9 | SMS failure (invalid recipient) | Bench | Set `EMS_PHONE_NUMBER` to an invalid number, trigger impact | Validation rejects unconfigured/invalid number; firmware logs `[SMS] EMS number not configured/invalid — skipping SMS` and enters EMERGENCY; no SMS sent | NOT TESTED | ☐ | Restore valid number afterwards |
| F10 | Low-battery behaviour | Bench supply or discharged pack | Set pack to ~3.6 V, then ~3.4 V, observing both rails | Works down to ~3.6 V (XL6009E1 min input); below ~3.4 V SIM808 is out of spec — expect brownout/reset; `[BAT] LOW BATTERY` logged below 3.60 V | NOT TESTED | ☐ | Measure, do not assume |
| F11 | ESP32 brownout under SIM808 TX burst | Bench, pack at 3.7 V | Monitor ESP32 5 V rail and SIM808 VBAT while sending several SMS | No ESP32 reset; SIM808 VBAT stays ≥3.4 V (1000 µF fitted) | NOT TESTED | ☐ | Use the multimeter/oscilloscope if available |
| F12 | Button stuck LOW / shorted | Bench | Short GPIO4 to GND while idle, then trigger an impact | Button appears pressed after 50 ms debounce; confirmation window cancels immediately (no SMS); log `Cancelled by push button` | NOT TESTED | ☐ | Fail-safe behavior; verify no hang |
| F13 | VC-02 voice module absent/unpowered at boot | Bench | Power on with VC-02 disconnected or unpowered (5 V off) | Boot logs `[BOOT] Voice UART ready: VC-02 on UART1 115200 8N1 (RX GPIO32 / TX GPIO33)` and `[BOOT] Voice presence is not probed over UART — button cancel always active` (no absence warning — UART cannot be probed); reaches MONITORING; button cancel works; alert timeout still sends SMS | NOT TESTED | ☐ | Fail-safe expected; confirm no hang/no false cancel |
| F14 | VC-02 unplugged/powered off after boot (UART silent) | Bench | Boot with VC-02 working, trigger impact, disconnect VC-02 5 V/GND/TX1 during countdown | No valid frames received; countdown continues to timeout/SMS; no crash; MPU6050 unaffected (separate I²C bus) | NOT TESTED | ☐ | Also inject malformed/noise bytes on GPIO32: bad checksum/reserved bytes discarded and parser resyncs on next `0x5A`; stale frames before window are flushed |
| F15 | Battery divider open/shorted at GPIO34 | Bench | Disconnect R1 (or short GPIO34 to GND) and boot | No crash; `[BAT]` reads near 0 V (or full-scale if R2 open — must not exceed 3.3 V at pin); low-battery warning may repeat every 60 s; cancel/SMS still work | NOT TESTED | ☐ | Never allow >3.3 V at GPIO34 |
| F16 | Invalid / missing EMS number | Bench | Run `CLEARPHONE`, trigger impact, no cancel | Serial logs `[SMS] EMS number not configured/invalid — skipping SMS`; firmware still enters EMERGENCY; no AT+CMGS sent | NOT TESTED | ☐ | Matches F9 path |
| F17 | NVS save/load failure | Bench | Run `SETPHONE`/`SETTHRESH`, reboot, check `STATUS` | Values persist across reboot; if NVS open fails, serial logs `[CFG] NVS open failed — using compiled defaults` and boot continues | NOT TESTED | ☐ | Record any NVS errors |

---

### 9.4c Phase 2 Integrated Tests (P1–P9)

All rows are **`NOT TESTED`** until executed on hardware.

| Test # | Objective | Steps | Expected Result | Actual Result | Pass/Fail |
|--------|-----------|-------|-----------------|---------------|-----------|
| P1 | Push-button cancel during window | Trigger impact; wait ~2 s; press SW2 once | Serial `[CONFIRMATION] Cancelled by push button`; red LED/buzzer stop; green LED ON; no SMS; no GPS/SMS AT traffic | NOT TESTED | ☐ |
| P2 | Button debounce / bounce rejection | Trigger impact; apply brief contact bounce (< 50 ms) on GPIO4; then stable press | Bounce alone does not cancel; stable ≥ 50 ms press cancels once | NOT TESTED | ☐ |
| P3 | VC-02 voice cancel during window | Flash EN/custom firmware; configure wake word + cancel keyword (cmd `0x01`); trigger impact; say wake word then cancel keyword during countdown | Serial `[CONFIRMATION] Cancelled by voice command`; red LED/buzzer off; green LED ON; returns to monitoring; no SMS; no GPS/SMS AT traffic. Also confirm wake word alone does NOT cancel; a keyword spoken before the window does NOT cancel (flushed); `STATUS` shows UART config | NOT TESTED | ☐ |
| P4 | VC-02 absent/off at boot (fail-safe) | Boot with VC-02 disconnected or unpowered; verify boot log; trigger impact and cancel with SW2; separately let one alert time out with no VC-02 | UART-ready boot log (no presence probe / no absence warning); reaches MONITORING; button cancel works; timeout path still sends SMS; no crash/false cancel | NOT TESTED | ☐ |
| P5 | Battery voltage accuracy | Measure pack at battery rails with multimeter; read boot `[BAT]` and `STATUS` | Reading follows pack/2 divider within recorded tolerance; log both values | NOT TESTED | ☐ |
| P6 | Low-battery warning | Use bench supply, lower from 3.7 V to 3.5 V while running | No warning at 3.7 V; `[BAT] LOW BATTERY` logged below 3.60 V, repeated at most every 60 s; `STATUS` shows LOW | NOT TESTED | ☐ |
| P7 | Serial config persistence (NVS) | `SETPHONE +63...`, `SETTHRESH 3.0`, verify `STATUS`; power cycle; verify `STATUS`; test invalid phone/threshold | Valid values accepted and persisted; invalid rejected with message; phone masked in output | NOT TESTED | ☐ |
| P8 | Cancel then re-trigger after cooldown | Trigger impact, cancel with button; wait > 3 s; trigger second impact and let timeout run (or cancel again) | Fresh 3 s cooldown prevents immediate retrigger; second impact alerts normally and can send SMS | NOT TESTED | ☐ |
| P9 | Cancel ignored after 15 s | Trigger impact, let countdown expire, then press SW2 and say cancel keyword during GPS/SMS | Inputs ignored; GPS/SMS/EMERGENCY completes; SMS still sent (if configured/network OK) | NOT TESTED | ☐ |

---

### 9.5 Calibration Procedure

1. **Mount sensor** in final orientation
2. **Record stationary readings** (engine off, level ground) → compute bias
3. **Record normal driving** (city, highway) → note max dynamic magnitude
4. **Record controlled impacts** (low-speed bumps) → note magnitude
5. **Set IMPACT_THRESHOLD** between normal max and impact min with margin
6. **Validate** with real-world testing on various road surfaces

**Calibration data table:**

| Scenario | Max Dynamic (g) | RMS (g) | 99th %ile (g) |
|----------|-----------------|---------|---------------|
| Stationary | | | |
| Engine Idle | | | |
| Smooth Road | | | |
| Rough Road | | | |
| Speed Bump | | | |
| Hard Braking | | | |
| Hard Accel | | | |
| Sharp Turn | | | |
| **Max Normal** | | | |
| **Controlled Impact (avg)** | | | |

**Recommended threshold:** max_normal + 0.5g margin

**Notes:**
- The default `IMPACT_THRESHOLD_G = 2.5` in the firmware is a **starting value
  only — the final threshold must be determined experimentally** and recorded in
  SETUP.md §19.8. Do not cite any threshold as validated until this table is filled.
- Phase 2 firmware stores a runtime threshold in NVS via `SETTHRESH <g>`
  (allowed range 0.5–12.0 g); this takes precedence over the compiled default on
  subsequent boots. Record the stored value and confirm with `STATUS`.
- The firmware performs its own offset calibration at every boot: **the device
  must be still, in its final mounting orientation, while `[CALIB]` runs**
  (otherwise the red-LED ERROR state or a shifted baseline will result).
- Repeat the calibration after re-mounting the sensor or changing the vehicle.

---

### 9.6 False Positive Reduction Strategies

```mermaid
flowchart LR
    A["Impact Detection"] --> B{"Threshold tuning"}
    B -->|Too low| C["False positives"]
    B -->|Too high| D["Missed impacts"]
    A --> E{"Persistence check"}
    E -->|N too low| F["Noise triggers"]
    E -->|N too high| G["Delayed detection"]
    A --> H{"Cooldown period"}
    H -->|Too short| I["Re-trigger"]
    H -->|Too long| J["Miss second impact"]
```

| Strategy | Description | Trade-off |
|----------|-------------|-----------|
| Threshold tuning | Set high enough to ignore bumps | Too high → missed impacts |
| Persistence check | Require N consecutive samples | N too high → delayed detection |
| Cooldown period | Ignore re-trigger for 3s | Misses second impact quickly |
| Directional check | Require dominant axis | Less effective for oblique impacts |
| Frequency analysis | Filter low-frequency road noise | More processing required |

---

### 9.7 Test Results Log

| Test # | Description | Result | Notes |
|--------|-------------|--------|-------|
| E1 | Visual inspection | ☐ | |
| E2 | Battery voltage | ☐ | |
| E12 | Battery divider midpoint | ☐ | |
| E13 | Button GPIO4 levels | ☐ | |
| E14 | VC-02 VCC 4.5–5.3 V / 100 nF at VCC–GND | ☐ | |
| E15 | VC-02 TX1/GND levels; 5 V I²C pins unconnected | ☐ | |
| T1 | Normal monitoring | ☐ | |
| T2 | Impact detection | ☐ | |
| P1–P9 | Phase 2 integrated tests | ☐ | See §9.4c |
| F1–F17 | Failure-mode tests | ☐ | See §9.4b |

**Document all test results for defense preparation.**

**Status: all rows above are `NOT TESTED`** (blank boxes = not executed, not a pass).

---

### 9.8 Phase 2 Testing

Phase 2 procedures are specified in:
- Module tests — §9.3 (push button, VC-02 voice module, battery monitor)
- Integrated tests P1–P9 — §9.4c
- Failure-mode tests F12–F17 — §9.4b

Summary checklist (all **NOT TESTED**):
- [ ] Push button cancellation during confirmation window (P1)
- [ ] Button debounce / bounce rejection (P2)
- [ ] VC-02 voice recognition cancellation (P3): EN/custom firmware, wake word + cancel keyword, 3.3 V USB-TTL shows `5A 01 00 00 5B`
- [ ] VC-02 absent/off fail-safe (P4 / F13)
- [ ] Battery voltage reading accuracy vs multimeter (P5)
- [ ] Low-battery warning below 3.60 V (P6)
- [ ] Serial config `SETPHONE` / `SETTHRESH` validation + NVS persistence (P7)
- [ ] Cancel then re-trigger after cooldown (P8)
- [ ] Cancel inputs ignored after timeout (P9)
- [ ] Combined operation: button cancel, voice cancel, timeout SMS in one session

---

### 9.9 Summary

1. Perform electrical tests first (E1–E15).
2. Module tests individually (including Phase 2 modules).
3. Integrated tests in sequence (T1–T12, P1–P9).
4. Calibrate threshold using real vehicle data (store with `SETTHRESH`).
5. Validate with extensive driving tests.
6. Document all results — no PASS without a real observation.
