# System Architecture
## IoT-Based Vehicle Impact Detection System

---

### 3.1 High-Level Overview

The system is an embedded IoT device that:
1. Monitors vehicle motion via MPU6050 accelerometer
2. Detects significant acceleration spikes (potential impact)
3. Enters a 15-second confirmation window (visual/audible alerts)
4. Accepts cancellation from a push button (GPIO4) or an I²C voice recognition
   module (address 0x30) during the window; if cancelled, returns to monitoring
5. If not cancelled, acquires GPS from SIM808
6. Formats and sends emergency SMS via SIM808
7. Stays in EMERGENCY state (red LED + periodic beeps); only a power cycle
   returns the device to monitoring

Phase 2 additions:
- Battery voltage monitoring on GPIO34 (100 kΩ / 100 kΩ divider, 100 nF filter,
  1 s sampling, low-battery warning below 3.60 V)
- Runtime configuration over the USB serial console (`HELP`, `STATUS`,
  `SETPHONE`, `CLEARPHONE`, `SETTHRESH`) persisted in ESP32 NVS

All processing occurs on the ESP32. No external server/cloud required.

---

### 3.2 System Block Diagram

```mermaid
graph TB
    subgraph SENSOR["SENSOR"]
        MPU6050["MPU6050 Accelerometer"]
        BATMON["Battery Divider → GPIO34"]
    end

    subgraph INPUTS["PHASE 2 INPUTS"]
        BTN["Cancel Push Button GPIO4"]
        VOICE["I2C Voice Module 0x30"]
    end

    subgraph MCU["MCU"]
        ESP32["ESP32 38-pin Development Board with Terminal Block"]
    end

    subgraph COMM["COMMUNICATION"]
        SIM808["SIM808 GSM/GPS Module"]
        CONSOLE["USB Serial Console"]
    end

    subgraph PERIPH["PERIPHERALS"]
        GREEN["Green LED"]
        RED["Red LED"]
        BUZZ["Buzzer"]
    end

    subgraph POWER["POWER"]
        BAT["Li-Po Pack 1S2P"]
        BOOST["Boost Converter 3.7V→5V"]
        TP4056["TP4056 Charger"]
    end

    MPU6050 -- "I²C" --> ESP32
    VOICE -- "I²C" --> ESP32
    BTN -- "GPIO4" --> ESP32
    BATMON -- "ADC" --> ESP32
    ESP32 -- "UART2" --> SIM808
    ESP32 -- "USB" --> CONSOLE
    SIM808 -- "GSM SMS" --> PHONE["Recipient phone"]
    ESP32 --> GREEN
    ESP32 --> RED
    ESP32 --> BUZZ
    BAT --> BOOST
    BAT --> TP4056
    BAT --> SIM808
    BAT --> BATMON
    BOOST --> ESP32
```

---

### 3.3 Data Flow

```mermaid
flowchart LR
    A["Power ON"] -->    B["System Init (GPIO, ADC, I²C, UART, NVS)"]
    B --> C["MPU6050 Init"]
    C --> D["SIM808 Init"]
    D --> E["GPS Power On (AT+CGNSPWR=1)"]
    E --> F["Main Loop"]
    F --> G["Read MPU6050"]
    G --> H["Compute Magnitude"]
    H --> I["Filter/Validate"]
    I --> J{"Impact Detected?"}
    J -- "NO" --> F
    J -- "YES" --> K["Red LED ON"]
    K --> L["Buzzer Warning"]
    L --> M["15s Countdown"]
    M --> N{"Cancelled?<br/>Button or Voice"}
    N -- "YES" --> F
    N -- "NO" --> O["GPS Acquisition"]
    O --> P{"GPS Fix?"}
    P -- "NO" --> Q["SMS: GPS Unavailable"]
    P -- "YES" --> R["Format SMS"]
    Q --> R
    R --> S["Send SMS"]
    S --> T["Emergency State"]
    T --> U["Reset?"]
    U -- "YES" --> F
    U -- "NO" --> T
    F -. "Every 1 s: battery ADC" .-> BATLOG["Low-battery warning log"]
    F -. "USB serial commands" .-> CFG["NVS config"]
```

---

### 3.4 State Machine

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
    SMS_SENDING --> EMERGENCY : SMS sent / retries exhausted / number invalid
    EMERGENCY --> MONITORING : reset power cycle
    ERROR --> BOOT : reset
```

---

### 3.5 Communication Interfaces

```mermaid
graph TB
    ESP32_GPIO["ESP32 GPIO"]
    I2C["I²C Bus 400 kHz"]
    UART["UART2 115200 bps"]
    ADC["ADC1_CH6"]

    I2C -- "SDA/SCL GPIO21/22" --> MPU6050["MPU6050 0x68"]
    I2C -- "SDA/SCL GPIO21/22" --> VOICE["Voice Module 0x30"]
    UART -- "TXD/RXD GPIO16/17" --> SIM808["SIM808"]
    ESP32_GPIO -- "GPIO18" --> GREEN["Green LED"]
    ESP32_GPIO -- "GPIO19" --> RED["Red LED"]
    ESP32_GPIO -- "GPIO25" --> BUZZ["Buzzer"]
    ESP32_GPIO -- "GPIO4" --> BTN["Cancel Push Button"]
    ADC -- "GPIO34" --> DIV["Battery Divider"]
    ESP32_GPIO -- "USB Serial (UART0)" --> CONSOLE["Configuration Console"]
