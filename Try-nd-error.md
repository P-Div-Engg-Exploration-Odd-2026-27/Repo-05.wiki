# Hand Gesture-Controlled Desktop Companion Robot

The objective of this project is to design an automatic, hand gesture-controlled desktop companion robot primarily intended for entertainment, desk organization, and interactive utility. The system provides a simple, touchless, and user-friendly control interface while doubling as a functional desk organizer.

## Functions

**Gesture Tracking:** The design includes a specialized processing module and sensor array interface for real-time proximity and hand gesture tracking.

**Responsive Articulation:** The robot detects hand position vectors and dynamically rotates its head assembly in the corresponding direction using an active servo link.

**Omnidirectional Locomotion:** The mobility framework drives the chassis toward or away by using chain/belt like wheels of tankers.

**Surface Compatibility:** The mechanical drivetrain operates effectively on smooth, flat desk surfaces.

## Problem Definition Summary

The objective of this project is to design a lightweight, user-friendly hand gesture-controlled companion robot for desktop entertainment and interactive utility. The robot will be developed within a strict budget of **₹2,200**, maintaining a small footprint of **100x130x90 mm**. It features a target battery life of **1 hour**. Operating effectively on smooth, flat desk surfaces, it detects hand gestures within a **10–30 cm range** with a minimum **90% accuracy threshold**. The bot translates these gestures into real-time physical actions: rotating its head assembly toward the user, utilizing its omnidirectional drivetrain to follow movements seamlessly, and responding dynamically within **2 seconds** to user presence.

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
