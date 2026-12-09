# Adaptive Street Light Control Using Time and Environmental Illumination

## 1. Project Overview

The **Adaptive Street Light Control System** is an embedded systems project developed using the LPC2148 ARM7 microcontroller.

The system uses environmental illumination and time information to control street lighting. An LDR sensor detects the surrounding light intensity through the ADC, while the internal RTC of the LPC2148 provides time information.

An LCD displays system information, and a matrix keypad allows user interaction. LEDs are used to represent the street light control.

## 2. Objectives

- To control street lights based on environmental illumination.
- To use time information for street light management.
- To interface an LDR sensor with the LPC2148 ADC.
- To display sensor and system information on an LCD.
- To use the internal RTC for time-related operations.
- To provide user interaction through a matrix keypad.
- To reduce unnecessary power consumption.

## 3. Hardware Requirements

| Component | Purpose |
|---|---|
| LPC2148 ARM7 | Main microcontroller |
| LDR Sensor | Detects environmental illumination |
| ADC | Converts analog sensor values into digital values |
| 16x2 LCD | Displays system information |
| Internal RTC | Provides real-time clock information |
| Matrix Keypad | User input |
| LEDs | Represent street light control |
| Power Supply | Provides required power |

## 4. Software Requirements

- Embedded C
- Keil µVision IDE
- Proteus Design Suite (for circuit simulation)

## 5. System Block Diagram

![System Block Diagram](Block_diagram/block_diagram.jpeg)

## 6. Circuit Diagram

![Circuit Diagram](Circuit_diagrams/Circuit_digram.png)

## 7. Working Principle

The Adaptive Street Light Control System is designed to automate street light operation by monitoring the surrounding environmental illumination and real-time clock information. The system uses an LPC2148 ARM7 microcontroller as its main processing unit. It combines an LDR sensor, an Analog-to-Digital Converter (ADC), an internal Real-Time Clock (RTC), a 16×2 LCD, and a 4×4 matrix keypad to achieve automatic street light control.

The complete working process is explained below:
1. Light Detection Using LDR Sensor
The Light Dependent Resistor (LDR) is used to detect the intensity of light present in the surrounding environment. The resistance of the LDR changes according to the amount of incident light.
- During bright daylight, the LDR resistance decreases.
- During low-light or dark conditions, the LDR resistance increases.
This variation in resistance produces a corresponding change in the analog voltage of the LDR sensing circuit. This voltage represents the surrounding illumination level and is provided to the microcontroller for further processing.
2. Analog-to-Digital Conversion (ADC)
The LPC2148 microcontroller cannot directly process analog voltage signals using its digital processing unit. Therefore, its inbuilt 10-bit ADC is used to convert the analog voltage from the LDR circuit into a digital value.

 The ADC operates with a 10-bit resolution, producing digital values ranging from 0 to 1023.
- 0 represents the minimum ADC input voltage.
- 1023 represents the maximum ADC input voltage.
The converted digital value is read through the corresponding ADC data register. This value represents the relative light intensity detected by the LDR sensing circuit.
3. ADC Value Processing and Threshold Comparison
After receiving the digital value from the ADC, the LPC2148 processes it and compares it with a predefined threshold value.

The threshold value acts as a reference for distinguishing between sufficient illumination and low-light conditions.

For example:
- If the ADC reading indicates sufficient environmental illumination, the controller identifies the condition as daytime.
- If the ADC reading indicates insufficient illumination, the controller identifies the condition as nighttime or low-light conditions.
Based on this comparison, the microcontroller determines the appropriate street light operating condition.

Note: The exact ADC comparison direction depends on the LDR circuit connections. The threshold value can be adjusted according to the required sensitivity.

4. Real-Time Clock (RTC) Operation
The LPC2148 contains an inbuilt Real-Time Clock peripheral that maintains the current time and date information.

The RTC provides the following information:
- Hours
- Minutes
- Seconds
- Date
- Month
- Year
The RTC is used to implement time-based street light control. The microcontroller reads the RTC registers and checks whether the current time falls within the predefined daytime or nighttime operating period.

For example, a programmed condition such as HOUR >= 6 && HOUR < 18 can be used to identify daytime hours. Outside this period, the system identifies nighttime hours.

The RTC allows the system to consider time information in addition to the illumination level detected by the LDR.

5. LCD Display Interface
A 16×2 Liquid Crystal Display (LCD) is interfaced with the LPC2148 to provide real-time monitoring of the system.

The LCD consists of two rows, with each row capable of displaying 16 characters.

