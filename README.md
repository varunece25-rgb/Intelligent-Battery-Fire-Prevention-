Intelligent Battery Fire Prevention and Safety Monitoring System for Electric Vehicles

This project focuses on developing an intelligent battery monitoring and safety system for electric vehicles using an ESP32 microcontroller.

The system monitors important battery parameters such as voltage, current, and temperature using the INA226 current and voltage sensor and DS18B20 temperature sensor.

When abnormal conditions such as overvoltage, overcurrent, or high temperature are detected, the system activates a buzzer and LED warning. It also uses an IRLZ44N MOSFET to disconnect a low-voltage demonstration load during fault conditions.

Key Features

- Real-time battery voltage monitoring
- Current monitoring
- Temperature monitoring
- Overvoltage and overcurrent detection
- Over-temperature protection
- Buzzer and LED alerts
- Automatic demonstration-load disconnection
- ESP32-based embedded monitoring

Hardware Components

- ESP32 Development Board
- INA226 Sensor
- DS18B20 Temperature Sensor
- IRLZ44N MOSFET
- OLED Display
- Buzzer
- LED
- Battery Pack and BMS
- Fuse and supporting components

Technologies Used

- Embedded C / Arduino IDE
- ESP32
- I2C Communication
- 1-Wire Temperature Sensing

Project Objective

To demonstrate an embedded battery monitoring and protective response system that can help identify abnormal battery conditions and improve safety awareness in electric vehicle battery systems.

Note: This is an educational prototype and not a certified EV battery protection system.
