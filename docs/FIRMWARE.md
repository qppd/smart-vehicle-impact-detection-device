# Firmware Implementation
## IoT-Based Vehicle Impact Detection System

---

### 8.1 Complete ESP32 Firmware (Arduino)

**Version 2.0 — Phase 2 complete** (impact detection → 15 s countdown with
push-button/voice cancellation → GPS → SMS, plus battery monitoring and runtime
serial configuration). Copy the following into your Arduino IDE project. All
code is in a single file for simplicity — split into modules as needed.

> **Validation status:** this exact code block compiles cleanly with PlatformIO
> (`platform = espressif32`, `board = esp32dev`, `framework = arduino`) — see
> `VALIDATION-REPORT.md`. **Hardware tests remain NOT TESTED** (TESTING.md).

```cpp
/*
  IoT-Based Vehicle Impact Detection System
  Phase 2 — Impact Detection → 15s Countdown (push-button / voice cancel) → GPS → SMS
             + battery voltage monitor + runtime serial configuration

  Hardware: ESP32 38-pin Development Board with Terminal Block, MPU6050, SIM808,
            Grove LEDs, Buzzer, cancel push button (GPIO4),
            I2C voice recognition module (addr 0x30), battery divider on GPIO34

  Author: Senior Embedded Systems Engineer
  Version: 2.0
*/

// ========================
// CONFIGURATION (config.h)
// ========================

// GPIO Assignments — VERIFY WITH YOUR BOARD!
#define PIN_MPU6050_SDA       21
#define PIN_MPU6050_SCL       22
#define PIN_SIM808_RXD        16   // ESP32 UART2 RX (connects to SIM808 TXD)
#define PIN_SIM808_TXD        17   // ESP32 UART2 TX (connects to SIM808 RXD)
#define PIN_GREEN_LED         18
#define PIN_RED_LED           19
#define PIN_BUZZER            25

// Phase 2 — push button, voice module, battery monitor
#define PIN_CANCEL_BUTTON     4     // momentary push button to GND (internal pull-up)
#define BUTTON_DEBOUNCE_MS    50
#define VOICE_I2C_ADDR        0x30  // 7-bit I2C address of voice recognition module
#define VOICE_REG_RESULT      0x00  // register returning recognized command ID
#define VOICE_CMD_CANCEL      0x01  // command ID configured for the cancel keyword
#define VOICE_POLL_MS         100
#define PIN_BATTERY_ADC       34    // ADC1_CH6, input-only
#define BATTERY_DIVIDER_RATIO 2.0f  // 100k/100k divider: ADC voltage x2 = pack voltage
#define BATTERY_WARN_MV       3600  // recharge threshold (XL6009 min input ~3.6 V)
#define BATTERY_SAMPLE_MS     1000
#define BATTERY_WARN_INTERVAL_MS 60000

// MPU6050 Settings
#define MPU6050_ADDR          0x68
#define MPU6050_ACCEL_FS      3      // 0=±2g, 1=±4g, 2=±8g, 3=±16g
#define MPU6050_ACCEL_LSB_G   2048.0 // for ±16g
#define MPU6050_SAMPLE_MS     10     // 100 Hz sampling

// Impact Detection
#define IMPACT_THRESHOLD_G      2.5f   // Default; override with SETTHRESH (saved in NVS)
#define IMPACT_THRESHOLD_MIN_G  0.5f
#define IMPACT_THRESHOLD_MAX_G  12.0f
#define IMPACT_PERSISTENCE      3      // Consecutive samples over threshold
#define IMPACT_COOLDOWN_MS      3000   // ms to ignore after detection

// System Timing
#define CONFIRMATION_WINDOW_MS  15000  // 15 seconds
#define GPS_TIMEOUT_MS          30000  // 30 seconds for GPS fix
#define SMS_TIMEOUT_MS          10000  // 10 seconds for SMS response
#define SMS_RETRY_COUNT         3

// Emergency SMS
#define EMS_PHONE_NUMBER      ""       // Optional compiled-in default; override with SETPHONE
#define SMS_MAX_LENGTH        160

// LED/Buzzer Patterns
#define BUZZER_ACTIVE_HIGH    true   // true = HIGH = on
#define LED_ACTIVE_HIGH       true

// ========================
// MAIN FIRMWARE (main.cpp)
// ========================

#include <Arduino.h>
#include <Wire.h>
#include <HardwareSerial.h>
#include <Preferences.h>
#include <math.h>
#include <string.h>
#include <ctype.h>
#include <stdlib.h>

// ---------- State Machine ----------
enum SystemState {
  STATE_BOOT,
  STATE_SELF_TEST,
  STATE_MONITORING,
  STATE_IMPACT_DETECTED,
  STATE_CONFIRMATION_WINDOW,
  STATE_GPS_ACQUISITION,
  STATE_SMS_SENDING,
  STATE_EMERGENCY,
  STATE_ERROR
};

SystemState currentState = STATE_BOOT;
unsigned long stateStartTime = 0;

// ---------- MPU6050 Data ----------
struct AccelData {
  float x, y, z;
  float magnitude;
  float dynamicMagnitude;
};

AccelData accelData;
float accelBias[3] = {0, 0, 0};
bool biasCalibrated = false;
int impactConsecutiveCount = 0;
unsigned long lastImpactTime = 0;

// ---------- Runtime Configuration (NVS) ----------
Preferences prefs;
char emsPhoneNumber[24] = EMS_PHONE_NUMBER;
float impactThresholdG = IMPACT_THRESHOLD_G;

// ---------- SIM808 Communication ----------
HardwareSerial sim808Serial(2);  // UART2
#define SIM808_BAUD 115200

String sim808Buffer;
unsigned long sim808LastCmdTime = 0;
enum Sim808Op {
  SIM808_IDLE,
  SIM808_INIT,
  SIM808_GPS_ON,
  SIM808_GPS_WAIT,
  SIM808_GPS_READ,
  SIM808_SMS_SEND,
  SIM808_SMS_WAIT
};
Sim808Op sim808Op = SIM808_IDLE;
int gpsRetryCount = 0;
int smsRetryCount = 0;
float gpsLatitude = 0, gpsLongitude = 0;
bool gpsFixAvailable = false;

// ---------- Phase 2 State ----------
bool voiceModulePresent = false;
unsigned long lastVoicePoll = 0;
float batteryVoltage = 0.0f;
unsigned long lastBatterySample = 0;
unsigned long lastBatteryWarn = 0;

// ---------- Serial Console ----------
#define CONSOLE_LINE_MAX 64
char consoleBuffer[CONSOLE_LINE_MAX];
size_t consoleLength = 0;

// ---------- Timing ----------
unsigned long lastSampleTime = 0;
unsigned long lastConfirmationBeep = 0;
bool confirmationBeepState = false;
unsigned long lastCountdownSec = 999;

// ---------- Function Prototypes ----------
void setState(SystemState newState);
void handleBoot();
void handleSelfTest();
void handleMonitoring();
void handleImpactDetected();
void handleConfirmationWindow();
void cancelAlert();
void handleGpsAcquisition();
void handleSmsSending();
void handleEmergency();
void handleError();

bool initMPU6050();
void readMPU6050();
void calibrateBias();
bool detectImpact();

bool initSIM808();
bool sendATCommand(const char* cmd, const char* expectedResponse, unsigned long timeout);
String waitForResponse(unsigned long timeout);
bool queryGPSFix();
bool parseGPSInfo(String response);
bool sendEmergencySMS(float lat, float lon, bool gpsAvail);
void processSIM808();

void setGreenLED(bool on);
void setRedLED(bool on);
void setBuzzer(bool on);
void beepPattern(int pattern);

void initBatteryMonitor();
void sampleBatteryVoltage();
void updateBatteryMonitor();
bool probeVoiceModule();
uint8_t readVoiceCommand();
bool buttonPressedEvent();
void loadConfig();
void savePhoneNumber(const char* phone);
void saveThreshold(float threshold);
bool isValidPhoneNumber(const char* phone);
String maskPhone(const char* phone);
void pollSerialConsole();
void handleConsoleCommand(char* line);
void printStatus();

// ========================
// SETUP
// ========================
void setup() {
  Serial.begin(115200);
  delay(100);
  Serial.println("\n=== Vehicle Impact Detection System ===");
  Serial.println("Phase 2 Firmware v2.0");

  // GPIO
  pinMode(PIN_GREEN_LED, OUTPUT);
  pinMode(PIN_RED_LED, OUTPUT);
  pinMode(PIN_BUZZER, OUTPUT);
  pinMode(PIN_CANCEL_BUTTON, INPUT_PULLUP);  // active LOW
  // Green LED stays OFF until MONITORING (green = normal monitoring only)
  digitalWrite(PIN_GREEN_LED, LED_ACTIVE_HIGH ? LOW : HIGH);
  digitalWrite(PIN_RED_LED, LED_ACTIVE_HIGH ? LOW : HIGH);
  digitalWrite(PIN_BUZZER, BUZZER_ACTIVE_HIGH ? LOW : HIGH);

  // Battery monitor ADC (GPIO34, input-only)
  initBatteryMonitor();

  // I2C for MPU6050 + voice module
  Wire.begin(PIN_MPU6050_SDA, PIN_MPU6050_SCL);
  Wire.setClock(400000);

  // UART for SIM808
  sim808Serial.begin(SIM808_BAUD, SERIAL_8N1, PIN_SIM808_RXD, PIN_SIM808_TXD);

  // Load saved phone/threshold from NVS, then probe the optional voice module
  loadConfig();
  voiceModulePresent = probeVoiceModule();
  if (voiceModulePresent) {
    Serial.println("[BOOT] Voice module detected (I2C 0x30)");
  } else {
    Serial.println("[BOOT] Voice module not found — voice cancel disabled (button active)");
  }

  // Start state machine
  setState(STATE_BOOT);
}

// ========================
// MAIN LOOP
// ========================
void loop() {
  // State machine handler
  switch (currentState) {
    case STATE_BOOT:            handleBoot();                break;
    case STATE_SELF_TEST:       handleSelfTest();            break;
    case STATE_MONITORING:      handleMonitoring();          break;
    case STATE_IMPACT_DETECTED: handleImpactDetected();      break;
    case STATE_CONFIRMATION_WINDOW: handleConfirmationWindow(); break;
    case STATE_GPS_ACQUISITION: handleGpsAcquisition();      break;
    case STATE_SMS_SENDING:     handleSmsSending();          break;
    case STATE_EMERGENCY:       handleEmergency();           break;
    case STATE_ERROR:           handleError();               break;
  }

  // Non-blocking housekeeping
  processSIM808();
  pollSerialConsole();
  updateBatteryMonitor();

  delay(1);  // yield
}

// ========================
// STATE MACHINE
// ========================
void setState(SystemState newState) {
  // Exit actions
  switch (currentState) {
    case STATE_MONITORING:
      digitalWrite(PIN_GREEN_LED, LED_ACTIVE_HIGH ? LOW : HIGH);
      break;
    case STATE_IMPACT_DETECTED:
    case STATE_CONFIRMATION_WINDOW:
      digitalWrite(PIN_RED_LED, LED_ACTIVE_HIGH ? LOW : HIGH);
      digitalWrite(PIN_BUZZER, BUZZER_ACTIVE_HIGH ? LOW : HIGH);
      break;
    default:
      break;
  }

  // Enter new state
  currentState = newState;
  stateStartTime = millis();
  Serial.printf("[STATE] %d\n", currentState);

  // Entry actions
  switch (currentState) {
    case STATE_MONITORING:
      digitalWrite(PIN_GREEN_LED, LED_ACTIVE_HIGH ? HIGH : LOW);
      digitalWrite(PIN_RED_LED, LED_ACTIVE_HIGH ? LOW : HIGH);
      digitalWrite(PIN_BUZZER, BUZZER_ACTIVE_HIGH ? LOW : HIGH);
      break;
    case STATE_IMPACT_DETECTED:
      digitalWrite(PIN_RED_LED, LED_ACTIVE_HIGH ? HIGH : LOW);
      beepPattern(1);
      break;
    case STATE_CONFIRMATION_WINDOW:
      lastConfirmationBeep = 0;
      confirmationBeepState = false;
      lastCountdownSec = 999;
      lastVoicePoll = 0;  // poll voice module immediately on entry
      break;
    case STATE_GPS_ACQUISITION:
      digitalWrite(PIN_RED_LED, LED_ACTIVE_HIGH ? HIGH : LOW);  // red ON through alert sequence
      gpsRetryCount = 0;
      gpsFixAvailable = false;
      gpsLatitude = 0;
      gpsLongitude = 0;
      sim808Op = SIM808_GPS_ON;
      break;
    case STATE_SMS_SENDING:
      digitalWrite(PIN_RED_LED, LED_ACTIVE_HIGH ? HIGH : LOW);
      smsRetryCount = 0;
      sim808Op = SIM808_SMS_SEND;
      break;
    case STATE_EMERGENCY:
      digitalWrite(PIN_RED_LED, LED_ACTIVE_HIGH ? HIGH : LOW);
      beepPattern(3);
      break;
    case STATE_ERROR:
      break;
    default:
      break;
  }
}

void handleBoot() {
  Serial.println("[BOOT] Initializing hardware...");

  if (initMPU6050()) {
    Serial.println("[BOOT] MPU6050 OK");
  } else {
    Serial.println("[BOOT] MPU6050 FAILED");
    setState(STATE_ERROR);
    return;
  }

  calibrateBias();

  if (initSIM808()) {
    Serial.println("[BOOT] SIM808 OK");
  } else {
    Serial.println("[BOOT] SIM808 FAILED");
    setState(STATE_ERROR);
    return;
  }

  // Power the GPS at boot so a warm fix is available seconds after an impact.
  // (GPS is re-enabled in STATE_GPS_ACQUISITION as well; power-on is idempotent.)
  if (sendATCommand("AT+CGNSPWR=1", "OK", 2000)) {
    Serial.println("[BOOT] GPS powered on — first fix may take up to ~30 s");
  } else {
    Serial.println("[BOOT] GPS power-on failed — will retry after alert");
  }

  Serial.printf("[BAT] Pack voltage: %.2f V\n", batteryVoltage);

  setState(STATE_SELF_TEST);
}

void handleSelfTest() {
  readMPU6050();
  if (accelData.magnitude > 0.5 && accelData.magnitude < 2.0) {
    Serial.println("[SELF_TEST] Sensors OK");
    setState(STATE_MONITORING);
  } else {
    Serial.println("[SELF_TEST] Sensor reading abnormal");
    setState(STATE_ERROR);
  }
}

void handleMonitoring() {
  unsigned long now = millis();

  if (now - lastSampleTime >= MPU6050_SAMPLE_MS) {
    lastSampleTime = now;
    readMPU6050();
    accelData.dynamicMagnitude = fabs(accelData.magnitude - 1.0);

    if (detectImpact()) {
      Serial.println("[MONITORING] IMPACT DETECTED!");
      setState(STATE_IMPACT_DETECTED);
    }
  }
}

void handleImpactDetected() {
  setState(STATE_CONFIRMATION_WINDOW);
}

void handleConfirmationWindow() {
  unsigned long now = millis();
  unsigned long elapsed = now - stateStartTime;

  // Phase 2 cancellation input — push button (debounced, active LOW)
  if (buttonPressedEvent()) {
    Serial.println("[CONFIRMATION] Cancelled by push button");
    cancelAlert();
    return;
  }

  // Phase 2 cancellation input — I2C voice module
  if (voiceModulePresent && (now - lastVoicePoll >= VOICE_POLL_MS)) {
    lastVoicePoll = now;
    uint8_t voiceCmd = readVoiceCommand();
    if (voiceCmd == VOICE_CMD_CANCEL) {
      Serial.println("[CONFIRMATION] Cancelled by voice command");
      cancelAlert();
      return;
    }
  }

  // Flash red LED and beep every 500ms
  if (now - lastConfirmationBeep >= 500) {
    lastConfirmationBeep = now;
    confirmationBeepState = !confirmationBeepState;
    digitalWrite(PIN_RED_LED, LED_ACTIVE_HIGH ? (confirmationBeepState ? HIGH : LOW) : (confirmationBeepState ? LOW : HIGH));
    if (confirmationBeepState) {
      digitalWrite(PIN_BUZZER, BUZZER_ACTIVE_HIGH ? HIGH : LOW);
      delay(50);
      digitalWrite(PIN_BUZZER, BUZZER_ACTIVE_HIGH ? LOW : HIGH);
    }
  }

  // Countdown log — one line per second (used by test T3 / demo script)
  unsigned long secsLeft = (elapsed < CONFIRMATION_WINDOW_MS)
                             ? (CONFIRMATION_WINDOW_MS - elapsed) / 1000 : 0;
  if (secsLeft != lastCountdownSec) {
    lastCountdownSec = secsLeft;
    Serial.printf("[CONFIRM] %lu s remaining\n", secsLeft);
  }

  // 15s timeout → GPS acquisition
  if (elapsed >= CONFIRMATION_WINDOW_MS) {
    Serial.println("[CONFIRMATION] Window expired, proceeding to emergency");
    setState(STATE_GPS_ACQUISITION);
  }
}

void cancelAlert() {
  // Fresh cooldown so residual movement from the impact cannot re-trigger at once.
  lastImpactTime = millis();
  impactConsecutiveCount = 0;
  setState(STATE_MONITORING);
}

void handleGpsAcquisition() {
  unsigned long now = millis();
  unsigned long elapsed = now - stateStartTime;

  if (elapsed >= GPS_TIMEOUT_MS) {
    Serial.println("[GPS] Timeout, no fix");
    gpsFixAvailable = false;
    setState(STATE_SMS_SENDING);
    return;
  }

  if (sim808Op == SIM808_GPS_ON) {
    if (sendATCommand("AT+CGNSPWR=1", "OK", 2000)) {
      sim808Op = SIM808_GPS_WAIT;
      sim808LastCmdTime = now;
    }
  } else if (sim808Op == SIM808_GPS_WAIT) {
    if (now - sim808LastCmdTime >= 2000) {
      sim808Op = SIM808_GPS_READ;
    }
  } else if (sim808Op == SIM808_GPS_READ) {
    // queryGPSFix() reads the COMPLETE +CGNSINF line and parses it before returning.
    // (sendATCommand() returns as soon as the prefix matches, which would discard
    //  the latitude/longitude fields before they could be parsed.)
    if (queryGPSFix()) {
      Serial.printf("[GPS] Fix acquired: %.6f, %.6f\n", gpsLatitude, gpsLongitude);
      setState(STATE_SMS_SENDING);
    } else if (gpsRetryCount < 10) {
      gpsRetryCount++;
      sim808Op = SIM808_GPS_WAIT;
      sim808LastCmdTime = now;
    } else {
      Serial.println("[GPS] Max retries, no fix");
      gpsFixAvailable = false;
      setState(STATE_SMS_SENDING);
    }
  }
}

void handleSmsSending() {
  if (sim808Op == SIM808_SMS_SEND) {
    if (!isValidPhoneNumber(emsPhoneNumber)) {
      Serial.println("[SMS] EMS number not configured/invalid — skipping SMS");
      Serial.println("[SMS] Configure with: SETPHONE +63XXXXXXXXXX");
      sim808Op = SIM808_IDLE;
      setState(STATE_EMERGENCY);
      return;
    }
    if (sendEmergencySMS(gpsLatitude, gpsLongitude, gpsFixAvailable)) {
      Serial.println("[SMS] Sent successfully");
      sim808Op = SIM808_IDLE;
      setState(STATE_EMERGENCY);
    } else {
      smsRetryCount++;
      if (smsRetryCount < SMS_RETRY_COUNT) {
        Serial.printf("[SMS] Failed, retry %d/%d\n", smsRetryCount, SMS_RETRY_COUNT);
        sim808Op = SIM808_SMS_SEND;
        delay(2000);  // 2 s between retries
      } else {
        Serial.println("[SMS] Max retries exceeded");
        sim808Op = SIM808_IDLE;
        setState(STATE_EMERGENCY);  // Still go to emergency state
      }
    }
  }
}

void handleEmergency() {
  static unsigned long lastPattern = 0;
  if (millis() - lastPattern >= 5000) {
    lastPattern = millis();
    beepPattern(3);
  }
}

void handleError() {
  static unsigned long lastBlink = 0;
  if (millis() - lastBlink >= 200) {
    lastBlink = millis();
    static bool ledState = false;
    ledState = !ledState;
    digitalWrite(PIN_RED_LED, LED_ACTIVE_HIGH ? (ledState ? HIGH : LOW) : (ledState ? LOW : HIGH));
  }
}

// ========================
// MPU6050 FUNCTIONS
// ========================
bool initMPU6050() {
  // Wake up MPU6050
  Wire.beginTransmission(MPU6050_ADDR);
  Wire.write(0x6B);  // PWR_MGMT_1
  Wire.write(0x00);  // Clear sleep mode
  if (Wire.endTransmission() != 0) return false;
  delay(100);

  // Digital low-pass filter (DLPF_CFG=2: accel bandwidth ~92 Hz)
  // Filters high-frequency road/vibration noise; impact transients still pass.
  Wire.beginTransmission(MPU6050_ADDR);
  Wire.write(0x1A);  // CONFIG (DLPF)
  Wire.write(0x02);
  Wire.endTransmission();

  // Set accelerometer full scale range (±16g)
  Wire.beginTransmission(MPU6050_ADDR);
  Wire.write(0x1C);  // ACCEL_CONFIG
  Wire.write(MPU6050_ACCEL_FS << 3);
  Wire.endTransmission();

  // Set sample rate divider (100 Hz from 1 kHz DLPF)
  Wire.beginTransmission(MPU6050_ADDR);
  Wire.write(0x19);  // SMPLRT_DIV
  Wire.write(9);     // DLPF enabled → 1kHz / (9+1) = 100 Hz
  Wire.endTransmission();

  // Verify WHO_AM_I
  Wire.beginTransmission(MPU6050_ADDR);
  Wire.write(0x75);  // WHO_AM_I
  Wire.endTransmission(false);
  Wire.requestFrom(MPU6050_ADDR, 1);
  if (Wire.available()) {
    uint8_t who = Wire.read();
    Serial.printf("[MPU6050] WHO_AM_I: 0x%02X\n", who);
    return who == 0x68;
  }
  return false;
}

void readMPU6050() {
  Wire.beginTransmission(MPU6050_ADDR);
  Wire.write(0x3B);  // ACCEL_XOUT_H
  Wire.endTransmission(false);
  Wire.requestFrom(MPU6050_ADDR, 6);

  if (Wire.available() >= 6) {
    int16_t ax = (Wire.read() << 8) | Wire.read();
    int16_t ay = (Wire.read() << 8) | Wire.read();
    int16_t az = (Wire.read() << 8) | Wire.read();

    accelData.x = ax / MPU6050_ACCEL_LSB_G;
    accelData.y = ay / MPU6050_ACCEL_LSB_G;
    accelData.z = az / MPU6050_ACCEL_LSB_G;

    // Apply bias correction (set during calibration at boot)
    if (biasCalibrated) {
      accelData.x -= accelBias[0];
      accelData.y -= accelBias[1];
      accelData.z -= accelBias[2];
    }

    accelData.magnitude = sqrt(pow(accelData.x, 2) + pow(accelData.y, 2) + pow(accelData.z, 2));
    accelData.dynamicMagnitude = fabs(accelData.magnitude - 1.0);
  }
}

void calibrateBias() {
  Serial.println("[CALIB] Calibrating offsets — keep device LEVEL, in its final mounting orientation, and still...");
  float sumX = 0, sumY = 0, sumZ = 0;
  int samples = 100;

  for (int i = 0; i < samples; i++) {
    readMPU6050();
    sumX += accelData.x;
    sumY += accelData.y;
    sumZ += accelData.z;
    delay(10);
  }

  // Sensor offsets only: subtract the expected 1 g gravity vector so that the
  // gravity component is PRESERVED. After calibration the magnitude at rest is
  // ~1.0 g and dynamicMagnitude = |magnitude − 1 g| ≈ 0 g, exactly as documented.
  accelBias[0] = sumX / samples;              // X offset
  accelBias[1] = sumY / samples;              // Y offset
  accelBias[2] = sumZ / samples - 1.0f;       // Z offset (remove expected +1 g)
  biasCalibrated = true;

  Serial.printf("[CALIB] Offsets: X=%.3f Y=%.3f Z=%.3f g\n",
                 accelBias[0], accelBias[1], accelBias[2]);
  Serial.println("[CALIB] Expected at rest: magnitude ~1.000 g, dynamic ~0.000 g");
}

bool detectImpact() {
  if (millis() - lastImpactTime < IMPACT_COOLDOWN_MS) {
    impactConsecutiveCount = 0;
    return false;
  }

  // dynamicMagnitude already computed in readMPU6050() with bias correction
  float dynamicMag = accelData.dynamicMagnitude;

  if (dynamicMag > impactThresholdG) {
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

// ========================
// SIM808 FUNCTIONS
// ========================
bool initSIM808() {
  Serial.println("[SIM808] Initializing...");

  if (!sendATCommand("AT", "OK", 1000)) return false;

  sendATCommand("ATE0", "OK", 1000);

  if (!sendATCommand("AT+CPIN?", "READY", 2000)) {
    Serial.println("[SIM808] SIM not ready");
    return false;
  }

  // Check network (0,1 or 0,5 = registered)
  bool regOK = sendATCommand("AT+CREG?", "+CREG: 0,1", 2000) ||
               sendATCommand("AT+CREG?", "+CREG: 0,5", 2000);
  if (!regOK) {
    Serial.println("[SIM808] Network not registered (may still work)");
  }

  sendATCommand("AT+CMGF=1", "OK", 1000);

  return true;
}

bool sendATCommand(const char* cmd, const char* expectedResponse, unsigned long timeout) {
  Serial.printf("[AT] >> %s\n", cmd);
  sim808Serial.println(cmd);

  unsigned long start = millis();
  String response = "";

  while (millis() - start < timeout) {
    while (sim808Serial.available()) {
      char c = sim808Serial.read();
      response += c;
      if (response.indexOf(expectedResponse) >= 0) {
        Serial.printf("[AT] << %s\n", response.c_str());
        return true;
      }
    }
    delay(1);
  }

  Serial.printf("[AT] << TIMEOUT: %s\n", response.c_str());
  return false;
}

String waitForResponse(unsigned long timeout) {
  unsigned long start = millis();
  String response = "";

  while (millis() - start < timeout) {
    while (sim808Serial.available()) {
      char c = sim808Serial.read();
      response += c;
    }
    delay(1);
  }

  if (response.length() > 0) {
    Serial.printf("[AT] << %s\n", response.c_str());
  }
  return response;
}

bool queryGPSFix() {
  // Send AT+CGNSINF and wait for the COMPLETE response line, then parse it.
  // Returns true when a valid fix was parsed (gpsFixAvailable == true).
  sim808Serial.println("AT+CGNSINF");
  String response = "";
  unsigned long start = millis();

  while (millis() - start < 3000) {
    while (sim808Serial.available()) {
      char c = sim808Serial.read();
      response += c;
      if (c == '\n' && response.indexOf("+CGNSINF:") >= 0) {
        Serial.printf("[AT] << %s", response.c_str());
        return parseGPSInfo(response);
      }
    }
    delay(1);
  }

  Serial.println("[GPS] CGNSINF timeout");
  return false;
}

bool parseGPSInfo(String response) {
  // Parse +CGNSINF: 1,1,20230101020304.000,14.567890,121.123456,...
  int firstComma = response.indexOf(',');
  if (firstComma < 0) return false;

  int fieldIdx = 0;
  int lastComma = firstComma;
  float lat = 0, lon = 0;
  int fixStatus = 0;

  while (lastComma >= 0 && fieldIdx < 5) {
    int nextComma = response.indexOf(',', lastComma + 1);
    if (nextComma < 0) break;

    String field = response.substring(lastComma + 1, nextComma);

    if (fieldIdx == 0) {
      fixStatus = field.toInt();
    } else if (fieldIdx == 2) {
      lat = field.toFloat();
    } else if (fieldIdx == 3) {
      lon = field.toFloat();
    }

    lastComma = nextComma;
    fieldIdx++;
  }

  if (fixStatus == 1 && (lat != 0 || lon != 0)) {
    gpsLatitude = lat;
    gpsLongitude = lon;
    gpsFixAvailable = true;
    return true;
  }

  gpsFixAvailable = false;
  return false;
}

bool sendEmergencySMS(float lat, float lon, bool gpsAvail) {
  if (!sendATCommand("AT+CMGF=1", "OK", 1000)) return false;

  String cmd = "AT+CMGS=\"" + String(emsPhoneNumber) + "\"";
  if (!sendATCommand(cmd.c_str(), ">", 2000)) return false;

  String message;
  if (gpsAvail) {
    // Keep the whole message under 160 characters so it is sent as ONE SMS
    // and the Google Maps link is never truncated.
    message  = "EMERGENCY ALERT: possible vehicle impact.\n";
    message += "Lat: " + String(lat, 6) + ", Lon: " + String(lon, 6) + "\n";
    message += "https://maps.google.com/?q=" + String(lat, 6) + "," + String(lon, 6);
  } else {
    message  = "EMERGENCY ALERT: possible vehicle impact.\n";
    message += "Location: GPS unavailable (no fix)\n";
    message += "Please check the vehicle/occupant.";
  }

  // Safety net only — both messages above fit in one 160-char SMS
  if (message.length() > SMS_MAX_LENGTH) {
    message = message.substring(0, SMS_MAX_LENGTH - 3) + "...";
  }
  sim808Serial.print(message);
  sim808Serial.write(26);  // Ctrl+Z

  String response = waitForResponse(SMS_TIMEOUT_MS);
  return response.indexOf("+CMGS:") >= 0;
}

void processSIM808() {
  while (sim808Serial.available()) {
    char c = sim808Serial.read();
    sim808Buffer += c;

    if (c == '\n') {
      if (sim808Buffer.indexOf("+CGNSINF:") >= 0) {
        parseGPSInfo(sim808Buffer);
      }
      sim808Buffer = "";
    }
  }
}

// ========================
// PHASE 2 FUNCTIONS
// ========================
bool buttonPressedEvent() {
  static bool lastRaw = false;      // true = pressed (LOW)
  static bool stable = false;
  static unsigned long lastChange = 0;

  bool raw = (digitalRead(PIN_CANCEL_BUTTON) == LOW);
  unsigned long now = millis();

  if (raw != lastRaw) {
    lastRaw = raw;
    lastChange = now;
  }
  if (now - lastChange >= BUTTON_DEBOUNCE_MS && raw != stable) {
    stable = raw;
    if (stable) return true;  // one event per press
  }
  return false;
}

bool probeVoiceModule() {
  Wire.beginTransmission(VOICE_I2C_ADDR);
  return (Wire.endTransmission() == 0);
}

uint8_t readVoiceCommand() {
  // Generic I2C voice-module adapter: set/read the module's result register
  // (VOICE_REG_RESULT) and compare against VOICE_CMD_CANCEL. If your module
  // uses a different register map, adapt only this function and the three
  // VOICE_* defines above.
  Wire.beginTransmission(VOICE_I2C_ADDR);
  Wire.write(VOICE_REG_RESULT);
  if (Wire.endTransmission(false) != 0) return 0;
  if (Wire.requestFrom((uint8_t)VOICE_I2C_ADDR, (uint8_t)1) != 1) return 0;
  if (!Wire.available()) return 0;
  return (uint8_t)Wire.read();
}

void initBatteryMonitor() {
  pinMode(PIN_BATTERY_ADC, INPUT);
  analogReadResolution(12);
  analogSetPinAttenuation(PIN_BATTERY_ADC, ADC_11db);
  sampleBatteryVoltage();
  lastBatterySample = millis();
}

void sampleBatteryVoltage() {
  uint32_t sumMv = 0;
  for (int i = 0; i < 8; i++) {
    sumMv += analogReadMilliVolts(PIN_BATTERY_ADC);
  }
  batteryVoltage = ((float)sumMv / 8.0f) * BATTERY_DIVIDER_RATIO / 1000.0f;
}

void updateBatteryMonitor() {
  unsigned long now = millis();
  if (now - lastBatterySample < BATTERY_SAMPLE_MS) return;
  lastBatterySample = now;
  sampleBatteryVoltage();

  uint32_t mv = (uint32_t)(batteryVoltage * 1000.0f);
  if (mv < BATTERY_WARN_MV &&
      (lastBatteryWarn == 0 || now - lastBatteryWarn >= BATTERY_WARN_INTERVAL_MS)) {
    lastBatteryWarn = now;
    Serial.printf("[BAT] LOW BATTERY: %.2f V — recharge (system stops below ~3.6 V)\n", batteryVoltage);
  }
}

void loadConfig() {
  if (!prefs.begin("vidcfg", true)) {
    Serial.println("[CFG] NVS open failed — using compiled defaults");
    return;
  }
  String storedPhone = prefs.getString("phone", String(EMS_PHONE_NUMBER));
  storedPhone.toCharArray(emsPhoneNumber, sizeof(emsPhoneNumber));
  impactThresholdG = prefs.getFloat("thresh", IMPACT_THRESHOLD_G);
  prefs.end();

  if (!isValidPhoneNumber(emsPhoneNumber)) {
    Serial.println("[CFG] EMS number not configured — use SETPHONE +63XXXXXXXXXX");
  } else {
    Serial.printf("[CFG] EMS number loaded: %s\n", maskPhone(emsPhoneNumber).c_str());
  }
  if (impactThresholdG < IMPACT_THRESHOLD_MIN_G || impactThresholdG > IMPACT_THRESHOLD_MAX_G) {
    Serial.println("[CFG] Stored threshold out of range — reverting to default");
    impactThresholdG = IMPACT_THRESHOLD_G;
  }
  Serial.printf("[CFG] Impact threshold: %.2f g\n", impactThresholdG);
}

void savePhoneNumber(const char* phone) {
  if (prefs.begin("vidcfg", false)) {
    prefs.putString("phone", phone);
    prefs.end();
  } else {
    Serial.println("[CFG] Failed to save phone to NVS");
  }
}

void saveThreshold(float threshold) {
  if (prefs.begin("vidcfg", false)) {
    prefs.putFloat("thresh", threshold);
    prefs.end();
  } else {
    Serial.println("[CFG] Failed to save threshold to NVS");
  }
}

bool isValidPhoneNumber(const char* phone) {
  if (!phone || phone[0] != '+') return false;
  size_t len = strlen(phone);
  if (len < 9 || len > 16) return false;  // '+' plus 8..15 digits (E.164 max 15)
  for (size_t i = 1; i < len; i++) {
    if (!isdigit((unsigned char)phone[i])) return false;
  }
  return true;
}

String maskPhone(const char* phone) {
  size_t len = strlen(phone);
  if (len <= 4) return String("****");
  String out = String(phone).substring(0, 3);
  out += "******";
  out += String(phone).substring(len - 4);
  return out;
}

void pollSerialConsole() {
  while (Serial.available()) {
    char c = (char)Serial.read();
    if (c == '\r') continue;
    if (c == '\n') {
      consoleBuffer[consoleLength] = '\0';
      if (consoleLength > 0) handleConsoleCommand(consoleBuffer);
      consoleLength = 0;
    } else if (consoleLength < CONSOLE_LINE_MAX - 1) {
      consoleBuffer[consoleLength++] = c;
    }
  }
}

void handleConsoleCommand(char* line) {
  // Trim leading/trailing whitespace
  while (*line == ' ' || *line == '\t') line++;
  size_t len = strlen(line);
  while (len > 0 && (line[len - 1] == ' ' || line[len - 1] == '\t')) {
    line[--len] = '\0';
  }
  if (len == 0) return;

  // Split command and argument
  char* arg = line;
  while (*arg && *arg != ' ' && *arg != '\t') arg++;
  if (*arg) {
    *arg++ = '\0';
    while (*arg == ' ' || *arg == '\t') arg++;
  }

  // Uppercase command
  for (char* p = line; *p; ++p) *p = (char)toupper((unsigned char)*p);

  if (strcmp(line, "HELP") == 0) {
    Serial.println("[CFG] Commands:");
    Serial.println("  HELP                    - show this help");
    Serial.println("  STATUS                  - state, threshold, phone, battery, voice, GPS");
    Serial.println("  SETPHONE +63XXXXXXXXXX  - set and save EMS SMS recipient");
    Serial.println("  CLEARPHONE              - remove saved EMS number");
    Serial.println("  SETTHRESH 2.5           - set and save impact threshold (0.5-12.0 g)");
  } else if (strcmp(line, "STATUS") == 0) {
    printStatus();
  } else if (strcmp(line, "SETPHONE") == 0) {
    if (!isValidPhoneNumber(arg)) {
      Serial.println("[CFG] Invalid number — use international format, digits only (e.g. SETPHONE +639171234567)");
    } else {
      strncpy(emsPhoneNumber, arg, sizeof(emsPhoneNumber) - 1);
      emsPhoneNumber[sizeof(emsPhoneNumber) - 1] = '\0';
      savePhoneNumber(emsPhoneNumber);
      Serial.printf("[CFG] EMS number saved: %s\n", maskPhone(emsPhoneNumber).c_str());
    }
  } else if (strcmp(line, "CLEARPHONE") == 0) {
    emsPhoneNumber[0] = '\0';
    savePhoneNumber("");
    Serial.println("[CFG] EMS number cleared");
  } else if (strcmp(line, "SETTHRESH") == 0) {
    char* endPtr = nullptr;
    float t = strtof(arg, &endPtr);
    if (endPtr == arg || t < IMPACT_THRESHOLD_MIN_G || t > IMPACT_THRESHOLD_MAX_G) {
      Serial.printf("[CFG] Invalid threshold — range %.2f to %.2f g\n",
                    IMPACT_THRESHOLD_MIN_G, IMPACT_THRESHOLD_MAX_G);
    } else {
      impactThresholdG = t;
      saveThreshold(t);
      Serial.printf("[CFG] Impact threshold saved: %.2f g\n", impactThresholdG);
    }
  } else {
    Serial.printf("[CFG] Unknown command '%s' — type HELP\n", line);
  }
}

void printStatus() {
  Serial.println("[STATUS] ---- Vehicle Impact Detection ----");
  Serial.printf("[STATUS] State: %d\n", currentState);
  Serial.printf("[STATUS] Impact threshold: %.2f g\n", impactThresholdG);
  if (isValidPhoneNumber(emsPhoneNumber)) {
    Serial.printf("[STATUS] EMS number: %s\n", maskPhone(emsPhoneNumber).c_str());
  } else {
    Serial.println("[STATUS] EMS number: NOT CONFIGURED (use SETPHONE)");
  }
  Serial.printf("[STATUS] Battery: %.2f V%s\n", batteryVoltage,
                (batteryVoltage * 1000.0f < BATTERY_WARN_MV) ? " (LOW)" : "");
  Serial.printf("[STATUS] Voice module: %s\n", voiceModulePresent ? "present" : "not detected");
  Serial.printf("[STATUS] GPS: %s\n", gpsFixAvailable ? "fix available" : "no fix");
  Serial.println("[STATUS] ------------------------------------");
}

// ========================
// PERIPHERAL FUNCTIONS
// ========================
void setGreenLED(bool on) {
  digitalWrite(PIN_GREEN_LED, LED_ACTIVE_HIGH ? (on ? HIGH : LOW) : (on ? LOW : HIGH));
}

void setRedLED(bool on) {
  digitalWrite(PIN_RED_LED, LED_ACTIVE_HIGH ? (on ? HIGH : LOW) : (on ? LOW : HIGH));
}

void setBuzzer(bool on) {
  digitalWrite(PIN_BUZZER, BUZZER_ACTIVE_HIGH ? (on ? HIGH : LOW) : (on ? LOW : HIGH));
}

void beepPattern(int pattern) {
  switch (pattern) {
    case 1:  // Single short beep
      setBuzzer(true); delay(100); setBuzzer(false);
      break;
    case 2:  // Double beep
      setBuzzer(true); delay(100); setBuzzer(false);
      delay(100);
      setBuzzer(true); delay(100); setBuzzer(false);
      break;
    case 3:  // Emergency pattern (long-short-long)
      setBuzzer(true); delay(300); setBuzzer(false);
      delay(100);
      setBuzzer(true); delay(100); setBuzzer(false);
      delay(100);
      setBuzzer(true); delay(300); setBuzzer(false);
      break;
  }
}

// ========================
// END OF FIRMWARE
// ========================
```

