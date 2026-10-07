# Hand Gesture-Controlled Desktop Companion Robot

A lightweight, user-friendly, and interactive touchless desktop companion robot designed for entertainment, desk organization, and utility applications.

---

## 🎯 Objectives
The objective of this project is to design an automatic, hand gesture-controlled desktop companion robot. The system provides a simple, touchless, and user-friendly control interface while doubling as a functional desk organizer.

---

## ⚙️ Core Functions

*   **Gesture Tracking:** Includes a specialized processing module and sensor array interface for real-time proximity and hand gesture tracking.
*   **Responsive Articulation:** Detects hand position vectors and dynamically rotates its head assembly in the corresponding direction using an active servo link.
*   **Omnidirectional Locomotion:** The mobility framework drives the chassis toward or away from the user by using chain/belt-like wheels similar to those of tankers.
*   **Surface Compatibility:** The mechanical drivetrain operates effectively on smooth, flat desk surfaces.

---

## 📊 Problem Definition Summary
The companion robot is engineered for desktop entertainment and interactive utility. Operating on flat surfaces, the bot translates detected hand gestures within a **10–30 cm range** into real-time physical actions. 

It responds dynamically within **2 seconds** of sensing user presence, seamlessly rotating its head assembly toward the user and utilizing its omnidirectional drivetrain to follow movements with a minimum tracking accuracy threshold of **90%**.

---

## 🛠️ Project Constraints

| Constraint Category | Target Specification |
| :--- | :--- |
| 💰 **Budget** | Total prototype development cost must not exceed **₹2,200**. |
| 📏 **Dimensions** | Compact physical footprint of **100 mm (W) × 130 mm (L) × 90 mm (H)**. |
| 🔍 **Detection Workspace** | Optimal range of **10 cm to 30 cm** using an infrared sensor array (**ADPS 9960** and **ESP32 With Cam**). |
| 🔋 **Power Dynamics** | Requires an operational battery runtime of approximately **1 hour**. |
| 🎯 **Reliability Target** | Firmware tracking must achieve at least **90% accuracy** in recognizing defined directional hand movements. |
