# 🗑️ Smart Dustbin Using Arduino UNO

A simple touch-free smart dustbin built using an Arduino UNO, ultrasonic sensor, and servo motor. The dustbin automatically opens its lid when a person or object comes close to it, allowing waste to be disposed of without touching the lid.

The project is designed as a basic automation and hygiene-focused prototype. I also explored the idea of adding a soil-moisture sensor to separate dry and wet waste automatically, but I was not able to successfully integrate that feature in the current version. It can be considered as a future improvement.

---

## ✨ Features

* 🚮 Automatically opens the dustbin lid when someone approaches.
* 📡 Uses an HC-SR04 ultrasonic sensor to measure distance.
* ⚙️ Uses an SG90 servo motor to control the lid.
* 🤲 Provides a touch-free waste disposal experience.
* 📏 Uses an average of multiple ultrasonic readings for more stable detection.
* ⏱️ Keeps the lid open for approximately 3.5 seconds before closing.
* 🔌 Servo is detached when not in use to reduce unnecessary power consumption and servo jitter.

---

## 🛠️ Components Required

| Component                 |    Quantity |
| ------------------------- | ----------: |
| Arduino UNO               |           1 |
| HC-SR04 Ultrasonic Sensor |           1 |
| SG90 Servo Motor          |           1 |
| Dustbin with movable lid  |           1 |
| Jumper Wires              | As required |
| USB Cable                 |           1 |
| Breadboard                |    Optional |

---

# 💻 Software Requirements

* Arduino IDE
* Arduino UNO
* USB cable
* Built-in Servo library

The project uses the standard Arduino `Servo` library, which is normally included with the Arduino IDE.

---

# ⚙️ Installing Arduino IDE

## 1. Download Arduino IDE

Download Arduino IDE from the official Arduino website:

**https://www.arduino.cc/en/software/**

Install the version appropriate for your operating system.

## 2. Connect the Arduino UNO

1. Connect the Arduino UNO to your computer using a USB cable.
2. Open **Arduino IDE**.
3. Select the board:

```text
Tools → Board → Arduino AVR Boards → Arduino Uno
```

4. Select the correct port:

```text
Tools → Port → COMx
```

The port number may be different depending on your computer.

---

# 🔌 Circuit Connections

Build the circuit according to the attached circuit diagram.

## 1. HC-SR04 Ultrasonic Sensor

The ultrasonic sensor is used to detect whether a person or object is within the defined distance.

| HC-SR04 Pin | Arduino UNO |
| ----------- | ----------- |
| VCC         | 5V          |
| TRIG        | D5          |
| ECHO        | D6          |
| GND         | GND         |

The **TRIG** pin sends the ultrasonic signal, while the **ECHO** pin receives the reflected signal.

---

## 2. Servo Motor

The servo motor is responsible for opening and closing the dustbin lid.

| Servo Connection | Arduino UNO |
| ---------------- | ----------- |
| Signal           | D9          |
| VCC              | 5V          |
| GND              | GND         |

The servo signal is connected to **Digital Pin 9**.

> **Important:** Depending on the physical mounting of the servo and lid, the angles for "open" and "closed" may need to be reversed or adjusted.

---

# 📌 Pin Configuration

The uploaded Arduino code uses:

```cpp
int trig = 5;
int echo = 6;
int servoPin = 9;
```

So the complete pin configuration is:

```text
HC-SR04 TRIG  → D5
HC-SR04 ECHO  → D6
Servo Signal  → D9
VCC           → 5V
GND           → GND
```

---

# 📁 Project Structure

A simple GitHub repository can be organized as:

```text
Smart-Dustbin-Arduino/
│
├── README.md
├── dustbin_circuit_diagram.png
└── smart.ino
```

You can also add photographs of the assembled dustbin later:

```text
images/
├── circuit.jpg
├── smart-dustbin.jpg
└── working.jpg
```

---

# 🧠 How the Project Works

The system continuously checks the distance between the ultrasonic sensor and a nearby person or object.

The working process is:

1. Arduino starts the ultrasonic sensor and servo motor.
2. The servo is initially moved to its starting position.
3. The ultrasonic sensor measures the distance.
4. The program takes _three distance readings_.
5. The three readings are averaged to reduce fluctuations.
6. If the measured distance is _20 cm or less_, the system activates the servo.
7. The lid moves to the programmed open position.
8. The lid remains open for approximately _3.5 seconds_.
9. The servo moves to the programmed closing position.
10. The servo is detached until another object is detected.

---

# 🔄 Working Flowchart

