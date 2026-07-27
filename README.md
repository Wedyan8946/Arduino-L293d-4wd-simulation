# 4WD Robot Simulation using Arduino and L293D (Task 2)

This project demonstrates the simulation of controlling 4 DC motors (4WD Robot Chassis) using an Arduino Uno and an L293D Motor Driver on Tinkercad.

---

## 📌 Project Overview
The objective of this task is to program four DC motors to execute a specific movement sequence:
1. Move Forward for 30 seconds.
2. Move Backward for 1 minute (60 seconds).
3. Alternate between Right and Left turns continuously for 1 minute (60 seconds).

---

## 🛠️ Components Used
- 1 x Arduino Uno
- 1 x L293D Motor Driver IC
- 4 x DC Motors
- 1 x 9V Battery (External power supply for motors)
- 1 x Breadboard
- Connecting Wires

---

## 🔌 Circuit Connection & Design
The motors on each side are connected in parallel to operate as a 4WD differential drive system:
- Left Motors (Motor 1 & Motor 2): Connected to Output 1 and Output 2 of the L293D.
- Right Motors (Motor 3 & Motor 4): Connected to Output 3 and Output 4 of the L293D.
- Control Pins:
  - IN1 -> Arduino Pin 3
  - IN2 -> Arduino Pin 4
  - IN3 -> Arduino Pin 5
  - IN4 -> Arduino Pin 6
  - Enable 1,2 & Enable 3,4 -> Connected to 5V for maximum speed.

![Circuit Diagram](./circuit.png) 

---
🔗 Live Simulation Link
You can test and view the interactive Tinkercad project here:
👉 [Tinkercad Simulation Link](https://www.tinkercad.com/things/f8nbUlE90Ah-shiny-amur-lahdi?sharecode=xvG7ONIN25ZKfcMj1wtpoXVFSRgc4mATwClYuJrGKsk)

## 🎥 Simulation Video
You can watch the full simulation video here:
👉 [Watch Simulation Video](https://drive.google.com/file/d/1s4bflCMRHkZkZM6OMTa9dtQiBVEWQH01/view?usp=drive_link)


## 💻 Arduino Code

```cpp
const int IN1 = 3;
const int IN2 = 4;
const int IN3 = 5;
const int IN4 = 6;

void setup() {
  pinMode(IN1, OUTPUT);
  pinMode(IN2, OUTPUT);
  pinMode(IN3, OUTPUT);
  pinMode(IN4, OUTPUT);
}

void loop() {
  // 1. Move Forward for 30 seconds
  moveForward();
  delay(30000);

  // 2. Move Backward for 60 seconds (1 minute)
  moveBackward();
  delay(60000);

  // 3. Alternate Turning Right and Left for 60 seconds total (6 cycles of 5s each)
  for (int i = 0; i < 6; i++) {
    turnRight();
    delay(5000);
    
    turnLeft();
    delay(5000);
  }

  // Stop for 2 seconds before repeating loop
  stopMotors();
  delay(2000);
}

void moveForward() {
  digitalWrite(IN1, HIGH);
  digitalWrite(IN2, LOW);
  digitalWrite(IN3, HIGH);
  digitalWrite(IN4, LOW);
}

void moveBackward() {
  digitalWrite(IN1, LOW);
  digitalWrite(IN2, HIGH);
  digitalWrite(IN3, LOW);
  digitalWrite(IN4, HIGH);
}

void turnRight() {
  digitalWrite(IN1, HIGH);
  digitalWrite(IN2, LOW);
  digitalWrite(IN3, LOW);
  digitalWrite(IN4, HIGH);
}

void turnLeft() {
  digitalWrite(IN1, LOW);
  digitalWrite(IN2, HIGH);
  digitalWrite(IN3, HIGH);
  digitalWrite(IN4, LOW);
}

void stopMotors() {
  digitalWrite(IN1, LOW);
  digitalWrite(IN2, LOW);
  digitalWrite(IN3, LOW);
  digitalWrite(IN4, LOW);
}
