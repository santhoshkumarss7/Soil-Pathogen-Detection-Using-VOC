# Soil-Pathogen-Detection-Using-VOC
Embedded IoT-based soil pathogen detection using VOC sensor patterns and ESP32-based machine learning.
# Soil Pathogen Early Detection Using VOC Pattern Analysis

## Project Overview

This project focuses on early soil condition detection using Volatile Organic Compound (VOC) patterns collected from multiple gas sensors.

An IoT-based monitoring system collects sensor readings using Arduino and transfers the data to an ESP32 through UART communication.

The ESP32 uses a trained Random Forest machine learning model to classify soil conditions into three categories.

## Objectives

- Monitor soil conditions using multiple sensors.
- Collect gas, moisture and temperature readings.
- Process sensor data using an ESP32.
- Classify soil conditions using a Random Forest model.
- Provide real-time visual and Telegram notifications.

## Soil Classification

| Class | Soil Condition |
|---|---|
| 0 | Infected |
| 1 | Healthy |
| 2 | Stressed |

## Hardware Components

- ESP32 development board
- Arduino board
- MQ-4 gas sensor
- MQ-135 gas sensor
- MQ-136 gas sensor
- MQ-137 gas sensor
- Soil moisture sensor
- DS18B20 temperature sensor
- Red, Green and Yellow LEDs

## Software and Technologies

- Embedded C / Arduino programming
- Arduino IDE
- ESP32
- UART communication
- Random Forest machine learning
- Python
- Google Colab
- Telegram Bot API

## System Architecture

1. Sensors collect soil-related gas, moisture and temperature readings.
2. Arduino reads and processes sensor measurements.
3. Sensor data is transferred to ESP32 using UART.
4. ESP32 performs classification using the trained Random Forest model.
5. LEDs indicate the predicted soil condition.
6. Telegram sends notifications when the predicted condition changes.

## Machine Learning

A Random Forest classifier was trained using collected sensor data.

The trained model was exported into C++ format for deployment on the ESP32.

The model header is included in the ESP32 directory.

## Communication

UART communication is used between Arduino and ESP32.

- Baud rate: 115200
- ESP32 RX: GPIO 16
- ESP32 TX: GPIO 17

## LED Indication

| LED | GPIO | Indication |
|---|---|---|
| Red | 25 | Infected |
| Green | 26 | Healthy |
| Yellow | 27 | Stressed |

## Project Outcome

Developed an embedded IoT-based soil monitoring and classification prototype integrating sensor interfacing, UART communication, machine learning inference on ESP32 and Telegram notifications.

## Author

Santhosh Kumar

Electronics and Communication Engineering

## Note

This is an academic prototype. Classification performance depends on sensor calibration, dataset quality and model validation.
