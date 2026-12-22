# Wiring Guide & Pin Assignments

## IoT-Based Vehicle Impact Detection System

---

### 6.1 Circuit Diagrams

<!-- Wiring Image -->
![Wiring Diagram](../wiring/circuit_image.png)

**Circuit file:** [smart-vehicle-impact-detection-device.ckt](../wiring/smart-vehicle-impact-detection-device.ckt)

**Interactive wiring diagram:** [View on CirKit Designer](https://app.cirkitdesigner.com/project/2e962a5d-9e84-46b6-87e7-2afaff00305b)

> **Phase 2 note:** the CirKit circuit file/diagram above documents the Phase 1
> baseline (power, MPU6050, SIM808, LEDs, buzzer). The Phase 2 additions — cancel
> push button on GPIO4, **Ai-Thinker VC-02-Kit voice module on UART1 (GPIO32 RX /
> GPIO33 TX optional; 5 V supply)**, and the battery-monitor divider on GPIO34 —
> are specified in §6.2, §6.5, and §6.10 and must be added to the build.

---

### 6.2 Pin Assignment

```mermaid
graph LR
    ESP32["ESP32 38-pin Development Board with Terminal Block"]
    MPU6050["MPU6050 0x68"]
    VOICE["Ai-Thinker VC-02-Kit Voice Module<br/>UART1, 5V supply"]
    SIM808["SIM808"]
    GREEN["Green LED"]
    RED["Red LED"]
    BUZZ["Buzzer"]
    BTN["Cancel Push Button SW2"]
    DIV["Battery Divider 100k/100k"]
    P5V["Boost 5.0V rail"]

    ESP32 -- "GPIO21 SDA" --> MPU6050
    ESP32 -- "GPIO22 SCL" --> MPU6050
    VOICE -- "TX1 (pin 12, 3.3V) → GPIO32 RX1" --> ESP32
    ESP32 -. "GPIO33 TX1 (optional)" .-> VOICE
    P5V -- "5V >500mA" --> VOICE
    ESP32 -- "GPIO16 RX2" --> SIM808_TX["SIM808 TXD"]
    ESP32 -- "GPIO17 TX2" --> SIM808_RX["SIM808 RXD"]
    ESP32 -- "GPIO18" --> GREEN
    ESP32 -- "GPIO19" --> RED
    ESP32 -- "GPIO25" --> BUZZ
    BTN -- "GPIO4 (active LOW)" --> ESP32
    DIV -- "GPIO34 ADC1_CH6" --> ESP32

    subgraph NOTES["NOTES"]
        VMCU["VMCU = 3.3V"]
        BAUD["UART1 @ 115200 8N1 (VC-02)<br/>UART2 @ 115200 (SIM808)"]
        PULLUP["MPU6050 pull-ups if needed"]
        ADDR["I2C: MPU6050 0x68 only<br/>VC-02 is UART, not I2C"]
        VFRAME["VC-02 frame: 5A cmd 00 00 XOR<br/>cancel ID = 0x01"]
    end
```

| Peripheral | Signal | ESP32 GPIO | Notes |
|------------|--------|------------|-------|
| **MPU6050** | SDA | GPIO21 | I²C data (open-drain, 4.7kΩ pull-up to 3.3V **if the breakout has none**) |
|  | SCL | GPIO22 | I²C clock (open-drain, 4.7kΩ pull-up to 3.3V **if the breakout has none**) |
| **SIM808** | TXD (module TX → ESP32 RX) | GPIO16 | UART2_RX |
|  | RXD (module RX ← ESP32 TX) | GPIO17 | UART2_TX |
| **Green LED** | Signal | GPIO18 | Output — ON = normal monitoring |
| **Red LED** | Signal | GPIO19 | Output — ON = impact detected / emergency |
| **Buzzer** | Signal | GPIO25 | Output — active buzzer (HIGH = tone) |
| **Main Switch** | Power | N/A | Hardware switch on main positive line |
| **Cancel Push Button (Phase 2)** | Signal | GPIO4 | Input with internal pull-up; other terminal to GND; active LOW; 50 ms debounce; optional 100 nF across switch |
| **VC-02 Voice Kit (Phase 2)** | TX1 → ESP32 UART1 RX | GPIO32 | UART1 RX at 115200 8N1; 3.3 V logic direct from VC-02-Kit **pin 12 (TX1)** |
|  | RX1 ← ESP32 UART1 TX | GPIO33 | UART1 TX, **optional** (firmware never transmits); VC-02-Kit **pin 13 (RX1)**; disconnect before USB flashing the kit |
|  | VCC / GND | 5V rail / GND | VC-02-Kit pins 1 or 10 (VCC) and 5/9/11 (GND); **5 V (4.5–5.3 V)**, supply >500 mA, 100 nF VCC–GND; never power from ESP32 3.3 V pin |
| **Battery Monitor (Phase 2)** | Divider midpoint | GPIO34 | **Input-only** ADC1_CH6; 100 kΩ from switched rail to GPIO34, 100 kΩ GPIO34→GND, 100 nF GPIO34→GND; 0–2.1 V at pin |
| **USB Serial Console** | USB | N/A | Programming port (UART0), 115200 baud for `SETPHONE`/`SETTHRESH`/`STATUS` |

**Phase 2 GPIO notes:**
- **GPIO4** is not a strapping pin; `INPUT_PULLUP` is enabled in firmware, so the
  switch only needs to short GPIO4 to GND.
- **GPIO34** is input-only (no output driver, no internal pull-up). Never tie it
  to 5 V; with a 4.2 V pack the divider midpoint is 2.1 V maximum.
- **GPIO32/GPIO33** are used as remapped UART1 RX/TX for the VC-02 and are not
  ESP32 boot-strapping pins. GPIO32 receives the VC-02 TX1 3.3 V signal directly.
  GPIO33 TX is optional (firmware never sends to the module); leave it
  unconnected unless needed, and disconnect it before flashing the VC-02 via its
  onboard USB port. The VC-02 is **not** on the I²C bus — the MPU6050 is the only
  I²C device (0x68). Never connect the kit's 5 V-level I²C pins (`SDA_5V`/
  `SCL_5V`) to the ESP32.