```

**I²C addresses:** MPU6050 = 0x68, voice module = 0x30 (no conflict). Both share
GPIO21/22; pull-up total must stay ≥ ~1.0 kΩ (check onboard pull-ups on both
breakouts before adding external 4.7 kΩ resistors).

**Serial console commands (USB, 115200 baud, newline-terminated):**

| Command | Effect |
|---------|--------|
| `HELP` | List commands |
| `STATUS` | Print state, threshold, masked phone, battery, voice presence, GPS fix |
| `SETPHONE +63XXXXXXXXXX` | Validate (`+` + 8–15 digits), apply, save to NVS |
| `CLEARPHONE` | Remove saved number |
| `SETTHRESH <g>` | Set impact threshold 0.5–12.0 g, save to NVS |

---

### 3.6 Timing Characteristics

```mermaid
timeline
    title System Timing Overview
    section Normal Monitoring
      MPU6050 Read : 10ms interval : 100 Hz sampling
      Battery ADC Sample : 1s interval : 8-sample average
      Button Debounce : 50 ms : active-low event
    section Impact Detected
      Countdown : 15 seconds : 500ms flash interval
      Cancel Inputs : continuous button : voice polled every 100 ms
      GPS Acquisition : 30 seconds max : poll every 2s
      SMS Sending : 10s timeout : retry 3 times
    section Emergency
      Beep Pattern : 5s interval : long-short-long
      Battery Warning : 60s repeat : below 3.60 V
```

---

### 3.7 Fault Tolerance

```mermaid
graph LR
    A["Sensor/Module"] --> B{"Response?"}
    B -- "OK" --> C["Continue"]
    B -- "FAIL" --> D["ERROR State"]
    D --> E["Fast Blink LED"]
    E --> F["Reset?"]
    F -- "YES" --> A
    F -- "NO" --> G["Await User"]

    V["Voice Module"] --> V1{"Probe at boot"}
    V1 -- "Present" --> V2["Enable voice cancel"]
    V1 -- "Absent" --> V3["Log warning; button still works"]
```

- MPU6050 or SIM808 failure at boot → ERROR state (red LED fast-blink).
- Voice module absent at boot → non-fatal warning; push-button cancellation and
  all other functions continue.
- No valid EMS number configured → SMS step logs and skips sending, then still
  enters EMERGENCY.
- Low battery (below 3.60 V) → serial warning repeated at most every 60 s; no
  brownout protection is claimed (the XL6009E1/SIM808 operating floor is ~3.6 V).

---

### 3.8 Power Management

```mermaid
graph TB
    BAT["Li-Po Pack 1S2P"] --> SW["Main Switch"]
    SW --> TP4056["TP4056 B+"]
    SW --> SIM808["SIM808 BAT+"]
    SW --> DIV["100k/100k Divider + 100nF"]
    DIV --> ADC["ESP32 GPIO34 ADC"]
    TP4056 --> BOOST["Boost Converter<br/>(from OUT±)"]
    BOOST --> ESP32["ESP32 VIN 5V"]
    TP4056 -. "USB-C Charging" .-> SW
    BAT --> CAP["1000µF 25V Capacitor<br/>(at SIM808)"]
    CAP --> SIM808
```

The battery divider taps the switched rail (after SW1), so it draws no current
when the device is off. At a 4.2 V pack the divider midpoint is 2.1 V, safely
below the 3.3 V ADC limit; an RC filter (100 nF at GPIO34) buffers the
sample-and-hold. The ADC uses 12-bit resolution and 11 dB attenuation.

---

### 3.9 Phase 2 Integrated Features

```mermaid
graph TB
    P1["Phase 1: Core"]
    P2A["Phase 2A: Push Button<br/>GPIO4 — IMPLEMENTED"]
    P2B["Phase 2B: Voice Recognition<br/>I2C 0x30 — IMPLEMENTED"]
    P2C["Phase 2C: Battery Monitor<br/>GPIO34 — IMPLEMENTED"]
    P2D["Phase 2D: Runtime Config<br/>USB serial + NVS — IMPLEMENTED"]

    P1 --> P2A
    P1 --> P2B
    P1 --> P2C
    P1 --> P2D
```

| Feature | Interface | Integration Point | Status |
|---------|-----------|-------------------|--------|
| Push-button cancel | GPIO4, internal pull-up, active LOW, 50 ms debounce | `handleConfirmationWindow()` → `cancelAlert()` | Implemented (firmware/design) |
| Voice cancel | I²C 0x30, result register read every 100 ms | `handleConfirmationWindow()` → `cancelAlert()` | Implemented (generic adapter; verify module register map) |
| Battery monitor | GPIO34 ADC1_CH6, 100k/100k divider, 1 s sample | `initBatteryMonitor()` / `updateBatteryMonitor()` | Implemented (firmware/design) |
| Runtime config | USB serial + ESP32 NVS (`Preferences`) | `pollSerialConsole()` | Implemented (firmware/design) |

**Cancellation rule:** either input during `STATE_CONFIRMATION_WINDOW` cancels
the alert: LEDs and buzzer turn off, green LED returns on, no SMS is sent, and a
fresh 3 s impact cooldown is applied. Inputs are ignored after the 15 s window
expires (during GPS/SMS/EMERGENCY). Both inputs are polled, so no ISR is used.

---

## Summary

- Clear state machine with 9 states
- Modular architecture (sensor, communication, peripheral modules)
- millis()-based state timing (blocking waits remain inside AT-command and beep
  helpers — see FIRMWARE.md §8.3)
- Configurable parameters in config.h plus NVS runtime settings
- Boot-time fault detection (MPU6050/self-test failure → ERROR); runtime SMS
  failures are logged and the alert sequence still completes
- Phase 2 features integrated: push button, voice cancel, battery monitor, serial config
