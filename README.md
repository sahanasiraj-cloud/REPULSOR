# REPULSOR
### Wearable Gesture-Controlled Device Prototype

REPULSOR is a wearable gesture-controlled prototype designed for modern switchless control of electronic devices using natural hand movements. Built with ESP8266 and MPU6050, it demonstrates touch-free control through gesture recognition, with potential applications in smart homes, robotics and wearable technology.

---

## Project Overview

REPULSOR explores an alternative way of interacting with electronic devices by converting hand movements into control commands. A motion sensor mounted on a wearable glove detects movements, while the ESP8266 processes the sensor data and performs the corresponding output operations.

The current prototype demonstrates gesture-based LED control and serves as a foundation for developing switchless control systems for other electronic devices.

<img width="987" height="1024" alt="WhatsApp Image 2026-12-25 at 10 16 29 AM" src="https://github.com/user-attachments/assets/54876f18-17cf-48bc-b63d-60120d7c14c3" />
<img width="1152" height="864" alt="WhatsApp Image 2026-12-25 at 10 16 29 AM (2)" src="https://github.com/user-attachments/assets/5babf450-5923-431e-bf1b-eb0a7e859af7" />


## Key Features

- Gesture-controlled LED ON and OFF.
- Gesture-controlled LED blinking.
- Brightness increase and decrease.
- Hand movement and rotational sensing.
- Real-time sensor data processing.
- Wearable glove-based control system.

## Hardware Components

| Component | Purpose |
|---|---|
| ESP8266 NodeMCU | Main microcontroller |
| MPU6050 | 6-axis motion sensor |
| LED | Output indicator |
| Resistor | Limits LED current |
| Breadboard | Circuit prototyping |
| Jumper Wires | Component connections |
| USB Cable | Power and programming |
| Wearable Glove | Holds the motion sensor |

## Technologies Used

- Embedded C/C++
- Arduino IDE
- ESP8266 NodeMCU
- MPU6050 Accelerometer and Gyroscope
- I2C Communication
- PWM (Pulse Width Modulation)

## Circuit Connections

The MPU6050 communicates with the ESP8266 NodeMCU using the I2C interface.

| MPU6050 | ESP8266 NodeMCU |
|---|---|
| VCC | 3.3V |
| GND | GND |
| SDA | D2 (GPIO4) |
| SCL | D1 (GPIO5) |

The LED is connected to the NodeMCU output through a suitable resistor.

## Working Principle

**Hand Movement → MPU6050 → ESP8266 → Gesture Recognition → LED Control**

1. The user wears the glove containing the MPU6050 sensor.
2. The sensor detects hand movements and rotational changes.
3. Sensor readings are transferred to the ESP8266 through I2C communication.
4. The ESP8266 processes the incoming motion data.
5. Programmed gesture conditions identify the corresponding movement.
6. The microcontroller triggers the assigned LED operation.

## Applications

- Smart-home control systems
- Wearable technology
- Assistive technology
- Robotics
- Touch-free electronic interfaces
- Hands-free control systems

## Future Scope

- Extending gesture control to multiple electronic devices.
- Integration with smart-home appliances.
- Adding more gesture-based commands.
- Developing a compact, battery-powered wearable design.
- Exploring applications in robotics and assistive technology.

## Project Outcome

Successfully developed a wearable gesture-controlled prototype with five working LED functions: ON, OFF, BLINK, brightness increase and brightness decrease.

REPULSOR demonstrates how natural hand movements can be transformed into electronic commands, providing a foundation for modern switchless device-control systems.

---

## Project Information

| Detail | Description |
|---|---|
| Project Name | REPULSOR |
| Project Type | Wearable Embedded Systems Prototype |
| Microcontroller | ESP8266 NodeMCU |
| Motion Sensor | MPU6050 |
| Programming Language | Embedded C/C++ |
| Development Environment | Arduino IDE |
