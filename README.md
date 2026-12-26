# MIRA — Mining Intelligence & Risk Assistant

**An intelligent underground mining safety rover designed to assist in environmental monitoring, hazard awareness, and remote mine surveillance.**

\<p align="center">
&#x20; \<strong>IoT · Robotics · Computer Vision · Embedded Systems · AI\</strong>
\</p>

---

## Overview

Underground coal mines present challenging working conditions, including hazardous atmospheric conditions, restricted visibility, and potential safety risks.

**MIRA (Mining Intelligence & Risk Assistant)** is a prototype intelligent mining rover developed to explore how embedded systems, IoT-based sensing, robotics, and computer vision can work together to improve underground mine safety.

The system integrates environmental sensors, a mobile robotic platform, camera-based surveillance, and a remote monitoring dashboard to provide operators with information about the rover's surroundings.

Rather than relying entirely on manual inspection, MIRA aims to support continuous environmental observation and remote hazard awareness.

## Problem Statement

Underground mining environments introduce several safety challenges:

- Potential accumulation of hazardous gases.
- Oxygen-level variations.
- Temperature and humidity fluctuations.
- Limited visibility in underground environments.
- Difficulty in remotely inspecting potentially hazardous areas.

Traditional monitoring approaches can require personnel to enter areas before obtaining sufficient environmental information.

MIRA explores a robotic monitoring approach that can assist with remote observation and environmental data collection.

## Proposed Solution

MIRA combines three major subsystems:

1. **Environmental Monitoring:** Sensor-based collection of gas, oxygen, temperature, and humidity readings.
2. **Intelligent Surveillance:** Camera integration and a computer vision pipeline for visual observation and experimental hazard detection.
3. **Robotic Mobility:** A motor-controlled rover platform designed for remote movement and exploration.

The collected information is intended to be presented through a centralized monitoring interface.

## System Architecture

MIRA follows a distributed hardware-software architecture.

### 1. Embedded Hardware Layer

The rover uses an ESP8266-based control system connected to environmental sensors and motor-control components.

| Component      | Purpose                                   |
| -------------- | ----------------------------------------- |
| ESP8266        | Embedded controller and IoT communication |
| MQ-2           | Gas and smoke sensing                     |
| Oxygen sensor  | Oxygen-level monitoring                   |
| DHT11          | Temperature and humidity sensing          |
| IR sensor      | Infrared obstacle detection               |
| L298N          | DC motor driver                           |
| DC gear motors | Rover mobility                            |
| Camera         | Visual surveillance                       |
| Piezo buzzer   | Audible alert mechanism                   |

### 2. Computer Vision Layer

The computer vision subsystem explores visual hazard detection using YOLOv8.

The planned pipeline includes:

- Camera-based image acquisition.
- Frame processing.
- Object detection using YOLOv8.
- Detection result visualization.
- Integration with the monitoring dashboard.

Roboflow is used for dataset preparation and annotation.

*The detection model is currently under development; trained-model performance and real-world detection capabilities are not yet established.*

### 3. Monitoring & Communication Layer

A Flask-based monitoring application provides a centralized interface for observing rover information.

The prototype explores:

- Sensor data visualization.
- Camera feed integration through IP Webcam.
- Computer vision result visualization.
- Remote monitoring.
- Alert and status indication.

Blynk is used for IoT monitoring and control integration.

## Technology Stack

| Category         | Technologies                   |
| ---------------- | ------------------------------ |
| Programming      | Python                         |
| Embedded Systems | ESP8266                        |
| Computer Vision  | OpenCV, YOLOv8                 |
| AI / ML Dataset  | Roboflow                       |
| Backend          | Flask                          |
| IoT Platform     | Blynk                          |
| Sensors          | MQ-2, DHT11, Oxygen Sensor, IR |
| Motor Control    | L298N                          |
| Hardware         | DC Gear Motors, Camera         |

## Key Features

- **Environmental Sensing:** Collects environmental readings through connected sensors.
- **Gas Monitoring:** Explores gas and smoke monitoring using the MQ-2 sensor.
- **Oxygen Monitoring:** Integrates an oxygen sensor for atmospheric monitoring.
- **Temperature & Humidity Monitoring:** Uses DHT11 for environmental measurements.
- **Obstacle Awareness:** Uses an IR sensor as part of the rover's obstacle-detection setup.
- **Remote Surveillance:** Camera integration for visual observation.
- **AI-Based Visual Analysis:** YOLOv8-based detection pipeline under development.
- **IoT Connectivity:** Blynk integration for remote monitoring and control.
- **Robotic Mobility:** Motor-driven rover platform.

## Project Status

MIRA is being developed as a prototype, with hardware integration and software development progressing in stages.

| Subsystem                        | Status         |
| -------------------------------- | -------------- |
| ESP8266 hardware integration     | Prototype      |
| Environmental sensor integration | Prototype      |
| Rover motor-control system       | Prototype      |
| Blynk integration                | In development |
| Flask monitoring dashboard       | Prototype      |
| Camera integration               | Prototype      |
| Roboflow dataset preparation     | In progress    |
| YOLOv8 model training            | Pending        |
| End-to-end field validation      | Pending        |

## Future Scope

The project can be extended through:

- Training and validating a dedicated mining-environment hazard detection model.
- Integrating multiple sensor readings into a unified risk-assessment mechanism.
- Developing intelligent alerts based on configurable safety thresholds.
- Improving communication reliability in underground environments.
- Adding autonomous navigation and obstacle avoidance.
- Implementing data logging and historical monitoring.
- Conducting controlled environmental and hardware validation.

## Safety Disclaimer

MIRA is an experimental prototype intended for research and educational purposes.

It is not a certified mining safety system and must not replace approved mine safety equipment, professional inspections, or established emergency procedures. Sensor accuracy, communication reliability, and AI detection performance require further validation under controlled conditions before any operational deployment.

## Project Information

**Project Name:** MIRA
**Full Form:** Mining Intelligence & Risk Assistant
**Domain:** Artificial Intelligence, IoT, Robotics and Embedded Systems
**Application Area:** Underground Coal Mine Safety

---

*Building intelligent systems for safer underground environments.*
