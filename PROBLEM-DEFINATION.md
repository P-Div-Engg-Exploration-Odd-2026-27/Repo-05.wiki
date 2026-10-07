# PROBLEM DEFINITION

### OBJECTIVES
Design an **automatic, hand gesture-controlled desktop companion robot** primarily intended for entertainment, desk organization, and interactive demonstration. The system provides a **simple, touchless, and user-friendly control interface** that allows seamless interaction between the user and the desktop environment.

### FUNCTIONS
* **Gesture Tracking:** The design includes a specialized processing module and sensor array interface for real-time proximity and hand gesture tracking.
* **Responsive Articulation:** The robot detects hand position vectors and dynamically rotates its head assembly in the corresponding direction using an active servo link.
* **Omnidirectional Locomotion:** The mobility framework drives the chassis toward or away from the user using precise Mecanum wheel vectors.
* **Signal Conditioning:** The system utilizes robust noise filtering algorithms within the firmware to prevent false triggering from ambient desk lighting.
* **Surface Compatibility:** The mechanical drivetrain operates optimally on smooth, flat indoor surfaces such as office desks and tabletops.

### CONSTRAINTS
* **Budget:** The total prototype development cost must not exceed **₹2,200** (optimized by removing the wireless charging module).
* **Dimensions:** The physical footprint must remain compact for desktop placement, measuring approximately **120 mm (width) × 150 mm (length) × 85 mm (height)**.
* **Latency:** The control loop must process sensor inputs and trigger a motor response within **1 second**.
* **Detection Workspace:** The infrared sensor array must reliably track hand placements within an optimal range of **10 cm to 30 cm** (approx. 0.3 to 1 foot).
* **Power Dynamics:** The system requires a operational battery runtime of approximately **1 hour**, with a targeted wired charging duration not exceeding **40 minutes**.
* **Reliability Target:** The tracking firmware must achieve at least **90% accuracy** in recognizing defined directional hand movements.

### PROBLEM DEFINITION SUMMARY
The objective of this project is to design a lightweight, user-friendly hand gesture-controlled companion robot for desktop entertainment and interactive utility. The robot will be developed within a strict budget of **₹2,200**, maintaining a small footprint of **120x150x85 mm** to avoid cluttering workspaces. It features a target battery life of **1 hour** with a fast-charging window under **40 minutes**. Operating effectively on smooth, flat desk surfaces, it detects hand gestures within a **10–30 cm** range with a minimum **90% accuracy threshold**. The bot translates these gestures into real-time physical actions: rotating its head assembly toward the user, utilizing its omnidirectional drivetrain to follow movements seamlessly, and responding dynamically within **1 second** to user presence.
