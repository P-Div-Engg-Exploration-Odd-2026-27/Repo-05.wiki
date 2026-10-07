## 2. GATHERING PERTINENT INFORMATION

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