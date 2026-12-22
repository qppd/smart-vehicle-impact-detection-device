# Software Stack & Firmware Architecture
## IoT-Based Vehicle Impact Detection System

---

### 7.1 Firmware Overview

Complete ESP32 firmware **v2.0 — Phase 2** (impact detection → countdown with
push-button/voice cancellation → GPS → SMS, plus battery monitoring and runtime
serial configuration). Written as a **single file** (see FIRMWARE.md §8.1) with
logically separated sections so it can be split into modules later. The exact
code compiles cleanly with PlatformIO (see `VALIDATION-REPORT.md`); hardware
tests remain NOT TESTED.

---

### 7.2 Firmware Architecture

> **Logical structure only** — the firmware deliverable is one `.ino`/`.cpp` file
> (FIRMWARE.md §8.1). The diagram shows how the code is organized inside it.

```mermaid
graph TB
    MAIN["main.cpp<br/>setup() / loop()"]
    SM["state_machine"]
    SENSOR["sensor code<br/>MPU6050"]
    IMPACT["impact_detector"]
    COMM["communication code<br/>SIM808"]
    PERIPH["peripherals<br/>LEDs + Buzzer"]
    CANCEL["Phase 2 inputs<br/>button + voice module"]
    BAT["Phase 2 battery monitor<br/>GPIO34 ADC"]
    CFG["Phase 2 config<br/>USB serial + NVS"]
    CONFIG["configuration<br/>(#define block)"]

    MAIN --> SM
    MAIN --> SENSOR
    MAIN --> IMPACT
    MAIN --> COMM
    MAIN --> PERIPH
    MAIN --> CANCEL
    MAIN --> BAT
    MAIN --> CFG
    SM --> CANCEL
    SM --> CONFIG
    SENSOR --> CONFIG
    IMPACT --> CONFIG
    COMM --> CONFIG
    PERIPH --> CONFIG
    CFG --> CONFIG
```

---

### 7.3 State Machine

```mermaid
stateDiagram-v2
    [*] --> BOOT
    BOOT --> SELF_TEST : init OK
    BOOT --> ERROR : init FAIL

    SELF_TEST --> MONITORING : sensors OK
    SELF_TEST --> ERROR : sensor FAIL

    MONITORING --> IMPACT_DETECTED : impact detected
    IMPACT_DETECTED --> CONFIRMATION_WINDOW : start countdown

    CONFIRMATION_WINDOW --> MONITORING : cancelled (button or voice)
    CONFIRMATION_WINDOW --> GPS_ACQUISITION : timeout 15s

    GPS_ACQUISITION --> SMS_SENDING : fix acquired or timeout
    SMS_SENDING --> EMERGENCY : SMS sent / retries exhausted / no valid number
    EMERGENCY --> MONITORING : reset power cycle
    ERROR --> BOOT : reset
```

---

### 7.4 Software Stack

```mermaid
graph TB
    MCU["ESP32<br/>Xtensa dual-core 240MHz"]
    I2C["Wire.h 400kHz"]
    UART["HardwareSerial UART2<br/>115200 bps"]
    GPIO["digitalWrite/read"]
    ADC["analogReadMilliVolts<br/>ADC1_CH6 GPIO34"]
    TIMING["millis()<br/>Non-blocking"]
    POWER["Boost 3.7V→5V<br/>TP4056"]
    SMS["AT Commands<br/>Text mode"]
    GPS["AT+CGNSINF<br/>NMEA"]
    NVS["Preferences<br/>ESP32 NVS"]
    CONSOLE["USB Serial Console<br/>115200 bps"]

    MCU --> I2C
    MCU --> UART
    MCU --> GPIO
    MCU --> ADC
    MCU --> TIMING
    MCU --> POWER
    MCU --> SMS
    MCU --> GPS
    MCU --> NVS
    MCU --> CONSOLE
```

