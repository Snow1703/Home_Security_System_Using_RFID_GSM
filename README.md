# Home Security System Using RFID & GSM

## Overview
The Home Security System Using RFID & GSM is designed to provide secure access control for homes. The system authenticates users using RFID cards and sends GSM notifications to the homeowner, enhancing security and enabling real-time monitoring.

## Features
- RFID-based user authentication
- Secure door access for authorized users
- GSM-based SMS notifications
- Unauthorized access detection
- Simple and reliable embedded system design

## Technologies Used
- Arduino Uno
- RFID Module (MFRC522)
- GSM Module (SIM800L/SIM900)
- Servo Motor / Electronic Door Lock
- Embedded C / Arduino IDE

## Hardware Components
- Arduino Uno
- RFID Reader (MFRC522)
- RFID Tags/Cards
- GSM Module
- Servo Motor
- Jumper Wires
- Power Supply

## Working
1. The user scans an RFID card.
2. The system checks whether the card is authorized.
3. If authorized, the door unlocks.
4. If unauthorized, access is denied.
5. A GSM module sends an SMS notification about the access attempt.

## Project Structure
```
Home_Security_System_Using_RFID_GSM/
├── Arduino_Code/
├── Documentation/
├── Images/
└── README.md
```

## Installation
1. Clone the repository:
```bash
git clone https://github.com/Snow1703/Home_Security_System_Using_RFID_GSM.git
```

2. Open the Arduino code in the Arduino IDE.

3. Install the required libraries:
   - MFRC522
   - SPI
   - SoftwareSerial (if required)

4. Connect the hardware components.

5. Upload the code to the Arduino board.

## Future Enhancements
- Mobile application integration
- IoT-based remote monitoring
- Fingerprint authentication
- Face recognition
- Cloud-based event logging

## Authors
Prashant

## License
This project is developed for educational purposes.
