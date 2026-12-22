# System Architecture

## IoT-Based Vehicle Impact Detection System

---

### 3.1 High-Level Overview

The system is an embedded IoT device that:
1. Monitors vehicle motion via MPU6050 accelerometer
2. Detects significant acceleration spikes (potential impact)
3. Enters a 15-second confirmation window (visual/audible alerts)
4. Accepts cancellation from a push button (GPIO4) or an **Ai-Thinker VC-02-Kit**
   offline voice module over UART1 (GPIO32 RX ← VC-02 TX1; GPIO33 TX optional;
   115200 8N1, 3.3 V logic, 5 V supply) during the window; if cancelled, returns
   to monitoring
5. If not cancelled, acquires GPS from SIM808
6. Formats and sends emergency SMS via SIM808
7. Stays in EMERGENCY state (red LED + periodic beeps); only a power cycle
   returns the device to monitoring

Phase 2 additions:
- Voice cancellation over UART1 using the VC-02-Kit: parses the 5-byte frame
  `5A <cmd> 00 00 <xor>`; cancel keyword = command ID `0x01`; frames outside the
  15 s window are ignored and flushed on window entry. Voice requires a
  microphone (the kit includes a microphone and speaker, plug-and-play); the
  `CN` listing needs English/custom firmware for English keywords.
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
        VOICE["AI-Thinker VC-02-Kit Voice Module<br/>UART1 115200, 3.3V logic"]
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

    MPU6050 -- "I²C 0x68" --> ESP32
    VOICE -- "UART1 TX1 → GPIO32<br/>115200 8N1" --> ESP32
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
    BOOST -- "5V >500mA" --> VOICE
```

---

### 3.3 Data Flow

```mermaid
flowchart LR
    A["Power ON"] -->    B["System Init (GPIO, ADC, I²C MPU6050, UART2 SIM808, UART1 VC-02, NVS)"]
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
    M --> N{"Cancelled?<br/>Button or VC-02 UART frame<br/>(5A 01 00 00 5B)"}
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

    CONFIRMATION_WINDOW --> MONITORING : cancelled (button or VC-02 voice)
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
    UART2["UART2 115200 bps"]
    UART1["UART1 115200 8N1 (remapped)"]
    ADC["ADC1_CH6"]

    I2C -- "SDA/SCL GPIO21/22" --> MPU6050["MPU6050 0x68"]
    UART1 -- "TX1 → GPIO32 RX<br/>GPIO33 TX optional (3.3V)" --> VOICE["AI-Thinker VC-02-Kit<br/>Voice Module (5V supply)"]
    UART2 -- "TXD/RXD GPIO16/17" --> SIM808["SIM808"]
    ESP32_GPIO -- "GPIO18" --> GREEN["Green LED"]
    ESP32_GPIO -- "GPIO19" --> RED["Red LED"]
    ESP32_GPIO -- "GPIO25" --> BUZZ["Buzzer"]
    ESP32_GPIO -- "GPIO4" --> BTN["Cancel Push Button"]
    ADC -- "GPIO34" --> DIV["Battery Divider"]
    ESP32_GPIO -- "USB Serial (UART0)" --> CONSOLE["Configuration Console"]
    PWR["Boost 5V rail (>500mA)"] -- "VCC pin 1/10 + 100nF" --> VOICE
```

**I²C addresses:** only the MPU6050 = `0x68` is on the I²C bus (GPIO21/22). The
VC-02 voice module is **UART only** in this design, so there is no I²C address
conflict. Check the MPU6050 breakout's onboard pull-ups; total pull-up must stay
≥ ~1.0 kΩ (add external 4.7 kΩ only if none are fitted).

**VC-02 voice link (UART1):** ESP32 UART1 is remapped to **GPIO32 (RX)** and
**GPIO33 (TX, optional)** at **115200 baud, 8N1**; VC-02 TX1 (pin 12, 3.3 V) →
ESP32 GPIO32; ESP32 GPIO33 → VC-02 RX1 (pin 13) is optional because the firmware
never transmits. VC-02-Kit is powered from the **5 V rail** (4.5–5.3 V, supply
capability >500 mA; measured ~56 mA standby, ~115 mA average / 232 mA max active
with mic/speaker) with 100 nF decoupling at VCC/GND; add a 100–470 µF bulk
capacitor if leads are long. Do **not** connect the kit's 5 V-level I²C pins
(`SDA_5V`/`SCL_5V`) to the ESP32. UART cannot be probed: an absent/off module
sends no frames and the push button remains the guaranteed cancel input.
Frame format: `5A <cmd> 00 00 <xor of first 4 bytes>`; factory wake word = `0x00`
(`5A 00 00 00 5A`); configured cancel keyword = command ID `0x01`
(`5A 01 00 00 5B`). The `CN` kit ships with Chinese factory firmware — flash
English/custom firmware via Ai-Thinker's voice platform and update tool.

**Serial console commands (USB, 115200 baud, newline-terminated):**

| Command | Effect |
|---------|--------|
| `HELP` | List commands |
| `STATUS` | Print state, threshold, masked phone, battery, voice UART config, GPS fix |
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
      Cancel Inputs : button continuous : VC-02 UART1 polled every 100 ms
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

    V["VC-02 Voice Module (UART1)"] --> V1{"Frames received?"}
    V1 -- "Valid frame 5A cmd 00 00 xor" --> V2["Cancel if cmd = 0x01<br/>during 15 s window only"]
    V1 -- "No module / no frames / bad checksum" --> V3["Ignore; button always works<br/>(non-fatal, no boot probe)"]
```

