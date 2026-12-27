# Smart-industrial-risk-detection-and-emergency-alert-system
Smart Industrial Risk Detection System using ARM7 LPC2129 microcontroller. This project monitors temperature, smoke, vibration, and flame using sensors and provides real-time alerts through UART communication and LED indicators.
Smart Industrial Risk Detection System using ARM7 (LPC2129)

Project Description

The Smart Industrial Risk Detection System is an embedded systems project developed using the ARM7 LPC2129 microcontroller. It is designed to monitor industrial environments and detect potential hazards such as excessive temperature, smoke, vibration, and fire.

The system uses different sensors to continuously monitor environmental conditions. Sensor values are processed by the microcontroller, and the detected conditions are displayed through UART serial communication. LED indicators provide visual alerts whenever abnormal conditions are detected.

Features

- Temperature monitoring using an ADC interface.
- Smoke detection using the MQ2 sensor.
- Vibration detection using a vibration sensor.
- Flame detection using a flame sensor.
- UART0 serial communication for displaying sensor readings and alerts.
- Timer1 interrupt for periodic sensor monitoring.
- LED indicators for individual hazard detection.

Hardware Components

- ARM7 LPC2129 Microcontroller
- Temperature Sensor
- MQ2 Gas/Smoke Sensor
- Vibration Sensor
- Flame Sensor
- LEDs
- UART Serial Communication Interface

Software Requirements

- Embedded C
- Keil µVision IDE
- ARM7 LPC2129
- UART and ADC drivers

Working Principle

The microcontroller monitors four industrial parameters: temperature, smoke, vibration, and flame. It reads analog sensor values through the ADC and digital sensor signals through GPIO pins. Based on predefined threshold conditions, it identifies potential risks and activates the corresponding LED indicators. Sensor readings and warning messages are transmitted through UART0.

Objective

To develop a simple embedded-based industrial safety monitoring system that helps identify hazardous conditions and provides immediate visual and serial alerts.
