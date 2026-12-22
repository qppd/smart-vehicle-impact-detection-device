# Troubleshooting Guide
## IoT-Based Vehicle Impact Detection System

---

### 10.1 Power Issues

```mermaid
flowchart TD
    NO_POWER["No power at all"] --> CHECK_SWITCH["Check switch continuity"]
    NO_POWER --> CHECK_BAT["Check battery charge"]
    
    ESP_RESET["ESP32 randomly resets"] --> CHECK_UV["Under-voltage?"]
    ESP_RESET --> CHECK_BOOST["Weak boost converter?"]
    
    SIM_RESET["SIM808 resets during TX"] --> CHECK_SAG["Voltage sag? Add bulk cap"]
    
    BOOST_OVER["Boost converter overheats"] --> CHECK_INPUT["Input voltage too low?"]
    BOOST_OVER --> CHECK_LOAD["Overloaded?"]
    
    TP4056["TP4056 not charging"] --> CHECK_CABLE["USB cable (data+power)?"]
    TP4056 --> CHECK_BOARD["Faulty board?"]
    TP4056 --> CHECK_5V["Car charger C103 / socket giving 5V?"]
    
    BAT_DRAIN["Battery drains overnight"] --> CHECK_SHORT["Parasitic drain?"]
    BAT_DRAIN --> CHECK_LEAK["Leakage?"]
    
    BAT_HOT["Battery hot"] --> STOP["Stop use immediately"]
    BAT_HOT --> CHECK_TP4056["Check TP4056"]

    LOWBAT["Low battery warning on serial"] --> CHG["Charge pack at ≥ 3.7 V; check divider/ADC"]
```

| Symptom | Possible Cause | Solution |
|---------|----------------|----------|
| No power at all | Switch broken, battery empty | Check switch continuity, charge battery |
| ESP32 randomly resets | Under-voltage, weak boost converter | Verify boost output under load |
| SIM808 resets during TX | Voltage sag (2A peak) | Add bulk cap near SIM808 VIN |
| Boost converter overheats | Input voltage too low or overloaded | Check input, reduce load, add heatsink |
| TP4056 not charging | **Main switch is OFF (TP4056 B+ sits after the switch)**, charge-only USB cable, faulty board, **car charger not outputting 5V / wrong variant (must be `C103 TYPE-C`) or ignition-switched 12V socket is off** | Turn the switch ON while charging; use a proper USB-C data+power cable; for in-vehicle charging plug the HBK C103 car charger into a live accessory socket and confirm 5V at the TP4056 |
| Boost output = 0 V from a 3.7 V pack | Boost module minimum input (XL6009E1: 3.6 V) or module defective | Verify module datasheet/startup voltage; test with a bench supply ≥4 V |
| ESP32 browns out when SMS sends | Pack sag below ~3.6 V or 1000 µF missing at SIM808 | Charge pack, verify capacitor at SIM808 BAT+/BAT− (18 AWG, short leads) |
| VC-02 silent/resets or ESP32 resets when VC-02 speaks | 5 V rail below 4.5 V, >500 mA capacity exceeded, missing decoupling, or powered from ESP32 3.3 V | Measure Boost VOUT+ under load (4.5–5.3 V); confirm converter rating >500 mA; fit 100 nF at VC-02 VCC–GND (add 100–470 µF bulk for long leads); never power VC-02 from the 3.3 V pin |
| Battery drains overnight | Parasitic drain, short circuit | Disconnect loads, check with multimeter. Note: battery divider on switched rail draws ~21 µA only when SW1 is ON |
| Battery hot | Internal short, overcharge | Stop use immediately, check TP4056 |
| `[BAT] LOW BATTERY` printed below 3.60 V | Pack genuinely low (normal when discharging) | Recharge pack (≥3.7 V resting); if pack measures >3.7 V with multimeter, see §10.9 battery-monitor troubleshooting |
| `[BAT] Pack voltage` reads 0.00 V with switch ON | Divider open, wrong tap point, GPIO34 wiring, or R2 short | Check R1/R2 100 kΩ, 100 nF, tap after SW1, GPIO34 continuity; measure midpoint ≤2.1 V |