It is used to display:
- Current time obtained from the RTC.
- Current date information.
- Digital ADC reading from the LDR sensor.
- Street light operating status.
The LCD helps the user understand the current environmental conditions and monitor whether the street lights are switched ON or OFF.
6. Matrix Keypad Interface
A 4×4 matrix keypad is connected to the LPC2148 to provide user interaction with the system.

The keypad contains 16 keys arranged in four rows and four columns. The microcontroller scans these rows and columns to identify the pressed key.

The keypad is mainly used for setting or modifying the RTC information.

For example, the user can enter:
- Hours
- Minutes
- Seconds
- Date
- Month
- Year
When a key is pressed, the corresponding input is detected by the microcontroller, and the RTC values are updated according to the entered information.

This feature provides flexibility in configuring the system without requiring external programming.

7. Automatic Street Light Control
The LPC2148 acts as the central controller and makes the final decision regarding street light operation.

It uses two important inputs:
1. The ADC value obtained from the LDR sensor, which represents environmental illumination.
2. The current time obtained from the internal RTC, which represents the programmed operating schedule.
The microcontroller evaluates these inputs using predefined conditional statements in the embedded C program.

Based on the programmed conditions:
- During sufficient daylight, the street light LEDs remain OFF.
- During nighttime, the street light LEDs are activated.
- The LDR reading helps the controller identify changes in surrounding illumination.
- The RTC provides time-based control according to the programmed schedule.
The LEDs are controlled through the LPC2148 GPIO output pins. The controller changes the corresponding output pin states to switch the LEDs ON or OFF.

8. Continuous Monitoring and System Operation
The entire process is repeated continuously while the system is powered ON.

The LDR keeps sensing the surrounding illumination, the ADC continuously converts the analog voltage into digital values, and the RTC maintains the current time and date.

The LPC2148 processes the information and updates the LCD display and LED output states according to the programmed control logic.

By combining sensor-based illumination detection and RTC-based scheduling, the system provides an automatic street lighting solution that reduces unnecessary power consumption and minimizes manual intervention.

## 8. Implemented and Tested Modules

| Module | Description |
|---|---|
| LPC2148 | ARM7 microcontroller interfacing |
| LDR + ADC | Environmental illumination sensing |
| LCD | Display interfacing |
| Internal RTC | Real-time clock interfacing |
| Matrix Keypad | Keypad interfacing and user input |
| LED Control | Street light LED control |

**Note:** The RTC used in this project is the internal RTC peripheral of the LPC2148. No external RTC module is required.

## 9. Project Folder Structure

```text
Adaptive_street_light_control/
│
├── Block_diagram/
│   └── block_diagram.jpeg
│
├── Circuit_diagrams/
│   └── Circuit_digram.png
│
├── header_files/
│   ├── defines.h
│   ├── delay.h
│   ├── interrupt.h
│   ├── kpm.h
│   ├── kpm_defines.h
│   ├── lcd.h
│   ├── lcd_defines.h
│   └── types.h
│   ├──rtc.h
    ├──adc.h
├── Project_images/
│   └── hardware_connection.jpg
│
├── source_code/
│   ├── delay.c
│   ├── interrupt.c
│   ├── kpm.c
│   ├── lcd.c
│   ├── main.c
│   ├──rtc.c
│   ├──adc.c
└── README.md
```

## 10. Project Hardware Image

![Project Hardware](Project_images/hardware_connection.jpeg)

## 11. Testing

The following modules have been implemented and tested:

- LPC2148 microcontroller interfacing
- LDR sensor and ADC interfacing
- LCD interfacing
- Internal RTC interfacing
- Matrix keypad interfacing
- LED street light control

## 12. Advantages

- Automatic street light control based on environmental illumination.
- Time-based lighting management.
- Reduced unnecessary energy consumption.
- Simple user interaction through a keypad.

## 13. Future Enhancements

- Wireless monitoring and control.
- IoT-based street light management.
- Energy consumption monitoring.
- Expansion to multiple street light sections.

## 14. Conclusion

The Adaptive Street Light Control System demonstrates the application of embedded systems using the LPC2148 ARM7 microcontroller. By integrating an LDR sensor, ADC, internal RTC, LCD, matrix keypad and LED control, the project provides a practical approach to intelligent street light management.

## 15. GitHub Repository

This repository contains the source code, header files, block diagram, circuit diagram and project image.

**Project Repository:**  
https://github.com/durgaguntaka/Adaptive_Street_Light_Control

---
**Project Title:** Adaptive Street Light Control Using Time and Environmental Illumination  
**Microcontroller:** LPC2148 ARM7  
**Programming Language:** Embedded C
