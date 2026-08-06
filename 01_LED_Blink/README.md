# Project 01 - LED Blink

## Overview

This Arduino project demonstrates the basic operation of blinking an LED. The LED is turned ON for one second and OFF for one second repeatedly using Arduino's digital output pins.

## Hardware Required

* Arduino Uno (or compatible board)
* 1 LED
* 1 Current-limiting resistor (220Ω recommended)
* Breadboard and jumper wires

## Pin Configuration

| Component | Arduino Pin |
| --------- | ----------- |
| LED       | D2          |

## Circuit Diagram

![Circuit Diagram](circuit.png)

## Wokwi Simulation

Add your Wokwi project link here.

Example:

https://wokwi.com/projects/467076077169716225

---
## Working Principle

The program configures digital pin D2 as an output. Inside the `loop()` function, the LED is turned ON for one second, then turned OFF for one second. This sequence repeats continuously.

## Concepts Demonstrated

* Configuring output pins using `pinMode()`
* Controlling digital outputs with `digitalWrite()`
* Creating time delays using `delay()`
* Using constants for pin definitions

## Author

**Lohith Vella**
