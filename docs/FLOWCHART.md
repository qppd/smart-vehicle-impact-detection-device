# System Flowchart

## IoT-Based Vehicle Impact Detection System

---

### 5.1 Core System Flowchart (Phase 2 — Complete)

```mermaid
flowchart TD
    POWER["POWER ON"] --> INIT["🔧 SYSTEM INIT<br/>GPIO, ADC, I²C MPU6050, UART2 SIM808,<br/>UART1 VC-02, NVS config"]
    INIT --> VOICE_INIT["🔎 INIT VC-02 UART1 (GPIO32 RX / GPIO33 TX)<br/>115200 8N1 — no boot probe; button always active"]
    VOICE_INIT --> CHECK_MPU["📋 CHECK MPU6050"]
    CHECK_MPU -->|FAIL| ERROR["WARNING ERROR"]
    CHECK_MPU -->|OK| CALIB["📐 CALIBRATE BIAS<br/>(device still, final orientation)"]
    CALIB --> CHECK_SIM["📋 CHECK SIM808"]
    CHECK_SIM -->|FAIL| ERROR
    CHECK_SIM -->|OK| CHECK_GPS["📋 POWER GPS<br/>AT+CGNSPWR=1"]
    CHECK_GPS -->|FAIL| MONITOR_WARN["⚠ GPS power-on failed — continue"]
    MONITOR_WARN --> MONITOR
    CHECK_GPS -->|OK| MONITOR["🟢 NORMAL MONITORING<br/>GREEN LED ON"]

    MONITOR --> READ_MPU["📖 Read MPU6050 @100Hz"]
    READ_MPU --> COMPUTE["📐 Compute Magnitude<br/>√(x²+y²+z²)"]
    COMPUTE --> FILTER["🔇 Filter/Validate"]
    FILTER --> IMPACT{"IMPACT DETECTED?"}
    IMPACT -->|NO| MONITOR

    IMPACT -->|YES| RED_ON["🔴 RED LED ON"]
    RED_ON --> BUZZER_WARN["🔊 BUZZER WARNING"]
    BUZZER_WARN --> COUNTDOWN["15s CONFIRMATION WINDOW"]
    COUNTDOWN --> CANCEL_INPUTS{"CANCELLED?<br/>Push button OR VC-02 UART frame<br/>(5A 01 00 00 5B)"}
    CANCEL_INPUTS -->|YES| RESET["🔄 RESET TO MONITORING<br/>fresh 3 s cooldown, no SMS"]
    RESET --> MONITOR

    CANCEL_INPUTS -->|NO — 15 s timeout| GPS_START["📡 GET GPS LOCATION"]
    GPS_START --> GPS_POLL{"📍 GPS FIX?"}
    GPS_POLL -->|NO| GPS_UNAVAIL["📱 SMS: GPS unavailable (no fix)"]
    GPS_POLL -->|YES| FORMAT_SMS["FORMAT EMERGENCY SMS"]
    GPS_UNAVAIL --> FORMAT_SMS
    FORMAT_SMS --> SEND_SMS["📤 SEND SMS<br/>(skip if EMS number invalid)"]
    SEND_SMS --> EMERGENCY["🚨 EMERGENCY STATE<br/>RED LED + BUZZER PATTERN"]
    EMERGENCY -->|Power cycle| RESET
```

---

### 5.2 State Machine Diagram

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
    SMS_SENDING --> EMERGENCY : SMS sent / retries exhausted / no valid number
    EMERGENCY --> MONITORING : reset power cycle
    ERROR --> BOOT : reset
```

---

### 5.3 Impact Detection Sub-Flow

```mermaid
flowchart TD
    READ["📖 READ MPU6050<br/>(x, y, z @ 100Hz)"] --> MAG["📐 COMPUTE MAGNITUDE<br/>mag = √(x²+y²+z²)"]
    MAG --> GRAVITY["🔇 REMOVE GRAVITY<br/>dynamic = |mag − 1g|"]
    GRAVITY --> THRESH{"dynamic > runtime threshold?<br/>(default 2.5 g)"}
    THRESH -->|NO| MONITOR["Continue monitoring"]
    THRESH -->|YES| PERSIST["📊 PERSISTENCE COUNT++"]
    PERSIST --> COUNT{"COUNT >= 3?"}
    COUNT -->|NO| MONITOR
    COUNT -->|YES| DETECT["IMPACT DETECTED<br/>(last_impact = millis())"]
    DETECT --> COOLDOWN["COOLDOWN 3s"]
    COOLDOWN --> MONITOR
```

The threshold is stored in NVS (default 2.5 g) and can be changed at runtime with
`SETTHRESH <g>`; the calibrated value is recorded in TESTING.md §9.5.

---

### 5.4 GPS Acquisition Sub-Flow

```mermaid
flowchart TD
    GPS_ON["📡 GPS POWER ON<br/>AT+CGNSPWR=1"] --> WAIT["WAIT 2s"]
    WAIT --> POLL["📋 POLL GPS<br/>AT+CGNSINF"]
    POLL --> FIX{"📍 FIX AVAILABLE?<br/>(fix status = 1)"}
    FIX -->|NO| RETRY{"🔄 RETRY < 10?"}
    RETRY -->|YES| POLL
    RETRY -->|NO| NO_FIX["📱 SMS: GPS unavailable (no fix)"]
    FIX -->|YES| EXTRACT["📝 EXTRACT LAT/LON"]
    EXTRACT --> GPS_OK["PASS GPS FIX OK"]