---

### 10.2 MPU6050 Issues

```mermaid
flowchart TD
    WRONG_ID["WHO_AM_I wrong"] --> CHECK_ADDR["Check address 0x68/0x69"]
    WRONG_ID --> CHECK_WIRING["Check wiring"]
    
    NO_DATA["No data at all"] --> CHECK_PULLUP["Add 4.7kΩ pull-ups"]
    NO_DATA --> CHECK_BUS["Check I²C bus"]
    
    JUMP["Values jump wildly"] --> CHECK_NOISE["Noise/ground loop"]
    JUMP --> CHECK_CABLE["Shorten cables"]
    
    Z_ZERO["Z-axis ~0g"] --> CHECK_TILT["Verify orientation"]
    Z_ZERO --> CHECK_BREAK["Check connections"]
    
    NOT_DETECT["Impact not detected"] --> THRESH_HIGH["Threshold too high"]
    NOT_DETECT --> CALIB["Recalibrate"]
    
    FALSE_POS["False positives"] --> THRESH_LOW["Threshold too low"]
```

| Symptom | Possible Cause | Solution |
|---------|----------------|----------|
| WHO_AM_I returns wrong value | Wrong address, wiring error | Check address 0x68/0x69, verify wiring |
| No data at all | I²C bus issue, pull-ups missing | Add 4.7kΩ pull-ups to 3.3V |
| Data stuck at one value | Sensor frozen | Power cycle, re-init |
| Values jump wildly | Noise, ground loop, short cable | Use shorter wires, add filter |
| Z-axis reads ~0g | Sensor tilted or broken | Verify orientation, check connections |
| MPU6050 fails after adding VC-02 | I²C wiring/pull-ups fault; VC-02 is **not** on the I²C bus and its 5 V I²C pins may be wrongly connected | Check GPIO21/22 and pull-ups with MPU6050 alone (`WHO_AM_I: 0x68`); confirm VC-02 TX1→GPIO32 only and SDA_5V/SCL_5V (pins 19/18) are unconnected |
| Impact not detected | Threshold too high | Calibrate with real vehicle data; check `[CFG] Impact threshold` / `STATUS`; lower with `SETTHRESH` if justified |
| False positives on bumps | Threshold too low | Increase threshold (calibrate; `SETTHRESH`) |

---

### 10.3 SIM808 Issues

```mermaid
flowchart TD
    AT_NO["AT returns nothing"] --> CHECK_UART["Check baud rate"]
    AT_NO --> CHECK_VMCU["Check VMCU=3.3V"]
    AT_NO --> CHECK_PWR["Check power"]
    
    AT_ERR["AT returns ERROR"] --> CHECK_CMD["Check command spelling"]
    
    CPIN_NO["+CPIN: NOT INSERTED"] --> RESAT["Remove/reinsert SIM"]
    CPIN_PIN["+CPIN: SIM PIN"] --> DISABLE["Disable SIM PIN"]
    
    CREG["+CREG: 0,2/0,3"] --> WAIT["Wait/move to coverage"]
    
    GPS_NO["GPS no fix"] --> ANT["Check antenna/sky view"]
    
    SMS_NO["SMS not sent"] --> CHECK_NET["Check network/SIM balance"]
    SMS_NO --> CHECK_NUM["Check EMS number configured"]
```

