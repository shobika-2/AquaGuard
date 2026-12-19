
# AquaGuard
A innovative project developed for Hardware Hackathon
AquaGuard – IoT-Based Water Leakage Detection System

Project Overview

AquaGuard is an IoT-based water leakage detection system designed to monitor water flow in pipelines and identify possible water leakage.

Problem Statement

Water leakage in pipelines can cause unnecessary water wastage. Early detection helps reduce water loss and supports efficient water management.

Objectives

- Monitor water flow at two different points.
- Identify possible leakage by comparing flow readings.
- Display flow readings using an LCD.
- Send leakage notifications through the Blynk IoT platform.
- Control the relay during a detected leakage condition.

Hardware Components

- ESP32 Microcontroller
- Two Water Flow Sensors
- 16×2 I2C LCD
- Relay Module
- Buzzer / Alert Module
- Breadboard and Jumper Wires
- Water Pipeline Setup

Software and Technologies

- Arduino IDE
- Embedded C/C++
- Blynk IoT Platform
- Wi-Fi Communication

Working Principle

Two water flow sensors measure the water flow at different points in the pipeline. The ESP32 reads the sensor pulses and calculates the flow rates.

The measured values are displayed on the LCD and sent to the Blynk IoT platform. When the programmed leakage condition is detected, the system activates the relay and alert mechanism.

Key Features

- Real-time water flow monitoring
- Leakage detection
- LCD display
- IoT-based monitoring
- Remote leakage notifications

Source Code

The Arduino source code is available in this repository.

Future Scope

- Improve leakage detection accuracy.
- Add historical water consumption tracking.
- Develop a mobile monitoring interface.
- Improve automatic water supply control.

Project Status

Hardware prototype and source code available. Further documentation is in progress.

## Project Hardware Setup

The following image shows our AquaGuard hardware prototype.

![AquaGuard Hardware Setup]
https://github.com/shobika-2/AquaGuard/blob/main/image.png?raw=true

## Project Demonstration Video

Watch our AquaGuard working prototype:

[Click here to watch the demonstration video]
https://drive.google.com/file/d/1DXR973cIAa_19Nf-r6Q4M1coqOwbinvA/view?usp=sharing

## Key Features

- Detects water leakage using two water flow sensors.
- Monitors water flow in real time.
- Displays water flow readings on an LCD.
- Produces an audible buzzer alert when leakage is detected.
- Sends leakage notifications through the Blynk IoT platform.
- Uses ESP32 for IoT-based monitoring.
