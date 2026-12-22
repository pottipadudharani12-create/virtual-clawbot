# virtual-clawbot
Arduino-based virtual robotic claw with object detection and pick-and-place simulation.
🤖 Virtual Clawbot – Object Detection and Pick & Place Simulation

📌 Project Overview

Virtual Clawbot is an Arduino-based robotic arm simulation that detects nearby objects using an ultrasonic sensor and performs a simulated pick-and-place operation.

The system automatically detects objects, closes the robotic claw, lifts and lowers the arm, and releases the object. An LED indicates whether an object is detected.

This project is implemented and tested using the Wokwi online simulator.

🎯 Objectives

- Detect objects using an ultrasonic sensor.
- Automatically control the robotic claw using a servo motor.
- Simulate object gripping and releasing.
- Control arm movement using a second servo motor.
- Indicate object detection using an LED.

🛠️ Technologies and Components

- Arduino Uno
- HC-SR04 Ultrasonic Sensor
- SG90 Servo Motors (2)
- LED
- Resistor
- Wokwi Simulator
- Arduino C/C++

🔌 Circuit Connections

Component| Arduino Pin
Ultrasonic TRIG| D5
Ultrasonic ECHO| D6
Claw Servo Signal| D9
Arm Servo Signal| D10
LED| D7
Servo VCC| 5V
Sensor VCC| 5V
LED GND / Component GND| GND

⚙️ Working Principle

1. The HC-SR04 ultrasonic sensor measures the distance of an object.
2. When an object is detected within the configured threshold (15 cm), the LED turns ON.
3. The claw servo closes to simulate gripping the object.
4. The arm servo moves to simulate lifting the object.
5. The arm lowers and the claw opens to simulate releasing the object.
6. When no object is detected, the LED turns OFF and the system waits for the next object.

🧪 Testing and Results

Test Case 1: Object Detected

- Distance: Approximately 12 cm
- LED: ON
- Claw: Closed
- Result: Object gripping sequence triggered.

Test Case 2: No Object Detected

- Distance: Approximately 30 cm
- LED: OFF
- Claw: Open
- Result: System ready for the next object.

🚀 Simulation

The complete project was built and tested using Wokwi.

🔗 Wokwi Project: https://wokwi.com/projects/484097828541736961

💡 Future Enhancements

- Add AI-based object recognition.
- Integrate a camera for visual object detection.
- Implement object sorting based on color or shape.
- Develop a physical robotic arm using hardware components.

👩‍💻 Author

Dharani Pottipadu

B.Tech – Computer Science and Engineering (Data Science)

GitHub: https://github.com/Dharanipottipadu

---

⭐ If you find this project interesting, feel free to explore the simulation!

## 🚀 Simulation

The complete project was built and tested using Wokwi.

🔗 **Wokwi Project:** https://wokwi.com/projects/484097828541736961

