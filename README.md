# Multilevel-access-control
# Multi-Level Access Control System using RFID and PIN Authentication

## 📌 Project Overview

The Multi-Level Access Control System is an Arduino-based security solution that provides secure authentication using both RFID cards and PIN-based access. The system supports three different access levels, allowing users to gain entry based on their authorization level.

This project combines RFID technology, keypad authentication, EEPROM-based PIN storage, LCD display feedback, LEDs, and buzzer alerts to create a reliable and scalable access control system.

## 🚀 Features

- Three-Level Access Control (Level 1, Level 2, Level 3)
- RFID Card Authentication
- PIN-Based Authentication
- EEPROM Storage for PIN Persistence
- PIN Change Functionality
- LCD User Interface
- Visual Status Indication using LEDs
- Audio Alerts using Buzzer
- Security Lockout after Multiple Failed Attempts
- Real-Time Access Monitoring

## 🛠️ Components Used

- Arduino Uno
- RC522 RFID Module
- RFID Cards/Tags
- 4x4 Matrix Keypad
- 16x2 I2C LCD Display
- Green LED
- Yellow LED
- Red LED
- Buzzer
- 220Ω Resistors
- Jumper Wires

## 💻 Software Used

- Arduino IDE
- Wokwi Online Simulator
- C/C++ (Arduino Programming)

## 🔧 Working Principle

### PIN Authentication
- Users enter a 4-digit PIN using the keypad.
- The system compares the entered PIN with stored PINs in EEPROM.
- Access is granted according to the matched security level.

### RFID Authentication
- Users scan their RFID card.
- The system checks the card UID against authorized RFID cards.
- Access is granted based on the card's assigned access level.

### Access Levels

| Level | Access Type | Indicator |
|---------|------------|------------|
| Level 1 | Basic Access | Green LED |
| Level 2 | Elevated Access | Yellow LED |
| Level 3 | Administrator Access | Red LED |

### Security Features

- Three consecutive failed attempts trigger a security lockout.
- Buzzer alarm activates during unauthorized access attempts.
- System remains locked for 10 seconds after repeated failures.

## 📷 Circuit Connections

### Keypad
| Keypad Pin | Arduino Pin |
|------------|-------------|
| R1 | D2 |
| R2 | D3 |
| R3 | D4 |
| R4 | D5 |
| C1 | D6 |
| C2 | D7 |
| C3 | D8 |
| C4 | D9 |

### RFID RC522
| RFID Pin | Arduino Pin |
|-----------|-------------|
| SDA | D10 |
| SCK | D13 |
| MOSI | D11 |
| MISO | D12 |
| RST | D9 |
| VCC | 3.3V |
| GND | GND |

### LCD I2C
| LCD Pin | Arduino Pin |
|----------|-------------|
| SDA | A4 |
| SCL | A5 |
| VCC | 5V |
| GND | GND |

### Outputs
| Device | Arduino Pin |
|----------|-------------|
| Green LED | A0 |
| Yellow LED | A1 |
| Red LED | A2 |
| Buzzer | A3 |

## 🔐 Default PINs

| Access Level | Default PIN |
|-------------|------------|
| Level 1 | 1234 |
| Level 2 | 5678 |
| Level 3 | 9012 |

## 📂 Project Structure

```
├── sketch.ino
├── diagram.json
├── libraries.txt
└── README.md
```

## 🎯 Applications

- Smart Door Lock Systems
- Office Access Control
- Laboratory Security
- Restricted Area Monitoring
- Industrial Access Management
- Educational Institution Security

## 🔮 Future Enhancements

- GSM Notification Alerts
- IoT Cloud Integration
- Fingerprint Authentication
- Mobile App Control
- Database Logging
- Wi-Fi Enabled Monitoring

## 👨‍💻 Author

**M.Sulochana**

Electronics and Communication Engineering Student

## 🔗 Wokwi Simulation

Add your Wokwi project link here:

https://wokwi.com/projects/465875537099731969

---

⭐ If you found this project useful, consider giving it a star on GitHub!