| Symptom | Possible Cause | Solution |
|---------|----------------|----------|
| AT returns nothing | UART mismatch, no power, missing ESP32 GND ↔ SIM808 GND wire | Check baud rate (module autobauds — send `AT` repeatedly or set `AT+IPR=115200`), VMCU = 3.3V, power, and the common ground wire |
| AT returns ERROR | Command syntax | Check AT command spelling |
| +CPIN: NOT INSERTED | SIM not inserted or not seated | Remove and reinsert SIM |
| +CPIN: SIM PIN | SIM has PIN enabled | Disable SIM PIN |
| +CREG: 0,2 | Searching for network | Wait, move to better coverage |
| +CREG: 0,3 | Network denied | Check SIM compatibility, coverage |
| GPS no fix | No sky view, antenna disconnected | Move outside, check antenna |
| GPS cold start >30s | First time or cold | Wait 1-2 minutes for first fix |
| SMS not sent | No network, SIM balance | Check signal, check account |
| `[SMS] EMS number not configured/invalid — skipping SMS` | No phone saved and compiled default empty, or malformed number | Send `SETPHONE +63XXXXXXXXXX` (leading `+`, 8–15 digits), confirm with `STATUS`; number masked as `+63******1234` |
| SMS sent but no receive | Number format wrong | Use international format (+63...) with `SETPHONE`; verify with `STATUS` |
| SIM808 unresponsive | Power brownout | Check battery voltage under load |

---

### 10.4 LED and Buzzer Issues

| Symptom | Possible Cause | Solution |
|---------|----------------|----------|
| LED not lighting | Wrong GPIO, wrong polarity, dead LED | Verify pin assignment, check polarity |
| LED dim | Insufficient current, wrong voltage | Check LED datasheet, use proper resistor |
| Buzzer silent | Wrong type (active vs passive), wrong pin | Verify buzzer type, drive method |
| Buzzer always on | GPIO stuck high, code issue | Check GPIO state, code logic |
| Buzzer beeping randomly | Interrupt noise, code bug | Add debounce, check ISR |
| Red LED stays on / green LED off during countdown | Cancel input not triggered or still in confirmation state | Check serial for `[CONFIRM]` lines; check button not shorted; VC-02 not sending valid cancel frame `5A 01 00 00 5B` (check EN/custom firmware, wake word + cancel keyword, 3.3 V UART1 wiring) |
| Red LED remains on after cancel | SW2 stuck LOW (re-trigger) or firmware old version | Release/check SW2, verify firmware v2.1 compile and flash |

---

### 10.5 System-Level Issues

```mermaid
flowchart TD
    HANG["System hangs"] --> CHECK_DELAY["Check for delay() in main loop"]
    HANG --> CHECK_WDT["Check watchdog"]
    
    WATCHDOG["Watchdog reset"] --> CHECK_LOOP["Code stuck in infinite loop?"]
    
    BROWNOUT["Brownout reset"] --> CHECK_BAT["Battery too low?"]
    
    INTERMIT["Intermittent reset"] --> CHECK_CONN["Loose connection?"]
    INTERMIT --> CHECK_NOISE["Noise?"]
    
    FLICKER["LEDs flicker randomly"] --> CHECK_GND["Ground loop?"]
    FLICKER --> CHECK_CAP["Add decoupling caps"]
    
    CORRUPT["SIM808 TX corrupt"] --> CHECK_BAUD["Baud rate mismatch?"]
```

| Symptom | Possible Cause | Solution |
|---------|----------------|----------|
| Boots but no monitoring (red LED fast-blink) | MPU6050/SIM808 init failure or self-test failed (device moved during boot calibration) | Read the serial log: `[BOOT] ... FAILED` / `[SELF_TEST] Sensor reading abnormal`; hold the device still during power-on and reset |
| Green LED never turns on | Never reached MONITORING (see above) or GPIO18 wiring | Check serial, then wiring |
| Impact detected but no SMS | GPS timeout, SIM808 issue, or EMS number not configured | Verify GPS fix, check AT commands, verify `STATUS` shows configured number |
| SMS sent with wrong location | GPS data stale or wrong parsing | Update GPS acquisition logic |
| Countdown not timing correctly | millis() overflow or wrong math | Use unsigned long math carefully |
| System hangs | Blocking delay in main loop | Replace delay() with millis() |
| Watchdog reset | Code stuck in infinite loop | Check all loops for exit conditions |
| Brownout reset | Battery too low or weak | Charge battery, check voltage |
| Intermittent reset | Loose connection, noise | Check all solder joints and wiring |
| LEDs flicker randomly | Power noise, ground loop | Add decoupling caps, check grounds |
| SIM808 TX corrupt | Baud rate mismatch | Verify baud rate (115200) |
| Serial console commands do nothing | Wrong baud/line ending, firmware v1.0 | Use 115200 baud with Newline line ending (not CR-only), verify Phase 2 v2.1 banner, type `HELP` |
| Saved phone/threshold resets after reboot | NVS open/save failure, wrong partition, erased flash | Check `[CFG]` serial logs; verify normal NVS partition; re-run `SETPHONE`/`SETTHRESH` and confirm `STATUS` after power cycle |

