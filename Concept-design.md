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
| 14 | Robot should charge my devices | Provide suitable charging outputs for phone, AirPods, and smartwatch |
| 15 | Robot should be rechargeable and usable safely | Manage battery charging, power distribution, and battery protection |




## Morphological Analysis Matrix
To implement our core operations, Team 5 evaluated multiple working mechanisms before settling on our active component baseline:

| Subfunction | Option/Means 1 | Option/Means 2 | Option/Means 3 | Option/Means 4 |
| :--- | :--- | :--- | :--- | :--- |
| **Movement** | **Mecanum Wheels** | Tank Treads / Belts | Standard Wheels | Four legged gait system |
| **Charging** | **USB Wired Port** |  Wireless Pad | Magnetic Coupling | 
| **Sound** | **Buzzer/Beeper** | Audio Speaker | Synth Module | Siren |
| **Drive Motors** | **BO Motor** | DC Motor | Stepper Motor | Continuous Servo |
| **Rotating Head** | **SG90 Servo** | Brushless Motor | Stepper Motor | Direct Drive |
| **Hand Tracking**| **IR Array Sensors**| Ultrasonic Transducer| Time of Flight (ToF) | ADPS9960 Gesture |
| **Power Storage**| **18650 Battery** | Li-Po battery | CUBONIC GaN Charging Hub | Power bank |

<img width="896" height="1200" alt="WhatsApp Image 2026-10-07 at 4 31 41 PM" src="https://github.com/user-attachments/assets/5206549e-79ac-4d24-a1eb-40e586c9c8e0" />