---

### 8.2 Build Instructions

1. **Arduino IDE:**
   - Install ESP32 board package (Espressif)
   - Select "ESP32 Dev Module"
   - Set upload speed 921600
   - Compile and upload
   - No third-party libraries are required: `Wire.h` and `Preferences.h` ship with
     the ESP32 Arduino core (MPU6050 is driven directly over `Wire.h`)

2. **PlatformIO:**
   ```ini
   [env:esp32dev]
   platform = espressif32
   board = esp32dev
   framework = arduino
   monitor_speed = 115200
   ```

3. **Before upload:**
   - Optionally set a compiled-in default `EMS_PHONE_NUMBER` in config; otherwise
     leave it empty and configure the recipient at runtime over the serial
     console (`SETPHONE +63XXXXXXXXXX` — stored in NVS and survives reflash of
     the application unless NVS is erased)
   - Verify GPIO assignments match your board (GPIO4 button, GPIO21/22 I²C,
     GPIO16/17 UART2, GPIO18/19 LEDs, GPIO25 buzzer, GPIO34 battery ADC)
   - Verify the voice module address/register map matches `VOICE_I2C_ADDR`,
     `VOICE_REG_RESULT`, and `VOICE_CMD_CANCEL` (see §8.4)
   - Open Serial Monitor at **115200 baud** with **Newline** line ending to use
     the configuration console