---

### 10.6 Serial Debug Output Guide

When troubleshooting, monitor the serial output (115200 baud):

```
=== Vehicle Impact Detection System ===
Phase 2 Firmware v2.1
[BOOT] Voice UART ready: VC-02 on UART1 115200 8N1 (RX GPIO32 / TX GPIO33)
[BOOT] Voice presence is not probed over UART — button cancel always active
[CFG] EMS number loaded: +63******1234          <-- or "EMS number not configured — use SETPHONE ..."
[CFG] Impact threshold: 2.50 g
[BOOT] Initializing hardware...
[MPU6050] WHO_AM_I: 0x68
[BOOT] MPU6050 OK
[CALIB] Offsets: X=... Y=... Z=... g
[SIM808] Initializing...
[BOOT] SIM808 OK
[BOOT] GPS powered on — first fix may take up to ~30 s
[BAT] Pack voltage: 3.95 V
[SELF_TEST] Sensors OK
[STATE] 2                                      (2 = MONITORING, green LED ON)
```

**Cancellation logs:**
```
[CONFIRM] 14 s remaining
...
[CONFIRMATION] Cancelled by push button
[STATE] 2
```
or (VC-02 UART1: valid frame `5A 01 00 00 5B`; wake word then cancel keyword):
```
[CONFIRMATION] Cancelled by voice command
```
or on timeout:
```
[CONFIRMATION] Window expired, proceeding to emergency
```

**Configuration console examples:**
```
HELP
STATUS
SETPHONE +639171234567
SETTHRESH 2.8
CLEARPHONE
```

**If you see ERROR states:**
- Check the error code printed
- Refer to specific subsystem troubleshooting
- Check power, wiring, and initialization sequence

---

### 10.7 Common Mistakes

```mermaid
flowchart TD
    M1["Wrong VMCU setting"] --> FIX1["Set VMCU=3.3V"]
    M2["No pull-up resistors on I²C"] --> FIX2["Add 4.7kΩ pull-ups"]
    M3["Boost output not verified"] --> FIX3["Measure output before ESP32"]
    M4["Hard-coded EMS_PHONE_NUMBER"] --> FIX4["Configure via SETPHONE / config.h"]
    M5["Ignoring Li-Po safety"] --> FIX5["Follow battery safety"]
    M6["TP4056 used as 5V regulator"] --> FIX6["TP4056 is charger only"]
    M7["GPS antenna enclosed in metal"] --> FIX7["Clear sky view"]
    M8["GSM antenna near battery"] --> FIX8["Away from battery"]
    M9["No common ground"] --> FIX9["Single-point ground"]
    M10["Using delay() instead of millis()"] --> FIX10["Replace with millis()"]
    M11["Battery divider wired to battery before switch"] --> FIX11["Tap switched rail after SW1"]
    M12["GPIO34 connected to 5V/battery rail"] --> FIX12["Use 100k/100k divider; max 2.1V at pin"]
    M13["VC-02 powered from 3.3V pin or 5V I²C pins wired to ESP32"] --> FIX13["Power VC-02 from 5V rail (>500mA); use UART1 3.3V logic only"]
    M14["CN firmware left in Chinese / wrong cancel command ID"] --> FIX14["Flash EN/custom firmware; cancel keyword cmd 0x01 (5A 01 00 00 5B)"]
```

