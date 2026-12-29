# ESP32 WakeForce Smart Alarm Clock

An ESP32-based smart alarm clock that combines precision timekeeping, embedded system control, and a multi-stage alert mechanism to provide a more effective wake-up experience.

## Project Overview

The **ESP32 WakeForce Smart Alarm Clock** is an embedded systems project developed using the ESP32 microcontroller and DS3231 Real-Time Clock (RTC) module.

Unlike conventional alarm clocks that rely only on audible alerts, this project introduces a multi-stage alarm mechanism. It uses a piezo buzzer for the initial alert and a controlled escalation mechanism to demonstrate advanced hardware actuation.

The project integrates microcontroller programming, real-time clock synchronization, display multiplexing, relay-based isolation, and power electronics.

## Key Features

- **Accurate Timekeeping:** DS3231 RTC module for reliable time synchronization.
- **ESP32-Based Control:** Microcontroller-based processing and hardware management.
- **Digital Time Display:** 4-digit 7-segment display with multiplexing.
- **Audible Alarm:** Piezo buzzer for initial alarm notification.
- **Multi-Stage Alert Mechanism:** Progressive alarm escalation.
- **User Interaction:** Push buttons for time and alarm configuration.
- **Embedded Control Logic:** State-machine-based software architecture.
- **Hardware Isolation:** Relay-based separation of control and power sections.

## Hardware Components

| Component                  | Purpose              |
| -------------------------- | -------------------- |
| ESP32 Development Board    | Main microcontroller |
| DS3231 RTC Module          | Accurate timekeeping |
| 4-Digit 7-Segment Display  | Digital time display |
| Piezo Buzzer               | Audible alarm        |
| Push Buttons               | User input           |
| Dual Relay Module          | Controlled switching |
| Transformer                | Power section        |
| Bridge Rectifier           | AC-to-DC conversion  |
| Capacitors                 | Energy storage       |
| Resistors and Jumper Wires | Circuit connections  |

## Technologies & Concepts

- ESP32 Microcontroller
- Embedded C / C++
- Arduino IDE
- Real-Time Clock (RTC)
- I2C Communication
- GPIO Interfacing
- Display Multiplexing
- Finite State Machine (FSM)
- Relay Control and Electrical Isolation
- Power Electronics

## System Architecture

The system follows a modular architecture consisting of:

1. **Control Unit:** ESP32 manages the overall system.
2. **Timing Unit:** DS3231 RTC provides accurate time information.
3. **Display Unit:** 7-segment display shows the current time.
4. **Input Unit:** Push buttons allow user interaction.
5. **Alert Unit:** Buzzer provides the initial alarm.
6. **Actuation Unit:** Isolated relay-controlled hardware demonstrates the second-stage alert mechanism.

## Working Principle

The system operates through the following stages:

1. The DS3231 RTC continuously provides real-time information to the ESP32.
2. The ESP32 compares the current time with the configured alarm time.
3. When the alarm condition is met, the buzzer generates an audible alert.
4. If the alarm remains active, the programmed escalation logic initiates the next alert stage.
5. The system uses relay-based isolation to separate its low-voltage control section from the power section.

## Software Architecture

The firmware follows a modular, state-machine-based approach.

The main software functions include:

- `updateDisplay()` – Manages display refreshing.
- `isAlarmTime()` – Checks the alarm condition.
- `handleAlarmEscalation()` – Manages alarm stages.
- `triggerWakeForce()` – Handles the escalation control logic.

## Applications

- Personal smart wake-up systems
- Embedded systems demonstrations
- Industrial safety alert prototypes
- Emergency notification systems
- Educational electronics projects
- Smart home automation concepts

## Future Enhancements

- Mobile application integration
- Wi-Fi and Bluetooth-based remote control
- IoT cloud connectivity
- AI-based sleep pattern detection
- Battery backup support
- Customizable alarm modes
- Smart alarm dismissal mechanisms

## Project Information

| Details          | Information                                   |
| ---------------- | --------------------------------------------- |
| Project Title    | ESP32 WakeForce Smart Alarm Clock             |
| Project Type     | Mini Project                                  |
| Department       | Electronics & Communication Engineering (ECE) |
| Institution      | Government Engineering College, Bikaner       |
| University       | Bikaner Technical University                  |
| Academic Session | 2025–26                                       |

## Contributors

- Vijay Pratap Singh Rathore
- Virendra Saini
- Vinod Rajwhaput

**Project Guide:** Dr. Indu Bhuria

## Repository Structure

```text
ESP32-WakeForce-Smart-Alarm-Clock/
│
├── README.md
├── src/
│   └── main.ino
├── circuit/
│   └── circuit_diagram.png
├── images/
│   └── project_setup.jpg
└── docs/
    └── project_report.pdf
```

*Note: Update the repository structure according to the actual files uploaded.*

## Safety Notice

This project describes a prototype involving power electronics and stored electrical energy. High-voltage and capacitor-discharge sections can be hazardous. Do not reproduce or operate these sections without qualified supervision, proper isolation, discharge protection, and appropriate electrical safety measures.

---

**Developed as an Electronics & Communication Engineering Mini Project | 2025–26**
