# SETUP.md

## IoT-Based Vehicle Impact Detection System

---

### 1.1 Project Overview

Develop an IoT-based vehicle impact/collision detection device installed inside a vehicle. The device detects suspected impacts, acquires GPS location, and sends an automated SMS emergency notification to a registered EMS/hospital recipient.

### 1.2 Phase 2 — Complete Prototype (Implemented in Firmware/Design)

| Feature | Status |
|---------|--------|
| Impact detection via MPU6050 accelerometer | Implemented |
| Impact processing via ESP32 | Implemented |
| GPS coordinate acquisition via SIM808 | Implemented |
| SMS emergency notification via SIM808 | Implemented |
| Green LED — normal/monitoring status | Implemented |
| Red LED — impact/emergency indication | Implemented |
| Buzzer — audible warning | Implemented |
| 15-second emergency confirmation window | Implemented |
| Push-button cancellation during window (GPIO4, active LOW, 50 ms debounce) | Implemented (Phase 2) |
| VC-02 offline voice recognition/cancellation over UART1 (GPIO32 RX / GPIO33 TX optional, optional/fail-safe) | Implemented (Phase 2) |
| Battery voltage monitoring (GPIO34, 100k/100k divider, 1 s sample) | Implemented (Phase 2) |
| Runtime configuration over USB serial + NVS (`SETPHONE`, `SETTHRESH`, `STATUS`, `HELP`) | Implemented (Phase 2) |
| VC-02-Kit power from boosted 5 V rail (4.5–5.3 V, >500 mA) with 100 nF decoupling | Implemented (Phase 2) |
| Automatic SMS if not cancelled | Implemented |
| GPS location in emergency SMS | Implemented |
| Operation from Li-Po battery system | Implemented |
| Weatherproof enclosure installation | Implemented |

> **Status legend:** *Implemented* means implemented in the Phase 2 firmware v2.1 / design documentation. **Physical build and test status: TBD / NEED USER INPUT — no test has been performed yet (see TESTING.md, all tests NOT YET TESTED).** Firmware v2.1 is compile-verified only (see VALIDATION-REPORT.md).

### 1.3 Phase 2 — Previously Deferred Features (Now Included)

| Feature | Status | Notes |
|---------|--------|-------|
| Push-button cancellation | **Implemented** | SW2 on GPIO4 to GND, internal pull-up, 50 ms debounce; BOM item 21 |
| Voice recognition/cancellation | **Implemented** | **Ai-Thinker VC-02-Kit** on **UART1** (GPIO32 RX ← VC-02 TX1 pin 12; GPIO33 TX optional → RX1 pin 13), 115200 8N1, 3.3 V logic; 5 V supply >500 mA; BOM item 22. Listing's `CN` kit needs English/custom firmware; cancel keyword command ID `0x01` (frame `5A 01 00 00 5B`) |
| Microphone/voice command | **Implemented via VC-02-Kit** | Kit includes a microphone and 8 Ω 2 W speaker (plug-and-play to the VC-02 board); microphone on MIC+/MIC− is required; speaker on SPK+/SPK− only if spoken reply prompts are wanted (not used by the alarm) |
| Battery voltage monitoring | **Implemented** | 100 kΩ / 100 kΩ divider + 100 nF on switched rail → GPIO34 ADC1_CH6; BOM items 23–24 |
| Runtime SMS/threshold configuration | **Implemented** | USB serial console + ESP32 NVS (`Preferences`, namespace `vidcfg`) |

Fail-safe behavior: UART has no boot presence probe. If the VC-02 is absent,
powered off, muted, or sends no frames, the push button continues to work
(non-fatal). Stale UART bytes/frames are flushed when the confirmation window
opens; invalid frames are discarded. Cancellation returns the device to
monitoring with a fresh 3 s cooldown and sends no SMS. Inputs are ignored after
the 15 s window.

### 1.4 Out of Scope (Not Included)

- LCD / OLED display
- Raspberry Pi / Arduino Mega
- ADXL345
- Telegram bot
- Wi-Fi cloud dashboard
- Mobile application / web application
- Database / external server
- External audio/PA system or spoken emergency prompts (the VC-02's reply speaker
  output is optional and not part of this project's alert output — the buzzer is
  the audible alarm)

These are not part of Phase 2 and remain future-enhancement ideas only.

### 1.5 SIM Card

- TNT SIM card, registered
- Use for GSM/SMS testing
- Do NOT request or expose the user's actual phone number
- Actual SMS behavior depends on: SIM registration, network availability, GSM coverage, account load/service availability, SIM compatibility, antenna connection, module power stability

### 1.6 Core System Flow

```text
POWER ON
  ↓
SYSTEM INITIALIZATION
  ↓
CHECK MPU6050
  ↓
CHECK SIM808
  ↓
CHECK GSM NETWORK STATUS (AT)
  ↓
NORMAL MONITORING
  ↓
GREEN LED ON
  ↓
CONTINUOUS MPU6050 MONITORING
  ↓
IMPACT DETECTED?
  ├── NO → Continue monitoring
  │
  └── YES
      ↓
     RED LED ON
      ↓
     BUZZER WARNING
      ↓
     15-SECOND CONFIRMATION WINDOW
      ↓
     CANCELLATION? (push button OR VC-02 voice command)
     ├── YES → Reset to monitoring (no SMS, fresh 3 s cooldown)
     └── NO
         ↓
       GET GPS LOCATION
         ↓
       FORMAT EMERGENCY SMS
         ↓
       SEND SMS TO REGISTERED EMS/HOSPITAL NUMBER
         ↓
       EMERGENCY STATE
         ↓
       LOG/INDICATE RESULT
```

### 1.7 Phase 2 Cancellation Mechanism

The 15-second confirmation window accepts either of two cancellation inputs:

1. **Push button SW2** on GPIO4 (other terminal to GND, internal pull-up, active
   LOW, 50 ms software debounce + optional 100 nF across the switch).
2. **Ai-Thinker VC-02-Kit offline voice module** on **UART1**: VC-02 **TX1
   (pin 12, 3.3 V logic) → ESP32 GPIO32 (UART1 RX)**; ESP32 GPIO33 (UART1 TX) →
   VC-02 RX1 (pin 13) is optional and unused by the firmware. UART1 runs at
   **115200 8N1** and is polled every 100 ms during the window. The module sends
   5-byte frames `5A <cmd> 00 00 <xor>`; the cancel keyword is configured as
   command ID `0x01` (`5A 01 00 00 5B`). Wake-word ID `0x00` and all other
   commands are ignored.
   - **Power:** VC-02-Kit VCC (pin 1 or 10) from the **boosted 5 V rail**
     (4.5–5.3 V, supply capable of **>500 mA**), GND (pins 5/9/11) to common GND,
     plus **100 nF** at VCC–GND (add 100–470 µF bulk if leads are long). Do not
     power from the ESP32 3.3 V pin or connect the 5 V-level I²C pins.
   - **Firmware/language:** the Shopee `CN` variant ships with Chinese factory
     firmware; flash Ai-Thinker's Standard EN or custom English firmware via the
     voice platform/update tool (not Arduino IDE). The kit includes a microphone
     and speaker (plug-and-play to the VC-02 board); microphone required on
     MIC+/MIC−; speaker only for spoken reply prompts.
   - **Fail-safe:** UART cannot be probed at boot. If the module is absent, off,
     or muted it sends no bytes, and the button still cancels. Stale bytes are
     flushed when the window opens; malformed frames are discarded.

Either input cancels the alert: red LED and buzzer turn off, green LED turns on,
no SMS is sent, and a fresh 3 s impact cooldown prevents immediate re-trigger.
After the 15 s window expires, cancellation inputs are ignored (GPS/SMS/EMERGENCY
continue normally; only a power cycle resets EMERGENCY).

### 1.8 Impact Detection Requirements

Do NOT use a simple `if acceleration > threshold` without justification.

Required considerations:
- X/Y/Z acceleration components
- Acceleration magnitude (sqrt(x² + y² + z²))
- Gravitational acceleration component
- Sudden acceleration spike detection
- Sampling rate configuration
- Filtering (noise reduction)
- Threshold calibration
- Persistence check
- Cooldown period
- False positive prevention
- Vehicle vibration vs. real impact distinction
- Sensor orientation compensation

### 1.9 GPS Requirements

- GPS initialization sequence
- GPS enable command
- GPS fix detection
- Latitude/longitude extraction
- GPS accuracy indication
- Timeout handling
- No-fix handling
- SMS behavior when GPS unavailable

### 1.10 SMS Requirements

- Configurable emergency SMS format
- Registered EMS/hospital recipient (configurable, NOT hard-coded in public docs)
  — set at runtime with `SETPHONE +63XXXXXXXXXX` on the USB serial console
  (stored in ESP32 NVS) or via the compiled `EMS_PHONE_NUMBER` default