1. **Wrong VMCU setting** → SIM808 UART logic mismatch with ESP32
2. **No pull-up resistors on I²C** → MPU6050 not detected (MPU6050 is the only I²C device; VC-02 is on UART1)
3. **Boost output not verified** → ESP32 damaged by over/under voltage
4. **Hard-coded EMS_PHONE_NUMBER** → Configure with `SETPHONE` (NVS) or config.h default
5. **Ignoring Li-Po safety** → Fire hazard
6. **TP4056 used as 5V regulator** → Incorrect, may damage components
7. **GPS antenna enclosed in metal** → No fix
8. **GSM antenna near battery** → Poor signal
9. **No common ground** → Intermittent issues
10. **Using delay() instead of millis()** → System freezes
11. **Battery divider tapped before switch** → Small constant drain when off; tap after SW1
12. **GPIO34 connected directly to battery or 5V** → Damages input-only ADC pin; use divider
13. **VC-02 powered from ESP32 3.3V or its 5V I²C pins connected** → Insufficient/brownout supply and possible ESP32 damage; power VC-02 from boosted 5V rail (>500mA, 100nF at VCC/GND); connect only TX1 pin 12 → GPIO32 and GND (GPIO33 → RX1 pin 13 optional); never connect SDA_5V/SCL_5V
14. **Assuming the CN kit speaks English or the cancel keyword maps to 0x01** → Flash Ai-Thinker Standard EN/custom firmware (not Arduino IDE; no Tagalog); configure the cancel keyword to command ID `0x01`; verify frame `5A 01 00 00 5B` on a 3.3 V USB-TTL adapter

---

### 10.8 Diagnostic Checklist

```mermaid
flowchart TD
    DIAG["🔍 Diagnostic Checklist"]
    DIAG --> PWR["Power on? Serial output starts?"]
    DIAG --> MPU["MPU6050 WHO_AM_I=0x68?"]
    DIAG --> SIM["SIM808 AT returns OK?"]
    DIAG --> GSM["CREG shows registered?"]
    DIAG --> GPS["CGNSPWR=1, CGNSINF returns data?"]
    DIAG --> LEDS["Toggle GPIO, LED responds?"]
    DIAG --> BUZZ["Tone on GPIO, buzzer sounds?"]
    DIAG --> SMS["Send test SMS, recipient receives?"]
    DIAG --> IMPACT["Shake sensor, see data on serial?"]
    DIAG --> COUNT["15s timer counts down correctly?"]
    DIAG --> BTN["SW2 changes GPIO4 HIGH→LOW?"]
    DIAG --> VOICE["VC-02 UART1: VCC 4.5–5.3V, TX1→GPIO32, boot log Voice UART ready, EN firmware + 5A 01 00 00 5B?"]
    DIAG --> VBAT["GPIO34 = pack/2; STATUS matches?"]
    DIAG --> CFG["SETPHONE/SETTHRESH persist after reboot?"]
    DIAG --> RESET["Power cycle returns to monitoring?"]
```

| Check | How |
|-------|-----|
| Power on | Serial output starts? |
| MPU6050 | WHO_AM_I = 0x68? |
| SIM808 | AT returns OK? |
| GSM | CREG shows registered? |
| GPS | CGNSPWR=1, CGNSINF returns data? |
| LEDs | Toggle GPIO, LED responds? |
| Buzzer | Tone on GPIO, buzzer sounds? |
| SMS | Send test SMS, recipient receives? |
| Impact detection | Shake sensor, see data on serial? |
| Countdown | 15s timer counts down correctly? |
| Push button | GPIO4 idles ≈3.3 V, pressed ≈0 V; press during countdown cancels |
| VC-02 voice module | Boot log `[BOOT] Voice UART ready: VC-02 on UART1 115200 8N1 (RX GPIO32 / TX GPIO33)` (no presence probe); VCC 4.5–5.3 V at pin 1/10; EN/custom firmware; 3.3 V USB-TTL on TX1 shows `5A 01 00 00 5B` after wake word + keyword; key word cancels |
| Battery monitor | GPIO34 ≈ pack/2 (≤2.1 V); boot/`STATUS` reading compares with multimeter |
| Serial config | `SETPHONE`/`SETTHRESH` accepted, masked in `STATUS`, persist across reboot |
| Reset | Power cycle returns to monitoring? |

