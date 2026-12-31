# Driver Drowsiness Detection System — Version 1

## Overview

The Driver Drowsiness Detection System is an embedded systems project developed to monitor head movement using a motion sensor and provide warning indications based on predefined conditions.

The system is built around an Arduino Nano and an MPU6050 accelerometer and gyroscope. Sensor readings are collected through I2C communication and processed by the microcontroller to identify movement patterns that meet the configured detection conditions.

This project was developed as a practical exercise in microcontroller programming, sensor interfacing, and hardware–software integration.

## Objectives

- Interface the MPU6050 motion sensor with an Arduino Nano using I2C.
- Read and process accelerometer data for head-movement monitoring.
- Develop firmware to implement basic detection conditions.
- Integrate LED indicators and an active buzzer for warning outputs.
- Gain practical experience in embedded programming and hardware integration.

## Hardware Components

- Arduino Nano V3.0
- MPU6050 accelerometer and gyroscope
- Red and green LEDs
- Current-limiting resistors
- Active buzzer
- Breadboard and jumper wires

## System Architecture

Head Movement → MPU6050 → I2C Communication → Arduino Nano → Detection Logic → LED Indicators and Buzzer

## Working Principle

The MPU6050 is used to measure acceleration and angular velocity associated with head movement. The Arduino Nano reads the sensor data through its I2C interface and processes the readings using the implemented detection logic.

Based on the configured conditions, the system activates the corresponding LED indicators and buzzer to provide a warning.

The detection logic in this version is based on predefined conditions and serves as a basic approach to sensor-based head-movement monitoring.

## Repository Structure

- `Codes/` — Firmware source code and development stages.
- `Data/` — Recorded sensor data and project observations.
- `Hardware/` — Component details, hardware setup images, and wiring diagrams.
- `Notes/` — Development notes and implementation records.
- `Versions/` — Saved firmware versions and experimental stages.
- `Working video` — Demonstration of the project and its operation.

## Engineering Concepts Applied

- Embedded C/C++ programming
- Arduino Nano microcontroller interfacing
- MPU6050 sensor interfacing
- I2C communication
- Sensor-data acquisition and processing
- Basic embedded detection logic
- LED and buzzer interfacing
- Hardware–software integration

## Project Status

Version 1 was completed in April 2026 as a working prototype. It demonstrated basic sensor-based head-movement monitoring and warning indication using an Arduino Nano.

## Future Scope

Further development could include improving the detection logic, refining sensor calibration, evaluating different head-movement conditions, and conducting more systematic testing to improve the consistency of detection.

## Disclaimer

This project was developed for educational purposes and embedded systems experimentation. It is a prototype and has not been validated for production automotive applications or real-world driver safety.