| Layer | Technology | Notes |
|-------|-----------|-------|
| MCU | ESP32 38-pin Development Board with Terminal Block (Xtensa dual-core, 240 MHz) | FPU available |
| I²C | Wire.h (400 kHz) | MPU6050 0x68 + voice module 0x30 on GPIO21/22 |
| UART | HardwareSerial (UART2, GPIO16/17) | SIM808 at 115200 bps |
| GPIO | digitalWrite/read | LEDs, buzzer, cancel button (GPIO4) |
| ADC | analogReadMilliVolts | Battery divider on GPIO34 (ADC1_CH6) |
| Timing | millis() | Non-blocking |
| Power | Boost 3.7V→5.0V, TP4056 charger | See SYSTEM-ARCHITECTURE |
| SMS | SIM808 AT commands (text mode) | AT+CMGF=1, AT+CMGS |
| GPS | SIM808 AT+CGNSINF | NMEA or parsed response |
| NVS | Preferences (`vidcfg`) | Persists `phone` and `thresh` |
| Console | USB Serial (UART0) | `HELP`, `STATUS`, `SETPHONE`, `CLEARPHONE`, `SETTHRESH` |

---

### 7.5 Configuration (config.h)

```cpp
// GPIO Assignments — VERIFY WITH YOUR BOARD!
#define PIN_MPU6050_SDA       21
#define PIN_MPU6050_SCL       22
#define PIN_SIM808_RXD        16   // ESP32 UART2 RX
#define PIN_SIM808_TXD        17   // ESP32 UART2 TX
#define PIN_GREEN_LED         18
#define PIN_RED_LED           19
#define PIN_BUZZER            25

// Phase 2 — push button, voice module, battery monitor
#define PIN_CANCEL_BUTTON     4     // momentary push button to GND (internal pull-up)
#define BUTTON_DEBOUNCE_MS    50
#define VOICE_I2C_ADDR        0x30  // 7-bit I2C address of voice recognition module
#define VOICE_REG_RESULT      0x00  // register returning recognized command ID
#define VOICE_CMD_CANCEL      0x01  // command ID configured for cancel keyword
#define VOICE_POLL_MS         100
#define PIN_BATTERY_ADC       34    // ADC1_CH6, input-only
#define BATTERY_DIVIDER_RATIO 2.0f  // 100k/100k divider
#define BATTERY_WARN_MV       3600  // recharge threshold (XL6009 min input ~3.6 V)
#define BATTERY_SAMPLE_MS     1000
#define BATTERY_WARN_INTERVAL_MS 60000

// MPU6050 Settings
#define MPU6050_ADDR          0x68
#define MPU6050_ACCEL_FS      3    // ±16g
#define MPU6050_ACCEL_LSB_G   2048.0
#define MPU6050_SAMPLE_MS     10   // 100 Hz

// Impact Detection
#define IMPACT_THRESHOLD_G      2.5f   // Default; override with SETTHRESH (NVS)
#define IMPACT_THRESHOLD_MIN_G  0.5f
#define IMPACT_THRESHOLD_MAX_G  12.0f
#define IMPACT_PERSISTENCE      3      // Consecutive samples
#define IMPACT_COOLDOWN_MS      3000   // ms

// System Timing
#define CONFIRMATION_WINDOW_MS  15000  // 15 seconds
#define GPS_TIMEOUT_MS          30000  // 30 seconds
#define SMS_TIMEOUT_MS          10000  // 10 seconds
#define SMS_RETRY_COUNT         3

// Emergency SMS
#define EMS_PHONE_NUMBER      ""       // Optional compiled-in default; use SETPHONE
#define SMS_MAX_LENGTH        160

// LED/Buzzer
#define BUZZER_ACTIVE_HIGH    true
#define LED_ACTIVE_HIGH       true
```

---

### 7.6 Sensor Module (MPU6050)

**Functions:**
- `initMPU6050()` — Wake sensor, set ±16g FSR, 100 Hz sample rate, verify WHO_AM_I = 0x68
- `readMPU6050()` — Read x/y/z acceleration (16-bit → float g)
- `calibrateBias()` — Averages 100 stationary readings (device level, in its
  final mounting orientation) and stores **sensor offsets only**: measured mean
  minus the expected 1 g on Z, so gravity is preserved and the magnitude at rest
  reads ~1.0 g

