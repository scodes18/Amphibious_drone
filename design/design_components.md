# System Design – Amphibious Drone Prototype

This document describes the **conceptual and preliminary design** of an amphibious
drone intended for operation in air, on the water surface, and underwater.
The design focuses on system integration, feasibility analysis, and identification
of key engineering challenges.

---

## Design Objectives

The primary objectives of the system design were:

- Enable stable aerial flight using a quadrotor configuration
- Explore feasibility of water surface operation (float mode)
- Conceptually plan underwater operation (dive mode)
- Maintain modularity for future improvements
- Use available university-provided resources effectively

The design intentionally prioritizes **learning and experimentation** over
full-scale deployment.

---

## High-Level System Architecture

The drone system is divided into the following subsystems:

- Mechanical Structure
- Propulsion System
- Power System
- Control & Software System
- Communication & Safety System

Each subsystem was designed independently and later integrated
to form a working aerial platform.

---

## Mechanical Design

### Frame Design
- Quadcopter (X-configuration) frame
- Lightweight structure to support motors, electronics, and battery
- Provides fixed motor geometry for stable flight

### Design Considerations
- Structural rigidity to minimize vibration
- Sufficient space for electronics and wiring
- Potential allowance for future waterproof enclosures

---

## Propulsion System Design

### Air Propulsion
- Four BLDC motors mounted on frame arms
- Counter-rotating propellers for torque balance
- ESCs independently control motor speed

### Design Rationale
- Quadrotor configuration chosen for simplicity and stability
- Allows independent control of roll, pitch, and yaw
- Well-supported by existing flight control software

---

## Power System Design

- 4S LiPo battery as the main power source
- Power distributed to ESCs via power module
- Regulated voltage supplied to flight controller

### Design Constraints
- High current demand during takeoff
- Need to prevent voltage drop during sudden throttle changes
- Weight limitations affecting flight time

---

## Control System Design

### Flight Control
- STM32-based flight controller
- IMU-based stabilization (gyroscope + accelerometer)
- Manual radio control via transmitter and receiver

### Control Philosophy
- Closed-loop stabilization for flight mode
- Manual control prioritized for safety and testing
- Autonomous features deferred to future iterations

---

## Float Mode – Conceptual Design

Float mode was designed at a **conceptual level**.

### Intended Behavior
- Drone lands on water surface
- Maintains buoyant stability
- Motors disabled or limited during floating

### Key Challenges Identified
- Waterproofing electronic components
- Maintaining center of mass above center of buoyancy
- Added flotation increasing system weight

Float mode remains under development due to these challenges.

---

## Dive Mode – Conceptual Design

Dive mode is planned as a **future extension**.

### Intended Capabilities
- Full waterproof enclosure
- Underwater propulsion
- Pressure-resistant structure

### Major Design Constraints
- Specialized underwater motors required
- Sealing rotating shafts
- Increased drag and control complexity

Dive mode was not implemented due to cost and hardware limitations.

---

## Design Trade-Offs

Several trade-offs were identified during the design process:

- Weight vs waterproofing
- Modularity vs structural complexity
- Feature completeness vs system reliability

The design scope was intentionally constrained to ensure
successful implementation of at least one operational mode.

---

## Design Learnings

- System-level design is critical before implementation
- Mechanical, electrical, and software systems are tightly coupled
- Environmental changes drastically affect design requirements
- Honest limitation analysis is part of good engineering practice

---

## Conclusion

The system design establishes a foundation for an amphibious drone
while clearly identifying the challenges involved in extending aerial
platforms to aquatic environments. The design reflects a learning-focused
approach and provides a roadmap for future development.