# 🤖 WALL-E – Autonomous Obstacle-Avoiding Robot

--

## 🏫 College
PCET's Nutan Maharashtra Institute of Engineering and Technology, Pune

---

## 👥 Team Members
1. Khushal Choudhary  
2. Om Joshi  
3. Aryan Ahirrao  
4. Virendra Bendale  
5. Sarthak Ghogare  
6. Shreyas Gore  

---

## 🧑‍💻 My Contribution
• Components procurement and verification  
• Complete hardware assembly  
• Circuit wiring and system integration  
• Testing and troubleshooting  
• Overall project support and coordination  

---

## 🎯 Project Overview
WALL-E is an autonomous obstacle-avoiding robot designed to detect obstacles in real time and navigate safely without human intervention. The project demonstrates practical implementation of embedded systems, sensor interfacing, and motor control using Arduino.

---

## ⚙️ Technologies & Components Used
• Arduino UNO  
• Ultrasonic Sensor (HC-SR04) / IR Sensor  
• DC Motors  
• Motor Driver Module (L298N / L293D)  
• Servo Motor  
• Battery (9V / 12V / Li-ion)  
• Robot Chassis and Connecting Wires  

---

## ⭐ Special Features
1. Automatic obstacle detection using ultrasonic/IR sensors  
2. Self-decision autonomous navigation without human input  
3. Real-time distance measurement  
4. Collision avoidance algorithm using Arduino logic  
5. Motor direction and movement control via motor driver  
6. 180° / 360° environment scanning using servo-mounted sensor  
7. Low power and efficient operation  
8. Fully autonomous operation after power ON  
9. Expandable design with Bluetooth, GPS, Camera, and IoT modules  
10. Safe and reliable operation with motor driver protection  

---

## 🔍 Working Principle
The ultrasonic sensor continuously measures the distance to nearby objects and sends data to the Arduino. When an obstacle is detected within a predefined range, Arduino processes the data and decides the safest direction by controlling the motors through the motor driver. This process repeats continuously to ensure smooth and safe autonomous navigation.

---

## 📂 Project Contents
- [Arduino source code](./Source%20code) (stored as `Source code` in this repository)
- Project PPT Presentation (add file when available)
- Project Poster (add file when available)
- Hardware Model Images (add files when available)

---

## 🧰 Firmware Setup

The Arduino sketch uses these libraries:
- **AFMotor** — motor control for the Adafruit Motor Shield v1-compatible setup
- **NewPing** — ultrasonic distance measurements
- **Servo** — servo positioning for sensor scanning

Install the required libraries through the Arduino IDE Library Manager where available, or from the library installation instructions linked in the source-code comments. Select the board and port in the Arduino IDE, then upload the sketch.

> **Hardware compatibility note:** The sketch uses `AFMotor`, which is intended for specific motor-shield hardware. Confirm your motor driver, wiring, power supply, and pin connections match the sketch before powering the robot. The README lists component alternatives, but they may not be interchangeable without code or wiring changes.


---

## 📚 Learning Outcomes
• Embedded systems programming  
• Sensor interfacing and calibration  
• Motor driver control  
• Autonomous system design  
• Hardware integration and debugging  
• Team collaboration and documentation  

---

## 🚀 Future Enhancements
• AI-based navigation  
• Camera vision integration  
• IoT-based remote monitoring  
• Path optimization algorithms  

---

## 📜 License
This project is developed for academic and educational purposes only.

---

## ⭐ Acknowledgement
We sincerely thank our faculty and institute for their guidance and support throughout the project.

