# PROBLEM DEFINITION

### OBJECTIVES
Design an **automatic, hand gesture-controlled desktop companion robot** primarily intended for entertainment, desk organization, and interactive utility. The system provides a **simple, touchless, and user-friendly control interface** while doubling as a functional desk organizer featuring an integrated device charging compartment.

### FUNCTIONS
* **Gesture Tracking:** The design includes a specialized processing module and sensor array interface for real-time proximity and hand gesture tracking.
* **Responsive Articulation:** The robot detects hand position vectors and dynamically rotates its head assembly in the corresponding direction using an active servo link.
* **Omnidirectional Locomotion:** The mobility framework drives the chassis toward or away from the user using precise Mecanum wheel vectors.
* **Utility Storage & Charging:** The top surface features a dedicated compartment designed to hold personal electronics (such as wireless earbud cases or smartwatches) with integrated routing slots for clean, wired cable access.
* **Surface Compatibility:** The mechanical drivetrain operates optimally on smooth, flat indoor surfaces such as office desks and tabletops.

### CONSTRAINTS
* **Budget:** The total prototype development cost must not exceed **₹2,200** (optimized by utilizing wired cutouts rather than expensive wireless coils).
* **Dimensions:** The physical footprint must remain compact for desktop placement, measuring approximately **120 mm (width) × 150 mm (length) × 85 mm (height)**.
* **Detection Workspace:** The infrared sensor or ADPS 9960 array must reliably track hand placements within an optimal range of **10 cm to 30 cm** (approx. 0.3 to 1 foot).
* **Power Dynamics:** The system requires an operational battery runtime of approximately **1 hour**, with a targeted wired charging duration not exceeding **40 minutes**.
* **Reliability Target:** The tracking firmware must achieve at least **90% accuracy** in recognizing defined directional hand movements.

### PROBLEM DEFINITION SUMMARY
The objective of this project is to design a lightweight, user-friendly hand gesture-controlled companion robot for desktop entertainment and interactive utility. The robot will be developed within a strict budget of **₹2,200**, maintaining a small footprint of **120x150x85 mm** to avoid cluttering workspaces while incorporating a structural top charging compartment for small devices. It features a target battery life of **1 hour** with a fast-charging window under **40 minutes**. Operating effectively on smooth, flat desk surfaces, it detects hand gestures within a **10–30 cm** range with a minimum **90% accuracy threshold**. The bot translates these gestures into real-time physical actions: rotating its head assembly toward the user, utilizing its omnidirectional drivetrain to follow movements seamlessly, and responding dynamically within **2 second** to user presence.


# 2. GATHERING PERTINENT INFORMATION

## 🔍 Morphological Analysis Matrix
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