**[WARNING] VERIFY:** These GPIO numbers are for a generic ESP32 38-pin Development Board with Terminal Block. You MUST verify the exact pinout of your ESP32 board before finalizing connections.

**[WARNING] WROVER WARNING:** If your ESP32 module is WROVER (has PSRAM), GPIO16 and GPIO17 are internally bonded to the PSRAM chip and NOT available externally. Use alternate UART2 pins (e.g., GPIO25/26) or switch to a WROOM module.

**[WARNING] I²C PULL-UPS — CHECK BEFORE ADDING:** Most MPU6050 breakouts (e.g.
GY-521 style boards, typically 2.2–4.7 kΩ) already have pull-ups on SDA/SCL.
**Inspect/measure your board first:**
- Pull-ups already fitted → add nothing (the circuit file adds none).
- No pull-ups → fit external 4.7 kΩ from SDA to 3.3V and SCL to 3.3V.
- Never end up below ~1.0 kΩ total on either line.

---

### 6.3 UART Selection Rationale

```mermaid
graph TB
    UART0["UART0 GPIO1, GPIO3"] -->|"USB-Serial Programming/Console"| USB["[USB]"]
    UART1["UART1 default GPIO9, GPIO10"] -->|"Remap via GPIO matrix:<br/>RX = GPIO32, TX = GPIO33"| VC["[VC-02 VOICE]"]
    UART2["UART2 GPIO16, GPIO17"] -->|"Free on most dev boards"| SIM["[SIM808]"]
```

- **UART0 (GPIO1, GPIO3):** Reserved for USB-to-UART programming/console — avoid.
- **UART2 (GPIO16, GPIO17):** Free on most dev boards, not used for bootstrapping —
  used for **SIM808** at 115200 bps (configurable via AT+IPR).
- **UART1 (default GPIO9, GPIO10):** On ESP32-WROOM modules GPIO9/GPIO10 are
  commonly tied to the flash chip, so do not use the default pins. The ESP32 GPIO
  matrix allows **UART1 to be remapped to GPIO32 (RX) and GPIO33 (TX)**; the
  firmware calls `voiceSerial.begin(115200, SERIAL_8N1, 32, 33)`. These pins are
  not boot-strapping pins. **VC-02 TX1 → GPIO32**, GPIO33 → VC-02 RX1 optional.
  UART logic is **3.3 V**; VC-02-Kit is powered separately from **5 V**.

---

### 6.4 Power Wiring (as-built reference — matches the CirKit circuit file)

```mermaid
graph TB
    BAT["Li-Po Pack 1S2P<br/>BAT+ / BAT-"]
    SW["Main Switch SW1"]
    TP4056["TP4056 + DW01<br/>B+ / B− → OUT+ / OUT−"]
    SIM808["SIM808 BAT+ / GND"]
    CAP["1000µF 25V<br/>(at SIM808)"]
    BOOST["Boost Converter<br/>VIN+ / VIN− → VOUT+ / VOUT−"]
    ESP32["ESP32 VIN 5.0V / GND"]
    VC02["VC-02-Kit VCC (pin 1/10)<br/>5V, >500mA + 100nF"]

    BAT --> SW
    SW --> TP4056
    SW --> SIM808
    SW --> CAP
    BAT --> TP4056
    BAT --> SIM808
    TP4056 --> BOOST
    BOOST --> ESP32
    BOOST -- "5.0V rail" --> VC02
```

