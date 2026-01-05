# Hardware Components List

This document lists the primary hardware components used in the amphibious drone prototype.
The selection was made based on availability, budget constraints, and compatibility.

---

## Propulsion System

### 1. Brushless DC Motors (BLDC)
- Quantity: 4
- Rating: 920 KV
- Battery Compatibility: 4S LiPo → Nominal Voltage: 14.8 V
- Purpose: Provides lift and thrust for flight mode

---

### 2. Electronic Speed Controllers (ESC)
- Current Rating: 35A
- Battery Support: Up to 5S
- BEC Output: 5V (approx. 4.25V regulated)
- Purpose: Controls motor speed and direction for each BLDC motor

---

### 3. Propellers
- Quantity: 4
- Type: Multirotor propellers (clockwise and counter-clockwise pairs)
- Material: Carbon (standard hobby-grade)
- Purpose:
  - Converts motor torque into lift
  - Determines thrust efficiency and flight stability
- Notes:
  - Propeller size selected to balance thrust and power consumption
  - Propeller matching is critical for vibration reduction

---

## Control & Processing

### 4. Flight Controller (FC)
- Type: STM32-based flight controller
- Purpose:
  - Stabilization
  - Sensor integration
  - Flight control logic
- Status: Successfully configured for basic flight mode

---

## Power System

### 5. Battery
- Type: Lithium Polymer (LiPo)
- Rating: 4S
- Purpose: Primary power source for motors and onboard electronics

---

### 6. Power Distribution System
- Components:
  - Power Module
  - Power Distribution Board (PDB) or integrated wiring harness
- Purpose:
  - Distributes battery power evenly to all ESCs
  - Provides regulated voltage to the flight controller
  - Enables voltage and current monitoring
- Importance:
  - Ensures electrical safety
  - Prevents voltage drops during high current draw

---

## Mechanical Structure

### 7. Frame
- Type: Quadcopter frame
- Material: Lightweight composite / plastic
- Purpose:
  - Structural support for motors, electronics, and battery
  - Maintains fixed motor geometry for stable flight
- Design Considerations:
  - Weight optimization
  - Space for future waterproofing
  - Structural rigidity to reduce vibration

---

## Communication System

### 8. Radio Receiver
- Purpose: Receives control signals from the transmitter
- Status: Functional during flight testing

---

### 9. Radio Transmitter
- Purpose: Manual control of drone movement and throttle
- Usage: Used for initial testing and flight mode operation

---

## Navigation & Safety

### 10. GPS Module
- Purpose:
  - Position tracking
  - Future autonomous navigation
- Status: Installed, not yet fully utilized

---

### 11. Buzzer
- Purpose:
  - Audio alerts
  - Drone location assistance
  - Error signaling

---

## Notes
- Waterproofing of components is a major challenge for float and dive modes.
- Current configuration supports **Flight Mode only**.
- Float Mode and Dive Mode will require additional mechanical and electrical modifications.

---

## Future Additions – Dive Mode
- Waterproof casing for electronics
- Underwater-rated motors or propeller sealing
- Pressure-resistant sensors for dive mode
