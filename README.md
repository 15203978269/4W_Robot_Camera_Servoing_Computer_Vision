
# **Vision-Based Robot Car**

## **Project Overview**
Autonomous 4WD robot that detects objects using YOLO vision and smoothly approaches them. Raspberry Pi 5 handles computer vision while ESP32 manages motor control.

---

## **Raspberry Pi 5 - Vision Controller** (`robot_controller.py`)

**Core Functions:**
- Real-time object detection using YOLO neural network
- Smart tracking with miss-detection handling
- Size-based speed control (slows down when close to object)
- Serial communication with ESP32

**Key Features:**
- Processes camera frames at 10-15 FPS
- Maintains tracking during brief detection losses
- Calculates differential steering commands
- Prevents overshoot by slowing near objects

---

## **ESP32 - Motor Controller** (`robot_motor_controller.ino`)

**Core Functions:**
- Smooth motor acceleration/deceleration
- Differential steering for 4WD movement
- Safety timeout handling
- PWM-based speed control

**Key Features:**
- Implements motion smoothing for jerk-free movement
- Independent left/right motor control
- Auto-stop on communication loss
- Hardware-level motor protection

---

## **System Integration**

**Communication:**
- Serial protocol at 115200 baud
- Commands: `"action,left_speed,right_speed"`
- Real-time coordination between vision and motion

**Performance:**
- Smooth object tracking and approach
- Adaptive speed based on distance
- Robust to temporary vision loss
- Safe motor operation