---

### 8.3 Firmware Features Summary

- **State machine:** 9 states, millis()-based timing
- **Impact detection:** gravity-preserving offset calibration → dynamic magnitude
  `|√(x²+y²+z²) − 1 g|` vs runtime threshold (default 2.5 g, range 0.5–12.0 g,
  configurable via `SETTHRESH` and stored in NVS), persistence check
  (3 samples ≈ 30 ms), 3 s cooldown, hardware DLPF (≈92 Hz) noise filtering
- **GPS:** powered at boot (`AT+CGNSPWR=1`) for warm fixes; polled with
  `AT+CGNSINF`, 30 s timeout, 10 retries at 2 s, parsed inline
- **SMS:** text mode, Ctrl+Z termination, ≤160-char message, 3 attempts with 2 s
  delay; recipient validated (`+` plus 8–15 digits) before sending; if no valid
  number is configured the firmware logs and skips SMS but still enters EMERGENCY
- **Phase 2A — push-button cancellation:** GPIO4 `INPUT_PULLUP` (active LOW),
  50 ms software debounce; a stable press during `CONFIRMATION_WINDOW` cancels
  the alert, turns off red LED/buzzer, returns to MONITORING (green LED) without
  sending SMS, and starts a fresh 3 s cooldown
- **Phase 2B — voice cancellation:** I²C voice module at address 0x30 probed at
  boot; polled every 100 ms during the confirmation window; command ID
  `VOICE_CMD_CANCEL` cancels identically to the button. If the module is absent
  at boot, a warning is logged and voice cancellation is disabled without
  blocking the push button or the rest of the system
