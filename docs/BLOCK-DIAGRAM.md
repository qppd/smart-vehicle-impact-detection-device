# Block Diagrams
## IoT-Based Vehicle Impact Detection System

---

### 4.1 System Block Diagram (Top-Level)

```mermaid
graph TB
    subgraph SENSOR["SENSOR"]
        MPU6050["MPU6050<br/>Accelerometer + Gyroscope"]
        BATMON["Battery Monitor<br/>100k/100k Divider → GPIO34"]
    end

    subgraph MCU["MCU"]
        ESP32["ESP32 38-pin Development Board with Terminal Block<br/>Main MCU"]
    end

    subgraph INPUTS["PHASE 2 INPUTS"]
        BTN["Cancel Push Button<br/>GPIO4"]
        VOICE["I2C Voice Module<br/>0x30"]
    end

    subgraph COMM["COMMUNICATION"]
        SIM808["SIM808 Module<br/>GSM + GPS"]
        USB["USB Serial Console<br/>115200 baud"]
    end

    subgraph PERIPH["PERIPHERALS"]
        GREEN["🟢 Green LED"]
        RED["🔴 Red LED"]
        BUZZ["🔊 Buzzer"]
    end

    subgraph POWER["POWER SUBSYSTEM"]
        BAT["Li-Po Pack<br/>1S2P 3.7V 4000mAh"]
        BOOST["Boost Converter<br/>3.7V → 5V"]
        TP4056["TP4056 Charger<br/>USB-C"]
        CAP["1000µF 25V Capacitor<br/>(Decoupling)"]
    end

    MPU6050 -- "I²C 0x68" --> ESP32
    VOICE -- "I²C 0x30" --> ESP32
    BTN -- "GPIO4 (active LOW)" --> ESP32
    BATMON -- "ADC1_CH6" --> ESP32
    ESP32 -- "UART2" --> SIM808
    ESP32 -- "USB serial" --> USB
    SIM808 -- "GSM SMS" --> PHONE["Recipient phone"]
    ESP32 --> GREEN
    ESP32 --> RED
    ESP32 --> BUZZ
    BAT --> BOOST
    BAT --> TP4056
    BAT --> CAP
    CAP --> SIM808
    BOOST --> ESP32
    TP4056 -. "Charging only" .-> BAT
```

---

### 4.2 Power Block Diagram

```mermaid
graph TB
    BAT["Li-Po Pack<br/>3.7V 4000mAh"]
    SW["Main Switch"]
    BOOST["Boost Converter<br/>3.7V → 5V"]
    TP4056["TP4056<br/>USB-C Charger"]
    ESP32["ESP32 VIN<br/>5V"]
    SIM808["SIM808<br/>BAT+"]
    CAP["1000µF 25V Capacitor<br/>(Decoupling)"]
    DIV["Battery Divider<br/>100k / 100k + 100nF"]
    ADC["ESP32 GPIO34<br/>ADC1_CH6"]

    BAT --> SW
    SW --> SIM808
    SW --> TP4056
    SW --> DIV
    TP4056 --> BOOST
    BOOST --> ESP32
    BAT --> CAP
    CAP --> SIM808
    DIV --> ADC
    TP4056 -. "USB-C Charging<br/>(switch ON to charge)" .-> BAT
```

---

### 4.3 Signal Flow Diagram

```mermaid
flowchart LR
    subgraph MONITOR["MONITORING"]
        MPU["MPU6050"]
        BAT["Battery Monitor<br/>1 s sampling"]
    end

    subgraph DETECT["IMPACT DETECTION"]
        IMPACT["Impact Detector<br/>Threshold + Persistence"]
    end

    subgraph CONFIRM["CONFIRMATION WINDOW"]
        COUNTDOWN["15s Countdown"]
        CANCEL{"Cancel Inputs<br/>Button or Voice"}
    end

    subgraph GPSACQ["GPS ACQUISITION"]
        GPSNODE["AT+CGNSINF Poll"]
    end

    subgraph SMSENG["SMS SENDING"]
        SEND["AT+CMGS"]
    end

    subgraph EMERGENCY["EMERGENCY STATE"]
        ALERT["RED LED + BUZZER"]
    end

    MPU --> IMPACT
    IMPACT --> COUNTDOWN
    COUNTDOWN --> CANCEL
    CANCEL -->|"YES"| MONITOR
    CANCEL -->|"NO (15 s timeout)"| GPSACQ
    GPSACQ --> SEND
    SEND --> ALERT
    BAT -. "LOW BATTERY log" .-> ALERT
```

