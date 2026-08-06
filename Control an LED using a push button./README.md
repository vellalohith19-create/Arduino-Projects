# Project 02 - Push Button Controls LED

## Overview

This Arduino project demonstrates how to control an LED using a push button. The push button is configured with Arduino's internal pull-up resistor (`INPUT_PULLUP`), eliminating the need for an external pull-up resistor and ensuring reliable button detection.

---

## Features

- Controls an LED using a push button.
- Uses Arduino's internal pull-up resistor.
- Demonstrates digital input and digital output.
- Introduces decision-making using `if...else`.
- Beginner-friendly embedded systems project.

---

## Hardware Required

- Arduino Uno (or compatible board)
- Push Button
- LED
- 220Ω Current-Limiting Resistor
- Breadboard
- Jumper Wires

---

## Pin Configuration

| Component | Arduino Pin |
|-----------|-------------|
| Push Button | D2 |
| LED | D13 |

---

## Circuit Diagram

> Add your Wokwi circuit screenshot here.

![Circuit Diagram](circuit.png)

---

## Wokwi Simulation

Add your Wokwi project link here.

Example:

https://wokwi.com/projects/470610659551378433

---

## Working Principle

The push button is configured using `INPUT_PULLUP`, which enables Arduino's internal pull-up resistor.

- When the button is **not pressed**, the input pin reads **HIGH**, and the LED remains **OFF**.
- When the button is **pressed**, the input pin reads **LOW**, and the LED turns **ON**.

The Arduino continuously monitors the button state using `digitalRead()` and controls the LED using `digitalWrite()`.

---

## Source Code

The complete Arduino source code is available in:

- `Push_Button_LED.ino`

---

## Learning Outcomes

This project demonstrates:

- Configuring digital input using `INPUT_PULLUP`
- Reading button states using `digitalRead()`
- Controlling LEDs using `digitalWrite()`
- Using `pinMode()` for input and output pins
- Implementing decision-making using `if...else`

---

## Project Structure

```text
02_Push_Button_LED/
│── Push_Button_LED.ino
│── README.md
│── circuit.png
│── diagram.json
│── wokwi-link.txt
```

---

## Files Included

| File | Description |
|------|-------------|
| Push_Button_LED.ino | Arduino source code |
| README.md | Project documentation |
| circuit.png | Wokwi circuit screenshot |
| diagram.json | Wokwi circuit configuration |
| wokwi-link.txt | Wokwi project link |

---

## Future Improvements

- Control multiple LEDs using a single button.
- Implement button debouncing.
- Toggle the LED state with each button press.
- Add an LCD to display the button status.

---

## Author

**Lohith Vella**
