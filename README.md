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

1. The LDR sensor detects the surrounding environmental illumination.
2. The analog output from the LDR circuit is given to the ADC of the LPC2148.
3. The microcontroller reads and processes the digital ADC value.
4. The internal RTC provides the current time information.
5. The LCD displays relevant sensor values and system information.
6. The matrix keypad provides user input.
7. Based on the programmed control conditions, the microcontroller controls the street light LEDs.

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
│   ├── rtc.h
│   └── types.h
│
├── Project_images/
│   └── IMG_20261123_163124.jpg
│
├── source_code/
│   ├── delay.c
│   ├── interrupt_1.c
│   ├── kpm_1.c
│   ├── lcd_1.c
│   ├── main.c
│   └── rtc_1.c
│
└── README.md
```

## 10. Project Hardware Image

![Project Hardware](Project_images/IMG_20261123_163124.jpg)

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
- Integrated microcontroller-based control system.

## 13. Future Enhancements

- Wireless monitoring and control.
- IoT-based street light management.
- Energy consumption monitoring.
- Fault detection and reporting.
- Expansion to multiple street light sections.

## 14. Conclusion

The Adaptive Street Light Control System demonstrates the application of embedded systems using the LPC2148 ARM7 microcontroller. By integrating an LDR sensor, ADC, internal RTC, LCD, matrix keypad and LED control, the project provides a practical approach to intelligent street light management.

## 15. GitHub Repository

This repository contains the source code, header files, block diagram, circuit diagram and project images.

**Project Repository:**  
https://github.com/durgaguntaka/Adaptive_Street_Light_Control

---
**Project Title:** Adaptive Street Light Control Using Time and Environmental Illumination  
**Microcontroller:** LPC2148 ARM7  
**Programming Language:** Embedded C
