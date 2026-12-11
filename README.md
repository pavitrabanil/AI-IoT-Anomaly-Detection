# AI-Assisted IoT Network Anomaly Detection System

## Project Overview
This project implements an AI-assisted IoT network anomaly detection system using an ESP32-S3 microcontroller and a DHT11 temperature and humidity sensor.

Sensor data is transmitted to a Python-based receiver over TCP. Network traffic characteristics are analysed using a machine learning model to identify unusual traffic patterns.

## Objectives
- Collect temperature and humidity data using the DHT11 sensor.
- Transmit IoT telemetry from ESP32-S3 to a Python receiver.
- Monitor network traffic characteristics.
- Detect unusual traffic patterns using Isolation Forest.
- Capture and analyse TCP traffic using Wireshark.
- Preserve evidence integrity using SHA-256 hashing.

## Technologies Used
- ESP32-S3
- DHT11 Sensor
- Arduino IDE
- Python 3
- Scikit-learn
- Isolation Forest
- Wireshark
- TCP Communication
- SHA-256

## System Architecture
ESP32-S3 + DHT11 → Wi-Fi Network → TCP Python Receiver → Feature Extraction → Isolation Forest → Anomaly Classification

Wireshark is used for network traffic observation, while SHA-256 is used for evidence integrity verification.

## Repository Structure
- `Arduino/` – ESP32 firmware
- `Python/` – Python-based anomaly analysis program
- `Source_Code/` – Project source code
- `Datasets/` – Collected IoT results and alert log
- `Diagrams/` – Circuit and system block diagrams
- `Wireshark_Captures/` – Network capture evidence
- `Integrity/` – SHA-256 hash values and verification screenshots
- `Results_and_Reports/` – Technical report and project evidence

## Anomaly Simulation
The project includes a controlled high-frequency traffic simulation to demonstrate anomaly detection. This is a test condition and does not represent a real cyberattack.

## Evidence Integrity
SHA-256 hashes are provided to support verification of the collected network capture, results dataset and anomaly alert log.

## Limitations
The prototype uses a controlled test environment and a limited dataset. Its results should not be interpreted as proof of generalised real-world intrusion detection performance.

## Academic Project
**Project:** AI-Assisted IoT Network Anomaly Detection System  
**Domain:** Advanced IoT and Digital Evidence Forensics