- **Phase 2C — battery monitor:** GPIO34 (ADC1_CH6, input-only), 12-bit, 11 dB
  attenuation, 8-sample average every 1 s, divider ratio 2.0; low-battery warning
  logged when below 3.60 V, repeated at most every 60 s; initial voltage logged
  at boot; shown in `STATUS`
- **Phase 2D — runtime configuration:** USB serial console at 115200 baud
  (`HELP`, `STATUS`, `SETPHONE`, `CLEARPHONE`, `SETTHRESH`); phone and threshold
  persisted in ESP32 NVS (`Preferences`, namespace `vidcfg`, keys `phone`/`thresh`).
  Phone numbers are printed masked (`+63******1234`) in logs and status
- **Peripherals:** green/red LEDs (explicit state on every alert state), buzzer patterns
- **Fault tolerance:** MPU6050 init failure or failed self-test → ERROR state (red LED
  fast blink, reset required). SIM808 init failure at boot → ERROR state. Runtime
  SMS failures after retries are logged and the firmware still enters EMERGENCY.
  Voice module absence is non-fatal.
- **Countdown logging:** one `[CONFIRM] n s remaining` line per second (used by test T3)
- **Cancellation logging:** `[CONFIRMATION] Cancelled by push button` or
  `[CONFIRMATION] Cancelled by voice command`