---

### 10.9 Phase 2 Troubleshooting

#### Push button not cancelling
- Confirm SW2 is wired GPIO4 → GND (normally-open); check continuity when pressed
- Confirm GPIO4 reads ≈3.3 V released and ≈0 V pressed (internal pull-up)
- Press must be stable for ≥ 50 ms; check serial for `[CONFIRMATION] Cancelled by push button`
- Inputs are ignored after the 15 s window — test during countdown only
- If button is stuck/shorted LOW, entering the window will cancel immediately (F12)

#### Unintended cancellation right when window starts
- SW2 shorted to GND or defective (stuck closed)
- VC-02 sends a cancel frame (`5A 01 00 00 5B`) continuously or a stale cancel frame was buffered — check cancel keyword configuration and test with a 3.3 V USB-TTL adapter. Firmware flushes UART RX on window entry, so only fresh frames during the countdown should count; verify the v2.1 firmware is flashed (`Phase 2 Firmware v2.1` banner)
- Noise on long button leads — add 100 nF across SW2, shorten wiring

#### VC-02 voice command not recognized / no voice cancel
- Check boot log for both lines:
  `[BOOT] Voice UART ready: VC-02 on UART1 115200 8N1 (RX GPIO32 / TX GPIO33)` and
  `[BOOT] Voice presence is not probed over UART — button cancel always active`.
  There is **no "detected" message or boot probe** over UART; `STATUS` reports the UART configuration only.
- **Power:** measure VC-02 VCC (pin 1 or 10) at **4.5–5.3 V** from the boosted 5 V rail; it must be capable of **>500 mA** and have 100 nF at VCC–GND (add 100–470 µF bulk if leads are long). Never power the kit from the ESP32 3.3 V pin. Confirm VC-02 GND (pins 5/9/11) is common with ESP32 GND.
- **Wiring:** VC-02 **TX1 (pin 12, 3.3 V logic) → ESP32 GPIO32 (UART1 RX)**, 115200 8N1. ESP32 GPIO33 → VC-02 RX1 (pin 13) is optional and unused by the firmware; leave it open if not needed. Do **not** connect SDA_5V/SCL_5V (pins 19/18) or other I²C pins to the ESP32.
- **Firmware/language:** the Shopee `CN` variant ships with Chinese factory firmware. Flash Ai-Thinker Standard EN or custom English firmware via the Ai-Thinker voice platform/update tool (not Arduino IDE; no Tagalog support). The kit includes a microphone and 8 Ω 2 W speaker (plug-and-play); fit the **microphone** on MIC+/MIC− (the speaker on SPK+/SPK− is optional and only for spoken prompts).
- **Keyword/frame:** configure the cancel keyword to output **command ID `0x01`** → frame `5A 01 00 00 5B` (format `5A <cmd> 00 00 <xor(first 4 bytes)>`). Wake-word ID `0x00` (`5A 00 00 00 5A`), other commands, and bad-checksum frames are ignored; the parser resyncs on the next `0x5A`. Say the configured wake word then the cancel keyword during the countdown.
- **Raw check:** disconnect TX1 from GPIO32 and use a **3.3 V** USB-TTL adapter on TX1/GND at 115200. Say wake word → expect `5A 00 00 00 5A`; say cancel keyword → expect `5A 01 00 00 5B`. If frames differ, fix the VC-02 firmware/keyword mapping; if frames are correct, check the GPIO32 joint and that the v2.1 defines match (`VOICE_UART_RX_PIN 32`, `VOICE_UART_TX_PIN 33`, `VOICE_BAUD 115200`, `VOICE_FRAME_START 0x5A`, `VOICE_CMD_CANCEL 0x01`).
- An absent/off/muted VC-02 is non-fatal (no UART frames); the push button should still cancel. For a voice test, wait until the 15 s countdown is active; keywords spoken before the window are flushed/ignored.

