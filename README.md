#include <ESP32Servo.h>

#define SOIL_PIN 34
#define SERVO_PIN 18

Servo myServo;

int moistureValue;

void setup() {
  Serial.begin(115200);

  myServo.setPeriodHertz(50);
  myServo.attach(SERVO_PIN, 500, 2400);

  // Initial position
  myServo.write(90);
  delay(1000);
}

void loop() {

  moistureValue = analogRead(SOIL_PIN);

  Serial.print("Moisture Value: ");
  Serial.println(moistureValue);

  if (moistureValue >= 3000) {

    // DRY WASTE
    Serial.println("DRY WASTE DETECTED");

    myServo.write(0);
    delay(2000);

    // Return to center
    myServo.write(90);
    delay(1000);
  }

  else {

    // WET WASTE
    Serial.println("WET WASTE DETECTED");

    myServo.write(180);
    delay(2000);

    // Return to center
    myServo.write(90);
    delay(1000);
  }

  delay(500);
}