**Topology (verified against `smart-vehicle-impact-detection-device.ckt`):**

1. Pack **BAT+ → SW1**, then the switched rail feeds
   **TP4056 B+** and **SIM808 BAT+** (1000 µF across SIM808 BAT+/BAT−).
2. Pack **BAT−** feeds **TP4056 B−** and **SIM808 GND** (common ground).
3. **TP4056 OUT+ / OUT− → Boost VIN+ / VIN−** (protected charger output feeds the boost).
4. **Boost VOUT+ → ESP32 5V**, **Boost VOUT− → ESP32 GND**.
5. **ESP32 GND → SIM808 GND** explicit wire (UART signal ground — see note below).
6. **Phase 2:** battery-monitor divider taps the **switched rail** (SW1 output /
   SIM808 BAT+) → R1 100 kΩ → GPIO34 → R2 100 kΩ → GND, with 100 nF from GPIO34
   to GND (§6.10). Tapping after SW1 means zero divider drain when switched off.
7. **Phase 2:** **VC-02-Kit VCC (pin 1 or 10) → Boost VOUT+ (5.0 V)**, VC-02 GND
   (pins 5/9/11) → common GND, and 100 nF from VCC to GND right at the kit. The
   boost output must stay **4.5–5.3 V** and be capable of **>500 mA** for the
   VC-02 alone; verify the module rating and adjust the boost trimpot before
   connecting. Do **not** power the kit from the ESP32 3.3 V pin.

**As-built consequences (documented, not changed):**

- **Charging requires SW1 = ON** (TP4056 B+ sits after the switch). *Optional
  improvement:* move the TP4056 B+ lead to the battery side (before SW1) so the pack
  can charge with the switch off.
- The DW01/FS8205 **discharge protection only covers currents returning through
  OUT−** (the boost/ESP32 branch). The SIM808 returns straight to B−, so it is not
  covered by that protection — keep the pack charged and do not leave the device
  draining a flat pack unattended.

**[WARNING] COMMON GROUND:** the CirKit diagram relies on the boost module's
internal VIN−/OUT− connection to join ESP32 ground to battery ground. **Do not rely
on it** — the written table (connection P10 / UART3) requires a direct
**ESP32 GND ↔ SIM808 GND** wire. Without it the UART has no solid reference and
AT communication becomes unreliable.

---

### 6.5 Complete Connection Table

```mermaid
graph LR
    subgraph POWER["POWER"]
        P1["BAT+ → Switch SW1"]
        P2["SW1 → TP4056 B+"]
        P3["SW1 → SIM808 BAT+"]
        P4["BAT- → TP4056 B-"]
        P5["BAT- → SIM808 GND"]
        P6["TP4056 OUT+ → Boost VIN+"]
        P7["TP4056 OUT- → Boost VIN-"]
        P8["Boost VOUT+ → ESP32 VIN"]
        P9["Boost VOUT- → ESP32 GND"]
        P10["ESP32 GND → SIM808 GND"]
        P11["1000µF across SIM808 BAT+/BAT-"]
        P14["Boost VOUT+ 5V → VC-02 VCC (pin 1/10)"]
    end

    subgraph I2C["I²C"]
        I1["GPIO21 → MPU6050 SDA"]
        I2["GPIO22 → MPU6050 SCL"]
        I3["3.3V → MPU6050 VCC"]
        I4["GND → MPU6050 GND"]
    end

    subgraph UART["UART"]
        U1["GPIO16 → SIM808 TXD"]
        U2["GPIO17 → SIM808 RXD"]
        U3["GND → SIM808 GND"]
        U4["3.3V → SIM808 VMCU"]
    end

    subgraph LED["LEDs"]
        L1["GPIO18 → Green LED SIG"]
        L2["3.3V → Green LED VCC"]
        L3["GND → Green LED GND"]
        L4["GPIO19 → Red LED SIG"]
        L5["3.3V → Red LED VCC"]
        L6["GND → Red LED GND"]
    end

    subgraph BUZZ["BUZZER"]
        B1["GPIO25 → Buzzer SIG"]
        B2["3.3V → Buzzer VCC"]
        B3["GND → Buzzer GND"]
    end

    subgraph BUTTON["PHASE 2 — CANCEL BUTTON"]
        BTN1["GPIO4 → SW2 terminal 1"]
        BTN2["SW2 terminal 2 → GND"]
        BTN3["Optional 100nF across SW2"]
    end

    subgraph VOICE["PHASE 2 — VC-02-KIT VOICE (UART1, 5V)"]
        V1["VC-02 TX1 (pin 12) → ESP32 GPIO32 RX1"]
        V2["ESP32 GPIO33 TX1 → VC-02 RX1 (pin 13) [optional]"]
        V3["Boost 5V → VC-02 VCC (pin 1/10)"]
        V4["VC-02 GND (pins 5/9/11) → ESP32 GND"]
        V5["100nF at VC-02 VCC–GND"]
    end

    subgraph BATMON["PHASE 2 — BATTERY MONITOR"]
        BM1["SW1 output → R1 100kΩ"]
        BM2["R1 → GPIO34"]
        BM3["GPIO34 → R2 100kΩ → GND"]
        BM4["GPIO34 → 100nF → GND"]
    end
```

