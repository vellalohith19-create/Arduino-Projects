# Project 02 - Push Button Controls LED

## Objective
Learn how to read a push button input and control an LED.

## Components Used
- Arduino Uno
- Push Button
- LED
- 220Ω Resistor

## Circuit Connections

### LED
- Anode (+) → D13
- Cathode (-) → 220Ω Resistor → GND

### Push Button
- One side → D2
- Opposite side → GND

## Code

See `Push_Button_LED.ino`

## Working

When the button is pressed, the LED turns ON.
When the button is released, the LED turns OFF.

## Concepts Learned

- INPUT_PULLUP
- digitalRead()
- pinMode()
- if...else
- Digital Input
