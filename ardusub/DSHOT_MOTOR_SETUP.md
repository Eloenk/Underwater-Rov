# ArduSub DShot Digital ESC & Motor Configuration

This document covers hardware timer requirements, ESC firmware setup (Bluejay / BLHeli_32 / AM32), parameter configuration, and thruster frame matrices for operating underwater thrusters with DShot.

---

## ⚡ Why DShot for Underwater ROVs?

Traditional analog PWM (1100µs – 1900µs with 1500µs neutral) suffers from significant drawbacks in underwater robotics:
1. **Calibration Drift**: ESC internal RC oscillators drift with temperature variations between air (25°C) and cold deep water (4°C–12°C), causing neutral thruster spin creep.
2. **Zero Throttle Precision**: DShot uses a 16-bit digital frame (11-bit throttle value, 1 telemetry bit, 4-bit CRC). Value 0 = Disarmed, Values 48–2047 = Throttle command.
3. **No Calibration Needed**: Because throttle is communicated digitally as an integer, ESC throttle range calibration is eliminated.
4. **Bidirectional DShot (RPM Telemetry)**: The ESC sends real-time motor RPM back over the same signal wire, allowing ArduSub to monitor thruster cavitation or weed/sediment fouling.

---

## 🔌 Hardware Timer Groups & Flight Controller Pinouts

DShot requires microsecond-precision DMA bursts from the microcontroller timer channels. All motor outputs in a timer group must share the same protocol:

### 1. Matek Systems (H743 / F405-TE) & Kakute H7
- **Direct MCU Timer Outputs**: All motor outputs (M1 through M8) run directly off STM32 Advanced/General Timers with dedicated DMA streams.
- **Support**: Native DShot150, DShot300, DShot600, and Bidirectional DShot across all 8 pins simultaneously.

### 2. Pixhawk 1 / Pixhawk 4 / Cube Black / Cube Orange
- **MAIN Outputs (1–8)**: Controlled by the IOMCU (STM32F100 coprocessor). Only standard PWM is supported on MAIN outputs.
- **AUX Outputs (1–6 or 1–8)**: Controlled directly by the FMU (STM32F4/F7/H7 processor). **DShot must be connected to AUX ports**.
  - AUX 1 -> Motor 1
  - AUX 2 -> Motor 2
  - ...
  - AUX 6 or AUX 8 -> Motor 8 (on boards exposing 8 FMU outputs)

---

## 🛠️ ESC Firmware Setup: Reversible 3D Mode

ROV thrusters require instantaneous forward and reverse thrust. Standard drone ESCs are configured for unidirectional spin and must be reconfigured:

### 1. BLHeli_S Hardware
1. Connect the flight controller to your computer with the ESCs powered.
2. Open the web-based **ESC-Configurator** (`https://esc-configurator.com/`) in Chromium / Edge.
3. Select **Bluejay** firmware (v0.19 or later).
4. Flash all ESCs with the appropriate layout (e.g. `G-H-30`, `48kHz` or `24kHz` PWM frequency).
5. In settings, configure:
   - **Motor Direction**: `Bidirectional 3D` (or `Bidirectional Soft`)
   - **Brake on Stop**: Enabled
   - **Startup Power**: Set between 0.125 and 0.25 to prevent inrush current spikes in water.

### 2. BLHeli_32 Hardware
1. Launch **BLHeliSuite32**.
2. Connect to the flight controller via MAVLink / USB passthrough.
3. Set **Motor Direction** to `Bidirectional 3D`.
4. Ensure **PWM Frequency** is set to 24kHz or 48kHz for acoustic noise reduction underwater.

### 3. AM32 Hardware
1. Open the AM32 web configurator.
2. Flash latest AM32 firmware.
3. Select **Motor Direction**: `Bidirectional 3D`.

---

## ⚙️ ArduSub Parameter Configuration

Apply the following parameters to enable DShot and map outputs:

### 1. Actuator Protocol
```text
MOT_PWM_TYPE = 5
```
*(Options: 4 = DShot150, 5 = DShot300, 6 = DShot600. DShot300 is recommended for subsea wiring harnesses due to signal integrity over long internal runs)*

