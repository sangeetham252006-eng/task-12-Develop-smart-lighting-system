# Task 12 - Develop Smart Lighting System

## Objective
To develop an automatic smart lighting system using Arduino and LDR sensor module. The LED automatically turns ON in darkness and turns OFF in bright light.

---

## Components Required

- Arduino UNO
- LDR Sensor Module
- LED
- 220Ω Resistor
- Jumper Wires

---

## Arduino Code

```cpp
int ldrPin = A0;
int ledPin = 9;

int ldrValue = 0;

void setup() {
  pinMode(ledPin, OUTPUT);
  Serial.begin(9600);
}

void loop() {

  ldrValue = analogRead(ldrPin);

  Serial.print("LDR Value: ");
  Serial.println(ldrValue);

  // Darkness condition
  if (ldrValue < 500) {
    digitalWrite(ledPin, HIGH);
  }
  else {
    digitalWrite(ledPin, LOW);
  }

  delay(500);
}
```

---

## Working Principle

- The LDR sensor detects surrounding light intensity.
- Arduino continuously reads analog values from the sensor.
- When the environment becomes dark:
  - LED automatically turns ON.
- When brightness increases:
  - LED automatically turns OFF.

---

## Output

- LED glows automatically in low light conditions
- LED turns OFF in bright light
- LDR values displayed in Serial Monitor

---

## Learning Outcomes

- Learned LDR sensor interfacing
- Understood analog input reading
- Implemented automation using sensors
- Developed smart lighting logic
- Improved Arduino programming skills

---

## Result

The Smart Lighting System was successfully developed using Arduino UNO and LDR sensor module with automatic light control functionality.