#### Power Connections

| # | FROM | TO | WIRE | VOLTAGE | PURPOSE | NOTES |
|---|------|----|------|---------|---------|-------|
| P1 | Li-Po Pack BAT+ | Main Switch SW1 | 18 AWG red | 3.5–4.2V | Main power switch | |
| P2 | Switch SW1 output | TP4056 B+ | 18 AWG red | 3.5–4.2V | Charger input | Charge only works with SW1 ON (as-built) |
| P3 | Switch SW1 output | SIM808 BAT+ | 18 AWG red | 3.5–4.2V | Power SIM808 | Add 1000µF cap at SIM808 end |
| P4 | Li-Po Pack BAT- | TP4056 B- | 18 AWG black | 0V | Charger/protect ground | |
| P5 | Li-Po Pack BAT- | SIM808 BAT- | 18 AWG black | 0V | Ground for SIM808 | |
| P6 | TP4056 OUT+ | Boost VIN+ | 18 AWG red | = pack voltage | Protected boost input | **Use OUT, not B+, per circuit file** |
| P7 | TP4056 OUT- | Boost VIN- | 18 AWG black | 0V | Boost ground input | |
| P8 | Boost VOUT+ | ESP32 VIN (5V) | 20 AWG red | 5.0V set | ESP32 power | **Measure before connecting** |
| P9 | Boost VOUT- | ESP32 GND | 20 AWG black | 0V | ESP32 ground | |
| P10 | ESP32 GND | SIM808 GND | 22 AWG black | 0V | **UART signal ground** | Required — omitted from circuit diagram |
| P11 | 1000µF 25V Cap + | SIM808 BAT+ | Short red wire | 3.5–4.2V | TX-burst smoothing | Low ESR preferred |
| P13 | 1000µF 25V Cap - | SIM808 BAT- | Short black wire | 0V | Capacitor negative | Across power input |
| P14 | Boost VOUT+ (5.0V rail) | VC-02-Kit VCC (pin 1 or 10) | 22 AWG red | 5.0V (4.5–5.3V) | VC-02 power | >500mA supply capability; 100nF at kit VCC–GND; verify 5.0 V before connecting |

#### ESP32–MPU6050 I²C

| # | FROM | TO | WIRE | VOLTAGE | PURPOSE | NOTES |
|---|------|----|------|---------|---------|-------|
| I2C1 | ESP32 GPIO21 | MPU6050 SDA | 22 AWG yellow | 3.3V | I²C data | 4.7kΩ pull-up **if breakout has none** |
| I2C2 | ESP32 GPIO22 | MPU6050 SCL | 22 AWG yellow | 3.3V | I²C clock | 4.7kΩ pull-up **if breakout has none** |
| I2C3 | ESP32 3.3V | MPU6050 VCC | 22 AWG red | 3.3V | Power MPU6050 | |
| I2C4 | ESP32 GND | MPU6050 GND | 22 AWG black | 0V | Ground | |

#### ESP32–SIM808 UART

| # | FROM | TO | WIRE | VOLTAGE | PURPOSE | NOTES |
|---|------|----|------|---------|---------|-------|
| UART1 | ESP32 GPIO16 (RX2) | SIM808 TXD | 22 AWG green | 3.3V | SIM808 → ESP32 | |
| UART2 | ESP32 GPIO17 (TX2) | SIM808 RXD | 22 AWG green | 3.3V | ESP32 → SIM808 | |
| UART3 | ESP32 GND | SIM808 GND | 22 AWG black | 0V | UART ground | |
| UART4 | ESP32 3.3V | SIM808 VMCU | 22 AWG white | 3.3V | UART logic level | **SET TO 3.3V** |

#### ESP32–LEDs

| # | FROM | TO | WIRE | VOLTAGE | PURPOSE | NOTES |
|---|------|----|------|---------|---------|-------|
| LED1 | ESP32 GPIO18 | Green LED SIG | 22 AWG green | 3.3V | Green LED control | |
| LED2 | ESP32 3.3V | Green LED VCC | 22 AWG red | 3.3V | Green LED power | |
| LED3 | ESP32 GND | Green LED GND | 22 AWG black | 0V | Green LED ground | |
| LED4 | ESP32 GPIO19 | Red LED SIG | 22 AWG red | 3.3V | Red LED control | |
| LED5 | ESP32 3.3V | Red LED VCC | 22 AWG red | 3.3V | Red LED power | |
| LED6 | ESP32 GND | Red LED GND | 22 AWG black | 0V | Red LED ground | |