**Impact Detection:**
```cpp
bool detectImpact() {
  if (millis() - lastImpactTime < IMPACT_COOLDOWN_MS) {
    impactConsecutiveCount = 0;
    return false;
  }
  
  // dynamicMagnitude = |√(x²+y²+z²) − 1 g|, computed in readMPU6050()
  float dynamicMag = accelData.dynamicMagnitude;
  
  if (dynamicMag > impactThresholdG) {   // runtime threshold (NVS, default 2.5 g)
    impactConsecutiveCount++;
    if (impactConsecutiveCount >= IMPACT_PERSISTENCE) {
      lastImpactTime = millis();
      impactConsecutiveCount = 0;
      return true;
    }
  } else {
    impactConsecutiveCount = 0;
  }
  return false;
}
```

---

### 7.7 Communication Module (SIM808)

**AT Command Sequence:**
1. `AT` → OK (basic test)
2. `ATE0` → OK (disable echo)
3. `AT+CPIN?` → +CPIN: READY
4. `AT+CREG?` → registered
5. `AT+CMGF=1` → OK (text mode SMS)
6. `AT+CGNSPWR=1` → OK (GPS on)
7. `AT+CGNSINF` → parse latitude/longitude

**SMS Sending:**
```
AT+CMGF=1
AT+CMGS="+63XXXXXXXXXX"
> EMERGENCY ALERT...
[Ctrl+Z]
+CMGS: <ref>
OK
```

---

### 7.8 MPU6050 Guide

See full guide in original documentation set:
- Accelerometer fundamentals (±2g/±4g/±8g/±16g)
- Gravity component removal
- Dynamic magnitude: |√(x² + y² + z²) − 1g|
- Threshold with persistence check (3 samples)
- Cooldown period (3s)
- Calibration procedure (scenario table in TESTING.md §9.5)
- False positive reduction strategies

---

### 7.9 SIM808 GPS Guide

**GPS Initialization:**
```
AT+CGNSPWR=1          // Enable GPS power
AT+CGNSSEQ="RMC"      // Set NMEA output (optional)
// Wait for fix (firmware polls every 2s)
AT+CGNSINF            // Get GPS info
```

**Parsing AT+CGNSINF:**
```
+CGNSINF: <run_status>,<fix_status>,<utc>,<lat>,<lon>,<alt>,<speed>,<course>,<fix_mode>,...
```
- fix_status = 1 → valid fix
- lat/long in DD.dddddd format

**Timeout:** firmware allows 30 s total, polling every 2 s (up to 10 polls).
Manufacturer-typical TTFF: ~30 s cold start, ~1 s hot start (**UNVERIFIED for
this build**) — the GPS is powered at boot so fixes are normally warm by alert time.

**No-fix handling:** Send SMS containing "GPS unavailable (no fix)".

---

### 7.10 SIM808 SMS Guide

**Prerequisites:**
- SIM registered (AT+CPIN? = READY)
- Network registered (AT+CREG? = 0,1 or 0,5)
- Signal strength (AT+CSQ) > 10
- Valid EMS number configured (`SETPHONE +63...` saved in NVS, or compiled-in
  `EMS_PHONE_NUMBER`); if not, firmware logs and skips SMS but still enters EMERGENCY

**Configuration:**
- Text mode: AT+CMGF=1
- GSM charset: AT+CSCS="GSM"
- Recipient configurable via serial console `SETPHONE` (stored in NVS) or
  `EMS_PHONE_NUMBER` default; **not hard-coded in public docs**
- Phone printed masked in logs/status (`+63******1234`)

**Message Format:**
```
EMERGENCY ALERT: possible vehicle impact.
Lat: <lat>, Lon: <lon>
https://maps.google.com/?q=<lat>,<lon>
```
(≤160 characters — sent as a single SMS; the maps link is never truncated)

**GPS Unavailable:**
```
EMERGENCY ALERT: possible vehicle impact.
Location: GPS unavailable (no fix)
Please check the vehicle/occupant.
```

**Retry:** 3 attempts, 2 s delay between retries (matches firmware).

---

### 7.11 Peripherals