**Honest limitations:**
- Blocking `delay()` still exists inside beep patterns, AT-command waits, and SMS
  retries; state timing itself is millis()-based.
- No explicit watchdog configuration; the ESP32 Arduino core defaults apply.
- One alert sequence per power cycle — after EMERGENCY only a power cycle returns
  to monitoring (button/voice cancel only applies during the 15 s window).
- GPS cold start (first fix after a long power-off) can exceed the 30 s window;
  powering the GPS at boot makes this rare in normal use.
- The voice-module register protocol is a generic adapter — the actual module's
  register map/keyword ID must be verified against its datasheet (§8.4).
- The ESP32 ADC is not a precision instrument; battery voltage readings are
  approximate and must be checked against a multimeter (TESTING.md §9.8 P5).
- Battery life/current draw is still **NOT MEASURED**.
- No deep sleep or low-battery shutdown is implemented; below ~3.6 V the boost
  converter/SIM808 operating floor is reached and behavior is unverified (F10).

---

### 8.4 Phase 2 Implementation Notes & Customization Points

#### Cancellation
Both cancel inputs are checked in `handleConfirmationWindow()` before the LED/
buzzer flash and countdown checks. `cancelAlert()` sets `lastImpactTime = millis()`
and clears the persistence counter before `setState(STATE_MONITORING)`, so
leftover motion from the impact cannot immediately re-trigger. Once the window
expires, the button and voice inputs are no longer polled — cancellation is not
possible during GPS/SMS/EMERGENCY.

