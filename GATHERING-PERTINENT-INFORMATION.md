## The Gesture Robot

The Gesture Robot is an advanced, touchless desktop system designed to mimic responsive human-robot interaction. Instead of traditional physical buttons or remotes, the robot uses an infrared sensor array and computer vision to track gestures, improving interactivity and utility on home or office desks. The model integrates a coordinated head articulation mechanism, proximity tracking, and an electronic control system for stable operation.

## Functions

The robot uses a specialized processing module and sensor array interface in which each input signal moves in a synchronized sequence to maintain responsiveness. The assembly axes are driven by servo


## Applications

Educational demonstration of gesture recognition and robotics

Robotics and automation training

Search and inspection in uneven terrain

Companion/assistance robotic concept development

## Some basic components of the robot

| Sl. No. | Component | Description |
| :---: | :--- | :--- |
| 1 | **ESP32 with Cam** | Functions as the main control and tracking unit for parsing visual inputs. |
| 2 | **ADPS 9960** | Infrared sensor array module optimized for close-range touchless hand gesture tracking. |
| 3 | **Servo Links** | Provides active, responsive mechanical articulation for rotating the head assembly. |
| 4 | **Tank Drivetrain** | Uses a chain/belt wheel layout to facilitate robust omnidirectional tracking on desks. |



| SI No. | Components / Parts Used - Electronics | Components / Parts Used - Mechanical | Mechanism / Working Principle Identified | Links |
|---|---|---|---|---|
| 1 | **ESP32-S3-CAM with PSRAM** – Main controller, Wi-Fi/Bluetooth and camera processing | — | Processes camera input, sensors and controls the robot | [ESP32-S3](https://www.espressif.com/en/products/socs/esp32-s3) |
| 2 | **TB6612FNG Motor Driver** – Dual DC motor driver | — | Controls the speed and direction of the drive motors | [TB6612FNG](https://toshiba.semicon-storage.com/ap-en/semiconductor/product/motor-driver-ics/brushed-dc-motor-driver-ics/detail.TB6612FNG.html) |
| 3 | **N20 Geared DC Motors – 2 Nos.** – Compact geared motors | Tank tracks + drive wheels | Drives the left and right tracks independently for forward, backward and turning movement | — |
| 4 | **VL53L0X ToF Distance Sensor** – I2C distance sensor | — | Measures the distance between the robot and the user's hand | [VL53L0X](https://www.st.com/en/imaging-and-photonics-solutions/vl53l0x.html) |
| 5 | **Downward Distance Sensor** – ToF/Ultrasonic sensor | — | Detects the edge of the desk and prevents the robot from falling | — |
| 6 | **OLED Display – 1.3 inch, 128×64, I2C** | 3D-printed display mount | Displays animated eyes, expressions and other information | [OLED](https://learn.adafruit.com/monochrome-oled-breakouts) |
| 7 | **Hall Effect Sensor + Small Magnet** | Rotating head | Detects the head's reference/home position | — |
| 8 | **N20 Geared DC Motor – 1 No.** | Small gear pair + rotary bearing | Rotates the robot's head left and right | — |
| 9 | **Buzzer / Mini Speaker** | — | Produces simple robotic sounds and feedback | — |
| 10 | **Rechargeable Battery** – Suitable Li-ion/LiPo battery | Battery holder/compartment | Supplies power to the complete robot | — |
| 11 | **Voltage Regulator / Power Module** | — | Converts battery voltage to the required voltage for the electronics | — |
| 12 | **Power Switch** | Switch mount | Turns the robot ON and OFF | — |
| 13 | **Tank Track System – 2 Tracks** | Tracks, drive wheels and idler wheels | Provides stable movement and differential steering | — |
| 14 | — | **3D-Printed Chassis – 10 × 13 × 9 cm** | Holds and supports the electronic and mechanical components | — |
| 15 | — | **3D-Printed Rotating Head** | Holds the camera, OLED and head-rotation mechanism | — |