#### Battery reading wrong / 0 V / always LOW
- Divider must tap **switched rail after SW1**; with switch OFF the reading is 0 V by design
- Verify R1 = 100 kΩ (rail → GPIO34), R2 = 100 kΩ (GPIO34 → GND), C1 = 100 nF (GPIO34 → GND)
- Measure GPIO34 vs GND: should equal pack voltage / 2 and never exceed 2.1 V at 4.2 V pack
- Confirm wiring to GPIO34 (input-only ADC1_CH6), not another pin
- Compare boot `[BAT]`/`STATUS` with multimeter; adjust `BATTERY_DIVIDER_RATIO` if resistor tolerance causes a consistent offset

#### Serial configuration commands not working
- Serial Monitor must be **115200 baud** with **Newline** line ending; commands are line-based
- Banner should read `Phase 2 Firmware v2.1`; reflash if v1.0/v2.0
- Type `HELP`; command names are case-insensitive but arguments (phone) require `+` and digits only
- Phone format: `+` followed by 8–15 digits (e.g., `SETPHONE +639171234567`); printed masked (`+63******4567`)
- Threshold range: 0.5–12.0 g via `SETTHRESH 2.5`
- If saved values do not persist, check serial `[CFG]` messages and NVS partition; normal application upload preserves NVS

#### SMS skipped / `[SMS] EMS number not configured/invalid`
- Configure recipient with `SETPHONE +63XXXXXXXXXX` and confirm `STATUS` shows `EMS number: +63******....`
- Alternative: set `EMS_PHONE_NUMBER` default in config.h and reflash
- Note: with a missing/invalid number the firmware still enters EMERGENCY after GPS; only SMS is skipped (F16)

#### VC-02 UART / 5 V supply issues
- UART has **no boot presence probe**: if the kit is absent, unpowered, or muted, no frames arrive and voice cancel is simply inactive; the push button remains the guaranteed cancel input. A missing VC-02 does not prevent boot or SMS.
- Measure VC-02 VCC (pin 1 or 10) under load: **4.5–5.3 V**, from the boosted 5 V rail with **>500 mA** available; 100 nF at VCC–GND (add 100–470 µF bulk if leads are long). Do not power from the ESP32 3.3 V pin; check polarity before connecting.
- Confirm common ground (VC-02 GND pins 5/9/11 ↔ ESP32 GND) and VC-02 TX1 (pin 12) → ESP32 GPIO32; check the GPIO32 solder joint and that no other device drives it. Never connect VC-02 5 V-level `SDA_5V`/`SCL_5V` (pins 19/18) to the ESP32.
- UART must be 115200 8N1, 3.3 V logic. Inspect raw frames with a **3.3 V** USB-TTL adapter on TX1/GND: wake `5A 00 00 00 5A`, cancel `5A 01 00 00 5B`. Chinese factory firmware on `CN` kits will not recognize English keywords — flash Standard EN or custom English firmware; configure the cancel keyword to command ID `0x01`; confirm the kit-supplied microphone is plugged into MIC+/MIC− and unobstructed.
- If voice still fails, verify the firmware defines and parser (`voiceSerial` UART1 GPIO32 RX / GPIO33 TX, `VOICE_FRAME_START 0x5A`, `VOICE_CMD_CANCEL 0x01`, 5-byte frame `5A <cmd> 00 00 <xor>`); do not adapt I²C definitions — the VC-02 is UART only.
- The MPU6050 is the only I²C device on GPIO21/22 (0x68). If its `WHO_AM_I` fails, troubleshoot that bus separately (wiring, pull-ups ≥ ~1.0 kΩ total); the VC-02 does not share it.