#### ESP32–Buzzer

| # | FROM | TO | WIRE | VOLTAGE | PURPOSE | NOTES |
|---|------|----|------|---------|---------|-------|
| BZ1 | ESP32 GPIO25 | Buzzer SIG | 22 AWG blue | 3.3V | Buzzer control | **Active buzzer module (DC drive) required** |
| BZ2 | ESP32 3.3V | Buzzer VCC | 22 AWG red | 3.3V | Buzzer power | |
| BZ3 | ESP32 GND | Buzzer GND | 22 AWG black | 0V | Buzzer ground | |

#### Phase 2 — ESP32–Cancel Push Button (SW2)

| # | FROM | TO | WIRE | VOLTAGE | PURPOSE | NOTES |
|---|------|----|------|---------|---------|-------|
| BTN1 | ESP32 GPIO4 | SW2 terminal 1 | 22 AWG yellow | 3.3V | Button sense | Internal pull-up in firmware (idle HIGH) |
| BTN2 | SW2 terminal 2 | ESP32 GND | 22 AWG black | 0V | Button return | Press = LOW (active LOW) |
| BTN3 | SW2 terminal 1 | SW2 terminal 2 | 100 nF ceramic (optional) | 3.3V | Hardware debounce | Across the switch, near SW2 |

#### Phase 2 — ESP32–VC-02-Kit Voice Module (UART1, 5 V supply)

| # | FROM | TO | WIRE | VOLTAGE | PURPOSE | NOTES |
|---|------|----|------|---------|---------|-------|
| V1 | VC-02-Kit **TX1 (pin 12)** | ESP32 **GPIO32 (UART1 RX)** | 22 AWG green | 3.3V logic | Voice command frames | 115200 8N1; direct connection (3.3 V logic) |
| V2 | ESP32 **GPIO33 (UART1 TX)** | VC-02-Kit **RX1 (pin 13)** | 22 AWG blue | 3.3V logic | Optional UART TX | Firmware never transmits; leave unconnected if not needed; disconnect before USB flashing |
| V3 | Boost VOUT+ **5.0 V rail** | VC-02-Kit **VCC (pin 1 or 10)** | 22 AWG red | 5.0V (4.5–5.3V) | Module power | Datasheet: >500 mA supply; ~56 mA standby, 232 mA max active; measure before connecting |
| V4 | VC-02-Kit **GND (pins 5/9/11)** | ESP32 GND | 22 AWG black | 0V | Common signal/power ground | Required for UART reference |
| V5 | VC-02-Kit VCC (pin 1 or 10) | GND (short lead at kit) | 100 nF ceramic (item 24) | 5V | Local decoupling | Place close to VCC/GND; add 100–470 µF bulk if power leads are long |
| — | VC-02 pins 16/17/18/19 (I²C/SDA/SCL incl. 5 V I²C) | — | **Do not connect** | — | Not used | Firmware/design uses UART1 only; **never connect `SDA_5V`/`SCL_5V` to ESP32** |
| — | VC-02 MIC+/MIC−, SPK+/SPK− | Kit-supplied microphone / optional speaker (plug-and-play) | per kit | Analog / speaker | Voice input / reply playback | Microphone required on MIC+/MIC−; 8 Ω 2 W speaker on SPK+/SPK− only if spoken prompts wanted (not used by alert firmware) |

#### Phase 2 — Battery Monitor Divider (GPIO34)

| # | FROM | TO | WIRE | VOLTAGE | PURPOSE | NOTES |
|---|------|----|------|---------|---------|-------|
| BM1 | SW1 output (switched rail / SIM808 BAT+) | R1 lead 1 | 22 AWG red | 3.5–4.2V | Battery sense tap | After switch — no drain when OFF |
| BM2 | R1 lead 2 | ESP32 GPIO34 (junction) | 22 AWG white | ≤ 2.1V | Divider midpoint | R1 = 100 kΩ, 1% preferred |
| BM3 | GPIO34 junction | R2 lead 1 | 22 AWG white | ≤ 2.1V | Lower divider leg | R2 = 100 kΩ, 1% preferred |
| BM4 | R2 lead 2 | ESP32 GND | 22 AWG black | 0V | Divider return | |
| BM5 | GPIO34 junction | C1 lead 1 | 22 AWG white | ≤ 2.1V | ADC filter | C1 = 100 nF ceramic |
| BM6 | C1 lead 2 | ESP32 GND | 22 AWG black | 0V | Filter return | C1 close to GPIO34/GND |

