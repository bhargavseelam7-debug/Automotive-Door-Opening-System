🚗 Automotive Door Opening System

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Arduino_Uno-blue?style=for-the-badge&logo=arduino" />
  <img src="https://img.shields.io/badge/Language-Embedded_C-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Simulation-Proteus-green?style=for-the-badge" />
</p>📌 Project Overview

The Automotive Door Opening System is an embedded system designed to control vehicle door locking and unlocking operations using an Arduino microcontroller.

The system processes user commands through input devices and controls an actuator to perform door operations.

🎯 Objectives

- Develop an automated door locking and unlocking system.
- Implement embedded control logic using Arduino.
- Handle input signals using GPIO pins.
- Control actuators based on user commands.
- Validate functionality through Proteus simulation.

🛠️ Components Required

Component| Purpose
Arduino Uno| Main controller
Servo Motor| Door lock mechanism
Push Buttons| User input
LEDs| Status indication
Resistors| Current limiting
Breadboard| Circuit assembly
Jumper Wires| Connections

⚙️ Working Principle

1. Arduino initializes input and output pins.
2. The user presses the lock or unlock button.
3. Arduino reads the input signal.
4. The controller processes the command.
5. Servo motor changes its position.
6. LEDs indicate the door status.

💻 Pseudocode

START

Initialize Arduino
Configure input and output pins
Set initial state = LOCKED

WHILE system is running:

    Read LOCK button
    Read UNLOCK button

    IF UNLOCK button is pressed:

        Set state = UNLOCKED
        Move servo to unlock position
        Turn ON unlock LED
        Turn OFF lock LED

    ELSE IF LOCK button is pressed:

        Set state = LOCKED
        Move servo to lock position
        Turn ON lock LED
        Turn OFF unlock LED

    ELSE:

        Maintain previous state

END WHILE

STOP

🔌 System Features

- 🔒 Door locking operation
- 🔓 Door unlocking operation
- ⚡ GPIO-based input processing
- 🎛️ Servo motor control
- 💡 LED status indication

📊 Expected Output

User Action| System Response
Press LOCK| Servo moves to lock position
Press UNLOCK| Servo moves to unlock position
No input| Previous state maintained

🌍 Applications

- Automotive central locking
- Smart vehicle security
- Automated access control
- Embedded control applications

🚀 Future Enhancements

- RFID authentication
- Bluetooth door control
- Password-based access
- Vehicle security alarm

🏁 Conclusion

This project demonstrates the practical implementation of an automotive door control system using Arduino and Embedded C. It provides knowledge of GPIO interfacing, actuator control and embedded programming.

---

<p align="center">
  ⭐ <b>Developed as an Embedded Systems Project</b> ⭐
</p>