- MPU6050 or SIM808 failure at boot → ERROR state (red LED fast-blink).
- VC-02 voice module absent, powered off, or muted → no UART frames; non-fatal.
  There is no UART presence probe at boot; the push-button cancellation and all
  other functions continue. Invalid checksum/reserved-byte frames are discarded;
  stale frames received before the window are flushed when the window opens.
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
    BOOST --> VC02["VC-02-Kit VCC 5V<br/>>500mA + 100nF decoupling"]
    TP4056 -. "USB-C Charging" .-> SW
    SW --> CAP["1000µF 25V Capacitor<br/>(at SIM808 BAT+/BAT−)"]
```

The battery divider taps the switched rail (after SW1), so it draws no current
when the device is off. At a 4.2 V pack the divider midpoint is 2.1 V, safely
below the 3.3 V ADC limit; an RC filter (100 nF at GPIO34) buffers the
sample-and-hold. The ADC uses 12-bit resolution and 11 dB attenuation.

The VC-02-Kit is also fed from the boosted 5 V rail (after SW1, so it is off when
the main switch is off). At 5 V its datasheet-measured draw with mic/speaker is
~56 mA standby, ~115 mA average / 232 mA max active (0.6–0.7 mA hibernation,
but voice wake does not work from hibernation). The datasheet requires a supply
capable of **>500 mA**; keep DC-DC ripple ≤50 mV and place 100 nF at the kit's
VCC/GND. Budget this standby current in vehicle use — it is not a zero-power
load when the switch is left on.

---

### 3.9 Phase 2 Integrated Features

```mermaid
graph TB
    P1["Phase 1: Core"]
    P2A["Phase 2A: Push Button<br/>GPIO4 — IMPLEMENTED"]
    P2B["Phase 2B: VC-02 Voice (UART1)<br/>GPIO32 RX, frame 5A cmd 00 00 XOR — IMPLEMENTED"]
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
| Voice cancel | VC-02-Kit on UART1 GPIO32 RX (GPIO33 TX optional), 115200 8N1, 3.3 V logic, 5 V >500 mA supply; 5-byte frame `5A <cmd> 00 00 <xor>` polled every 100 ms; cancel ID `0x01` | `initVoiceModule()` / `flushVoiceInput()` / `readVoiceCommand()` → `handleConfirmationWindow()` → `cancelAlert()` | Implemented (firmware/design; flash EN/custom firmware for English keyword; hardware NOT TESTED) |
| Battery monitor | GPIO34 ADC1_CH6, 100k/100k divider, 1 s sample | `initBatteryMonitor()` / `updateBatteryMonitor()` | Implemented (firmware/design) |
| Runtime config | USB serial + ESP32 NVS (`Preferences`) | `pollSerialConsole()` | Implemented (firmware/design) |

**Cancellation rule:** either input during `STATE_CONFIRMATION_WINDOW` cancels
the alert: LEDs and buzzer turn off, green LED returns on, no SMS is sent, and a
fresh 3 s impact cooldown is applied. Inputs are ignored after the 15 s window
expires (during GPS/SMS/EMERGENCY). Both inputs are polled, so no ISR is used.
Stale VC-02 UART bytes are flushed on entry to the window so a command received
before the impact cannot cancel the alert; malformed frames (bad reserved bytes
or XOR checksum) are discarded with resynchronization on the next `0x5A`.

---

## Summary

- Clear state machine with 9 states
- Modular architecture (sensor, communication, peripheral modules)
- millis()-based state timing (blocking waits remain inside AT-command and beep
  helpers — see FIRMWARE.md §8.3)
- Configurable parameters in config.h plus NVS runtime settings
- Boot-time fault detection (MPU6050/self-test failure → ERROR); runtime SMS
  failures are logged and the alert sequence still completes
- Phase 2 features integrated: push button, VC-02 UART voice cancel, battery monitor, serial config
