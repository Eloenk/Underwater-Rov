# ArduSub Compassless (No-Magnetometer) Configuration

This document explains why compasses are omitted in underwater ROV operations, how to configure the Extended Kalman Filter (EKF3) for gyro-only yaw estimation, and how to configure pre-arm checks.

---

## 🧲 Why Underwater ROVs Must Run Compassless

In subsea robotics, magnetic compasses are fundamentally unreliable and frequently trigger catastrophic flight controller errors:

1. **Ferrous Structure Distortion**:
   - ROVs routinely inspect steel pilings, ship hulls, submerged pipelines, and harbor bulkheads. These structures distort the Earth's geomagnetic field vectors, causing immediate EKF compass variance alerts and violent uncontrolled spinning in heading hold modes.
2. **High-Current DC Thruster Interference**:
   - 8 brushless thrusters draw between 40A and 150A during rapid maneuvering. High-current DC conduits running through the electronics enclosure generate localized electro-magnetic fields proportional to throttle position.
3. **Indoor / Test Tank Distortion**:
   - Testing inside concrete pools or steel test tanks warps heading references.

Running in **compassless mode** eliminates these failures, utilizing high-performance MEMS gyroscopes for smooth relative heading tracking.

---

## ⚙️ Complete Parameter Configuration

Apply these parameters in QGroundControl or load them via the default parameter file:

### 1. Disable the Compass Subsystem Completely
```text
COMPASS_ENABLE = 0
COMPASS_USE = 0
COMPASS_USE2 = 0
COMPASS_USE3 = 0
COMPASS_AUTODEC = 0
```
- Completely halts all I2C/SPI communication with onboard or external magnetometers.
- Prevents magnetometer driver execution and eliminates compass sensor health warnings.

### 2. Configure EKF3 for Gyro-Only Yaw Source
In ArduPilot 4.1+, navigation sources are managed by the `EK3_SRC` parameters:
```text
EK3_SRC1_YAW = 0
```
*(Setting `EK3_SRC1_YAW = 0` configures the EKF3 state estimator to use `None` as its yaw source. The estimator integrates the 3-axis angular rate gyroscopes for relative heading estimation without forcing convergence to a geomagnetic vector)*

### 3. Ensure Robust IMU Gyro Bias Calibration on Boot
Because yaw relies on gyro integration, accurate zero-rate bias calibration on power-up is essential:
```text
INS_GYR_CAL = 1
```
- During boot, ArduSub samples the gyroscopes while the vehicle is stationary to compute zero-offset calibration.
- **Operational Requirement**: Keep the ROV still for 3–5 seconds after powering on until the companion daemon receives the first solid MAVLink telemetry heartbeat.

### 4. Configure Pre-Arm Checks
To prevent bootloader lockouts from missing compass calibrations:
```text
ARMING_CHECK = 1
```
When `COMPASS_ENABLE = 0`, ArduSub automatically bypasses compass pre-arm requirements. If manual masking is required, disable bit 2 (Compass) by subtracting `4` from `ARMING_CHECK` or setting:
```text
ARMING_CHECK = 65531
```
*(Bitmask 65531 enables all safety checks—barometer, parameters, hardware safety—while strictly masking out the magnetometer check)*

---

## 🎯 Operational Behavior in Compassless Mode

| Autopilot Mode | Behavior without Compass | Operational Viability |
| :--- | :--- | :--- |
| **MANUAL** | Direct open-loop thruster control; no stabilization or heading hold. | 100% Viable (standard inspection mode) |
| **STABILIZE** | Self-levels pitch and roll using gravity vectors from accelerometers. Free yaw rotation. | 100% Viable (recommended for transit) |
| **ALT_HOLD** | Maintains depth using the external pressure barometer (MS5837) while self-leveling pitch and roll. | 100% Viable (rock-solid inspection hold) |
| **POSHOLD** | Holds depth and maintains relative yaw heading using gyro integration. | Viable for short-to-medium durations. Small heading drift (~1°–2° per minute) may occur over time. |

---

## 💡 Topside Heading Alignment (QGroundControl)

Without an absolute magnetic compass, the QGroundControl heading indicator displays relative vehicle heading starting from 0° (North) upon power-up.

- If absolute geographic heading is required during a mission, heading can be injected from a topside GPS/compass orientation or acoustic USBL positioning system via the companion computer's MAVLink bridge.