**Divider verification (power off):** measure R1 ≈ 100 kΩ and R2 ≈ 100 kΩ; with
power on and pack at 4.2 V, GPIO34 must read **≤ 2.1 V** vs GND. Never connect
GPIO34 directly to the battery rail.

---

### 6.6 Wire Gauge Guide

```mermaid
graph LR
    subgraph HIGH["HIGH CURRENT ≥1A"]
        H1["Battery → SIM808<br/>2A peak"]
        H2["Battery → Boost input<br/>2A peak"]
        H1_G["18–20 AWG"]
        H2_G["18–20 AWG"]
    end

    subgraph MED["MEDIUM CURRENT 500mA–1A"]
        M1["Boost → ESP32 VIN<br/>1A"]
        M1_G["20–22 AWG"]
        M2["Boost → VC-02 VCC 5V<br/>0.24A peak"]
        M2_G["22 AWG"]
    end

    subgraph LOW["LOW CURRENT <100mA"]
        L1["I²C, UART, GPIO signals"]
        L1_G["22–28 AWG"]
    end

    H1 --> H1_G
    H2 --> H2_G
    M1 --> M1_G
    M2 --> M2_G
    L1 --> L1_G
```

| Path | Expected Current | Recommended AWG |
|------|-----------------|-----------------|
| Battery → SIM808 | Up to 2A peak | 18–20 AWG |
| Battery → Boost input | Up to 2A peak | 18–20 AWG |
| Boost → ESP32 VIN | Up to 1A | 20–22 AWG |
| Boost → VC-02 VCC (5 V) | 0.23A peak (datasheet max active), ~56 mA standby | 22 AWG |
| I²C, UART, GPIO signals | <100 mA | 22–28 AWG |

---

### 6.7 Voltage Compatibility Checks

```mermaid
graph TB
    MPU["MPU6050 VCC 3.3V"] --> OK1["Compatible"]
    SIM["SIM808 UART 3.3V<br/>VMCU=3.3V"] --> OK2["Compatible"]
    LED["Grove LEDs 3.3V"] --> OK3["Compatible"]
    BUZZ["Buzzer 3.3V/5V"] --> CHECK["Verify rating"]
    ESP32_V["ESP32 VIN 5.0V"] --> OK4["Compatible"]
    VC["VC-02-Kit VCC 5V / UART 3.3V"] --> OK5["Compatible (5V rail >500mA; UART 3.3V)"]
```

| Device | Voltage | ESP32/GPIO Compatible? |
|--------|---------|------------------------|
| MPU6050 VCC | 3.3V | [OK] Yes |
| SIM808 UART | 3.3V (set VMCU) | [OK] Yes |
| Grove LEDs | 3.3V | [OK] Typically |
| Buzzer | 3.3V/5V | [WARNING] Verify |
| ESP32 VIN | 5.0V | [OK] Set boost to 5.0V |
| VC-02-Kit VCC | 5V (4.5–5.3V), supply >500 mA | [OK] from boosted 5V rail; do **not** use ESP32 3.3V pin |
| VC-02-Kit UART TX1/RX1 | 3.3V logic | [OK] direct to GPIO32/GPIO33; **never connect SDA_5V/SCL_5V** |
| Cancel push button (GPIO4) | 3.3V internal pull-up, switch to GND | [OK] Yes (active LOW) |
| Battery divider midpoint (GPIO34) | 0–2.1V (4.2V pack / 2) | [OK] Yes; GPIO34 is input-only, 3.3V max |

**If any device is 5V-only:** Use a logic level shifter — except the VC-02-Kit,
which is powered from 5 V but has 3.3 V UART IO; never connect its 5 V-level I²C
pins to the ESP32.

---

### 6.8 Pre-Power-On Checks

```mermaid
flowchart TD
    A["Pre-Power-On Checks"] --> B["Battery voltage 3.5–4.2V?"]
    B -->|NO| FIXB["Charge/replace battery"]
    B -->|YES| C["Boost output 5.0V?"]
    C -->|NO| ADJ["Adjust potentiometer"]
    C -->|YES| D["ESP32 VIN 5.0V?"]
    D -->|NO| CHECK["Check boost output"]
    D -->|YES| E["SIM808 voltage = battery?"]
    E -->|NO| CHECK2["Check wiring"]
    E -->|YES| F["Ground continuity <0.1Ω?"]
    F -->|NO| FIXG["Check ground connections"]
    F -->|YES| G["No short circuits?"]
    G -->|NO| FIXS["Find and fix short"]
    G -->|YES| H["Correct polarity?"]
    H -->|NO| FIXP["Reverse polarity"]
    H -->|YES| H2["VC-02 VCC = 4.5–5.3V from 5V boost?<br/>TX1/RX1 3.3V logic, 5V I²C pins unconnected?"]
    H2 -->|NO| FIXVC["Power VC-02 from 5V rail; check TX/RX/GND"]
    H2 -->|YES| I["SIM808 VMCU=3.3V?"]
    I -->|NO| SET["Set VMCU jumper"]
    I -->|YES| J["MPU6050 I²C pull-ups OK?<br/>(onboard or 4.7kΩ added)"]
    J -->|NO| ADDP["Add 4.7kΩ pull-ups"]
    J -->|YES| K["Antennas connected?"]
    K -->|NO| CONN["Connect antennas"]
    K -->|YES| READY["[OK] Ready to power on"]
```

