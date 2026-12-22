# Bill of Materials (BOM)

## IoT-Based Vehicle Impact Detection System

---

### 2.1 Component List

| # | Component | Qty | Verified Specs | Notes | Product Link |
|---|-----------|-----|----------------|-------|--------------|
| 1 | ESP32 38-pin Development Board with Terminal Block | 1 | Generic 38-pin variant with terminal blocks, main MCU | **TBD: exact model/pinout** | [Lazada - ESP32 38-pin Expansion Board](https://www.lazada.com.ph/products/expansion-board-for-30pin-38pin-esp32-development-board-terminal-block-type-i4540319304-s26017613003.html) |
| 2 | MPU6050 Breakout | 1 | Soldered variant, I²C, accelerometer + gyroscope | Impact detection | [Lazada - MPU6050](https://www.lazada.com.ph/products/triple-axis-accelerometer-and-gyro-breakout-mpu6050-i309260737-s609286653.html) |
| 3 | SIM808 Module | 1 | GSM + GPS, TTL UART, DC044/V_IN/Li-Po inputs | Antennas included | [Lazada - SIM808](https://www.lazada.com.ph/products/pdp-i141829650-s161561560.html) |
| 4 | Grove LED — Green | 1 | Module form factor | Normal status | [Lazada - Grove LED](https://www.lazada.com.ph/products/grove-blue-red-green-purple-led-arduino-raspberry-pi-compatible-i1932813041-s8305193829.html) |
| 5 | Grove LED — Red | 1 | Module form factor | Emergency status | [Lazada - Grove LED](https://www.lazada.com.ph/products/grove-blue-red-green-purple-led-arduino-raspberry-pi-compatible-i1932813041-s8305193829.html) |
| 6 | Li-Po Battery 3.7V 2000 mAh | 2 | **PARALLEL / 1S2P** | Nominal 3.7V, Full 4.2V, ~4000 mAh | [Lazada - PKCELL Li-Po](https://www.lazada.com.ph/products/pkcell-lithium-ion-polymer-battery-37v-500mah-2000mah-dashcamwireless-keyboard-battery-i315312163-s17644383464.html) |
| 7 | TP4056 USB-C Charger | 1 | 5V input, ~1A charge, protection circuit | **Charger only, NOT 5V regulator** | [Lazada - TP4056](https://www.lazada.com.ph/products/type-c-micro-usb-5v-1a-18650-tp4056-lithium-battery-charger-module-charging-board-with-protection-i109875975-s12903019466.html) |
| 8 | Boost Converter | 1 | XL6009E1 / LM2577-type | Boost 3.7V → 5.0V for ESP32 VIN + VC-02 voice kit 5 V rail | [Lazada - Boost Converter](https://www.lazada.com.ph/products/pdp-i127879529-s137115635.html) |
| 9 | Buzzer | 1 | Active/passive TBD | Audible warning | [Lazada - Buzzer](https://www.lazada.com.ph/products/pdp-i3474748260-s17874906532.html) |
| 10 | Miniature Rocker Switch | 1 | ON-OFF, main power | Switch main positive supply | [Lazada - Rocker Switch](https://www.lazada.com.ph/products/pdp-i3015510213-s14819033850.html) |
| 11 | Tinned Copper Wire | 1 spool | Multiple AWG options | Power + signal wiring | [Lazada - Tinned Wire](https://www.lazada.com.ph/products/model-1007-18awg-20awg-22-awg-24awg-tinned-copper-wire-5-color-spool-i3154761672-s16587708998.html) |
| 12 | USB Type-C Cable | 1+ | Power + data variants | ESP32 programming, TP4056 charging | [Lazada - USB-C Cable](https://www.lazada.com.ph/products/usb-type-c-data-cable-i2990384044-s14655790370.html) |
| 13 | DT-830D Digital Multimeter | 1 | Yellow variant | Voltage, continuity, resistance | [Lazada - DT-830D](https://www.lazada.com.ph/products/dt-830b-dt-830d-digital-multimeter-lcd-acdc-7501000v-mini-portable-multimeter-for-ohm-voltmeter-aneng-620a-47-inch-large-lcd-screen-automatic-manual-intelligent-true-rms-digital-multimeter-i2292363253-s14093338657.html) |
| 14 | IP65 ABS Enclosure | 1 | 160 × 160 × 90 mm, transparent lid | Weatherproof housing | [Lazada - Enclosure](https://www.lazada.com.ph/products/weatherproof-enclosure-ip65-nema-4-abs-transparent-lid-i2906352389-s15191892279.html) |
| 15 | Dupont Wire Kit | 1 | Assorted | Prototyping only | [Lazada - Dupont Kit](https://www.lazada.com.ph/products/pdp-i2658568071-s12646800983.html) |
| 16 | TNT SIM Card | 1 | Registered | GSM/SMS testing | (User supplied) |
| 17 | Electrolytic Capacitor 1000µF 25V | 1 | Low ESR preferred, 25V min | SIM808 input decoupling (smooths 2A TX bursts) | [Lazada - 1000uF 25V](https://www.lazada.com.ph/products/pdp-i4246157653-s23691141314.html) |
| 18 | 4.7 kΩ Resistor | 0–2 | ¼W, any tolerance | I²C pull-ups — **only if your MPU6050 breakout has none** (most GY-521-style boards already do). See WIRING.md 6.2 | (Not needed if breakout has pull-ups) |
| 19 | Heat-shrink / Electrical Tape | 1 | — | Insulating the parallel pack joints (SETUP.md Step 1) | (Consumable) |
| 20 | HBK Travel Car Charger — **C103 USB-C variant** | 1 | 12/24V accessory socket → **5V output on USB Type-C**, dual USB output | **Charging source for the TP4056**: its Type-C output connects directly to the **TP4056 Type-C port**. **Order variant `C103 TYPE-C`** (not C102 / micro-V8 / iOS) | [Lazada - HBK Car Charger C103 USB-C](https://www.lazada.com.ph/products/hbk-travel-car-charger-c102-c103-dual-usb-output-for-andriod-micro-v8-and-type-c-ios-onhand-sale-i4112106562-s133615824176.html) |
| 21 | Momentary Push Button (SW2, normally-open, panel-mount) | 1 | Active LOW to GND; 8 mm panel hole (verify switch body) | **Phase 2** — cancel during 15 s window (GPIO4, internal pull-up) | (User supplied — no Lazada link captured) |
| 22 | Ai-Thinker **VC-02-Kit** Offline Voice Recognition Development Board | 1 | US516P6; up to 150 command words / 10 wake words; 2 MB flash; **UART1 115200 8N1, 3.3 V logic**; **5 V (4.5–5.3 V) supply, >500 mA**; CH340C USB; kit size 42.2 × 35.6 mm; listing variant 2 MB **CN** (Chinese factory firmware) | **Phase 2** — offline voice keyword cancellation over UART1 (VC-02 TX1 → ESP32 GPIO32; 5-byte frame `5A <cmd> 00 00 <xor>`; cancel ID `0x01`). Kit includes microphone and 8 Ω 2 W speaker (plug-and-play to the VC-02 board). Flash English/custom firmware for an English keyword. Microphone is required; speaker is only for spoken prompts | [Shopee PH - VC-02 Kit (2MB, CN)](https://shopee.ph/VC-02-Kit-AI-Intelligent-Offline-Voice-Recognition-Control-Module-Development-Board-i.988758167.29405236517) |
| 23 | Resistor 100 kΩ, 1% ¼W | 2 | R1/R2 battery-monitor divider | **Phase 2** — switched rail → GPIO34, ratio 2.0 (max 2.1 V at pin) | (Standard part) |
| 24 | Ceramic Capacitor 100 nF (0.1 µF) | 3 | 16 V+ | **Phase 2** — 1× ADC filter at GPIO34 to GND; 1× VC-02 VCC–GND decoupling; 1× optional button debounce across SW2 | (Standard part) |

**Phase 2 additions (items 21–24)** complete the push-button cancellation,
VC-02 voice cancellation, battery monitoring, and enable the runtime serial
console (`SETPHONE`, `SETTHRESH`, `STATUS`). **Item 22** uses the user-supplied
[Shopee PH VC-02-Kit listing](https://shopee.ph/VC-02-Kit-AI-Intelligent-Offline-Voice-Recognition-Control-Module-Development-Board-i.988758167.29405236517)
(availability not independently verified). Items 21, 23, and 24 have no captured
Lazada/Shopee links; source equivalents locally and verify specs before build.
The VC-02 listing's `CN` variant ships with Chinese factory firmware — see the
VC-02 notes in §2.2 and `FIRMWARE.md` §8.4 before buying.

**Not listed here:** enclosure mounting hardware (standoffs, screws, cable
glands, sealant, Velcro) is itemized separately in **SETUP.md §14.18**.
Antennas ship with the SIM808 module (item 3). Lazada product links above are
**UNVERIFIED** (live availability not checked) — substitute equivalent parts if
a link is dead.

---

### 2.2 Detailed Component Specifications

#### ESP32 Development Board (Generic 38-pin Development Board with Terminal Block)

- **Architecture:** ESP32-D0WDQ6 (dual-core) or similar
- **Flash:** 4 MB typical
- **USB-to-UART:** CP2102 / CH340 / CH9102 — **TBD: verify actual chip**
- **I/O:** 3.3V logic
- **Pinout:** 38-pin — **TBD: map actual GPIO to pin numbers**
- **Power:** VIN 5V, 3.3V output, GND
- **Bootstrapping pins:** GPIO0, GPIO2, GPIO12, GPIO15 — avoid for peripherals
- **Strapping warning:** Do not pull GPIO0/2/12/15 high/low at boot

#### MPU6050 (Soldered Breakout)

- **Interface:** I²C (default address 0x68, AD0 low)
- **Accelerometer:** ±2g / ±4g / ±8g / ±16g (configurable)
- **Gyroscope:** ±250 / ±500 / ±1000 / ±2000 °/s
- **VDD:** 2.375V – 3.46V (typically 3.3V)
- **Logic:** 3.3V compatible
- **INT pin:** Available for interrupt-driven detection
- **Mounting:** 4-hole breakout, soldered headers

#### SIM808 Module

- **Power Inputs:**
  - DC044: 5–26V (barrel jack)
  - V_IN: 5–26V (pin header)
  - Li-Po interface: 3.5–4.2V (direct battery)
- **VBAT (module supply):** 3.4V–4.4V (SIMCom), **peak up to 2 A** during GSM TX
  bursts — this project powers it straight from the 1S pack, so the pack,
  wiring (18–20 AWG) and the 1000µF capacitor must handle that burst
- **GSM:** Quad-band 850/900/1800/1900 MHz
- **GPS:** L1 C/A, 22 tracking / 66 acquisition channels, −165 dBm tracking,
  −147 dBm cold start (SIMCom SIM808 specification)
- **TTFF:** typically ~30 s cold start, ~1 s hot start (manufacturer-typical —
  **not measured on this project: UNVERIFIED**)
- **Accuracy:** <2.5 m CEP (manufacturer spec, open-sky conditions)
- **UART:** TTL, RXD/TXD/VMCU
- **VMCU:** some SIM808 breakout boards expose a VMCU jumper/resistor that selects
  the UART logic level (commonly 3.3V / 5V). **SET TO 3.3V FOR ESP32 — ESP32
  GPIO inputs are NOT 5V tolerant.** *Verify your actual board: NEED USER INPUT.*
  (The bare SIM808 module runs ~2.8V IO; only the breakout's level selection
  matters here.)
- **Antenna:** GSM + GPS antennas included
- **Current:** Up to 2A peak during TX burst

#### Grove LEDs (Green & Red)

- **Interface:** 4-pin Grove (GND, VCC, NC, SIG)
- **Logic:** 3.3V / 5V compatible
- **Current:** ~10-20 mA per LED
- **Mounting:** Panel-mountable

#### Li-Po Battery (2× 3.7V 2000 mAh)

- **Configuration:** PARALLEL / 1S2P
- **Nominal voltage:** 3.7V (typical operating point)
- **Full charge voltage:** 4.2V (per cell)
- **Minimum safe discharge voltage:** 3.0V per cell (do not discharge below this)
- **Cut-off voltage (recommended):** 3.2V (protects cell longevity)
- **System operating limit (this design):** the SIM808 needs ≥3.4V and the
  XL6009E1 boost needs ≥3.6V input, so **recharge at ~3.7V pack voltage** —
  the electronics stop working before the cells reach their 3.0V safety floor
- **Total capacity:** ~4000 mAh (parallel connection)
- **⚠️ Safety:** Must verify voltage match (<0.1V diff) before paralleling
- **⚠️ Protection:** Each cell must have protection circuit or use protected cells
- **⚠️ Warning:** Do not exceed 4.2V per cell during charging; overcharge causes fire

#### TP4056 USB-C Charger/Protection

- **Input:** 5V USB-C, ~1A charge current
- **Output:** Battery terminals (B+, B-)
- **Protection:** Overcharge, over-discharge, over-current, short-circuit
- **⚠️ NOT a 5V regulator** — cannot power ESP32 directly
- **⚠️ 1S only** — designed for single-cell (3.7V nominal)
- **Implication for 1S2P:** Parallel cells appear as one larger 1S cell — OK if cells matched
- **Verify on board:** DW01 protection IC, FS8205 MOSFETs, charge current resistor

#### HBK Travel Car Charger (5V source for TP4056 charging)

- **Purpose:** provides the **5V feed into the TP4056 Type-C input** so the 1S2P
  pack can be recharged from the vehicle's accessory (cigarette-lighter) socket
- **Part / variant:** HBK Travel Car Charger C102/C103 — **order the `C103 TYPE-C`
  variant only.** The same listing also sells C102 and micro-USB-V8 / iOS builds;
  those connectors will not plug into the TP4056
- **Input:** 12/24V DC from the vehicle accessory socket *(typical for this
  class of travel charger — **UNVERIFIED, not measured on this project**)*
- **Output:** **5V DC on the USB Type-C output** *(confirmed — C103 variant)*,
  dual USB outputs
- **Connection:** **car charger Type-C output → USB-C cable → TP4056 Type-C
  port** (direct 5V charge feed; no wiring into the device harness — external
  accessory only)
- **Current:** charger rating **TBD: verify label/datasheet**; the TP4056 draws
  its ~1A charge current, so any ≥1A USB source is sufficient
- **⚠️ NOT a pack regulator** — it only sources 5V. CC/CV charging, 4.2V
  cut-off and protection stay with the TP4056/DW01
- **⚠️ Charging still requires the main switch ON** (TP4056 B+ sits after SW1)
  — see SETUP.md Step 7 and WIRING.md §6.4
- **⚠️ Vehicle socket:** check whether the socket is ignition-switched or
  always-on; an always-on socket will keep the charger powered when the vehicle
  is parked — unplug when not charging *(NEED USER INPUT)*

#### Boost Converter (XL6009E1 / LM2577-type)

- **Input:** datasheet-dependent — **XL6009E1 is rated 3.6V–36V input** (XLSEMI
  datasheet; some older/duplicate datasheets state 5V–32V). **LM2577: 3.5V–40V**
  (TI). *A Li-Po runs 3.0–4.2V, so operation below ~3.6V is NOT guaranteed*
  — verify your actual module starts and regulates down to 3.5V, otherwise use a
  boost rated for ≥3V input (e.g. MT3608, 2–24V). **NEED USER INPUT / measure.**
- **Output:** Adjustable, target 5.0V for ESP32 VIN + VC-02-Kit 5 V supply
- **Current:** Up to 3-4A (XL6009) / ~2A (LM2577) — **TBD: verify module rating**.
  The VC-02-Kit datasheet specifies a **5 V supply capable of >500 mA** (measured
  active average 115.1 mA, max 232 mA with mic/speaker) and recommends DC-DC
  ripple ≤50 mV; verify the 5 V rail stays in spec while the ESP32 and VC-02
  operate together
- **Adjustment:** Multi-turn potentiometer
- **⚠️ MUST measure output before connecting ESP32 or VC-02**

#### Buzzer

- **Type:** Active (built-in oscillator) or Passive (needs PWM) — **TBD: verify**
- **Voltage:** 3.3V or 5V — **TBD: verify**
- **Current:** ~10-30 mA

#### Miniature Rocker Switch

- **Rating:** 3A+ @ 250VAC / 6A @ 125VAC (typical)
- **DC rating:** Verify for 5V/3.7V switching
- **Mounting:** Panel mount

#### IP65 Enclosure (160×160×90 mm)

- **Material:** ABS
- **Lid:** Transparent
- **Sealing:** Gasket + screws
- **Mounting:** Internal standoffs or external brackets
- **Cable glands:** TBD for antenna/power entry

#### Phase 2 Additions

##### Momentary Push Button (Cancel)

- **Type:** Normally-open momentary tactile / panel-mount push button
- **Wiring:** One terminal to ESP32 **GPIO4**, other terminal to **GND**;
  firmware enables the internal pull-up (active LOW, idle HIGH)
- **Debounce:** 50 ms software debounce + optional 100 nF across the switch
- **Mounting:** Front panel, 8 mm hole (check actual switch body)
- **Behavior:** Stable press during `CONFIRMATION_WINDOW` cancels the alert and
  returns to MONITORING; ignored outside the window

##### Ai-Thinker VC-02-Kit Offline Voice Recognition Development Board

*Source: [Shopee PH listing](https://shopee.ph/VC-02-Kit-AI-Intelligent-Offline-Voice-Recognition-Control-Module-Development-Board-i.988758167.29405236517)
(user supplied; variant shown: 150 command entries, Flash 2 MB, **CN**);
[VC-02 Specification V1.0.2](https://aithinker-static.oss-cn-shenzhen.aliyuncs.com/docs/Public%20Document%20Center/VoiceModule/vc/Specification/VC-02_V1.0.2%20Specification-20260421.pdf);
[VC-02-Kit Specification V1.0.0](https://aithinker-static.oss-cn-shenzhen.aliyuncs.com/docs/Public%20Document%20Center/VoiceModule/vc/Specification/VC-02-Kit_V1.0.0%20Specification-20220317.pdf).*

- **Module / kit:** Ai-Thinker VC-02 (SMD-20, 18 × 17 × 3.2 mm) mounted on the
  VC-02-Kit development board (DIP-19, 2.54 mm headers, 42.2 × 35.6 mm)
- **Chip:** Unisound US516P6, 32-bit RISC @ 240 MHz, DSP + FPU, 242 KB SRAM,
  **2 MB Flash**, offline recognition (no internet/cloud)
- **Recognition capacity:** up to **150 local command words** and up to
  10 wake words (Ai-Thinker FAQ); supported languages **Chinese and English**
  (one language per firmware; cannot mix; no Tagalog/dialects/recording/TTS/OTA)
- **Interface:** **UART1 at 115200 bps, 8N1, 3.3 V logic** on TX1/RX1 — used by
  this project. Module also exposes I²C (3.3 V and 5 V-level pins), PWM, SPI,
  ADC, DAC, GPIO, but Ai-Thinker's online voice SDK/FAQ says I²C development is
  not supported, so the project uses UART1. Kit USB port (CH340C) is for
  debugging/flashing.
- **Power:** VC-02 module accepts 3.6–5 V; the **VC-02-Kit requires 5 V**
  (4.5–5.3 V per kit electrical table) and a supply capable of **>500 mA**.
  Datasheet measured consumption (5 V, 25 °C, with mic/speaker): active
  (playing a reply) 56.1 mA min / 115.1 mA typ / 232 mA max; standby 55.7 /
  56.1 / 56.6 mA; hibernation 0.6–0.7 mA. **Voice wake does not work from
  hibernation** (standby only) → budget ~56 mA continuous when voice cancel is
  armed. Add a local 100 nF decoupling capacitor (item 24) plus, if the 5 V
  leads are long, a 100–470 µF bulk capacitor near VCC/GND. Do **not** power the
  kit from the ESP32 3.3 V pin.
- **Pins used (VC-02-Kit):**
  - Pin 1 or 10 — VCC, 5 V from the switched/boosted 5 V rail
  - Pin 5/9/11 — GND (common with ESP32)
  - Pin 12 — **TX1 → ESP32 GPIO32** (UART1 RX; 3.3 V logic, direct connection)
  - Pin 13 — RX1 ← ESP32 GPIO33 (optional; firmware does not transmit; leave
    unconnected, and disconnect if fitted before flashing via the kit's USB)
  - Pins 18/19 — SCL_5V/SDA_5V: **never connect to ESP32**
- **Protocol:** UART1 sends a 5-byte frame `0x5A <cmd> <0x00> <0x00> <xor>` where
  the checksum is the XOR of the first four bytes. Factory example: wake word
  command `0x00` → `5A 00 00 00 5A`; cancel keyword is configured to command
  `0x01` → `5A 01 00 00 5B`. Custom/EN firmware built on Ai-Thinker's voice
  platform must keep this frame (or update `VOICE_CMD_CANCEL`/`readVoiceCommand()`
  in firmware). A wake word is required before the command word.
- **Default firmware / language:** the `CN` listing ships with **Chinese factory
  firmware**; flash Ai-Thinker's Standard EN firmware or a custom English
  firmware (free Ai-Thinker voice platform account; SDK compiled in Linux with
  `./build.sh update` → `uni_app_release_update.bin` flashed with
  `UniOneUpdateTool.exe` via kit USB; **not programmable in Arduino IDE**). The
  module and dev-board factory firmware share the same command words; the dev
  board adds LEDs (React/Warm/Cool) and the IOA26 wake-up button. Only one
  language/firmware set can be active at a time.
- **Audio:** microphone required on MIC+/MIC− (analog mic input, SNR ≥94 dB;
  recommended mic ~−27 dB); 8 Ω 2 W speaker on SPK+/SPK− only if spoken reply
  prompts are used. The Shopee kit includes a microphone and speaker (plug-and-play
  to the VC-02 board); connect the microphone to MIC+/MIC− (required) and, if
  wanted, the speaker to SPK+/SPK−.
- **Recognition:** >98% recognition rate and <100 ms recognition time
  (manufacturer figures, not measured here); wake-up distance up to ~5 m in
  quiet conditions (manufacturer figure; not verified in vehicle noise).
- **Fail-safe in this project:** UART has no device-presence probe. If the
  module is absent/powered off/muted, it simply sends no frames; the push button
  (GPIO4) remains the guaranteed cancel input. Voice frames received outside the
  15 s confirmation window are ignored and flushed when the window opens.
- **⚠️ Verify before build:** flash an EN/custom firmware and confirm the cancel
  keyword outputs `5A 01 00 00 5B` at 115200 8N1; verify 5 V rail >500 mA and
  ≤5.3 V; use the kit-supplied microphone (plug into MIC+/MIC−) and optional kit speaker; check UART1
  noise/grounding in vehicle harness.

##### Battery Monitor Divider

- **R1:** 100 kΩ (¼W, 1% preferred) from switched rail (SW1 output / SIM808 BAT+) to GPIO34
- **R2:** 100 kΩ from GPIO34 to GND → ratio **2.0** (4.2 V pack → 2.1 V at pin)
- **C1:** 100 nF from GPIO34 to GND (ADC sample-and-hold filter)
- **ESP32 pin:** GPIO34 = ADC1_CH6, **input-only**, 12-bit, 11 dB attenuation
- **Draw:** ~21 µA at 4.2 V; taps after SW1 so it is zero when powered off
- **Accuracy:** ESP32 ADC is approximate; verify against a multimeter and record
  the measured error (TESTING.md §9.4c P5). Adjust `BATTERY_DIVIDER_RATIO` if
  precision 1% resistors are not used.

---

### 2.3 Items Requiring Physical Verification

| Item | Must Verify |
|------|-------------|
| ESP32 exact model & pinout | Pin numbers, USB-UART chip, strapping pins |
| SIM808 UART logic level | VMCU jumper/resistor setting for 3.3V |
| Boost converter max current | Module label / datasheet |
| Buzzer type & voltage | Active vs passive, 3.3V vs 5V |
| SIM808 antenna connectors | SMA / U.FL / onboard |
| 1000µF capacitor polarity | BAT+ = positive, BAT- = negative |
| TP4056 charge current resistor | Actual charge current |
| Car charger variant & output | Received **C103 TYPE-C** (not C102/V8/iOS); **5V on its Type-C output at the TP4056 port** under load |
| Li-Po cell protection | Protected vs bare cells |
| Grove LED pinout | Signal pin position |
| Push button (SW2) | Normally-open, tactile action, fits 8 mm panel hole, panel-mount or wired |
| VC-02-Kit voice module | Received variant 150 commands / 2 MB flash; **flash EN or custom firmware** (CN default recognizes Chinese); cancel keyword outputs `5A 01 00 00 5B` (or matching `VOICE_CMD_CANCEL`) at UART1 115200 8N1; kit includes microphone and 8 Ω 2 W speaker (plug-and-play); 5 V rail >500 mA and ≤5.3 V; speaker used only if voice prompts wanted |
| Battery divider | R1/R2 = 100 kΩ (±1%), measure GPIO34 ≤ 2.1 V at 4.2 V pack, reading matches multimeter |
| 100 nF capacitors | 3×: at GPIO34–GND, at VC-02 VCC–GND, and (optional) across SW2 |

---

### 2.4 NOT in BOM (Out of Scope)

- LCD / OLED
- Additional MCU (Raspberry Pi, Arduino)
- ADXL345
- Telegram bot / cloud dashboard / mobile or web app
- Database / external server
- External audio/PA system / spoken emergency prompt integration (the VC-02
  provides keywords for recognition only in this project; its reply audio, if
  used, is not part of the emergency alert output — the buzzer is the audible alarm)