```

---

### 5.5 SMS Sending Sub-Flow

```mermaid
flowchart TD
    CHECK_NUM{"✅ VALID EMS NUMBER?<br/>(+ and 8–15 digits)"}
    CHECK_NUM -->|NO| SKIP["LOG: SMS skipped<br/>no valid EMS number"]
    CHECK_NUM -->|YES| CMGF["📱 SET TEXT MODE<br/>AT+CMGF=1"]
    CMGF --> CMGS["📝 SET RECIPIENT<br/>AT+CMGS=+63..."]
    CMGS --> WAIT_PROMPT{"> PROMPT RECEIVED?"}
    WAIT_PROMPT -->|NO| RETRY_SEND["🔄 Retry"]
    WAIT_PROMPT -->|YES| SEND_MSG["FORMAT SMS SEND MESSAGE<br/>+ Ctrl+Z 0x1A"]
    SEND_MSG --> WAIT_OK{"WAIT +CMGS: RESPONSE"}
    WAIT_OK -->|SUCCESS| EMERGENCY["🚨 EMERGENCY STATE"]
    WAIT_OK -->|FAIL| RETRY_COUNT{"🔄 RETRY < 3?"}
    RETRY_COUNT -->|YES| CMGS
    RETRY_COUNT -->|NO| EMERGENCY
    SKIP --> EMERGENCY
```

---

### 5.6 Cancellation Sub-Flow (Phase 2 — Implemented)

```mermaid
flowchart TD
    CONFIRM["15s CONFIRMATION WINDOW<br/>RED LED flashing, buzzer chirping"] --> FLUSH["On window entry: flush stale UART RX bytes<br/>reset voice frame parser"]
    FLUSH --> BTN{"Push button pressed?<br/>GPIO4 stable LOW ≥ 50 ms"}
    BTN -->|YES| CANCEL["CANCELLED<br/>log reason, cooldown 3 s"]
    BTN -->|NO| VOICEP{"VC-02 UART1 byte available?<br/>polled every 100 ms"}
    VOICEP -->|NO| TIMEOUT{"15 s elapsed?"}
    VOICEP -->|YES| FRAME{"Valid 5-byte frame?<br/>5A cmd 00 00 XOR(first 4 bytes)"}
    FRAME -->|NO| TIMEOUT
    FRAME -->|YES| CMD{"cmd == cancel ID 0x01?"}
    CMD -->|YES| CANCEL
    CMD -->|NO| TIMEOUT
    TIMEOUT -->|NO| CONFIRM
    TIMEOUT -->|YES| GPS_ACQ["📡 GPS ACQUISITION"]
    CANCEL --> MONITOR["🟢 RESET TO MONITORING<br/>RED LED OFF, BUZZER OFF, GREEN LED ON<br/>NO SMS"]
```

Invalid-checksum frames and commands other than `0x01` (including wake-word ID
`0x00`) are discarded, and the parser resynchronizes on the next `0x5A` start
byte. An absent, powered-off, or muted VC-02 simply never produces bytes, so the
button remains the guaranteed cancel input.

---

### 5.7 Timing Diagram

```mermaid
timeline
    title Impact Detection Timeline (Phase 2)
    section Impact Detected
      RED LED ON : 0s
      BUZZER WARNING : 0s - 15s
      COUNTDOWN : 15s (button / VC-02 voice can cancel)
    section Cancelled
      RESET : any time before 15s
      MONITORING : green LED ON, no SMS
    section Not Cancelled
      GPS ALREADY ON (powered at boot) : 15s
      POLL GPS : 15s - 45s max
    section SMS Sending
      SEND SMS : 45s+
      EMERGENCY STATE : ongoing
```

---

### 5.8 Battery Monitor & Configuration Sub-Flow

```mermaid
flowchart TD
    LOOP["Main loop housekeeping"] --> BAT["Every 1 s: average 8 ADC samples<br/>battery = ADC_mV × 2 / 1000"]
    BAT --> LOW{"battery < 3.60 V?"}
    LOW -->|NO| DONE["Continue"]
    LOW -->|YES| WARN{"Last warning ≥ 60 s ago?"}
    WARN -->|YES| LOG["[BAT] LOW BATTERY log"]
    WARN -->|NO| DONE
    LOG --> DONE

    LOOP --> SERIAL["Read USB serial characters"]
    SERIAL --> LINE{"Newline received?"}
    LINE -->|NO| DONE
    LINE -->|YES| CMD{"HELP / STATUS /<br/>SETPHONE / CLEARPHONE / SETTHRESH"}
    CMD --> APPLY["Validate → apply → save NVS"]
    APPLY --> DONE
```

---

## Summary

- Clear state machine with 9 states
- Modular architecture (sensor, communication, peripheral modules)
- millis()-based state timing (blocking waits only in AT/beep helpers)
- Configurable parameters in config.h plus NVS runtime settings
- Fault tolerance for sensor/communication failures; VC-02 voice module optional/fail-safe (UART cannot be probed; no frames = voice inactive, button still works)
- Phase 2 cancellation, battery monitoring, and serial configuration flows integrated
