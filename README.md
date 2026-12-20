# ESP32-Based Line Following Robot with PID Control

An intelligent Line Following Robot (LFR) developed using an ESP32 microcontroller, a five-channel IR sensor array, and PID-based control. The project also features a Wi-Fi-based web interface for real-time parameter adjustment and robot monitoring.

## Project Overview

This project focuses on designing and implementing an autonomous line-following robot capable of detecting and following a black line on a white surface.

The robot uses sensor feedback to determine its position relative to the line and adjusts motor speeds through a PID control algorithm to improve tracking performance.

A web-based control portal hosted by the ESP32 allows users to monitor sensor readings, control robot operation, and tune PID parameters wirelessly.

## Hardware Components

| Component | Purpose |
|---|---|
| ESP32 | Main microcontroller |
| 5-Channel TCRT5000 IR Sensor Array | Line detection |
| L298N Motor Driver | DC motor control |
| DC Motors | Robot movement |
| OLED Display (128×64) | System information |
| Battery | Power supply |

## Software and Technologies

- Arduino IDE
- Embedded C/C++
- ESP32 Wi-Fi WebServer
- PID Control Algorithm
- MATLAB / Simulink

## System Working Principle

1. The IR sensor array detects the black line against the white surface.
2. Sensor readings are processed by the ESP32.
3. The robot determines its deviation from the desired path.
4. A PID controller calculates the correction required.
5. The motor driver adjusts the left and right motor speeds.
6. This process repeats continuously to maintain line tracking.

## PID Control

The robot uses a Proportional-Integral-Derivative (PID) controller to calculate motor corrections.

The controller consists of three terms:

- **Proportional (Kp):** Responds to the current tracking error.
- **Integral (Ki):** Accounts for accumulated error over time.
- **Derivative (Kd):** Responds to changes in error.

The PID parameters can be adjusted through the ESP32-hosted Wi-Fi web portal.

## Wi-Fi Web Control Interface

The project includes a web-based interface that provides:

- Manual and autonomous line-following modes.
- Start and stop controls.
- Real-time sensor status visualization.
- Adjustable motor speed.
- Live PID parameter tuning (Kp, Ki, Kd).

## MATLAB / Simulink

MATLAB/Simulink is used to simulate the robot's motion and study its control-system behavior.

The simulation provides a way to observe robot movement and analyze system response through graphical results.

*Note: The MATLAB/Simulink simulation is currently separate from the physical ESP32 robot. Direct MATLAB-to-robot communication is not implemented.*

## Project Objectives

- Develop an autonomous line-following robot.
- Implement feedback-based PID control.
- Explore embedded systems and motor control.
- Enable wireless monitoring and parameter tuning.
- Study robot motion using MATLAB/Simulink.

## Future Improvements

- Establish MATLAB-to-ESP32 communication.
- Implement camera-based line detection.
- Improve PID tuning and tracking performance.
- Analyze steady-state error and dynamic response.
- Explore more advanced control techniques.

## Project Status

Developed as an Electrical Engineering project, combining embedded systems, robotics, and control engineering.

---

**Technologies:** ESP32 | Arduino IDE | Embedded C++ | PID Control | MATLAB | Simulink

**Author:** Muhammad Raaid