- [ ] Battery voltage: 3.5–4.2V (cells matched <0.1V)
- [ ] Boost output: 5.0V ±0.1V (no load); confirm VC-02 VCC stays 4.5–5.3V under load and supply can deliver >500 mA
- [ ] ESP32 VIN: 5.0V
- [ ] SIM808 voltage: = battery voltage (3.4–4.2V, SIM808 spec is 3.4–4.4V)
- [ ] Ground continuity <0.1Ω everywhere
- [ ] **ESP32 GND ↔ SIM808 GND wire present** (UART signal ground)
- [ ] **ESP32 GND ↔ VC-02 GND wire present** (UART signal ground)
- [ ] No short circuits on power rails
- [ ] Correct polarity on all polarized components (incl. 1000µF)
- [ ] SIM808 VMCU set to 3.3V (ESP32 inputs are NOT 5V tolerant)
- [ ] I²C pull-ups: verified present on MPU6050 breakout, or 4.7kΩ added (MPU6050 is the only I²C device)
- [ ] Antennas connected (GSM + GPS)
- [ ] Note: charging works only with the main switch ON (as-built)
- [ ] **Phase 2:** SW2 wired GPIO4 → GND (normally open, idle HIGH, press LOW)
- [ ] **Phase 2:** VC-02 VCC from boosted 5 V (not 3.3 V pin), 100 nF at VCC–GND; TX1 pin 12 → GPIO32; optional GPIO33 → RX1 pin 13; SDA_5V/SCL_5V unconnected
- [ ] **Phase 2:** VC-02 flashed with EN/custom firmware; cancel keyword confirmed to emit `5A 01 00 00 5B`; kit microphone plugged into MIC+/MIC− (kit includes mic + speaker, plug-and-play)
- [ ] **Phase 2:** battery divider R1/R2 = 100 kΩ, 100 nF at GPIO34, midpoint ≤ 2.1 V at 4.2 V pack, tap after SW1

---

### 6.9 Enclosure Wiring Notes

- Antenna routing: Keep GPS/GSM antennas away from noisy power wires
- Strain relief: Cable ties or clamps at entry points
- Serviceability: Leave slack for battery removal
- Heat: Keep boost converter and TP4056 away from enclosed batteries
- See `SETUP.md` §1.15 (enclosure layout) for enclosure layout
- Phase 2 panel wiring: route SW2 to GPIO4/GND with a 2-wire lead through the
  front-panel hole; keep the VC-02 microphone and UART leads short and away from
  antenna cables and the boost converter switching node. Mount the VC-02
  microphone with a clear path to the cabin (not buried behind metal), and keep it
  separated from the buzzer/speaker to reduce false recognition.

---

### 6.10 Phase 2 Additions — Wiring Detail

#### Cancel Push Button (SW2 → GPIO4)

```mermaid
graph LR
    GPIO4["ESP32 GPIO4<br/>INPUT_PULLUP"]
    SW2["SW2<br/>Normally-open momentary"]
    GND["ESP32 GND"]
    CAP["100nF (optional)<br/>across SW2"]

    GPIO4 --> SW2
    SW2 --> GND
    SW2 -.-> CAP
```

- Idle: GPIO4 pulled HIGH by internal pull-up → no cancel.
- Press: SW2 closes GPIO4 to GND → LOW; firmware requires 50 ms stable LOW.
- Do not add an external pull-up; do not connect SW2 to 3.3V (only to GND).

#### Ai-Thinker VC-02-Kit Voice Module (UART1, GPIO32/33, 5 V supply)

```mermaid
graph LR
    P5["Boost VOUT+ 5.0V<br/>(4.5–5.3V, >500mA)"] -- "pin 1 or 10" --> VC["VC-02-Kit VCC"]
    VCG["VC-02-Kit GND pins 5/9/11"] --- GND["Common GND<br/>(ESP32 GND)"]
    VC --- C1["100nF (item 24)<br/>+ optional 100–470µF bulk<br/>(across VCC–GND at kit)"]
    C1 --- VCG
    TX["VC-02-Kit pin 12 TX1<br/>(3.3V logic)"] --> RX32["ESP32 GPIO32<br/>UART1 RX"]
    TX33["ESP32 GPIO33<br/>UART1 TX (optional)"] -.-> RX1["VC-02-Kit pin 13 RX1<br/>(3.3V logic)"]
```

