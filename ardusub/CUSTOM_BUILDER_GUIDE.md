# ArduSub Custom Builder Walkthrough

This guide details how to build and flash a custom, stripped-down ArduSub firmware using both the official web-based **ArduPilot Custom Firmware Builder** and the command-line **waf** build system.

---

## 🌐 Method 1: Web-Based Custom Builder (`custom.ardupilot.org`)

The official ArduPilot Custom Firmware Server allows you to customize compile-time features without installing an ARM GCC toolchain locally.

### Step 1: Access the Custom Build Portal
Navigate to:
```
https://custom.ardupilot.org/
```

### Step 2: Vehicle & Release Selection
1. **Vehicle Type**: Select `Sub`.
2. **Version / Branch**: Select the latest stable release (e.g. `Sub-4.5` or `Sub-stable`). If testing bleeding-edge bidirectional DShot patches, select `master`.

### Step 3: Hardware Board Selection
Select the target hardware board matching your physical flight controller:
- **Pixhawk 1 / 2.4.8 (FMUv3)**: Select `Pixhawk1` or `fmuv3`
- **Pixhawk 4 / 4 Mini**: Select `Pixhawk4` or `PH4-mini`
- **Cube Autopilots**: Select `CubeBlack`, `CubeOrange`, or `CubeOrangePlus`
- **Matek Systems (recommended for compact ROVs)**:
  - `MatekH743-bdshot` (Direct high-speed timer DShot on all motor pins)
  - `MatekF405-TE` / `MatekF405-bdshot`
- **Holybro Kakute**: Select `KakuteH7` or `KakuteH7Mini`

### Step 4: Configuring Feature Flags

#### 1. Enable Motor & Actuator Protocols
- [x] **DShot**: Check `ENABLE_DSHOT` (Allows DShot150, DShot300, DShot600 digital ESC protocols)
- [x] **Bidirectional DShot**: Check `HAL_WITH_BIDIR_DSHOT` (Enables ESC telemetry feedback over signal line)
- [x] **ESC Telemetry & 3D Commands**: Check `AP_BLHELI_SUPPORTED` / `AP_BLHELI_BOOTLOADER_ENABLED` (Required for ArduSub to transmit `DSHOT_CMD_3D_MODE` and enable `SERVO_BLH_3DMASK = 255` for reversible thruster channels)

#### 2. Disable Extraneous Sensors & Peripherals
- [ ] **Compass / Magnetometer**: **UNCHECK** `AP_COMPASS_ENABLED` (Crucial: Prevents EKF divergence from magnetic distortion)
- [ ] **GPS / GNSS**: **UNCHECK** `AP_GPS_BLKP_ENABLED` (Water attenuates RF signals; eliminates GPS driver threads)
- [ ] **Terrain Database**: **UNCHECK** `AP_TERRAIN_AVAILABLE`
- [ ] **Optical Flow**: **UNCHECK** `AP_OPTICALFLOW_ENABLED`
- [ ] **Proximity / Avoidance**: **UNCHECK** `AP_PROXIMITY_ENABLED`
- [ ] **Airspeed / Wind Vane**: **UNCHECK** `AP_AIRSPEED_ENABLED`
- [ ] **Parachute**: **UNCHECK** `AP_PARACHUTE_ENABLED`
- [ ] **Landing Gear**: **UNCHECK** `AP_LANDINGGEAR_ENABLED`
- [ ] **Winch**: **UNCHECK** `AP_WINCH_ENABLED`
- [ ] **Wheel Encoders**: **UNCHECK** `AP_WHEEL_ENCODER_ENABLED`
- [ ] **Beacon / Pozyx**: **UNCHECK** `AP_BEACON_ENABLED`
- [ ] **Internal Combustion Engine / EFI**: **UNCHECK** `AP_ICENGINE_ENABLED`, `AP_EFI_ENABLED`

#### 3. Shave Extraneous Radio Telemetry Decoders
- [ ] **FrSky D-Port / S-Port**: **UNCHECK**
- [ ] **Spektrum Satellite**: **UNCHECK**
- [ ] **TBS CRSF / ELRS**: **UNCHECK**
- [ ] **Graupner HoTT**: **UNCHECK**
*(Control is transmitted via MAVLink over the tether; RC receiver parsing adds unneeded interrupt overhead)*

### Step 5: Build Generation & Download
1. Click **Submit** / **Generate Firmware**.
2. The cloud server invokes the ARM toolchain and compiles the binary.
3. Download the generated `.apj` package (e.g. `ardusub-custom.apj`).

---

## ⚡ Method 2: Local Compilation with `waf`

For offline workflows or custom hardware definitions (`hwdef.dat`):

### 1. Clone the ArduPilot Source Tree
```bash
git clone --recurse-submodules https://github.com/ArduPilot/ardupilot.git
cd ardupilot
```

### 2. Configure Board with Custom Defines
Create an override definition file `custom_features.h`:
```c
#define AP_COMPASS_ENABLED 0
#define AP_GPS_BLKP_ENABLED 0
#define AP_TERRAIN_AVAILABLE 0
#define AP_OPTICALFLOW_ENABLED 0
#define AP_PROXIMITY_ENABLED 0
#define AP_PARACHUTE_ENABLED 0
#define AP_LANDINGGEAR_ENABLED 0
#define AP_WINCH_ENABLED 0
#define AP_BEACON_ENABLED 0
#define AP_AIRSPEED_ENABLED 0
#define HAL_DSHOT_ENABLED 1
```

Configure with waf:
```bash
./waf configure --board MatekH743-bdshot --extra-hwdef ardusub/custom_hwdef.dat
```

### 3. Compile the Sub Binary
```bash
./waf sub
```
The compiled output is saved to:
```
build/<board-name>/bin/ardusub.apj
```

---

## 📲 Flashing the Firmware to the Flight Controller

### Using QGroundControl
1. Connect the flight controller via USB to your development computer.
2. Launch **QGroundControl**.
3. Open **Vehicle Setup (Gear Icon)** -> **Firmware**.
4. Disconnect and reconnect the flight controller USB cable to trigger bootloader detection.
5. In the right-hand options panel, check **Advanced settings**.
6. Select **Custom firmware file...** from the dropdown menu.
7. Click **OK**, browse to your downloaded `ardusub-custom.apj` file, and confirm.
8. Wait for the erase, write, and verify cycles to complete.

### Using Command-Line Uploader (`uploader.py`)
From the ArduPilot tools directory:
```bash
python3 Tools/scripts/uploader.py --port /dev/ttyACM0 build/MatekH743-bdshot/bin/ardusub.apj
```
