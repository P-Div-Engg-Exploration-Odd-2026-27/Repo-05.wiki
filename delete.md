---

## Functional Decomposition Hierarchy

### 🗺️ 1. Hand Interaction & Tracking Subsystem
*   **Detect and Track Hand Position:** Captures real-time user gestures using targeting arrays (IR/Camera/Ultrasonic options).
*   **Distance Calibration:** Measures hand-to-robot proximity to maintain an active **2-inch gap**.
*   **Directional Orientation:** Resolves whether the user's hand is located to the **left, center, or right** of the chassis.

### ⚙️ 2. Locomotion & Kinematics Subsystem
*   **Omnidirectional Movement:** Controls all four **mecanum wheels** synchronously to manage linear forward and backward trajectories.
*   **Lateral Translation:** Executes direct left/right strafing paths without spinning the main body chassis.
*   **Rotational Direction:** Modulates opposing wheel speeds to spin the robot framework into new headings.

### 🤖 3. Head Articulation Subsystem
*   **Targeted Vision Heading:** Commands an **SG90 micro-servo motor** to pivot the robot's head structure directly toward the tracked hand path.
*   **Mechanical Boundary Limiting:** Restricts physical servo sweeps strictly to a safe structural window of **±45° (90° total)**.

### 🛡️ 4. Safety & Edge Avoidance Subsystem
*   **Drop-Off Fall Prevention:** Continuous surface scanning using downward-pointing edge distance sensors.
*   **High Priority Emergency Stop:** Overrides and halts all active drive routines instantly upon edge detection to prevent table falls.

### 🔋 5. Power Distribution & Peripheral Charging Subsystem
*   **Device Power Auxiliary:** Outputs dedicated multi-rail power optimized for charging gadgets like a **Smartphone, AirPods, and Smartwatch**.
*   **Internal Energy Management:** Regulates the central **Li-ion / LiPo storage packs** with safe battery charging profiles and low-voltage protection.

### 📺 6. User Feedback & Multimedia Subsystem
*   **Visual Expression:** Renders animated eyes, status notifications, and interface cues over an integrated **OLED screen**.
*   **Acoustic Indication:** Delivers program-defined status sounds and audio feedback using a micro **buzzer or speaker assembly**.
*