#### Serial console protocol
- Fixed 115200 baud on USB `Serial` (UART0), line-based, `\n` terminated;
  `\r` is ignored; command is case-insensitive (`SETPHONE` == `setphone`)
- Buffer length 64 characters; overlong lines are truncated (a newline ends them)
- Commands:

| Command | Validation | Persistence |
|---------|------------|-------------|
| `HELP` | — | none |
| `STATUS` | — | none (prints state, threshold, masked phone, battery, voice, GPS) |
| `SETPHONE +63XXXXXXXXXX` | starts with `+`, 8–15 digits, total length 9–16 | NVS key `phone` |
| `CLEARPHONE` | — | NVS key `phone` set to empty |
| `SETTHRESH 2.5` | parseable float, 0.5 ≤ g ≤ 12.0 | NVS key `thresh` |

#### NVS storage
`Preferences` namespace `vidcfg`. On boot `loadConfig()` reads `phone` (default
`EMS_PHONE_NUMBER`, empty by default) and `thresh` (default `IMPACT_THRESHOLD_G`
= 2.5 g). Values out of range revert to defaults. NVS is not erased by a normal
sketch upload, so saved settings survive reflashing unless the flash is erased.

#### Voice module adapter
```cpp
#define VOICE_I2C_ADDR        0x30
#define VOICE_REG_RESULT      0x00
#define VOICE_CMD_CANCEL      0x01

uint8_t readVoiceCommand() {
  Wire.beginTransmission(VOICE_I2C_ADDR);
  Wire.write(VOICE_REG_RESULT);
  if (Wire.endTransmission(false) != 0) return 0;
  if (Wire.requestFrom((uint8_t)VOICE_I2C_ADDR, (uint8_t)1) != 1) return 0;
  if (!Wire.available()) return 0;
  return (uint8_t)Wire.read();
}
```
If the purchased module uses a different address, register, or keyword ID,
change only the three `VOICE_*` defines (or `readVoiceCommand()` if the frame
format differs). The keyword must be trained/configured in the module itself
(e.g., a "cancel" keyword mapped to command ID `0x01`).

#### Battery monitor calibration
GPIO34 reads `ADC_mV = pack_mV / 2` through the 100 kΩ/100 kΩ divider plus
100 nF filter. `sampleBatteryVoltage()` averages 8 calibrated
`analogReadMilliVolts()` samples and multiplies by `BATTERY_DIVIDER_RATIO`.
If measured pack voltage differs consistently, adjust `BATTERY_DIVIDER_RATIO`
or add a small calibration factor. Low-battery warning threshold is
`BATTERY_WARN_MV` (3600 mV) — raise toward 3700 mV for earlier warning.