```mermaid
graph LR
    GREEN["🟢 Green LED<br/>GPIO18"] --> MONITOR["MONITORING"]
    RED["🔴 Red LED<br/>GPIO19"] --> IMPACT["IMPACT/EMERGENCY"]
    BUZZ["🔊 Buzzer<br/>GPIO25"] --> PATTERN["Patterns"]

    PATTERN --> P1["Pattern 1<br/>Impact warning"]
    PATTERN --> P2["Pattern 2<br/>Confirmation"]
    PATTERN --> P3["Pattern 3<br/>Emergency"]
```

| Peripheral | GPIO | Behavior |
|------------|------|----------|
| Green LED | GPIO18 | ON = MONITORING |
| Red LED | GPIO19 | ON = IMPACT/EMERGENCY |
| Buzzer | GPIO25 | Active HIGH; patterns: 1=warning, 2=confirm, 3=emergency |

**Buzzer Patterns:**
- Pattern 1 (impact warning): Single 100ms beep
- Pattern 2 (reserved — the confirmation window uses an inline 50 ms chirp once per second with a 500 ms LED flash)
- Pattern 3 (emergency): Long-short-long (300-100-300ms), repeated every 5 s

---

### 7.12 Timing Design

- State-machine timing is `millis()`-based (countdown, GPS/SMS timeouts, LED flash)
- Blocking `delay()` still exists inside beep patterns, AT-command waits, and the
  2 s SMS retry pause (documented, acceptable for this prototype)
- Sensor read every 10ms (100 Hz) with hardware DLPF (≈92 Hz) filtering
- SIM808 sub-states with 2 s GPS polling interval
- Countdown logged once per second (`[CONFIRM] n s remaining`)
- Phase 2: button polled every loop with 50 ms debounce; voice module polled
  every 100 ms during the confirmation window; battery sampled every 1 s
  (8-sample average); serial console polled every loop

---

### 7.13 Phase 2 Modules (Implemented in v2.0)

```mermaid
graph TB
    PHASE1["Phase 1 Core"]
    BTN["Push Button<br/>GPIO4 — 50 ms debounce"]
    VOICE["Voice Module<br/>I²C 0x30 — 100 ms poll"]
    ADC["Battery Monitor<br/>ADC GPIO34 — 1 s"]
    CFG["Runtime Config<br/>USB serial + NVS"]

    PHASE1 --> BTN
    PHASE1 --> VOICE
    PHASE1 --> ADC
    PHASE1 --> CFG
```

| Feature | GPIO / Bus | Interface | Integration Point | Status |
|---------|------------|-----------|-------------------|--------|
| Push button | GPIO4 | Input (internal pull-up, active LOW, 50 ms debounce) | CONFIRMATION_WINDOW handler → `cancelAlert()` | Implemented (firmware/design) |
| Voice module | I²C (addr 0x30) | I²C result-register read every 100 ms | CONFIRMATION_WINDOW handler → `cancelAlert()` | Implemented (generic adapter — verify module protocol) |
| Battery monitor | ADC (GPIO34/ADC1_CH6) | 100k/100k divider + 100 nF, 12-bit 11 dB, 1 s sample | `initBatteryMonitor()` / `updateBatteryMonitor()` | Implemented (firmware/design) |
| Runtime config | USB Serial + NVS | Line-based console commands | `pollSerialConsole()` / `loadConfig()` | Implemented (firmware/design) |

#### Push-button cancellation (code excerpt)
```cpp
bool buttonPressedEvent() {
  static bool lastRaw = false;      // true = pressed (LOW)
  static bool stable = false;
  static unsigned long lastChange = 0;

  bool raw = (digitalRead(PIN_CANCEL_BUTTON) == LOW);
  unsigned long now = millis();

  if (raw != lastRaw) { lastRaw = raw; lastChange = now; }
  if (now - lastChange >= BUTTON_DEBOUNCE_MS && raw != stable) {
    stable = raw;
    if (stable) return true;        // one event per press
  }
  return false;
}
```

