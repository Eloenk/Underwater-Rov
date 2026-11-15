# ArduSub Custom Firmware Architecture & Integration

This directory contains the custom firmware definitions, parameter configurations, and build specifications for the ROV Flight Controller interfacing with the Orange Pi 4 Pro companion computer.

---

## 🧭 Hardware Architecture & Communication Topology

The ROV uses a distributed processing model where high-rate motor actuation and low-level inertial sensing occur on a dedicated real-time microcontroller flight controller (e.g. STM32 H7/F7/F4), while high-level telemetry routing, camera video distribution, and NPU crack detection occur on the Orange Pi 4 Pro (Linux ARM64):

```
+-------------------------------------------------------------+
|                     TOPSIDE GROUND STATION                   |
|                   QGroundControl / Web Browser              |
+------------------------------+------------------------------+
                               |
                               | Tether (Ethernet 100BASE-TX)
                               v
+-------------------------------------------------------------+
|             ORANGE PI 4 PRO COMPANION COMPUTER              |
|                                                             |
|   +-----------------------+     +-----------------------+   |
|   |  Go Companion Daemon  |     | Python NPU AI Engine  |   |
|   |  - MAVLink Router     |     | - Port 8082 Stream    |   |
|   |  - Port 8080 Web UI   |     | - VIP9000 Detection   |   |
|   |  - Port 8081 MJPEG    |     +-----------+-----------+   |
|   +-----------+-----------+                 |               |
|               |                             |               |
|               | UDP 127.0.0.1:14550         |               |
+---------------+-----------------------------+---------------+
                |
                | Hardware USB Serial (/dev/ttyACM0) or
                | Dedicated UART (/dev/ttyS1) at 115200/921600 baud
                v
+-------------------------------------------------------------+
|          CUSTOM ARDUSUB FLIGHT CONTROLLER (STM32)           |
|                                                             |
|   +-----------------------+     +-----------------------+   |
|   | EKF3 State Estimator  |     | DShot Motor Actuator  |   |
|   | - Gyro Yaw Integration|     | - DShot300 / DShot600 |   |
|   | - Depth Barometer     |     | - Bi-directional RPM  |   |
|   | - COMPASS DISABLED    |     | - Center Throttle 3D  |   |
|   +-----------------------+     +-----------+-----------+   |
+---------------------------------------------+---------------+
                                              |
                          DShot Digital Bus   | 8 Thrusters (PWM 1-8)
                                              v
+-------------------------------------------------------------+
|             8x BLHELI_S / BLUEJAY / BLHELI_32 ESCs          |
|                 Reversible 3D Mode Thrusters                |
+-------------------------------------------------------------+
```

---

## 📁 Directory Index

1. [CUSTOM_BUILDER_GUIDE.md](file:///c:/Users/Theotherguy.THEOTHERGUY/Downloads/FACK/ROV/ardusub/CUSTOM_BUILDER_GUIDE.md)
   Step-by-step procedure to generate and build custom ArduSub binaries using the online ArduPilot Custom Firmware Builder (`custom.ardupilot.org`) or local `waf` toolchain.

2. [FEATURE_SHAVING.md](file:///c:/Users/Theotherguy.THEOTHERGUY/Downloads/FACK/ROV/ardusub/FEATURE_SHAVING.md)
   Comprehensive audit of all extraneous ArduPilot components to strip out (Compass, GPS, Optical Flow, Terrain, Avoidance, Parachute, RC protocols), cutting binary footprint and freeing MCU execution time.

3. [DSHOT_MOTOR_SETUP.md](file:///c:/Users/Theotherguy.THEOTHERGUY/Downloads/FACK/ROV/ardusub/DSHOT_MOTOR_SETUP.md)
   Electrical wiring requirements, flight controller timer groups, ESC firmware configuration (Bluejay/BLHeli_32 bidirectional 3D mode), and ArduSub motor mapping parameters.

4. [COMPASSLESS_CONFIGURATION.md](file:///c:/Users/Theotherguy.THEOTHERGUY/Downloads/FACK/ROV/ardusub/COMPASSLESS_CONFIGURATION.md)
   Deep dive on running ArduSub without a magnetometer, configuring EKF3 for gyro-only yaw estimation, and masking pre-arm verification gates.

5. [rov_ardusub_dshot.parm](file:///c:/Users/Theotherguy.THEOTHERGUY/Downloads/FACK/ROV/ardusub/rov_ardusub_dshot.parm)
   Production-ready parameter default file configuring DShot300, 8-thruster frame, disabled compass, and high-rate MAVLink streaming for the Orange Pi 4 Pro.

6. [custom_build_options.json](file:///c:/Users/Theotherguy.THEOTHERGUY/Downloads/FACK/ROV/ardusub/custom_build_options.json)
   Machine-readable feature flags configuration for reproducing the stripped build.
