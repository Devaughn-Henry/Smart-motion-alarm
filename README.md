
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

## Author

**DeVaughn Henry**

Computer Engineering | University of Central Florida

[LinkedIn](https://www.linkedin.com/in/devaughn-henry-1428a4351/)