- **Power:** VC-02-Kit requires **5 V (4.5–5.3 V)** and a supply capable of
  **>500 mA**; connect VCC to the boosted 5.0 V rail and GND to the common ground.
  Datasheet-measured draw at 5 V with mic/speaker: ~56 mA standby, ~115 mA average
  / 232 mA max active; 0.6–0.7 mA hibernation, but voice wake does **not** work
  from hibernation. Keep DC-DC ripple ≤50 mV and place a 100 nF capacitor (item
  24) directly at VCC/GND; add 100–470 µF bulk near the kit if leads are long.
  Never power it from the ESP32 3.3 V pin.
- **UART1:** 115200 baud, 8N1, 3.3 V logic. Connect **VC-02-Kit pin 12 (TX1) →
  ESP32 GPIO32 (UART1 RX)**. **GPIO33 (UART1 TX) → pin 13 (RX1)** is optional
  because the firmware never transmits; leave it unconnected unless needed, and
  disconnect it if fitted before flashing the VC-02 through the kit's USB
  (CH340C) port to avoid driver contention. Both boards must share GND.
- **Do not connect** VC-02 I²C pins, especially the 5 V-level `SDA_5V`/`SCL_5V`
  (pins 19/18), to the ESP32. The MPU6050 remains the only I²C device (0x68).
- **Frame protocol:** the VC-02 outputs 5-byte frames on UART1:
  `0x5A <cmd> <0x00> <0x00> <xor>` where `<xor>` is the XOR of the first four
  bytes. Factory wake-word ID `0x00` = `5A 00 00 00 5A`; cancel command ID `0x01`
  = `5A 01 00 00 5B`. The firmware accepts only command ID `0x01` during the 15 s
  confirmation window; wake word, other commands, and bad-checksum frames are
  ignored, and the parser resyncs on the next `0x5A`. Any bytes received before
  the window opens are flushed on entry. Verify the exact behavior of your
  firmware (the wake word is normally required before the command word).
- **Firmware/language:** the Shopee `CN` variant ships with Chinese factory
  firmware. Flash Ai-Thinker's Standard EN firmware or build custom English
  firmware on the Ai-Thinker voice platform (Linux SDK build →
  `uni_app_release_update.bin` → flash via kit USB with `UniOneUpdateTool.exe`).
  Not programmable in Arduino IDE; no Tagalog support. The kit includes a
  microphone and 8 Ω 2 W speaker (plug-and-play to the VC-02 board). The
  microphone on MIC+/MIC− is required; the speaker on SPK+/SPK− is optional and
  only for spoken reply prompts — the alarm uses the separate buzzer.
- **Presence/fail-safe:** UART has no boot probe. `initVoiceModule()` logs
  `[BOOT] Voice UART ready: VC-02 on UART1 115200 8N1 (RX GPIO32 / TX GPIO33)`;
  an absent, off, or muted module simply sends no frames. The push button (GPIO4)
  remains the guaranteed cancel input.
- **Bench check:** after flashing EN/custom firmware, open the serial console and
  confirm the boot log; trigger an impact (or temporarily test with the button)
  during the countdown. To inspect the raw frames, use a **3.3 V** USB-TTL
  adapter on TX1/GND at 115200; say the wake word then the cancel keyword and
  confirm `5A 01 00 00 5B`. Do not connect 5 V TTL levels to TX1/RX1.

#### Battery Monitor Divider (GPIO34)

```mermaid
graph LR
    RAIL["Switched rail<br/>(SW1 output / SIM808 BAT+)"]
    R1["R1 100kΩ"]
    GPIO34["ESP32 GPIO34<br/>ADC1_CH6 input-only"]
    R2["R2 100kΩ"]
    C1["C1 100nF"]
    GND["GND"]

    RAIL --> R1
    R1 --> GPIO34
    GPIO34 --> R2
    R2 --> GND
    GPIO34 --> C1
    C1 --> GND
```

- `V_GPIO34 = V_pack × R2 / (R1 + R2) = V_pack / 2`.
- Pack 3.6 V → 1.8 V; 4.2 V → 2.1 V (within the ESP32 ADC 3.3 V limit).
- Firmware computes `batteryVoltage = analogReadMilliVolts(34) × 2.0 / 1000`.
- Low-battery warning is logged below 3.60 V (repeated at most every 60 s);
  check with `STATUS` over the USB serial console.
- Divider is powered from the switched rail, so it draws ~21 µA only when SW1 is ON.
