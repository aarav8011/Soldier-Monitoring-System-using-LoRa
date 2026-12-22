
# Soldier Monitoring System Using LoRa

## 1. Project Overview
The Soldier Monitoring System Using LoRa is designed to monitor soldiers' health and location in remote and dangerous environments. The system uses ESP32 and LoRa communication to transmit information to a base station.

## 2. Objectives
The Soldier Monitoring System Using LoRa is designed to monitor soldier location and transmit emergency information to a base station. The system uses ESP32, GPS, and LoRa communication. The GPS module provides location coordinates, while the SOS button is used to send an emergency alert. The LoRa module wirelessly transmits the information to the receiver unit.

## 3. Hardware Components
- ESP32 Development Board
- LoRa Module (SX1278 / RA-02)
- GPS Module (NEO-6M)
- MAX30100 Heart Rate and SpO2 Sensor
- Emergency SOS Push Button
- LoRa Receiver Module
- Jumper Wires
- Breadboard
- USB Cable
- Power Supply

## 4. Software Requirements
- Arduino IDE
- ESP32 Board Package
- TinyGPSPlus Library
- LoRa Library
- MAX30100 Library


## 5. Working Principle
The GPS module collects the soldier's location, while the MAX30100 sensor measures heart rate and SpO2. The ESP32 processes the sensor data and transmits it to the receiver using LoRa communication. The emergency SOS button is used to send an alert during emergency situations. The receiver collects the transmitted information and displays the soldier's health and location details.

## 6. Communication
LoRa is used for long-range, low-power wireless communication between the soldier unit and the base station.

## 7. Applications
- Soldier health monitoring
- Military communication
- Emergency location tracking
- Remote personnel monitoring
- Disaster response operations

## 8. Expected Outcome
The prototype is expected to transmit soldier location and available sensor information to a base station using LoRa communication.

## 9. Safety and Limitations
This is an educational prototype. Communication range and GPS accuracy depend on the environment, antenna, and hardware configuration. Sensor readings must be tested and validated before practical use.

## 10. Future Enhancements
- SpO2 monitoring
- Mobile application integration
- Google Maps location display
- Improved emergency notification system
- Cloud-based monitoring

## 11. Project Status
Hardware integration and testing are required to verify the complete system.


## System Flowchart

![System Flowchart](System_Flowchart.png)

## Circuit required
![Circuit Diagram](circuit_diagram.png)

## Block Diagram

![Block Diagram](Block_Diagram.png)
