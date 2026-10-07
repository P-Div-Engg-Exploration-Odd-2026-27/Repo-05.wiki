# 2. Gathering Pertinent Information

[Jump to bottom](#some-basic-components-of-the-robot)

aditii-n edited this page on Jan 11 · 12 revisions

## The Gesture Robot

The Gesture Robot is an advanced, touchless desktop system designed to mimic responsive human-robot interaction. Instead of traditional physical buttons or remotes, the robot uses an infrared sensor array and computer vision to track gestures, improving interactivity and utility on home or office desks. The model integrates a coordinated head articulation mechanism, proximity tracking, and an electronic control system for stable operation.

## Functions

The robot uses a specialized processing module and sensor array interface in which each input signal moves in a synchronized sequence to maintain responsiveness. The assembly axes are driven by servo motors, which allow controlled angular motion. The interactive pattern is achieved using a programmed detection cycle that ensures the machine maintains tracking stability while moving forward, turning, or stopping.

## Function Tree

```text
                  [ Hand Gesture Companion Robot ]
                                 │
      ┌──────────────────────────┼──────────────────────────┐
      ▼                          ▼                          ▼
[ Gesture Tracking ]     [ Responsive Artic. ]     [ Omnidirect. Locomotion ]
      │                          │                          │
      ├─► APDS-9960 Array        ├─► Hand Position Vectors  ├─► Tank Chain/Belt Wheels
      ├─► ESP32 Camera Feed      ├─► Dynamic Active Servo   ├─► Smooth Desk Operation
      └─► 10-30cm Range Vector   └─► <2s Response Delay     └─► Real-Time Tracking
```

## Problem Definition Summary

The objective of this project is to design a lightweight, user-friendly hand gesture-controlled companion robot for desktop entertainment and interactive utility. The robot will be developed within a strict budget of **₹2,200**, maintaining a small footprint of **100x130x90 mm**. It features a target battery life of **1 hour**. Operating effectively on smooth, flat desk surfaces, it detects hand gestures within a **10–30 cm range** with a minimum **90% accuracy threshold**. The bot translates these gestures into real-time physical actions: rotating its head assembly toward the user, utilizing its omnidirectional drivetrain to follow movements seamlessly, and responding dynamically within **2 seconds** to user presence.

## Some basic components of the robot

| Sl. No. | Component | Description |
| :---: | :--- | :--- |
| 1 | **ESP32 with Cam** | Functions as the main control and tracking unit for parsing visual inputs. |
| 2 | **ADPS 9960** | Infrared sensor array module optimized for close-range touchless hand gesture tracking. |
| 3 | **Servo Links** | Provides active, responsive mechanical articulation for rotating the head assembly. |
| 4 | **Tank Drivetrain** | Uses a chain/belt wheel layout to facilitate robust omnidirectional tracking on desks. |
