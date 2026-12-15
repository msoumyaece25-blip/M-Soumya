#include <Wire.h>
#include <MPU6050.h>

// ---------------- PIN DEFINITIONS ----------------
#define LDR_PIN     A0
#define LED_PIN     9
#define BUZZER_PIN  8

// ---------------- OBJECT ----------------
MPU6050 mpu;

// ---------------- VARIABLES ----------------
int16_t ax, ay, az;
int ldrValue;

// ---------------- THRESHOLDS ----------------
const int MOTION_THRESHOLD = 15000;   // adjust if needed
const int LIGHT_THRESHOLD  = 600;     // dark condition

void setup() {
  Serial.begin(9600);

  // Initialize I2C and MPU6050
  Wire.begin();
  mpu.initialize();

  // Set pin modes
  pinMode(LED_PIN, OUTPUT);
  pinMode(BUZZER_PIN, OUTPUT);

  Serial.println("Smart Helmet System Ready");
}

void loop() {

  // ---------- READ MPU6050 ----------
  mpu.getAcceleration(&ax, &ay, &az);

  Serial.print("AX: ");
  Serial.print(ax);
  Serial.print("  AY: ");
  Serial.print(ay);
  Serial.print("  AZ: ");
  Serial.print(az);

  // ---------- DIZZINESS DETECTION ----------
  if (abs(ax) > MOTION_THRESHOLD || abs(ay) > MOTION_THRESHOLD) {
    tone(BUZZER_PIN, 1000);    // Passive buzzer ON
    Serial.print("  | ALERT");
  } else {
    noTone(BUZZER_PIN);        // Buzzer OFF
  }

  // ---------- READ LDR ----------
  ldrValue = analogRead(LDR_PIN);
  Serial.print("  | LDR: ");
  Serial.print(ldrValue);

  // ---------- NIGHT DETECTION ----------
  if (ldrValue > LIGHT_THRESHOLD) {
    digitalWrite(LED_PIN, HIGH);
    Serial.println("  | LED ON");
  } else {
    digitalWrite(LED_PIN, LOW);
    Serial.println("  | LED OFF");
  }

  delay(300);   // Stability delay
}