---

### 4.4 Communication Architecture Diagram

```mermaid
graph TB
    ESP32["ESP32 GPIO"]
    I2C["I²C Bus"]
    UART["UART2"]
    ADC["ADC1"]

    I2C -- "SDA/SCL<br/>GPIO21/22" --> MPU6050["MPU6050<br/>0x68"]
    I2C -- "SDA/SCL<br/>GPIO21/22" --> VOICE["Voice Module<br/>0x30"]
    UART -- "TXD/RXD<br/>GPIO16/17" --> SIM808["SIM808"]
    ESP32 -- "GPIO18" --> GREEN["Green LED"]
    ESP32 -- "GPIO19" --> RED["Red LED"]
    ESP32 -- "GPIO25" --> BUZZ["Buzzer"]
    ESP32 -- "GPIO4 (INPUT_PULLUP)" --> BTN["Cancel Push Button"]
    ADC -- "GPIO34" --> DIV["Battery Divider"]
    ESP32 -- "USB (UART0)" --> CONSOLE["Serial Console"]

    subgraph NOTES["NOTES"]
        VMCU["VMCU = 3.3V"]
        BAUD["UART2 @ 115200 bps"]
        ADDR["I2C: 0x68 MPU6050, 0x30 Voice"]
    end
```

---

### 4.5 Enclosure Block Diagram

```mermaid
graph TB
    subgraph TOP["TOP - GPS ANTENNA"]
        GPS_ANT["GPS Antenna<br/>Ceramic Patch"]
    end

    subgraph FRONT["FRONT PANEL"]
        GLED["Green LED"]
        RLED["Red LED"]
        BZZ["Buzzer"]
        CANCELBTN["Cancel Push Button"]
        SW["Power Switch"]
        USB1["USB-C ESP32"]
    end

    subgraph INSIDE["INSIDE"]
        ESP32["ESP32"]
        SIM808["SIM808"]
        MPU6050["MPU6050"]
        VOICE["I2C Voice Module"]
        DIV["Battery Divider"]
        BOOST["Boost Converter"]
        TP4056["TP4056"]
        BAT["Battery Pack"]
        CAP["1000µF Decoupling Cap"]
    end

    subgraph BACK["BACK PANEL"]
        GSM_ANT["GSM Antenna"]
        USB2["USB-C TP4056"]
        GL["Cable Glands"]
    end

    GPS_ANT --> SIM808
    GSM_ANT --> SIM808
    BAT --> SIM808
    BAT --> CAP
    CAP --> SIM808
    BAT --> BOOST
    BAT --> TP4056
    BAT --> DIV
    DIV --> ESP32
    BOOST --> ESP32
    ESP32 --> MPU6050
    ESP32 --> VOICE
    ESP32 --> SIM808
    CANCELBTN --> ESP32
```

---

### 4.6 Phase 2 Cancellation & Monitoring Logic

```mermaid
graph TB
    PHASE2["Phase 2 Integrated Features"]

    PHASE2 --> BUTTON["Push Button<br/>GPIO4 — 50 ms debounce"]
    PHASE2 --> VOICEB["Voice Module<br/>I²C 0x30 — 100 ms poll"]
    PHASE2 --> ADC["Battery Monitor<br/>GPIO34 — 1 s sample"]
    PHASE2 --> CFG["Serial Console<br/>SETPHONE / SETTHRESH / STATUS"]

    subgraph CONFIRM["CONFIRMATION WINDOW"]
        CHECK_CANCEL{"Cancel?"}
    end

    BUTTON --> CHECK_CANCEL
    VOICEB --> CHECK_CANCEL
    CHECK_CANCEL -->|"YES"| RESET["RESET → MONITORING<br/>(fresh 3 s cooldown)"]
    CHECK_CANCEL -->|"NO"| GPS["GPS ACQUISITION"]
```

---

## Summary

- Clear state machine with 9 states
- Modular architecture (sensor, communication, peripheral modules)
- millis()-based state timing (blocking waits only in AT/beep helpers)
- Configurable parameters in config.h, plus NVS runtime settings
- Fault tolerance for sensor/communication failures
- Phase 2 cancellation, battery monitoring, and runtime configuration integrated
