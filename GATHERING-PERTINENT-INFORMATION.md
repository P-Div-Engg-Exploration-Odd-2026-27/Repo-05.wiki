# The Mecanum Wheeled Robot

The Mecanum Wheeled Robot is an advanced robotic system designed to achieve omnidirectional movement. Instead of traditional wheels, the robot utilizes a specialized Mecanum wheel configuration to move in any direction—including sideways, diagonally, and spinning in place—improving adaptability and maneuverability on flat or uneven terrains. The model integrates a coordinated motor system, hand-tracking sensor automation, and an electronic control system for stable operations.

---

## Movement (Locomotion) System

The robot uses a **four-wheel Mecanum drive mechanism** in which each wheel moves independently to achieve highly agile omnidirectional locomotion.
* **Actuators:** The wheels are driven by BO (Battery Operated) Motors, which provide high-torque, controlled angular motion.
* **Locomotion Pattern:** Vectoring algorithms manage the individual speeds and directions of the four motors, ensuring the machine maintains balance and precision while moving forward, strafing sideways, or turning smoothly.

---

## Hand Tracking & Automation System

To support intuitive interaction and navigation, the machine is equipped with an **IR Array Sensor system** that enables reactive movements.
1. The sensor array continuously reads changes in proximity, tracking human hand gestures and presence.
2. When hand gestures or objects are detected within the defined active zone, feedback is sent immediately to the central controller.
3. The microcontroller prompts the system to stop, alter its direction, or rotate its sensor head using an integrated SG90 servo motor to keep tracking the user.

---

## Control & Operation System

The **ESP32 / Arduino microcontroller** functions as the central control unit.
* It receives input signals from the IR array sensors and processes them to control the BO drive motors and the SG90 servo head in real time.
* The microcontroller stores the kinematics algorithm and coordinates overall vector movements based on programmed logic.
* The system is powered by an efficient **18650 Battery** setup and includes a **USB Wired Port** for reliable baseline charging and standalone operational mobility.

---

## Applications

* Educational demonstration of omnidirectional movement and kinematics
* Robotics and automation training
* Search and inspection in tight or restricted environments
* Gesture-controlled companion/assistance robotic concept development

---

## Some basic components of the robot

| Sl. No. | Component | Description |
| :---: | :--- | :--- |
| 1 | Controller (ESP32 / Arduino) | Main processing unit that runs the movement and sensor code. |
| 2 | Mecanum Wheels | Allows full omnidirectional movement including strafing sideways. |
| 3 | BO Motors | High-torque DC drive motors used to power individual wheels. |
| 4 | SG90 Servo | Compact actuator used for precise rotating head movements. |
| 5 | IR Array Sensors / ADPS 9960 | Sensor suite utilized for gesture tracking and hand interaction. |
| 6 | 18650 Battery / Power Bank | High-density rechargeable power cell configuration for cordless operation. |
| 7 | USB Wired Port | Standard localized interface for power delivery and system charging. |
| 8 | Buzzer/Beeper | Audio indicator module providing operational status alerts and sound cues. |
| 9 | Screen | To display the interactive eyes expression. |