- Number validation: leading `+`, 8–15 digits; phone numbers printed masked in
  logs/status (`+63******1234`)
- GPS location in SMS
- Google Maps link
- Handle GPS unavailable case
- Handle missing/invalid EMS number: log `[SMS] EMS number not configured/invalid
  — skipping SMS`, still enter EMERGENCY state

### 1.11 UART Requirements

- ESP32 ↔ SIM808 via TTL UART2 (GPIO16/17) (NOT USB)
- ESP32 ↔ VC-02 voice module via TTL **UART1** (remapped to GPIO32 RX / GPIO33 TX); 3.3 V logic; 115200 8N1
- Avoid default UART1 pins GPIO9/10 (often tied to flash)
- Avoid UART pins needed by MPU6050 I²C (GPIO21/22)
- Avoid ESP32 bootstrapping pins and USB/programming serial pins (UART0 GPIO1/3)
- Final pin assignment in a table

### 1.12 Power Architecture

- 2× 3.7V 2000 mAh Li-Po in parallel (1S2P, ~4000 mAh)
- **Main switch in the BAT+ lead** → switched rail
- Switched rail feeds **TP4056 B+** and **SIM808 BAT+** (with 1000µF 25V across SIM808 BAT+/BAT−)
- TP4056 for charging + protection (NOT a 5 V regulator)
- **Boost converter fed from TP4056 OUT+/OUT−** (XL6009E1 / LM2577-type, set to 5.0 V)
- Boost output (5.0 V) to ESP32 VIN and to the VC-02-Kit VCC (pin 1/10); verify >500 mA supply capability and add local 100 nF decoupling (VC-02 draws ~56 mA standby, ~115 mA avg / 232 mA max active at 5 V)
- SIM808 powered from the switched battery rail (3.5–4.2 V; SIM808 spec is 3.4–4.4 V, peak 2 A)
- Explicit **ESP32 GND ↔ SIM808 GND** wire for the SIM808 UART signal ground; explicit **ESP32 GND ↔ VC-02 GND** wire for the voice UART
- Verify before connecting: polarity, voltage, ground common
- **Charging requires the main switch ON** (as-built; see WIRING.md 6.4)
- **Practical empty voltage ≈ 3.6 V** — SIM808 stops below 3.4 V and the XL6009E1 boost is only rated from 3.6 V
- **Phase 2 battery monitor:** 100 kΩ from switched rail (after SW1) to GPIO34, 100 kΩ GPIO34→GND, 100 nF GPIO34→GND; max 2.1 V at pin with a 4.2 V pack; low-battery warning logged below 3.60 V

### 1.13 Engineering Standards

- CORRECTNESS → SAFETY → BUILDABILITY → TESTABILITY → CLARITY
- TBD for unknown values — VERIFY FROM ACTUAL HARDWARE
- No silent assumptions
- Configurable parameters, not hard-coded magic numbers
- millis()-based state timing (blocking waits allowed only in AT/beep helpers)
- Fail-safe behavior where practical

---

### 1.14 Hardware Assembly (from 13_HARDWARE_ASSEMBLY.md)

#### Step 1: Prepare Li-Po Battery Pack

1. Verify both batteries are 3.7V nominal and voltage-matched (<0.1V diff).
2. Place batteries side-by-side with terminals aligned.
3. **Parallel connection:**
   - Connect both positive terminals together with a short wire (red).
   - Connect both negative terminals together with a short wire (black).
4. Insulate connections with heat shrink or electrical tape.
5. Label the pack: BAT+ (red), BAT- (black).

#### Step 2: Install Main Power Switch

1. Connect the pack **BAT+** lead to one terminal of the rocker switch (18 AWG red).
2. The second switch terminal becomes the **switched rail** that feeds TP4056 B+ and SIM808 BAT+ (Step 3/6).
3. Verify the switch opens and closes the circuit with a multimeter.

#### Step 3: Connect TP4056 and Boost Converter Input

1. Connect the **switched rail** to **TP4056 B+** (red wire).
2. Connect pack **BAT−** to **TP4056 B−** (black wire).
3. Connect **TP4056 OUT+ → Boost VIN+** and **TP4056 OUT− → Boost VIN−** (18–20 AWG) — the boost runs from the charger board's protected output, exactly as in the circuit file.
4. Use 18–20 AWG wire for these high-current paths.

> **Note (as-built):** because TP4056 B+ sits after the switch, **charging only works with the main switch ON.** *Optional improvement:* move the TP4056 B+ lead to the battery side (before SW1) to allow charging with the switch off.

#### Step 4: Set Boost Converter Output Voltage

1. **Do not connect to ESP32 or VC-02 yet.**
2. Power on the system (close switch).
3. Measure boost converter output with multimeter.
4. Adjust potentiometer until output reads 5.0V (±0.1V).
   - This rail will power both the ESP32 VIN and the VC-02-Kit VCC (Step 14):
     it must stay within **4.5–5.3 V** under load and be capable of **>500 mA**
     for the voice kit. Datasheet-measured VC-02 draw at 5 V with mic/speaker is
     ~56 mA standby, ~115 mA average / 232 mA max active; keep DC-DC ripple
     ≤50 mV. Verify under load after wiring.
5. Power off before proceeding.

#### Step 5: Connect ESP32 Power

1. Connect boost converter VOUT to ESP32 VIN (red wire).
2. Connect boost converter GND to ESP32 GND (black wire).
3. Verify 5.0V at ESP32 VIN with multimeter.

#### Step 6: Power SIM808 from the Switched Rail

1. Connect the **switched rail (after switch)** to SIM808 BAT+ (red wire).
2. Connect pack **BAT−** to SIM808 BAT− (black wire).
   - *As built (matches the circuit file):* SIM808 is downstream of the main switch, so it powers off with the device — no standby drain, no GSM activity while stored.
3. Use 18-20 AWG wire.
4. **Install 1000µF 25V capacitor** across BAT+ and BAT- at SIM808 terminals:
   - Positive lead to BAT+, negative lead to BAT-
   - This suppresses voltage droop during 2A TX bursts

#### Step 7: Verify TP4056 Charging

1. With the main switch **ON** and USB-C plugged into the TP4056, verify the charging LED behaviour (charging → full).
2. Measure pack voltage while charging: should climb toward 4.2V.
3. If the charger shows no activity: check USB-C cable (charge-only cables exist), B+/B− polarity, and that the switch is ON.
4. **In-vehicle charging:** use the **HBK Travel car charger — `C103 TYPE-C` variant (BOM item 20)**: plug the charger into the vehicle accessory (cigarette-lighter) socket, then its **5V USB Type-C output → USB-C cable → TP4056 Type-C port**. Confirm 5V at the TP4056 input before relying on it; an ignition-switched socket only powers while the vehicle is on.

#### Step 8: MPU6050 Wiring

1. Connect MPU6050 VCC to ESP32 3.3V (red wire).
2. Connect MPU6050 GND to ESP32 GND (black wire).
3. Connect MPU6050 SDA to ESP32 GPIO21 (yellow wire).
4. Connect MPU6050 SCL to ESP32 GPIO22 (yellow wire).
5. Add 4.7kΩ pull-up resistors from SDA to 3.3V and SCL to 3.3V **only if your MPU6050 breakout does not already have them** (most GY-521-style boards do — see WIRING.md 6.2).

#### Step 9: SIM808 UART Wiring

1. Connect SIM808 TXD to ESP32 GPIO16 (green wire).
2. Connect SIM808 RXD to ESP32 GPIO17 (green wire).
3. Connect SIM808 GND to ESP32 GND (black wire).
4. **Set SIM808 UART logic level to 3.3V:**
   - Check SIM808 board for VMCU setting (jumper or resistor).
   - Adjust to output 3.3V logic.

#### Step 10: LED and Buzzer Wiring

1. **Green LED:**
   - SIG to ESP32 GPIO18 (green wire)
   - VCC to ESP32 3.3V (red wire)
   - GND to ESP32 GND (black wire)
2. **Red LED:**
   - SIG to ESP32 GPIO19 (red wire)
   - VCC to ESP32 3.3V (red wire)
   - GND to ESP32 GND (black wire)
3. **Buzzer:**
   - SIG to ESP32 GPIO25 (blue wire)
   - VCC to ESP32 3.3V (red wire) [if buzzer needs separate power]
   - GND to ESP32 GND (black wire)
   - *Note:* Some buzzers are powered directly from the signal pin.

#### Step 11: Common Ground Verification

1. With power off, measure resistance between:
   - Battery negative
   - ESP32 GND
   - SIM808 GND
   - MPU6050 GND
   - LED GNDs
   - Buzzer GND
2. All should read <0.1Ω (continuity).

#### Step 12: Neat and Secure Wiring

