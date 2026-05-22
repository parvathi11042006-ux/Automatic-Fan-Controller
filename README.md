# Task 17 - Automatic Fan Controller

## Objective
To develop an automatic fan controller using Arduino and TMP36 temperature sensor.

---

## Components Required

- Arduino UNO
- TMP36 Temperature Sensor
- DC Motor / Fan
- NPN Transistor
- 1KΩ Resistor
- Diode
- Breadboard
- Jumper Wires

---

## Arduino Code


int sensorPin = A0;
int ledPin = 9;

void setup() {
  pinMode(ledPin, OUTPUT);
  Serial.begin(9600);
}

void loop() {

  int sensorValue = analogRead(sensorPin);

  Serial.print("Sensor Value: ");
  Serial.println(sensorValue);

  if (sensorValue > 500) {
    digitalWrite(ledPin, HIGH);
  }
  else {
    digitalWrite(ledPin, LOW);
  }

  delay(500);
}

---

## Result

The Automatic Fan Controller was successfully developed using Arduino UNO and TMP36 temperature sensor.