# Intelligent Multi-Sensor IoT Burglar Detection System

## Overview

The Intelligent Multi-Sensor IoT Burglar Detection System is an embedded security solution designed to improve the reliability of intrusion detection by combining multiple sensing mechanisms rather than relying on a single sensor. Traditional alarm systems often suffer from false triggers caused by environmental disturbances, accidental movements, or sensor limitations. This project addresses these challenges through a multi-sensor verification approach that validates suspicious activity using independent sensor inputs before generating an alert.

The system utilizes an ESP32-CAM microcontroller platform integrated with an Infrared (IR) sensor and a Force Sensitive Resistor (FSR). The IR sensor monitors the presence of objects or individuals near an entry point, while the FSR detects pressure-based interactions such as stepping on a designated surface. An intrusion alert is generated only when predefined conditions are satisfied, significantly improving detection accuracy and reducing false alarms.

This project demonstrates the practical application of Embedded Systems, Internet of Things (IoT), Sensor Fusion, and Real-Time Monitoring concepts in the development of low-cost smart security solutions.

---

## Problem Statement

Conventional residential security systems frequently rely on single-sensor architectures. Such systems are prone to false positives caused by environmental changes, moving objects, pets, or accidental disturbances. Frequent false alarms reduce user confidence and can make security systems ineffective in real-world scenarios.

The objective of this project is to design a low-cost intelligent security system capable of improving intrusion detection reliability by combining multiple sensor inputs and validating suspicious activity before generating alerts.

---

## Objectives

* Design an embedded intrusion detection system using low-cost hardware components.
* Reduce false alarm generation through multi-sensor verification.
* Implement real-time monitoring of entry-point activity.
* Explore IoT-based approaches for smart security applications.
* Develop a scalable architecture suitable for future smart-home integration.

---

## System Architecture

The system consists of the following major components:

### ESP32-CAM

Acts as the central processing unit of the system. It receives sensor inputs, executes intrusion detection logic, and manages system operations.

### Infrared (IR) Sensor

Detects the presence of objects or individuals crossing a monitored region near an entry point.

### Force Sensitive Resistor (FSR)

Measures applied pressure and helps determine whether physical interaction has occurred within the monitored area.

### Intrusion Detection Logic

The system continuously evaluates sensor readings and applies predefined decision rules to determine whether an intrusion event has occurred.

### Alert Mechanism

When intrusion conditions are satisfied, the system triggers an alert event that can be extended to support notifications, image capture, cloud logging, or wireless communication.

---

## Working Principle

The system continuously monitors inputs from both the IR sensor and the Force Sensitive Resistor.

1. The IR sensor detects the presence of a person or object near the protected area.
2. The FSR monitors pressure changes caused by footsteps or physical interaction.
3. Sensor readings are analyzed by the ESP32-CAM.
4. Multi-sensor verification logic is applied.
5. If intrusion criteria are satisfied, an alert event is generated.
6. Future versions can trigger image capture, wireless notifications, cloud updates, or remote monitoring.

This approach significantly reduces false alarms compared to single-sensor systems by requiring multiple indicators of intrusion before taking action.

---

## Technologies Used

### Hardware

* ESP32-CAM
* Infrared (IR) Sensor
* Force Sensitive Resistor (FSR)
* Jumper Wires
* Breadboard
* USB Power Supply

### Software

* Arduino IDE
* Embedded C/C++
* ESP32 Development Framework

### Concepts

* Embedded Systems
* Internet of Things (IoT)
* Sensor Fusion
* Real-Time Monitoring
* Intrusion Detection Systems
* Smart Security Systems

---

## Key Features

* Multi-sensor intrusion verification.
* Reduced false alarm generation.
* Real-time monitoring capabilities.
* Low-cost and scalable design.
* Modular architecture for future expansion.
* Suitable for smart-home security applications.
* Embedded and IoT-based implementation.

---

## Applications

* Residential Security Systems
* Smart Homes
* Office Access Monitoring
* Laboratory Security
* Warehouse Protection
* IoT-Based Surveillance Systems
* Educational Embedded Systems Projects

---

## Future Enhancements

Several enhancements can further improve the system:

* Automatic image capture using ESP32-CAM.
* Wireless notification through Bluetooth or Wi-Fi.
* Mobile application integration.
* Cloud-based event logging.
* AI-assisted intrusion classification.
* Face recognition for authorized access control.
* Remote monitoring dashboard.

---

## Learning Outcomes

This project provided practical experience in:

* Embedded Systems Design
* ESP32 Development
* Sensor Interfacing
* Real-Time Data Acquisition
* Hardware-Software Integration
* IoT System Architecture
* Security System Development
* Engineering Problem Solving

---

## Project Status

Research manuscript and system documentation are currently under preparation. Development and testing of advanced security features are ongoing.

---

## Author

Sridhar Sailash Pillai

B.Tech Electronics and Communication Engineering

Amrita Vishwa Vidyapeetham