### 2. Output Assignment (8-Thruster Vectored Frame)
```text
SERVO1_FUNCTION = 33
SERVO2_FUNCTION = 34
SERVO3_FUNCTION = 35
SERVO4_FUNCTION = 36
SERVO5_FUNCTION = 37
SERVO6_FUNCTION = 38
SERVO7_FUNCTION = 39
SERVO8_FUNCTION = 40
```
*(Function 33–40 maps outputs 1 through 8 to Motor1 through Motor8)*

### 3. DShot Digital Mask, 3D Reversible Mode & Auto-Configuration
```text
SERVO_DSHOT_ESC = 1
SERVO_BLH_AUTO = 1
SERVO_BLH_MASK = 255
SERVO_BLH_3DMASK = 255
SERVO_BLH_OTYPE = 0
```
- `SERVO_DSHOT_ESC = 1`: Designates connected ESC architecture to enable DShot command dispatches on boot.
- `SERVO_BLH_AUTO = 1`: Automatically configures pass-through and communication protocol.
- `SERVO_BLH_MASK = 255`: Binary `11111111` enabling DShot across outputs 1 through 8.
- `SERVO_BLH_3DMASK = 255`: **CRITICAL FOR ROVs**. Designates outputs 1 through 8 as **3D / Reversible channels**. 
  - Standard drone DShot maps `48–2047` strictly to unidirectional forward throttle.
  - Setting `SERVO_BLH_3DMASK = 255` splits the digital frame into subsea reversible ranges:
    - `0`: Motor disarmed / zero output
    - `48 – 1047`: Reverse thrust range (maps to 1000µs – 1499µs)
    - `1048`: Neutral center stop (maps to 1500µs center stick)
    - `1049 – 2047`: Forward thrust range (maps to 1501µs – 2000µs)
  - On startup, ArduSub dispatches the DShot `DSHOT_CMD_3D_MODE` command across the bus to configure the ESCs into reversible mode automatically.

### 4. Optional Bidirectional DShot (RPM Telemetry)
If using Bluejay / BLHeli_32 with timer-compatible flight controller pins:
```text
SERVO_BLH_BDMASK = 255
SERVO_BLH_TRATE = 14
```

---

## 🔄 Thruster Frame Layout & Motor Mapping

ArduSub supports several frame geometries via the `FRAME_CONFIG` parameter:

### Frame 1: Vectored 6DOF (BlueROV2 Heavy Configuration - 8 Thrusters)
```text
FRAME_CONFIG = 1
```

```
           FORWARD
       M1 \       / M2   (45° Vectored Horizontal)
           \     /
       M5 [V]   [V] M6   (Vertical Thrusters)

       M7 [V]   [V] M8   (Vertical Thrusters)
           /     \
       M3 /       \ M4   (45° Vectored Horizontal)
           AFT
```

- **M1**: Forward Right Horizontal (Vectored 45°)
- **M2**: Forward Left Horizontal (Vectored 45°)
- **M3**: Aft Right Horizontal (Vectored 45°)
- **M4**: Aft Left Horizontal (Vectored 45°)
- **M5**: Forward Left Vertical
- **M6**: Forward Right Vertical
- **M7**: Aft Left Vertical
- **M8**: Aft Right Vertical

*Advantages*: Provides independent 6-degree-of-freedom control (Pitch, Roll, Yaw, Surge, Sway, Heave). Allows dynamic pitch tilting for seabed and vertical structure inspections.

---

### Frame 0: Vectored Standard (BlueROV2 Standard - 6 Thrusters)
```text
FRAME_CONFIG = 0
```
- **M1–M4**: 4x Vectored Horizontal Thrusters
- **M5–M6**: 2x Vertical Thrusters

---

## 🧪 Motor Spin Direction Testing & Software Reversal

With DShot, physical motor wires do not need to be desoldered if a thruster spins in reverse:

1. Connect to QGroundControl.
2. Navigate to **Vehicle Setup** -> **Motors**.
3. Arm the system in **MANUAL** mode with the ROV secured on a dry test stand or test tank.
4. Slide each motor throttle individually:
   - For horizontal thrusters, verify that positive throttle produces forward water thrust (propels ROV forward).
   - For vertical thrusters, verify that positive throttle pushes water upward (submerges ROV downward).
5. If any motor is reversed:
   - Set parameter `MOT_<x>_DIRECTION = -1` (where `<x>` is the motor number 1–8).
   - Alternatively, toggle the direction switch for that motor index inside the ESC Configurator.