```text
              START
                ↓
      Initialize Arduino
                ↓
       Initialize Servo
                ↓
      Read Ultrasonic Sensor
                ↓
      Take 3 Distance Readings
                ↓
        Calculate Average
                ↓
       Is Distance ≤ 20 cm?
            /          \
          YES           NO
           ↓             ↓
     Move Servo       Continue
     to Open Lid       Checking
           ↓
      Keep Lid Open
       for 3.5 sec
           ↓
     Move Servo to
      Closing Position
           ↓
      Detach Servo
           ↓
        Repeat
```

---

# 💻 Code Explanation

The project starts by including the Servo library:

```cpp
#include <Servo.h>
```

A servo object is created:

```cpp
Servo servo;
```

The pins are defined as:

```cpp
int trig = 5;
int echo = 6;
int servoPin = 9;
```

The servo is attached to Digital Pin 9:

```cpp
servo.attach(servoPin);
```

The ultrasonic sensor pins are configured as:

```cpp
pinMode(trig, OUTPUT);
pinMode(echo, INPUT);
```

---

## 📏 Measuring Distance

The `measure()` function sends an ultrasonic pulse and measures the time taken for its echo to return.

```cpp
digitalWrite(trig, HIGH);
delayMicroseconds(15);
digitalWrite(trig, LOW);
```

The returned echo duration is measured using:

```cpp
Duration = pulseIn(echo, HIGH);
```

The time is then converted into approximately **centimeters**:

```cpp
Distance = (Duration / 2) / 29.1;
```

---

## 📊 Averaging Sensor Readings

Instead of depending on one ultrasonic reading, the program takes three readings:

```cpp
for (int i = 0; i <= 2; i++) {
    measure();
    aver[i] = Distance;
    delay(10);
}
```

The average is then calculated:

```cpp
Distance = (aver[0] + aver[1] + aver[2]) / 3;
```

This helps make the distance detection more stable.

---

# 🚪 Automatic Lid Operation

The main detection condition is:

```cpp
if (Distance <= 20)
```

Therefore, when an object is detected within approximately **20 cm**, the servo is activated.

The current program uses:

```cpp
servo.attach(servoPin);
servo.write(0);
delay(3500);
servo.write(180);
delay(1500);
servo.detach();
```

This means the servo moves to one programmed angle, keeps the lid in that position for about 3.5 seconds, then moves to the other programmed angle to close the lid.

> **Note:** The actual open/close direction depends on how the servo is mechanically attached to your dustbin. If your lid moves in the opposite direction, change the servo angles in the code.

---

# 📤 Uploading the Code

1. Open the `smart.ino` file in Arduino IDE.
2. Connect the Arduino UNO to your computer.
3. Select:

```text
Tools → Board → Arduino AVR Boards → Arduino Uno
```

4. Select the correct COM port.
5. Click **Verify** to compile the program.
6. Click **Upload** to upload the code to the Arduino UNO.

After uploading, power the Arduino and place an object or your hand within approximately **20 cm** of the ultrasonic sensor.

The lid should automatically move using the servo motor.

---

# 🎯 How to Test the Dustbin

1. Power the Arduino UNO.
2. Keep the dustbin lid attached properly to the servo mechanism.
3. Stand or place your hand in front of the ultrasonic sensor.
4. Move within approximately **20 cm** of the sensor.
5. The sensor detects the nearby object.
6. The servo moves the lid to the programmed open position.
7. After approximately **3.5 seconds**, the lid moves back to the programmed closing position.
8. Move away and approach again to test the next detection cycle.

---

# 🌱 Future Improvements

I also explored adding a **soil-moisture sensor** to make the dustbin more advanced by automatically identifying and separating **wet and dry waste**.

The dry/wet waste separation feature was **not successfully completed in the current version**, so it is not part of the present circuit or Arduino code.

Possible future improvements include:

* Add a soil/moisture sensor for wet/dry waste detection.
* Use two separate compartments for waste separation.
* Add an LCD/OLED display for system status.
* Add an IR sensor for additional object detection.
* Add IoT connectivity for waste-level monitoring.
* Add a second servo motor for automatic waste segregation.
* Add a fill-level sensor to notify when the dustbin is full.

---

# 🎥 Project Demonstration

I have also recorded a demonstration of the working project.

**▶️ Google Drive Demonstration Video:**
https://drive.google.com/drive/folders/1SiLARDPmu5Q31ZkUBX3iIHHdYoxNle9H?usp=drive_link

The video demonstrates the automatic opening and closing of the dustbin lid when an object is detected nearby.

---

# ⚠️ Important Notes

* Ensure that all components have a **common GND**.
* Check the servo wiring carefully before powering the circuit.
* The **20 cm detection distance** can be changed in the code if required.
* The servo angles may need to be adjusted according to the physical construction of your dustbin.
* The ultrasonic sensor should have a clear path for reliable distance measurement.
* The soil/moisture sensor is **not included in the current implementation**.

---

## Author

_**Anushka Singh**_