#### Voice module adapter (code excerpt)
```cpp
bool probeVoiceModule() {
  Wire.beginTransmission(VOICE_I2C_ADDR);
  return (Wire.endTransmission() == 0);
}

uint8_t readVoiceCommand() {
  Wire.beginTransmission(VOICE_I2C_ADDR);
  Wire.write(VOICE_REG_RESULT);
  if (Wire.endTransmission(false) != 0) return 0;
  if (Wire.requestFrom((uint8_t)VOICE_I2C_ADDR, (uint8_t)1) != 1) return 0;
  if (!Wire.available()) return 0;
  return (uint8_t)Wire.read();
}
```
Probed once at boot; absent module logs a warning and disables only voice
cancellation. During the confirmation window it is polled every 100 ms; a read
equal to `VOICE_CMD_CANCEL` cancels.

#### Battery monitor (code excerpt)
```cpp
void sampleBatteryVoltage() {
  uint32_t sumMv = 0;
  for (int i = 0; i < 8; i++) {
    sumMv += analogReadMilliVolts(PIN_BATTERY_ADC);
  }
  batteryVoltage = ((float)sumMv / 8.0f) * BATTERY_DIVIDER_RATIO / 1000.0f;
}
```
Low-battery log below `BATTERY_WARN_MV` (3600 mV), at most once per 60 s.
Initial voltage is logged at boot (`[BAT] Pack voltage: x.xx V`).

#### Runtime serial console (code excerpt)
```
HELP
STATUS
SETPHONE +63XXXXXXXXXX
CLEARPHONE
SETTHRESH 2.5
```
Phone validation: leading `+`, 8–15 digits (length 9–16). Threshold validation:
0.5–12.0 g. Values persist in NVS namespace `vidcfg` (`phone`, `thresh`) using
`Preferences`. Phone is masked in all serial output.

---

### 7.14 Build Instructions

**Arduino IDE:**
1. Install ESP32 board package (Espressif)
2. Select "ESP32 Dev Module"
3. Set upload speed 921600
4. Compile and upload
5. No third-party libraries required (Wire and Preferences are core libraries)

**PlatformIO:**
```ini
[env:esp32dev]
platform = espressif32
board = esp32dev
framework = arduino
monitor_speed = 115200
```

**Before upload:**
- Set `EMS_PHONE_NUMBER` default in config.h if desired, or configure at runtime
  with `SETPHONE +63XXXXXXXXXX` (recommended; saved in NVS)
- Verify GPIO assignments match your board
- Verify voice module address/register map matches `VOICE_*` defines
- Set serial monitor line ending to Newline to send console commands

---

### 7.15 Troubleshooting Software

| Symptom | Check |
|---------|-------|
| MPU6050 WHO_AM_I ≠ 0x68 | I²C wiring, pull-ups, address |
| SIM808 AT no response | UART baud, VMCU level, power |
| GPS no fix | Antenna, sky view, CGNSPWR=1 |
| SMS not sent | Network, SIM balance, CMGF=1, valid number via `SETPHONE` |
| Impact not detected | Threshold too high, recalibrate, check `[CFG] Impact threshold` |
| False positives | Threshold too low, increase persistence or `SETTHRESH` higher |
| System hangs | Blocking delay, WDT reset |
| Buzzer silent | Active vs passive, wiring |
| Button does not cancel | GPIO4 wiring to GND, active LOW, press ≥ 50 ms, check serial `[CONFIRMATION]` log |
| Voice never cancels | Boot log `[BOOT] Voice module ...`; address 0x30, power, shared I²C bus, register/keyword ID |
| Voice module missing at boot | Expected fail-safe: warning logged, button still works; check wiring then reset |
| Battery voltage reads 0/wrong | Divider tap after SW1, GPIO34, R1/R2 100 kΩ, 100 nF, switch ON, compare with multimeter |
| Serial commands ignored | 115200 baud, Newline line ending, command spelling (`HELP`) |
| Saved config not persisting | NVS/flash error in `[CFG]` log, flash erase disabled, NVS partition present |

---

### 7.16 Summary

- Clear state machine with 9 states
- Modular architecture (sensor, communication, peripheral modules)
- millis()-based state timing (blocking waits remain in AT/beep helpers)
- Configurable parameters in config.h plus NVS runtime settings
- Boot-time fault detection → ERROR state; runtime SMS failures are logged
- Phase 2 modules implemented: push button, voice cancellation, battery monitor, serial config
- Firmware v2.0 compile-verified (PlatformIO); hardware tests NOT TESTED
