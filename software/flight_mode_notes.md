# Flight Mode – Software & Control Notes

This document defines the **design intent, operational logic, and open design questions** for **Flight Mode** in the amphibious drone system.

Flight Mode governs vehicle behavior when operating **fully airborne**, and is distinct from:
- **Water Mode** (buoyancy and surface propulsion)
- **Transition Mode** (water ↔ air)

---

## 1. Purpose of Flight Mode

The primary objectives of Flight Mode are:
- Stable and predictable multirotor flight
- Clean handoff from and to Transition Mode
- Conservative, safety-first response to faults and edge cases

Flight Mode does not manage takeoff or water exit mechanics, but assumes those actions have completed successfully before activation.

---

## 2. Core Assumptions

- The vehicle is a **multirotor airframe** (quadrotor or similar)
- Flight Mode may only activate when all of the following conditions are met:
  - Estimated altitude exceeds a defined *airborne threshold*
  - Water-contact sensors indicate no surface contact
  - IMU, barometer, and motor ESCs report nominal operation
- Manual or autonomous control inputs are available

---

## 3. Control Architecture

### 3.1 Attitude Control
- Roll, pitch, and yaw are stabilized using PID control loops
- IMU provides primary attitude feedback
- Yaw authority may be intentionally limited during high pitch or thrust conditions to preserve stability
- Controller outputs are mixed into motor-level thrust commands

### 3.2 Altitude Control
- Primary altitude estimation is barometer-based
- Optional vertical velocity damping may be applied
- Throttle commands are filtered to reduce oscillations and step-response shocks

---

## 4. Mode Transitions

### 4.1 Entry Conditions
Flight Mode is entered when:
- Transition Mode asserts **airborne confirmed**
- Motors reach and sustain flight RPM
- No water-contact sensors are triggered

### 4.2 Exit Conditions
Flight Mode exits when:
- Pilot or autonomous logic commands landing or water entry
- Battery level crosses a defined failsafe threshold
- Critical sensor faults or loss of stability are detected

---

## 5. Safety & Failsafe Behavior

### Immediate Actions
- Immediate motor cutoff on:
  - Severe attitude divergence beyond recovery limits
  - IMU or attitude estimator failure

### Controlled Degradation
- Controlled descent on:
  - Low battery condition
  - Loss of RC or command link
- Automatic disarm upon confirmed ground or water contact

---

## 6. Open Design Questions

- How aggressively should altitude hold engage immediately after transition?
- Should limited water contact (spray or brief surface strikes) be tolerated in Flight Mode?
- What is the optimal strategy for blending yaw control during high forward pitch?

These questions should be resolved through simulation and incremental flight testing.

---

## 7. Future Enhancements

- Adaptive or gain-scheduled PID tuning
- Wind estimation and compensation
- Vision-assisted landing and obstacle awareness
- Deeper integration with autonomous navigation and mission planning

---

## 8. Design Notes

Flight Mode is intended to be **modular**, simulation-friendly, and reusable across multiple airframe revisions.  
Its robustness is a critical dependency for the long-term **amphibious drone architecture**.


## Reference Image

![Flight Mode Diagram](../images/1.jpeg)
