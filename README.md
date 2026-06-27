# LED Blink Using Relay with Arduino

## Project Overview
This project demonstrates how to control an LED using a 5V relay module and an Arduino. The Arduino activates and deactivates the relay every second, causing the LED to blink.

## Components Required
- Arduino Uno (or compatible board)
- 5V Relay Module
- LED
- 220Ω Resistor
- Breadboard
- Jumper Wires
- USB Cable

## Circuit Connections

### Relay Module
- VCC → Arduino 5V
- GND → Arduino GND
- IN → Arduino Digital Pin 7

### LED Circuit
- Arduino 5V → 220Ω Resistor → LED (+)
- LED (-) → Relay COM
- Relay NO → Arduino GND

## Working Principle
- When the relay is OFF, COM and NO are disconnected, so the LED remains OFF.
- When the relay is ON, COM and NO connect, completing the circuit and turning the LED ON.
- The Arduino repeats this process every second, making the LED blink.

## Arduino Code

```cpp
const int relayPin = 7;

void setup() {
  pinMode(relayPin, OUTPUT);
}

void loop() {
  digitalWrite(relayPin, HIGH);   // Relay ON
  delay(1000);

  digitalWrite(relayPin, LOW);    // Relay OFF
  delay(1000);
}
```

## Output
- Relay clicks every second.
- LED turns ON for 1 second.
- LED turns OFF for 1 second.
- The blinking continues continuously.

## Applications
- Home Automation
- Industrial Control
- Smart Switching
- Appliance Control
- Safety and Protection Systems

## Author
Anshul Dixit# Relay-module-
