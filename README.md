# Color Detection Using HuskyLens and Arduino

## Project Overview

This project uses the HuskyLens AI camera with an Arduino UNO to detect different colors.

The HuskyLens camera is trained to recognize blue, red, green, and yellow objects. When a color is detected, the RGB LED lights up with the corresponding color.

## How It Works

1. The HuskyLens camera captures the object.
2. The camera identifies the learned color.
3. HuskyLens sends the detected color ID to the Arduino.
4. The Arduino controls the RGB LED.
5. The RGB LED displays the same detected color.

## Detected Colors

| HuskyLens ID | Detected Color | RGB LED Output |
|---|---|---|
| ID 1 | Blue | Blue LED |
| ID 2 | Red | Red LED |
| ID 3 | Green | Green LED |
| ID 4 | Yellow | Red and Green LEDs |

## Components

- Arduino UNO
- HuskyLens AI Camera
- RGB LED
- 3 × Resistors
- Breadboard
- Jumper Wires
- USB Cable

## Connections

### HuskyLens Connections

| HuskyLens Wire | Arduino |
|---|---|
| VCC | 5V |
| GND | GND |
| TX | Pin 2 |
| RX | Pin 3 |

### RGB LED Connections

| RGB LED Pin | Arduino |
|---|---|
| Red | Pin 9 |
| Green | Pin 10 |
| Blue | Pin 11 |
| Common Pin | GND |

Each RGB pin is connected through a resistor.

## Project Result

The system successfully detects the trained colors using HuskyLens. After detecting a color, the Arduino turns on the RGB LED using the corresponding color.

For example:

- When blue is detected, the LED becomes blue.
- When red is detected, the LED becomes red.
- When green is detected, the LED becomes green.
- When yellow is detected, the red and green parts of the RGB LED turn on together.

## Project Preview

<img width="1825" height="862" alt="3fa63bf9-9167-41d5-8a39-3716a252b8d0" src="https://github.com/user-attachments/assets/825cb6f8-b876-40e3-828b-f05abe1ffcbd" />


## Software Used

- Arduino IDE
- HuskyLens Library
- HuskyLens Color Recognition Algorithm

## Author

Designed and developed by **Amal yasser** , a Computer and Network Engineering student at the University of Jeddah.
.