1. Trim excess wire.
2. Use zip ties or adhesive mounts to secure wires.
3. Route wires away from moving parts and heat sources.
4. Label critical connections if helpful.

#### Step 13: Cancel Push Button (Phase 2)

1. Wire SW2 terminal 1 to **ESP32 GPIO4** (22 AWG yellow).
2. Wire SW2 terminal 2 to **ESP32 GND** (22 AWG black).
3. Optional: solder a **100 nF** ceramic capacitor across SW2 terminals for
   hardware debounce.
4. With power on, measure GPIO4: idle ≈ 3.3 V (internal pull-up); pressed = 0 V.
5. Mount SW2 in the 8 mm front-panel hole labeled "CANCEL" (see §14.17).

#### Step 14: Ai-Thinker VC-02-Kit Voice Module — UART1 + 5 V (Phase 2)

1. **Connect kit audio:** the Shopee kit includes a **microphone** and 8 Ω 2 W
   **speaker** (plug-and-play to the VC-02 board). Plug the microphone into
   MIC+/MIC− (required). Plug the speaker into SPK+/SPK− only if spoken reply
   prompts are wanted (not used by the alarm).
2. **Flash the voice firmware before final mounting.** The listing's `CN`
   variant ships with Chinese factory firmware. Flash Ai-Thinker's Standard EN
   firmware or build custom English firmware on the Ai-Thinker voice platform
   (Linux SDK `./build.sh update` → `uni_app_release_update.bin` → flash via the
   kit's USB/CH340C using `UniOneUpdateTool.exe`). Configure a wake word and a
   **cancel command with command ID `0x01`**, so the UART output is
   `5A 01 00 00 5B` (5-byte frame `5A <cmd> 00 00 <xor>`). Not programmable in
   Arduino IDE; Chinese/English only (no Tagalog).
3. Power off. Connect **VC-02-Kit VCC (pin 1 or 10)** to the **boosted 5.0 V
   rail (Boost VOUT+)** with 22 AWG red wire. The rail must measure **4.5–5.3 V**
   and be capable of **>500 mA**. **Never power the kit from the ESP32 3.3 V
   pin.** Connect VC-02 **GND (pins 5/9/11)** to **ESP32 GND** with 22 AWG black
   wire (common ground).
4. Place a **100 nF** ceramic capacitor (item 24) directly across VC-02 VCC
   (pin 1 or 10) and GND at the kit. Add a 100–470 µF bulk capacitor near the kit if
   power leads are long. Keep the kit away from the boost converter's switching
   node and antenna cables.
5. **UART1 wiring:** connect **VC-02-Kit pin 12 (TX1, 3.3 V logic) → ESP32
   GPIO32 (UART1 RX)** (22 AWG green). Optional: connect **ESP32 GPIO33 (UART1
   TX) → VC-02-Kit pin 13 (RX1)** (22 AWG blue); the firmware never transmits,
   so this wire is unnecessary — leave it unconnected, and disconnect it if
   fitted before flashing via the kit's USB port.
6. **Do not connect** VC-02 I²C pins 16/17 (SCL/SDA) or 5 V-level pins 18/19
   (SCL_5V/SDA_5V) to the ESP32. The MPU6050 remains the only I²C device on
   GPIO21/22. Never connect 5 V to ESP32 GPIOs.
7. Power on with the USB serial console open at 115200. The boot log should show
   `[BOOT] Voice UART ready: VC-02 on UART1 115200 8N1 (RX GPIO32 / TX GPIO33)`
   followed by `[BOOT] Voice presence is not probed over UART — button cancel
   always active`. **There is no "detected" message** — UART cannot be probed.
   `STATUS` reports the UART configuration, not physical presence.
8. **Bench check:** trigger an impact, wait for the countdown, say the wake word
   then the configured cancel keyword. Expect `[CONFIRMATION] Cancelled by voice
   command` with green LED ON and no SMS. If it fails, verify raw frames with a
   **3.3 V** USB-TTL adapter on TX1/GND at 115200: wake word → `5A 00 00 00 5A`;
   cancel → `5A 01 00 00 5B`.
9. Mount the kit on the reserved ~45×40 mm space (§14.17) with the microphone
   opening facing the front panel and unobstructed, and keep the kit's USB port
   accessible for future voice-firmware updates.

#### Step 15: Battery Monitor Divider (Phase 2)

1. Connect **R1 (100 kΩ, 1%)** from the **switched rail** (SW1 output / SIM808
   BAT+ node — after the switch) to a junction on **ESP32 GPIO34**.
2. Connect **R2 (100 kΩ, 1%)** from the GPIO34 junction to **ESP32 GND**.
3. Connect **C1 (100 nF)** from the GPIO34 junction to **ESP32 GND**, placed close
   to the ESP32.
4. With power off, verify R1 ≈ 100 kΩ, R2 ≈ 100 kΩ, and no short to adjacent pins.
5. With power on (pack ≤ 4.2 V), measure **GPIO34 ≤ 2.1 V** vs GND before running
   the firmware. Never connect GPIO34 directly to the battery rail.

---

### 1.15 Enclosure Layout (from 14_ENCLOSURE_LAYOUT.md)

#### 14.1 Enclosure Specifications

- **Model:** IP65 ABS Weatherproof Enclosure
- **Dimensions:** 160 × 160 × 90 mm (external)
- **Internal usable space:** ~150 × 150 × 80 mm (accounting for wall thickness and lid)
- **Lid:** Transparent (allows LED visibility)
- **Material:** ABS plastic
- **Sealing:** Gasket + 4-6 screws
- **Color:** Typically gray or black

#### 14.2 Component Dimensions (Approximate)

| Component | Approx. Size (mm) | Notes |
|-----------|-------------------|-------|
| ESP32 Dev Board with Terminal Block | 55 × 28 × 15 | With USB and headers |
| MPU6050 Breakout | 20 × 15 × 5 | Small, can be mounted anywhere |
| SIM808 Module | 50 × 30 × 10 | With pins, needs antenna connectors |
| SIM808 GPS Antenna | 25 × 25 × 8 | Ceramic patch, cable ~100mm |
| SIM808 GSM Antenna | 15 × 15 × 5 | Small PCB, cable ~100mm |
| Li-Po Pack (2× parallel) | 70 × 35 × 10 | Two cells side-by-side |
| TP4056 Board | 30 × 20 × 8 | USB-C on edge |
| Boost Converter | 45 × 25 × 15 | With pot and heatsink |
| Grove LEDs (each) | 20 × 20 × 12 | Panel-mount, 8mm hole |
| Buzzer | 12 × 12 × 8 | Panel-mount, 6-8mm hole |
| Rocker Switch | 15 × 10 × 12 | Panel-mount, 12mm hole |
| Cancel Push Button SW2 (Phase 2) | 12 × 12 × 10 | Panel-mount, 8mm hole |
| Ai-Thinker VC-02-Kit Voice Module (Phase 2) | 42.2 × 35.6 × ~12 | DIP-19 dev board; near ESP32; kit USB accessible for flashing; microphone opening unobstructed; 5 V VCC + 100 nF |
| Battery Divider R1/R2/C1 (Phase 2) | 15 × 10 × 5 | 2× 100 kΩ + 100 nF near ESP32 GPIO34 |
| Wiring harness | Variable | Allow space for cable routing |

#### 14.3 Recommended Layout (Top-Down View)

```text
┌─────────────────────────────────────────────────────────────────┐
│                    ENCLOSURE (160×160)                          │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    GPS ANTENNA (top center)             │   │
│  │  ⬤                                                       │   │
│  │                                                           │   │
│  │  ┌─────────┐                     ┌─────────┐             │   │
│  │  │  ESP32  │                     │ SIM808  │             │   │
│  │  │  (center)                   │(right)  │             │   │
│  │  └─────────┘                     └────┬────┘             │   │
│  │         │                              │                 │   │
│  │  ┌──────▼──────┐         ┌─────────────▼──────┐          │   │
│  │  │  Boost Conv. │         │  Battery Pack     │          │   │
│  │  │  (left)      │         │  (bottom left)    │          │   │
│  │  └─────────────┘         └────────────────────┘          │   │
│  │                                                           │   │
│  │  ┌─────┐  ┌─────┐     ┌─────┐  ┌─────┐  ┌──────┐         │   │
│  │  │ GLED│  │ RLED│     │ BUZ │  │ USB │  │ SWITCH│        │   │
│  │  │(left)   │(right)    │(mid)  │(mid)  │(right)        │   │
│  │  └─────┘  └─────┘     └─────┘  └─────┘  └──────┘         │   │
│  │                                                           │   │
│  │                    GSM ANTENNA (right side)               │   │
│  │                                                         ⬤  │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

#### 14.4 Detailed Placement Coordinates

Using bottom-left of internal space as origin (0,0), dimensions in mm:

| Component | X (mm) | Y (mm) | Z/Height | Mounting Method |
|-----------|--------|--------|----------|-----------------|
| ESP32 with Terminal Block | 50 | 50 | 15 | Standoffs (3mm) + screws |
| MPU6050 | 60 | 70 | 5 | Double-sided tape on ESP32 or separate standoffs |
| SIM808 | 110 | 50 | 10 | Standoffs (3mm) + screws |
| GPS Antenna | 75 | 80 | 8 | Adhesive on lid (top center) |
| GSM Antenna | 135 | 40 | 5 | Adhesive on right wall |
| Battery Pack | 20 | 20 | 10 | Velcro straps or foam block |
| Boost Converter | 20 | 60 | 15 | Standoffs + screws |
| TP4056 | 20 | 80 | 8 | Hot glue or standoffs |
| Green LED | 40 | 130 | 12 | Panel-mount in lid/wall |
| Red LED | 100 | 130 | 12 | Panel-mount in lid/wall |
| Buzzer | 70 | 130 | 8 | Panel-mount in lid/wall |
| Rocker Switch | 130 | 130 | 12 | Panel-mount in right wall |
| USB-C (ESP32) | 50 | 10 | - | Cutout in left wall |
| USB-C (TP4056) | 20 | 10 | - | Cutout in left wall (or shared) |
| Cancel Push Button SW2 | 55 | 130 | 10 | Panel-mount, 8mm front hole |
| VC-02-Kit Voice Module (Phase 2) | 80 | 70 | 12 | Standoffs/adhesive near ESP32; keep microphone away from buzzer/boost; USB accessible |
| Battery Divider (Phase 2) | 45 | 40 | 5 | Small perfboard near ESP32 |

#### 14.5 Mounting Hole Pattern

**Internal standoffs (M3, 10mm height):**
- ESP32 with Terminal Block: 4 holes matching board (typically 2.54mm pitch, ~48×25mm)
- SIM808: 2-4 holes matching module
- Boost Converter: 2-4 holes
- TP4056: 2 holes

**Panel cutouts (in walls/lid):**
- Green LED: 8mm hole (check Grove LED spec)
- Red LED: 8mm hole
- Buzzer: 6-8mm hole + sound holes (3-4mm × 4-6)
- Rocker Switch: 12mm × 8mm rectangular (or per switch spec)
- Cancel Push Button SW2: 8mm hole (check switch body) — front panel
- VC-02 microphone opening: 2–3 mm acoustic hole or dedicated microphone mount on the front panel with water-resistant membrane/labyrinth (do not seal the microphone behind solid plastic); module sits inside with leads kept short
- USB-C ports: 9mm × 7mm rectangular
- Antenna cables: 3-4mm holes for cable pass-through

#### 14.6 Antenna Placement Critical Rules

1. **GPS Antenna (ceramic patch):**
   - Must have clear view of sky
   - Mount on **TOP of enclosure** (lid center)
   - Keep away from metal (>20mm)
   - Cable: route away from power wires
   - Ground plane: ideally on metal plate, but ABS is fine

2. **GSM Antenna:**
   - Mount on **side wall** (vertical orientation best)
   - Keep away from battery and boost converter (>30mm)
   - Cable: keep straight, avoid sharp bends
   - No metal shielding in radiation pattern

3. **General:**
   - Antennas must NOT touch each other
   - Maintain ≥30mm separation between GPS and GSM antennas
   - Keep cables away from high-current power wires

#### 14.7 LED Visibility

- **Transparent lid:** LEDs visible through lid if mounted on PCB facing up
- **Alternative:** Mount LEDs on side wall for external visibility
- **Recommended:** Panel-mount Grove LEDs on **front face** (160mm side)
  - Green left, Red right, Buzzer center
  - Clear labels: "NORMAL", "EMERGENCY"

#### 14.8 Buzzer Audibility

- **Sound holes:** Drill 4-6 holes of 3mm diameter in front of buzzer
- **Cover:** Optional fine mesh to keep insects out while allowing sound
- **Orientation:** Buzzer face toward holes, back against wall
- **Test:** Verify >80dB at 1m in free air

#### 14.9 Switch Access

- **Main power switch:** Mount on **right side wall** (easy access)
- **Orientation:** UP = ON (standard), DOWN = OFF
- **Label:** "POWER" with ON/OFF markings
- **Sealing:** Use switch with built-in boot or add rubber cover

#### 14.10 USB-C Access

Two USB-C ports needed:
1. **ESP32 USB-C:** For programming/debug (left side wall, lower)
2. **TP4056 USB-C:** For charging (left side wall, lower, near ESP32)

**Option A:** Two separate cutouts
**Option B:** Single cutout with internal USB-C hub (not recommended for waterproofing)

**Recommendation:** Two separate cutouts with cable glands or rubber grommets.

The TP4056 port is fed either from a USB-C wall/power-bank source or from the
**HBK Travel car charger, `C103 TYPE-C` variant (BOM item 20)** plugged into the
vehicle's accessory socket — both land on the same port, so one cutout per
device port is enough.

#### 14.11 Thermal Management

| Component | Heat Generation | Mitigation |
|-----------|-----------------|------------|
| Boost Converter | Moderate (1-2W) | Mount on wall with air gap, add small heatsink |
| TP4056 | Low-Moderate (1W charging) | Air gap, not enclosed in foam |
| SIM808 | Burst (up to 2W during TX) | Mount with air gap, avoid insulation |
| ESP32 | Low (0.5W) | Normal convection |
| Battery | Low (unless fast charge) | Not in foam, allow convection |

**Ventilation:** Small vent holes (2-3mm) with hydrophobic membrane (Gore-Tex type) if available, or labyrinth path to maintain IP65.

#### 14.12 Cable Routing

```text
Power cables (18-20 AWG): Thick, short, along walls
Signal cables (22-28 AWG): Bundled, away from power
Antenna cables: Separate, straight, no loops
USB cables: Strain relief at exit point
```

**Cable management:**
- Use adhesive cable tie mounts on enclosure walls
- Leave service loops (50mm) at each component
- Color-code or label wires at both ends

#### 14.13 Assembly Sequence

1. **Drill all holes** in enclosure (verify layout first with paper template)
2. **Install panel components** (LEDs, buzzer, switch, USB cutouts with glands)
3. **Mount standoffs** for PCBs
4. **Install antennas** (GPS on lid, GSM on side)
5. **Wire power system** (battery → switch → boost → ESP32; battery → SIM808; battery → TP4056)
6. **Wire signals** (I²C, UART, GPIO)
7. **Test outside enclosure** (fully functional)
8. **Install PCBs** on standoffs
9. **Secure battery** with Velcro/foam
10. **Route and tie wires**
11. **Apply sealant** to all penetrations
12. **Close lid**, torque screws evenly
13. **Final test** with enclosure closed

#### 14.14 Waterproofing Checklist (IP65)

- [ ] All panel cutouts sealed (O-rings, gaskets, or silicone)
- [ ] Cable glands tightened on all external cables
- [ ] Lid gasket clean and undamaged
- [ ] Screws torqued evenly (compress gasket uniformly)
- [ ] Antenna cables sealed at exit
- [ ] No gaps at corners
- [ ] Test: spray water (IPX5) - no ingress
- [ ] Test: dust (IP5X) - no ingress

#### 14.15 Serviceability Features

- **Battery removal:** Velcro straps, accessible through lid
- **SIM card access:** SIM808 accessible or SIM slot on enclosure exterior
- **ESP32 USB:** Accessible through side port
- **TP4056 USB:** Accessible for charging
- **Debug header:** Optional 4-pin header inside for serial debug
- **VC-02 kit access:** Mount so the kit's USB port and microphone are reachable before the lid is sealed (needed for voice-firmware flashing and diagnostics); no external cutout is required if the board can be unmounted for updates

#### 14.16 Dimension Verification

**Before drilling, verify:**
- [ ] Actual enclosure internal dimensions (may differ from spec)
- [ ] Actual component dimensions (measure with calipers)
- [ ] Standoff heights clear all components
- [ ] Lid closes without pressing on tall components
- [ ] Antennas don't hit lid when closed

**Tolerance:** Allow 2-3mm clearance on all sides.

#### 14.17 Phase 2 Additions (Installed)

Reserve/plan space for the implemented Phase 2 hardware:
- **Cancel push button SW2:** 8mm hole on front panel, left of/near Green LED,
  labeled "CANCEL"; wired to GPIO4 and GND (Step 13)
- **Ai-Thinker VC-02-Kit voice module:** ~45×40mm PCB space near ESP32 with the
  **5 V boost rail** and 100 nF decoupling at VCC/GND; UART1 TX1 pin 12 → GPIO32
  (GPIO33 → RX1 pin 13 optional); microphone opening facing the front panel (not
  sealed behind solid plastic) so voice commands are picked up; keep the
  microphone separated from the buzzer and boost converter and keep the kit USB
  port accessible for firmware updates
- **VC-02 microphone/speaker:** kit-supplied microphone and 8 Ω 2 W speaker are
  plug-and-play to the VC-02 board. Mount the microphone at the front-panel
  acoustic opening; the speaker is optional and only for spoken reply prompts
  (not part of the alarm)
- **Battery divider:** 2× 100 kΩ resistors + 100 nF capacitor on a small perfboard
  near ESP32 GPIO34/GND; keep leads short and away from antenna cables
- **Optional hardware debounce capacitor:** 100 nF across SW2 terminals

#### 14.18 Bill of Materials for Enclosure

| Item | Qty | Spec |
|------|-----|------|
| IP65 Enclosure | 1 | 160×160×90mm, transparent lid |
| M3 Standoffs (10mm) | 12-16 | Male-female + screws |
| M3 Screws | 20+ | Pan head |
| Cable Glands (M12) | 4-6 | For USB, antenna, power |
| Rubber Grommets | 4 | For LED/buzzer holes |
| Silicone Sealant | 1 tube | Electronics-safe (neutral cure) |
| Velcro Straps | 4 | Battery retention |
| Double-sided Foam Tape | 1 roll | Component mounting |
| Hydrophobic Vent | 1-2 | Optional, for pressure equalization |

#### 14.19 Layout Validation Checklist

- [ ] All components fit with 2mm clearance
- [ ] Antennas have clear radiation paths
- [ ] LEDs visible through lid/wall
- [ ] Buzzer audible through sound holes
- [ ] Switch accessible and operable
- [ ] USB ports accessible
- [ ] Battery removable
- [ ] SIM card accessible (if needed)
- [ ] Wiring has strain relief
- [ ] Heat-generating components have airflow
- [ ] Center of gravity stable
- [ ] Mounting holes for vehicle attachment (external brackets)
- [ ] **Phase 2:** SW2 panel-mounted and accessible from front panel
- [ ] **Phase 2:** VC-02-Kit mounted with 5 V power, 100 nF at VCC/GND, TX1→GPIO32, GND common, microphone opening unobstructed, USB reachable for flashing
- [ ] **Phase 2:** battery divider secured, GPIO34 ≤ 2.1 V, 100 nF fitted
- [ ] **Phase 2:** USB serial port accessible for configuration commands

#### 14.20 Final Notes

- Dimensions are **approximate** — measure your actual components.
- Create a **paper/cardboard mockup** before drilling.
- Take photos of final layout for future reference.
- Document any deviations from this guide.

---

### 1.16 Chapter 1–3 Prototype Guide (from 17_CHAPTER_1_TO_3_PROTOTYPE_GUIDE.md)

#### 17.1 Purpose

This guide explains what can be demonstrated for the **Chapter 1–3 defense/prototype presentation** now that Phase 2 is complete in firmware/design. It clearly identifies implemented features vs. out-of-scope items.

#### 17.2 Implemented Features (Phase 2 — Ready for Demo after Hardware Testing)

| Feature | Status | Demo Method |
|---------|--------|-------------|
| **Impact Detection** | Implemented | Shake/tap device; red LED + buzzer activate |
| **MPU6050 Processing** | Implemented | Serial monitor shows raw/dynamic acceleration |
| **ESP32 Processing** | Implemented | State machine visible on serial output |
| **Green LED (Normal)** | Implemented | ON during monitoring |
| **Red LED (Impact)** | Implemented | ON + flashing during countdown |
| **Buzzer Warning** | Implemented | Beeps on impact, pattern during countdown |
| **Push-Button Cancellation** | Implemented (Phase 2) | Press SW2 during countdown → green LED ON, red/buzzer OFF, no SMS |
| **Voice Cancellation** | Implemented (Phase 2) | VC-02-Kit on UART1; say wake word + configured cancel keyword during countdown → same cancel behavior (requires EN/custom firmware; CN kit default is Chinese) |
| **Battery Voltage Monitor** | Implemented (Phase 2) | Serial `[BAT]` line; `STATUS` command shows voltage and LOW flag |
| **Runtime Configuration** | Implemented (Phase 2) | Serial console `SETPHONE +63...`, `SETTHRESH 2.5`, `STATUS`, `HELP` (saved in NVS) |
| **GPS Acquisition** | Implemented | After 15 s, GPS fix shown on serial |
| **SIM808 SMS** | Implemented | SMS sent to configured number |
| **Emergency Countdown** | Implemented | 15-second timer visible on serial |
| **GPS in SMS** | Implemented | Lat/long + Google Maps link in SMS |
| **No-Fix Handling** | Implemented | SMS says "GPS unavailable (no fix)" |

#### 17.3 Features NOT in Scope

| Feature | Status | Notes |
|---------|--------|-------|
| **Mobile App / Dashboard** | Not in scope | Not required |
| **Telegram / Cloud** | Not in scope | No internet connectivity |
| **LCD / OLED Display** | Not in scope | Not in BOM |
| **Speaker / Audio Output** | Not in scope | Alarm uses the separate buzzer; VC-02 optional reply speaker is not used for emergency prompts |

#### 17.4 Demo Script for Defense

**Duration:** ~5-10 minutes

##### 1. Power-On & Initialization (1 min)

- Ensure the pack is charged and the EMS number is configured (`STATUS` over USB serial)
- Close main power switch
- Show serial monitor: BOOT → SELF_TEST → MONITORING, plus Phase 2 boot lines
  (`[BOOT] Voice UART ready: VC-02 on UART1 115200 8N1 (RX GPIO32 / TX GPIO33)`,
  `[BOOT] Voice presence is not probed over UART — button cancel always active`,
  `[CFG] ...`, `[BAT] Pack voltage: ...`)
- Green LED ON, Red LED OFF, buzzer silent

##### 2. Normal Monitoring (30 sec)

- Device at rest on table
- Serial shows acceleration magnitude ~1.0g
- Dynamic magnitude ~0.0g
- No impact detection
- Type `STATUS` and show state, threshold, masked phone, battery voltage, voice
  UART configuration (no presence probe), GPS fix

##### 3. Impact Detection (1 min)

- Tap/shake device firmly (simulate impact)
- Red LED turns ON immediately
- Buzzer emits warning beep
- Serial shows: "IMPACT DETECTED!"
- State: IMPACT_DETECTED → CONFIRMATION_WINDOW

##### 4. 15-Second Countdown & Cancellation (2 min)

- Red LED flashes every 500ms
- Buzzer chirps (50 ms) once per second
- Serial prints `[CONFIRM] 14 s remaining` … down to `0 s remaining`
- **Demo 4a — Button cancel:** short-shake again and press SW2 during the
  countdown → serial shows `[CONFIRMATION] Cancelled by push button`; red LED and
  buzzer stop, green LED returns, **no SMS sent**
- **Demo 4b — Voice cancel:** short-shake again, say the wake word and then the
  configured cancel keyword (EN/custom firmware required) during the countdown →
  serial shows `[CONFIRMATION] Cancelled by voice command`; same reset. Confirm the
  VC-02 microphone is unobstructed and the kit is powered from 5 V.
- **Demo 4c — Timeout:** short-shake again and do not cancel → countdown reaches
  `0 s remaining` and proceeds to GPS acquisition

##### 5. GPS Acquisition (30 sec - 1 min)

- After 15s (when not cancelled), system enters GPS_ACQUISITION
- Serial shows GPS polling
- Wait for fix (outdoor recommended)
- Show latitude/longitude on serial

##### 6. SMS Emergency Notification (30 sec)

- System enters SMS_SENDING
- Serial shows AT command sequence
- Recipient phone receives SMS
- Show SMS content:
  ```
  EMERGENCY ALERT: possible vehicle impact.
  Lat: 14.XXXXXX, Lon: 121.XXXXXX
  https://maps.google.com/?q=14.XXXXXX,121.XXXXXX
  ```
  (If no fix: `Location: GPS unavailable (no fix)` — message still ≤160 chars)

##### 7. Emergency State (30 sec)

- System enters EMERGENCY state
- Periodic emergency beep pattern
- Red LED ON
- Cancel inputs are ignored here; only power cycle resets

##### 8. Runtime Configuration & Battery (30 sec, optional)

- Type `STATUS` → shows battery voltage and masked phone
- Type `SETTHRESH 2.5` → `[CFG] Impact threshold saved: 2.50 g`
- Reboot to show NVS persistence (do not expose actual phone number on screen)

##### 9. Reset Demonstration (30 sec)

- Power cycle (switch OFF then ON)
- System returns to MONITORING
- Green LED ON, Red LED OFF

#### 17.5 Technical Points to Emphasize

1. **Impact Detection Algorithm:**
   - Not simple threshold; uses dynamic magnitude (gravity removed)
   - Persistence check (3 consecutive samples)
   - Cooldown period (3s) prevents re-trigger; fresh cooldown after cancellation

2. **State Machine Architecture:**
   - State machine timed with `millis()` (blocking waits only in AT/beep helpers)
   - Clear states: BOOT → MONITORING → IMPACT_DETECTED → CONFIRMATION_WINDOW → GPS_ACQUISITION → SMS_SENDING → EMERGENCY
   - Confirmation window accepts push-button or VC-02 UART voice cancellation and returns to MONITORING

3. **Power Architecture:**
   - 1S2P Li-Po parallel (4000 mAh total)
   - TP4056 for charging only (NOT 5V regulator)
   - Boost converter (XL6009) to 5.0V for ESP32 VIN and VC-02-Kit VCC (4.5–5.3V, >500mA capability; 100 nF at the kit)
   - SIM808 powered directly from battery (3.7V)
   - VC-02-Kit draws ~56 mA standby / ~115 mA avg / 232 mA max active at 5 V with mic/speaker (datasheet); voice wake does not work from hibernation
   - Phase 2 battery monitor: 100 kΩ/100 kΩ divider + 100 nF on switched rail → GPIO34; low-battery warning below 3.60 V

4. **Communication:**
   - MPU6050 via I²C on GPIO21/22 (0x68) — the only I²C device
   - VC-02-Kit voice via UART1 on GPIO32 RX / GPIO33 TX (optional) at 115200 8N1, 3.3V logic; 5-byte frame `5A <cmd> 00 00 <xor>`, cancel ID 0x01
   - SIM808 via UART2 (GPIO16/17) at 115200 baud
   - SMS text mode, GPS via AT+CGNSINF
   - USB serial console at 115200 baud for runtime configuration (NVS persistence)

5. **Safety Features:**
   - 15-second cancellation window with push button (50 ms debounce) or VC-02 UART voice frame (`5A 01 00 00 5B`)
   - UART has no boot presence probe; absent/off/muted VC-02 sends no frames and is non-fatal (button still works); stale bytes flushed at window entry; malformed frames discarded
   - GPS timeout (30s) with fallback message
   - SMS retry (3 attempts, 2 s apart); invalid/missing number skips SMS with log and still enters EMERGENCY
   - No explicit watchdog configuration — ESP32 Arduino core defaults apply

#### 17.6 Hardware Walkthrough

Show the physical prototype:

1. **Enclosure** (IP65 ABS, 160×160×90mm)
2. **Main power switch** (right side)
3. **LED indicators** (Green = Normal, Red = Emergency)
4. **Buzzer** (audible alert)
5. **Cancel Push Button** (front panel, labeled CANCEL)
6. **GPS antenna** (top of enclosure)
7. **GSM antenna** (side of enclosure)
8. **USB-C ports** (ESP32 programming/config + TP4056 charging)
9. **Internal components:**
   - ESP32 38-pin Development Board with Terminal Block
   - MPU6050 breakout
   - SIM808 module
   - Ai-Thinker VC-02-Kit offline voice module (UART1 GPIO32/33) + kit microphone/speaker (plug-and-play)
   - Battery divider (2× 100 kΩ + 100 nF)
   - Boost converter
   - TP4056 charger
   - 2× Li-Po 2000mAh (parallel)

#### 17.7 Calibration Demonstration

Prepare/show calibration data (record actual values — do not pre-fill):
- Spreadsheet with test scenarios (stationary, driving, bumps, impacts)
- Maximum normal dynamic magnitude measured
- Threshold set with safety margin (default 2.5 g, adjustable with `SETTHRESH`)
- **False-positive results during driving: NOT YET TESTED** — log them in
  TESTING.md (tests T7–T12). Do not claim "zero false positives" until the
  driving tests have actually been run.

#### 17.8 Known Limitations (Honest Assessment)

1. **Cancellation only during the 15 s window** — button/voice ignored once GPS/SMS/EMERGENCY starts
2. **VC-02 voice requires English/custom firmware** — the listing's `CN` kit ships Chinese factory firmware; English or custom keywords must be flashed via Ai-Thinker's voice platform/update tool (not Arduino IDE; no Tagalog). A wake word plus command word is required; the cancel keyword must output command ID `0x01` (`5A 01 00 00 5B`)
3. **GPS requires sky view** — indoor demo will show "GPS unavailable (no fix)"
4. **SIM card must have load/coverage** — SMS fails without network; no valid EMS number skips SMS with log
5. **Threshold calibrated for specific vehicle** — needs re-tuning per vehicle (runtime `SETTHRESH` available)
6. **Battery reading is approximate** — ESP32 ADC accuracy not yet verified against multimeter (TESTING.md P5)
7. **No deep sleep** — continuous operation, GPS powered at boot; VC-02 adds ~56 mA at 5 V in standby (232 mA max active); total current draw **NOT MEASURED** (rough estimate 200–300 mA at the pack — UNVERIFIED)
8. **No low-battery shutdown** — warning only; below ~3.6 V behavior is unverified (F10)
9. **VC-02 safety/power** — supply must deliver >500 mA at 4.5–5.3 V; keep 5 V I²C pins unconnected; verify 5 V rail under load and microphone placement in vehicle noise (UART has no presence probe)

#### 17.9 Q&A Preparation

| Question | Answer |
|----------|--------|
| "How do you cancel a false alarm?" | Press SW2 or say the wake word + cancel keyword (VC-02 UART1) during the 15 s confirmation window; returns to monitoring with no SMS |
| "What if the voice module fails?" | UART has no boot probe; an absent/off/muted VC-02 sends no frames, so voice cancel is simply inactive and the push button still works (non-fatal). Check 5 V supply, GND, TX1→GPIO32, EN/custom firmware and mic |
| "What if GPS fails?" | Sends SMS with "GPS unavailable (no fix)" after the 30 s timeout |
| "How accurate is impact detection?" | Threshold-based impact detection (\|√(x²+y²+z²)−1g\| > 2.5 g default + 3-sample persistence); accuracy is **NOT YET VALIDATED** — it must be calibrated per vehicle (TESTING.md §9.5) |
| "Can it detect rollover?" | Not in Phase 2; gyroscope data available for future work |
| "Battery life?" | **NOT MEASURED** — depends on usage; total pack current and battery life are still **NOT TESTED** (see VALIDATION-REPORT.md) |
| "Why SMS not internet?" | Reliable in areas without data coverage; works on basic GSM |
| "How is the phone number configured?" | `SETPHONE +63XXXXXXXXXX` over USB serial, saved in ESP32 NVS (or compiled `EMS_PHONE_NUMBER` default); masked in logs |
| "How do you charge it in a vehicle?" | **HBK Travel car charger, `C103 TYPE-C` variant (BOM item 20)** → vehicle 12/24V accessory socket → USB-C → TP4056 input; main switch must be ON while charging (B+ sits after the switch) |

#### 17.10 Presentation Tips

- Keep serial monitor visible on screen
- Have a second phone ready to receive SMS
- Pre-charge batteries before demo
- Test GPS fix beforehand (cold start can take 30s)
- Configure the EMS number (`SETPHONE`) and threshold (`SETTHRESH`) before the demo; avoid showing the real phone number on screen
- Test button and VC-02 voice cancellation (wake word + cancel keyword; EN/custom firmware, microphone working) separately before the demo
- Bring backup USB cable and power bank
- Prepare slides showing block diagram, state machine, calibration data

#### 17.11 Summary

**Phase 2 implements the complete alert chain in firmware** (to be verified by
hardware testing — see TESTING.md):
- Detects impacts with a calibrated, persistence-checked algorithm
- Warns with LED + buzzer for 15 seconds
- Accepts push-button or VC-02 UART voice cancellation and returns to monitoring without SMS
- Monitors battery voltage and warns on serial below 3.60 V
- Supports runtime configuration of phone/threshold over USB serial with NVS persistence
- Acquires GPS location
- Sends emergency SMS with location
- Handles GPS/network/number failures with documented fallbacks

**Current status: NOT YET TESTED on hardware.** Firmware v2.1 is compile-verified
with PlatformIO only. Every claim above must be confirmed with the test procedures
in TESTING.md before it is presented as working.

---

### 1.17 Final Build Checklist (from 19_FINAL_BUILD_CHECKLIST.md)

#### 19.1 Hardware Checklist

| # | Component | Verified | Notes |
|---|-----------|----------|-------|
| H1 | ESP32 38-pin Development Board with Terminal Block | ☐ | Model: __________ |
| H2 | MPU6050 Breakout (soldered) | ☐ | I²C address 0x68 |
| H3 | SIM808 Module + Antennas | ☐ | GPS + GSM antennas |
| H4 | Grove LED Green | ☐ | Panel mounted |
| H5 | Grove LED Red | ☐ | Panel mounted |
| H6 | Li-Po 3.7V 2000mAh ×2 | ☐ | Matched voltage <0.1V |
| H7 | TP4056 USB-C Charger | ☐ | Protection IC verified |
| H8 | Boost Converter XL6009E1 | ☐ | Set to 5.0V; verify >500mA capability for ESP32 + VC-02 |
| H9 | Buzzer | ☐ | Type: active/passive |
| H10 | Mini Rocker Switch | ☐ | DC rated |
| H11 | Tinned Copper Wire (spool) | ☐ | Various AWG |
| H12 | USB Type-C Cable | ☐ | Data + power |
| H13 | DT-830D Multimeter | ☐ | Calibrated |
| H14 | IP65 Enclosure 160×160×90 | ☐ | Gasket + screws |
| H15 | Dupont Wire Kit | ☐ | Prototyping |
| H16 | TNT SIM Card (registered) | ☐ | Balance + coverage |
| H17 | Cancel Push Button SW2 (Phase 2) | ☐ | Normally-open, 8 mm panel hole |
| H18 | Ai-Thinker VC-02-Kit voice module + microphone (Phase 2) | ☐ | 5 V supply >500mA; UART1 3.3 V logic; EN/custom firmware; cancel frame `5A 01 00 00 5B`; kit mic + speaker included (plug-and-play) |
| H19 | 100 kΩ 1% Resistors ×2 (Phase 2) | ☐ | Battery divider R1/R2 |
| H20 | 100 nF Ceramic Capacitors ×3 (Phase 2) | ☐ | ADC filter C1 + optional SW2 debounce + VC-02 VCC–GND decoupling |

#### 19.2 Power Architecture Checklist

| # | Check | Verified | Reading |
|---|-------|----------|---------|
| P1 | Battery pack voltage | ☐ | _____ V |
| P2 | Cell voltage match | ☐ | Δ = _____ V |
| P3 | Boost converter output (no load) | ☐ | _____ V |
| P4 | Boost output under ESP32 + VC-02 load (4.5–5.3 V, >500 mA capable) | ☐ | _____ V |
| P5 | SIM808 supply voltage | ☐ | _____ V |
| P6 | TP4056 charge voltage | ☐ | _____ V |
| P7 | TP4056 charge current | ☐ | _____ mA |
| P8 | Common ground continuity | ☐ | _____ Ω |
| P9 | Main switch operation | ☐ | ☐ ON ☐ OFF |
| P10 | No short circuits (power rails) | ☐ | |
| P11 | Battery divider midpoint at GPIO34 (≤ 2.1 V at 4.2 V pack) | ☐ | _____ V |
| P12 | GPIO34 reading matches pack/2 (power off: R1≈R2≈100 kΩ) | ☐ | R1=_____ Ω R2=_____ Ω |
| P13 | VC-02-Kit VCC at 5 V rail under load (4.5–5.3 V); 100 nF at VCC–GND; ripple ≤50 mV if measurable | ☐ | _____ V |

#### 19.3 Wiring Checklist

| # | Connection | Verified | Wire AWG/Color |
|---|------------|----------|----------------|
| W1 | Battery BAT+ → Switch → TP4056 B+ and SIM808 BAT+ | ☐ | _____ |
| W2 | Battery BAT- → TP4056 B- and SIM808 BAT- | ☐ | _____ |
| W3 | TP4056 OUT+ → Boost VIN+ and TP4056 OUT- → Boost VIN- | ☐ | _____ |
| W4 | Boost VOUT+ → ESP32 VIN and Boost VOUT- → ESP32 GND | ☐ | _____ |
| W5 | ESP32 3.3V → MPU6050 VCC | ☐ | _____ |
| W6 | ESP32 GND → MPU6050 GND | ☐ | _____ |
| W7 | ESP32 GPIO21 → MPU6050 SDA | ☐ | _____ |
| W8 | ESP32 GPIO22 → MPU6050 SCL | ☐ | _____ |
| W9 | 4.7kΩ pull-up SDA → 3.3V (only if breakout lacks pull-ups) | ☐ | _____ |
| W10 | 4.7kΩ pull-up SCL → 3.3V (only if breakout lacks pull-ups) | ☐ | _____ |
| W11 | ESP32 GPIO16 → SIM808 TXD | ☐ | _____ |
| W12 | ESP32 GPIO17 → SIM808 RXD | ☐ | _____ |
| W13 | ESP32 GND → SIM808 GND | ☐ | _____ |
| W14 | SIM808 VMCU → 3.3V (logic level) | ☐ | _____ |
| W15 | ESP32 GPIO18 → Green LED SIG | ☐ | _____ |
| W16 | ESP32 3.3V → Green LED VCC | ☐ | _____ |
| W17 | ESP32 GND → Green LED GND | ☐ | _____ |
| W18 | ESP32 GPIO19 → Red LED SIG | ☐ | _____ |
| W19 | ESP32 3.3V → Red LED VCC | ☐ | _____ |
| W20 | ESP32 GND → Red LED GND | ☐ | _____ |
| W21 | ESP32 GPIO25 → Buzzer SIG | ☐ | _____ |
| W22 | ESP32 3.3V → Buzzer VCC (if needed) | ☐ | _____ |
| W23 | ESP32 GND → Buzzer GND | ☐ | _____ |
| W24 | 1000µF 25V across SIM808 BAT+/BAT- (polarity correct) | ☐ | _____ |
| W25 | ESP32 GPIO4 → SW2 terminal 1 | ☐ | _____ |
| W26 | SW2 terminal 2 → ESP32 GND | ☐ | _____ |
| W27 | 100 nF across SW2 terminals (optional debounce) | ☐ | _____ |
| W28 | VC-02-Kit TX1 (pin 12) → ESP32 GPIO32 (UART1 RX) | ☐ | _____ |
| W29 | ESP32 GPIO33 (UART1 TX) → VC-02-Kit RX1 (pin 13, optional/unused) | ☐ | _____ |
| W30 | Boost VOUT+ 5.0V → VC-02-Kit VCC (pin 1 or 10), >500 mA rail | ☐ | _____ |
| W31 | VC-02-Kit GND (pins 5/9/11) → ESP32 GND | ☐ | _____ |
| W32 | SW1 output (switched rail) → R1 100 kΩ → GPIO34 junction | ☐ | _____ |
| W33 | GPIO34 junction → R2 100 kΩ → ESP32 GND | ☐ | _____ |
| W34 | GPIO34 junction → C1 100 nF → ESP32 GND | ☐ | _____ |
| W35 | VC-02-Kit VCC (pin 1 or 10) → 100 nF → GND (at kit; optional 100–470 µF bulk) | ☐ | _____ |

#### 19.4 Software Checklist

| # | Item | Verified | Notes |
|---|------|----------|-------|
| S1 | ESP32 board package installed | ☐ | Version: _____ |
| S2 | Firmware compiled (no errors) | ☐ | v2.1 Phase 2 |
| S3 | EMS phone configured (`SETPHONE` saved in NVS or `EMS_PHONE_NUMBER`) | ☐ | Masked: +63******____ |
| S4 | GPIO pins match hardware | ☐ | Verified in config.h |
| S5 | MPU6050 init successful | ☐ | Serial: "MPU6050 OK" |
| S6 | SIM808 AT commands respond | ☐ | Serial: "SIM808 OK" |
| S7 | SIM808 CPIN READY | ☐ | |
| S8 | SIM808 CREG registered | ☐ | |
| S9 | GPS acquisition works | ☐ | Fix: Y/N, Time: _____ s |
| S10 | Test SMS sent successfully | ☐ | Received: Y/N |
| S11 | Impact threshold calibrated | ☐ | Value: _____ g |
| S12 | 15s countdown works | ☐ | Verified on serial |
| S13 | False positive test passed | ☐ | 0-1 per 10 km |
| S14 | GPS unavailable handled | ☐ | SMS: "GPS unavailable (no fix)" |
| S15 | SMS retry mechanism tested | ☐ | 3 retries |
| S16 | Emergency state entered | ☐ | After SMS |
| S17 | Power cycle resets to monitoring | ☐ | |
| S18 | Push-button cancellation works (no SMS) | ☐ | Serial: "Cancelled by push button" |
| S19 | VC-02 UART boot log shown (no presence probe); EN/custom firmware + cancel keyword frame confirmed | ☐ | Serial: "[BOOT] Voice UART ready: VC-02 on UART1 115200 8N1 (RX GPIO32 / TX GPIO33)"; USB-TTL: `5A 01 00 00 5B` |
| S20 | Voice cancellation works (no SMS) | ☐ | Serial: "Cancelled by voice command" |
| S21 | Battery voltage shown in boot/STATUS, matches multimeter | ☐ | Pack _____ V, STATUS _____ V |
| S22 | Low-battery warning below 3.60 V (bench supply) | ☐ | Serial: "[BAT] LOW BATTERY" |
| S23 | `SETPHONE` / `SETTHRESH` persist across reboot (NVS) | ☐ | `STATUS` after reset |
| S24 | Invalid phone/number/threshold rejected | ☐ | Usage message printed |

#### 19.5 Mechanical Checklist

| # | Item | Verified | Notes |
|---|------|----------|-------|
| M1 | Enclosure layout verified | ☐ | Components fit |
| M2 | Antenna placement optimal | ☐ | GPS top, GSM side |
| M3 | GPS antenna sky view clear | ☐ | No metal obstruction |
| M4 | GSM antenna clear | ☐ | Away from battery |
| M5 | LED visibility confirmed | ☐ | Through lid/wall |
| M6 | Buzzer audibility >80dB@1m | ☐ | Sound holes drilled |
| M7 | Main switch accessible | ☐ | Labeled ON/OFF |
| M8 | USB-C ports accessible | ☐ | ESP32 + TP4056 |
| M9 | Cable glands installed | ☐ | IP65 maintained |
| M10 | Cable strain relief | ☐ | Zip ties/mounts |
| M11 | Battery secured (Velcro) | ☐ | No movement |
| M12 | Components on standoffs | ☐ | No shorts |
| M13 | Silicone sealant applied | ☐ | All penetrations |
| M14 | Enclosure closes fully | ☐ | No pressure on components |
| M15 | Screws torqued evenly | ☐ | Gasket compressed |
| M16 | VC-02 microphone opening unobstructed; kit USB reachable for flashing | ☐ | Not behind solid plastic; separate from buzzer/boost |

#### 19.6 Integration Test Results

> **STATUS: ALL TESTS BELOW ARE NOT YET TESTED.** Record the actual result and
date for each; never mark a box PASS without a real observation.

| Test | Pass/Fail | Notes |
|------|-----------|-------|
| T1: Normal monitoring (green LED) | ☐ ☐ | |
| T2: Impact detection (tap test) | ☐ ☐ | |
| T3: 15s countdown (LED + buzzer) | ☐ ☐ | |
| T4: GPS fix acquired | ☐ ☐ | Time: _____ s |
| T5: Emergency SMS with GPS | ☐ ☐ | Format verified |
| T6: GPS unavailable SMS | ☐ ☐ | Indoor test |
| T7: Hard braking no trigger | ☐ ☐ | 3+ tests |
| T8: Speed bump no trigger | ☐ ☐ | 3+ tests |
| T9: Pothole no trigger | ☐ ☐ | 3+ tests |
| T10: Power cycle reset | ☐ ☐ | |
| T11: Repeated impacts (only one SMS) | ☐ ☐ | |
| T12: False positive driving (0-1 triggers / 10 km) | ☐ ☐ | Optional IP65 spray check if needed |
| P1: Push-button cancel during window | ☐ ☐ | No SMS; green LED ON |
| P2: Button debounce / bounce rejection | ☐ ☐ | Contact bounce does not cancel |
| P3: VC-02 voice cancel during window (wake word + cancel keyword) | ☐ ☐ | No SMS; green LED ON; `Cancelled by voice command` |
| P4: VC-02 absent/off (fail-safe) | ☐ ☐ | No UART frames (no probe); button still works |
| P5: Battery voltage accuracy vs multimeter | ☐ ☐ | Multimeter _____ V / STATUS _____ V |
| P6: Low-battery warning below 3.60 V | ☐ ☐ | `[BAT] LOW BATTERY` |
| P7: Serial config persists across reboot (NVS) | ☐ ☐ | SETPHONE / SETTHRESH |
| P8: Cancel → re-trigger after cooldown | ☐ ☐ | Second alert works |
| P9: Cancel ignored after 15 s timeout | ☐ ☐ | SMS still sends |

#### 19.7 Documentation Checklist

| # | Document | Created | Reviewed |
|---|----------|---------|----------|
| D1 | SETUP.md | ☐ | ☐ |
| D2 | BOM.md | ☐ | ☐ |
| D3 | SYSTEM-ARCHITECTURE.md | ☐ | ☐ |
| D4 | BLOCK-DIAGRAM.md | ☐ | ☐ |
| D5 | FLOWCHART.md | ☐ | ☐ |
| D6 | WIRING.md | ☐ | ☐ |
| D7 | STACKS.md | ☐ | ☐ |
| D8 | FIRMWARE.md | ☐ | ☐ |
| D9 | TESTING.md | ☐ | ☐ |
| D10 | TROUBLESHOOTING.md | ☐ | ☐ |
| D11 | VALIDATION-REPORT.md | ☐ | ☐ |

#### 19.8 Calibration Data Record

| Scenario | Max Dynamic (g) | RMS (g) | 99th %ile (g) | Date |
|----------|-----------------|---------|---------------|------|
| Stationary | | | | |
| Engine Idle | | | | |
| Smooth Road | | | | |
| Rough Road | | | | |
| Speed Bump | | | | |
| Hard Braking | | | | |
| Hard Accel | | | | |
| Sharp Turn | | | | |
| **Max Normal** | | | | |
| **Controlled Impact (avg)** | | | | |

**Final IMPACT_THRESHOLD_G = _______ g** (max_normal + 0.5g margin)

Store the calibrated threshold with `SETTHRESH <g>` (saved to NVS) or update
`IMPACT_THRESHOLD_G` in config.h; record the resulting value above.

#### 19.9 Known Issues / Deviations

| # | Issue | Mitigation / Note |
|---|-------|-------------------|
| 1 | | |
| 2 | | |
| 3 | | |
| 4 | | |
| 5 | | |

#### 19.10 Sign-Off

**Built by:** _________________________ **Date:** ___________

**Tested by:** _________________________ **Date:** ___________

**Approved for Defense:** ☐ Yes ☐ No

**Comments:**
________________________________________________________________
________________________________________________________________
________________________________________________________________

#### 19.11 Quick Reference: Critical Values

| Parameter | Value | Location |
|-----------|-------|----------|
| ESP32 GPIO (SDA/SCL) | 21 / 22 | config.h |
| ESP32 GPIO (UART2 RX/TX — SIM808) | 16 / 17 | config.h |
| ESP32 GPIO (UART1 RX/TX — VC-02) | 32 / 33 (TX optional) | config.h |
| ESP32 GPIO (Green/Red/Buzzer) | 18 / 19 / 25 | config.h |
| ESP32 GPIO (Cancel Button) | 4 (INPUT_PULLUP, active LOW) | config.h |
| ESP32 GPIO (Battery ADC) | 34 (ADC1_CH6, input-only) | config.h |
| VC-02 UART1 / 5 V supply | 115200 8N1, 3.3 V logic; 5.0 V (4.5–5.3 V), >500 mA; 100 nF at VCC–GND | BOM item 22 / WIRING §6.10 |
| VC-02 voice frame / cancel ID | `5A <cmd> 00 00 <xor>`; cancel = `5A 01 00 00 5B` (command `0x01`) | FIRMWARE §8.4 |
| IMPACT_THRESHOLD_G | _______ g (default 2.5 g) | NVS `SETTHRESH` / config.h |
| IMPACT_PERSISTENCE | 3 samples | config.h |
| IMPACT_COOLDOWN_MS | 3000 ms | config.h |
| CONFIRMATION_WINDOW_MS | 15000 ms | config.h |
| GPS_TIMEOUT_MS | 30000 ms | config.h |
| BUTTON_DEBOUNCE_MS | 50 ms | config.h |
| VOICE_POLL_MS | 100 ms | config.h |
| BATTERY_DIVIDER_RATIO | 2.0 (100k/100k) | config.h |
| BATTERY_WARN_MV | 3600 mV | config.h |
| EMS Phone Number | `SETPHONE` (NVS) / `EMS_PHONE_NUMBER` | config.h |
| Boost Converter Output | 5.00 V (shared ESP32 VIN + VC-02 VCC; 4.5–5.3 V, >500 mA) | Measured |
| Battery Pack (1S2P) | 3.7V / 4000mAh | BOM |
| SIM808 Supply | 3.5-4.2 V | Direct from battery |

#### 19.12 First Test to Perform After Assembly

**Electrical Tests (E1–E15)** (Section 9.2) before any firmware upload, then the
Phase 2 checks (P11–P13, W25–W35, S18–S24, P1–P9).

**Then:** follow the calibration procedure (TESTING.md §9.5) using the serial monitor → Record stationary data → Verify magnitude ≈ 1.0 g and dynamic ≈ 0.0 g at rest (self-test passes).

**Then:** Upload full firmware v2.1 → Open serial monitor at 115200 baud → Power on → Verify state sequence: BOOT → SELF_TEST → MONITORING → Green LED ON; run `STATUS` and configure `SETPHONE` / `SETTHRESH`; test button and VC-02 voice cancellation (EN/custom firmware; wake word + cancel keyword), battery reading, and low-battery warning before running the T/P test matrix.

---

*End of SETUP.md*
