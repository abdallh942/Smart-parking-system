# Smart-parking-system
Iot based smart parking system with RFID access control, IR sensors, and realtime monitoring via Blink Iot | Arduino Mega, ESP8266, c++
# Smart Parking System (SPS)

## Overview

Smart Parking System is an IoT-based solution designed to efficiently manage parking spaces using sensors, RFID authentication, and microcontroller communication. The system detects available parking slots, controls entry/exit gates automatically, and displays real-time availability to users via LCD and Blynk IoT mobile application.

-----

## Features

- Detection of parking occupancy using IR sensors
- RFID-based user identification (Employees & Visitors)
- Automatic gate control using servo motors
- Real-time display of available parking slots
- Multi-zone architecture (A, B for staff – C for visitors)
- Communication between multiple Arduino boards
- Central monitoring via ESP8266 and Blynk IoT dashboard
- Remote mobile app control and real-time notifications via Blynk

-----

## System Architecture

- Arduino Uno A & B → Manage staff parking zones (A, B)
- Arduino Uno C → Manages visitor parking zone (C)
- Arduino Mega / ESP8266 → Central controller & communication hub
- Sensors → IR sensors for slot detection and gate detection
- RFID Module → User authentication
- Servo Motors → Gate control
- LCD Display → Shows available slots and system status

-----

## Hardware Requirements

- Arduino Uno x3
- Arduino Mega
- ESP8266 Wi-Fi Module
- RFID RC522 Module
- IR Obstacle Sensors
- Ultrasonic Sensor HC-SR04 (for main gate)
- Servo Motors
- LCD Display (16x2 with I2C)
- Jumper Wires & Power Supply

-----

## Software Requirements

- Arduino IDE
- Blynk IoT Platform
- C/C++ (Arduino Programming Language)

-----

## How It Works

1. IR sensors detect whether parking slots are occupied or empty
1. Data is sent from each Arduino Uno to the central controller (Arduino Mega)
1. The system processes availability in real-time
1. RFID RC522 verifies user identity at the main gate
1. If a slot is available, the servo motor opens the gate automatically
1. LCD display shows updated parking status
1. ESP8266 sends live data to Blynk IoT app for remote monitoring

-----

## IoT Integration

The system is connected to a mobile application using ESP8266 and Blynk to:

- Monitor parking availability remotely
- Open/close gates
- Receive real-time notifications

-----

## Project Structure

```
Smart-Parking-System/
│
├── Arduino_A/        # Code for Zone A
├── Arduino_B/        # Code for Zone B
├── Arduino_C/        # Code for Zone C
├── Mega_Controller/  # Central system logic
├── ESP8266_Blynk/    # IoT integration code
└── README.md
```

-----

## Future Improvements

- AI-based parking prediction
- License plate recognition (LPR)
- Full mobile app control system
- Cloud database integration

-----

## Author

- Name: Abdallh Al-Abdallh
- Field: Internet of Things (IoT)
- Graduation Project: Smart Parking System
- University: Jadara University, Jordan | 2026
