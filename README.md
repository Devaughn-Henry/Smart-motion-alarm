
# Smart Motion Alarm

An Arduino-based motion detection and alarm system
integrating environmental sensors and audiovisual feedback.

## Overview

The Smart Motion Alarm uses a PIR motion sensor to detect
movement and a photoresistor to monitor ambient light.

An Arduino Uno processes sensor inputs and controls a buzzer,
LED, and LCD display to provide system status and alerts.

## Hardware

| Component | Function |
|---|---|
| Arduino Uno | Microcontroller |
| PIR motion sensor | Motion detection |
| Photoresistor (LDR) | Ambient light sensing |
| 16x2 LCD | System status display |
| Buzzer | Audible alarm |
| LED | Visual indicator |
| 10 kΩ resistor | LDR voltage divider |
| 220 Ω resistor | LCD backlight current limiting |
| Breadboard | Circuit prototyping |
| Jumper wires | Electrical connections |

## System Architecture

```mermaid
flowchart LR
    A[PIR Motion Sensor] --> C[Arduino Uno]
    B[Photoresistor] --> C
    C --> D[LCD Display]
    C --> E[Buzzer]
    C --> F[LED Indicator]
```

## Features

- Motion detection using a PIR sensor
- Ambient light monitoring
- Audible and visual alarm feedback
- LCD status display
- Microcontroller-based sensor processing

## Tools & Technologies

- C/C++
- Arduino IDE
- Analog and digital input/output
- Sensor integration
- Voltage divider circuits
- Circuit prototyping
- Electronic troubleshooting

## Engineering Concepts

- Embedded systems programming
- Analog-to-digital conversion
- Digital input and output
- Sensor-based control
- Hardware-software integration


## Pin Configuration

| Component | Arduino Pin |
|---|---|
| PIR sensor | D8 |
| Buzzer | D9 |
| LED | D10 |
| Photoresistor | A0 |
| LCD RS | D2 |
| LCD Enable | D3 |
| LCD D4 | D4 |
| LCD D5 | D5 |
| LCD D6 | D6 |
| LCD D7 | D7 |

## Operating Logic

The system uses ambient light measurements to determine
whether the alarm should be armed.

- In bright conditions, the alarm is disabled.
- In dark conditions, the system monitors for motion.
- When new motion is detected, the LED illuminates,
  the buzzer activates, and the LCD displays an alert.
- Once motion clears, the system returns to its armed state.

## Firmware Configuration

| Parameter | Value |
|---|---|
| Light detection threshold | 500 ADC counts |
| Serial baud rate | 9600 |
| Alarm duration | Approximately 3 seconds |
| Buzzer pulses | 6 |
| Buzzer pulse interval | 250 ms on, 250 ms off |
| Main loop delay | 200 ms |
| LCD dimensions | 16 × 2 |

## Dependencies

- Arduino LiquidCrystal library

## Project Files

- [Arduino Source Code](REALSMARTHOMEARDUINO.ino)
- [Project Documentation](Smart%20Motion-Activated%20Alarm%20System%20with%20Light%20Sensor%20%28Devaughn%20Henry%29.pdf)


## Author

**DeVaughn Henry**

Computer Engineering | University of Central Florida

[LinkedIn](https://www.linkedin.com/in/devaughn-henry-1428a4351/)
