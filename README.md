# ClearWay – Fire Exit Corridor & Door-Blockage Detector

## Project Overview

ClearWay is an IoT-based smart monitoring system designed to detect objects blocking emergency exit corridors and doorways.

The system uses an ESP32 microcontroller and an ultrasonic distance sensor to monitor a defined area. When an obstruction is detected, a red LED and buzzer provide warnings. A green LED indicates that the pathway is clear.

An OLED display shows the door status, measured distance and corridor condition.

## Project Objectives

- Monitor emergency exit corridors and doorways.
- Detect obstacles using ultrasonic distance measurement.
- Process sensor readings using ESP32.
- Generate audible and visual alerts.
- Display system status on an OLED display.
- Monitor door status using a magnetic reed switch.

## Group Members

| Name | Roll Number |
|---|---|
| B. Revanth Kumar | 2620030100 |
| P. Rohan | 2620030090 |
| Vishruth | 2620030042 |
| Ch. Yashas | 2620030034 |

## Hardware Components

1. ESP32 Development Board
2. HC-SR04 Ultrasonic Distance Sensor
3. SSD1306 OLED Display (128 × 64)
4. Red LED
5. Green LED
6. Buzzer
7. Magnetic Reed Switch
8. Breadboard
9. Jumper Wires
10. Power Supply

## Software and Libraries

- Arduino IDE
- Embedded C++ (Arduino framework)
- Wire.h
- Adafruit_GFX.h
- Adafruit_SSD1306.h

## Working Principle

1. The ultrasonic sensor measures the distance to objects in the monitored area.
2. The ESP32 processes the distance readings.
3. The system calculates the average of valid sensor readings.
4. If the measured distance is 10 cm or less, the corridor is considered blocked.
5. If the distance reaches 15 cm or more, the corridor is considered clear.
6. The red LED and buzzer activate when an obstruction is detected.
7. The green LED indicates a clear pathway.
8. The magnetic reed switch monitors whether the door is open or closed.
9. The OLED display shows the current system status.

## ESP32 Pin Configuration

| Component | ESP32 GPIO |
|---|---|
| Ultrasonic TRIG | GPIO 5 |
| Ultrasonic ECHO | GPIO 18 |
| Red LED | GPIO 26 |
| Green LED | GPIO 27 |
| Buzzer | GPIO 25 |
| Magnetic Reed Switch | GPIO 32 |
| OLED SDA | GPIO 21 |
| OLED SCL | GPIO 22 |

**Important:** If using an HC-SR04 with a 5 V ECHO output, use a suitable voltage divider or level shifter before connecting it to the ESP32.

## Simulation

Wokwi simulation:

https://wokwi.com/projects/483185860428412929

## Project Files

- Source code: `Source_Code/ClearWay.ino`
- Circuit diagram: `Circuit_Diagram/`
- Block diagram: `Block_Diagram/`
- Project report: `Project_Report/`
- Prototype photographs: `Prototype_Photos/`
- Demonstration video: `Demo_Video/`

## Future Enhancements

- Wi-Fi-based remote monitoring.
- IoT dashboard integration.
- Remote notifications.
- Improved monitoring and sensor calibration.

## Project Scope

This project focuses on detecting corridor and doorway blockages. It is not a fire, smoke or flame detection system.

## Course Details

**Course:** Fundamentals of IoT and Sensors  
**Course Code:** 26EC1101E  
**Department:** Computer Science and Engineering

---

**Repository:** S2G02  
**Project:** ClearWay – Fire Exit Corridor & Door-Blockage Detector
