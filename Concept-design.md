# Function List — User vs Designer Perspective

| No. | User Perspective — What the user wants | Designer Perspective — What the designer must provide |
|---:|---|---|
| 1 | Robot should follow my hand | Detect and track hand position |
| 2 | Robot should stay near my hand | Measure hand-to-robot distance and maintain approximately 2-inch gap |
| 3 | Robot should recognize where my hand is | Determine left, center, or right hand position |
| 4 | Robot should move forward | Drive all four mecanum wheels in the forward direction |
| 5 | Robot should move backward | Drive all four mecanum wheels in reverse |
| 6 | Robot should move left/right | Implement mecanum wheel motion for lateral movement |
| 7 | Robot should rotate | Control wheel speeds in opposite directions for rotation |
| 8 | Robot's head should look toward my hand | Control the SG90 servo according to hand position |
| 9 | Head should turn up to 90° | Limit servo movement to approximately ±45° |
| 10 | Robot should not fall from the desk | Detect a desk edge using downward-facing distance sensors |
| 11 | Robot should automatically stop at the edge | Give edge detection the highest movement priority |
| 12 | Robot should have expressive eyes | Display animated eyes on an OLED|
| 13 | Robot should make sounds | Generate programmed audio feedback using a buzzer/speaker |
| 14 | Robot should be rechargeable and usable safely | Manage battery charging, power distribution, and battery protection |




## Morphological Analysis Matrix
To implement our core operations, Team 5 evaluated multiple working mechanisms before settling on our active component baseline:

| Subfunction | Option/Means 1 | Option/Means 2 | Option/Means 3 | Option/Means 4 |
| :--- | :--- | :--- | :--- | :--- |
| **Movement** | **Mecanum Wheels** | Tank Treads / Belts | Standard Wheels | Four legged gait system |
| **Charging** | **USB Wired Port** |  Wireless Pad | Magnetic Coupling | 
| **Sound** | **Buzzer/Beeper** | Audio Speaker | Synth Module | Siren |
| **Drive Motors** | **BO Motor** | DC Motor | Stepper Motor | Continuous Servo |
| **Rotating Head** | **SG90 Servo** | Brushless Motor | Stepper Motor | Direct Drive |
| **Hand Tracking**| **IR Array Sensors**| ESP 32 CAM | Time of Flight (ToF) | ADPS9960 Gesture |
| **Power Storage**| **18650 Battery** | Li-Po battery | AA BATTERY | AAA BATTERY |



## 2. GATHERING PERTINENT INFORMATION

| SI No. | Components or Parts Used - Electronics | Components or Parts Used - Mechanical | Mechanism / Working Principle Identified | Links |
|---|---|---|---|---|
| 1 | ESP32-S3-CAM | — | Main controller and camera-based hand detection | [ESP32-S3](https://www.espressif.com/en/products/socs/esp32-s3) |
| 2 | TB6612FNG Motor Driver | — | Controls the speed and direction of DC motors | [TB6612FNG](https://toshiba.semicon-storage.com/ap-en/semiconductor/product/motor-driver-ics/brushed-dc-motor-driver-ics/detail.TB6612FNG.html) |
| 3 | ToF Distance Sensor | — | Measures the distance between the robot and hand | [VL53L0X](https://www.st.com/en/imaging-and-photonics-solutions/vl53l0x.html) |
| 4 | OLED Display | — | Displays animated eyes and robot information | [SSD1306](https://learn.adafruit.com/monochrome-oled-breakouts) |
| 5 | Hall Effect Sensor + Magnet | — | Detects the reference position of the rotating head | — |
| 6 | Buzzer | — | Produces simple robot sounds | — |
| 7 | Rechargeable Battery | — | Provides power to the robot | — |
| 8 | Voltage Regulator | — | Provides suitable voltage to the electronics | — |
| 9 | — | N20 Geared DC Motors | Drives the left and right tracks | — |
| 10 | — | Tank Track System | Provides movement and turning of the robot | — |
| 11 | — | N20 Motor + Gear + Bearing | Rotates the robot's head | — |
| 12 | — | 3D Printed Chassis | Supports and holds all components | — |
| 13 | — | 3D Printed Head | Holds the camera, OLED and head mechanism | — |


