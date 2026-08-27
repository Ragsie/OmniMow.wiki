
Here is the complete overview of all components, controllers, and wiring used for the mower and the RTK base station.

## 1. Hardware & Components (Bill of Materials)
*(PARTS LIST IS NOT FINAL!)*

| Category | Component / Model | Qty | Purpose in Project | Link |
| :--- | :--- | :---: | :---: | :--- |
| **GNSS / RTK** | Quectel LC29H(BS) | 1 | Fixed base station module (generates RTCM3). | [Link](https://www.aliexpress.com/item/1005009996916880.html) |
| **GNSS / RTK** | Quectel LC29H(DA) | 1 | Mounted in the rover for cm-precise positioning. | [Link](https://www.aliexpress.com/item/1005009996916880.html) |
| **GNSS / RTK** | Harxon Helix HX-103B | 2 | L1/L5 Dual-Band antennas (1x Base, 1x Rover). | [Link](https://www.aliexpress.com/item/1005011805699218.html) |
| **Communication** | EBYTE E32-900T20D-V8 | 2 | LoRa Transceiver (868/915 MHz transparent UART link). | [Link](https://www.aliexpress.com/item/1005001781777362.html) |
| **Motor Control** | Autoro Single ESC V6.7 BLDC FOC | 1 | Controls the mower motor. | [Link](https://www.aliexpress.com/item/1005012438738094.html) |
| **Motor Control** | Autoro Dual ESC V6.7 BLDC FOC | 1 | Controls the wheels motors. | [Link](https://www.aliexpress.com/item/1005010188792018.html) |
| **Power & Logic** | PLR Mini560 / Pro | 2 | Steps down battery voltage (18-28V) to clean 5V/3.3V. | [Link](https://www.aliexpress.com/item/1005005986412127.html) |
| **Power & Logic** | 230V to 5V USB Power Supply | 1 | Permanent power supply for the indoor base station. | - |
| **Power** | YOUME 5200mAh LiPo 6S 22.2V XT60 | 1 | Main battery power for the robot. | [Link](https://www.aliexpress.com/item/1005009973865436.html) |
| **Power & Logic** | Daly Smart BMS 60A | 1 | Battery Management System for safe charging/discharging. | [Link](https://www.aliexpress.com/item/1005010106629071.html) |
| **Safety** | 40A Car Relay + Blade Fuse Holder | 1 | Hardware E-Stop (cuts main power when Worx shield is hit). | - |
| **Cables & Plugs** | XT60 + 12-14 AWG Silicone Wire | 1 | High-current power distribution from battery to motors. | - |
| **Cables & Plugs** | Dupont / JST Wires (24-26 AWG) | 1 | Signal lines and data connections (UART, TX/RX, I2C). | - |
| **Enclosure** | IP65/IP67 Plastic Junction Box | 1 | Waterproof housing for the outdoor base station electronics. | - |
| **Navigation** | GXIVISION stereo depth camera | 1 | Camera module used for visual navigation/obstacle detection. | [Link](https://www.aliexpress.com/item/1005004587961991.html?spm=a2g0o.cart.0.0.9b1438daTc4EAE&mp=1&pdp_npi=6%40dis%21DKK%21DKK+359.31%21DKK+305.41%21%21DKK+305.41%21%21%21%402103810f17865715723491939e0f7d%2112000029735100185%21ct%21DK%21753190223%21%211%210%21) |
| **Navigation** | BNO085 IMU | 1 | 9-axis motion sensor for accurate heading and odometry. | [Link](https://www.aliexpress.com/item/1005008036466921.html) |
| **Logic** | ESP32 Microcontroller | 2 | Low-level hardware controller (VESC communication & sensors). | [Link](https://www.aliexpress.com/item/1005009127564554.html) |
| **Logic** | SN65HVD230 CAN Communication Module | 3 | ESP TWAI Can bus converter. | [Link](https://www.aliexpress.com/item/1005009260778505.html) |
| **Logic** | Orange pi 5 pro 8gb | 1 | The central brain running ROS 2, Nav, video processing and yolo image recognition | [link](https://www.aliexpress.com/item/1005008607839499.html?spm=a2g0o.cart.0.0.9b1438daTc4EAE&mp=1&pdp_npi=6%40dis%21DKK%21DKK+2938.82%21DKK+1469.41%21%21DKK+1469.41%21%21%21%402103810f17865715723491939e0f7d%2112000045931321565%21ct%21DK%21753190223%21%211%210%21) |
| **Tools / Test** | CP2102 USB-to-UART Adapter | 1 | Used for initial PC configuration of GPS and LoRa modules. | [Link](https://www.aliexpress.com/item/1005008880984585.html) |

### Hardware Selection Notes

1. Storage (SD Card Warning): An A2/U3 MicroSD card can be used for initial testing, but it is prone to I/O bottlenecks and filesystem corruption during sudden power cuts or heavy Docker/ROS 2 logging.

2. Recommended Storage: An eMMC module or an M.2 SSD (NVMe or SATA) is strongly recommended for long-term stability and reliability. (if using SATA see [here](https://github.com/Ragsie/OpenMow-AI/wiki/3-%F0%9F%92%BB-Software-Installation#-booting-orange-pi-5-pro-from-an-m2-sata-ssd))

3. Main Brain (SBC): The Orange Pi 5 Pro was selected due to its integrated M.2 slot and dedicated NPU for AI offloading.

4. Architecture Alternative: A small Mini PC (e.g., Intel N100) or an SBC with integrated M.2 is preferred over a Raspberry Pi setup, as the Pi requires too many add-on HATs (for NVMe, CAN-bus, etc.), increasing wiring clutter and failure points.

---

## 2. System Diagrams

### 🔌 Power Distribution (Power Bus)
```text
=================================================================================
                            POWER DISTRIBUTION (POWER BUS)
=================================================================================

  [ 6S LiPo Battery (22.2V nominal / 25.2V full) ]
               │
               ▼
      [ Daly 6S BMS (60A) ]
               │
               ▼
      [ 40A Main Fuse ]
               │
      ┌────────┴────────────────────────┬─────────────────────────────────┐
      │ (22.2V Main Bus)                │                                 │
      ▼                                 ▼                                 ▼
 [ Autoro Dual ESC ]          [ Automotive Relay / E-Stop ]     [ Optional 3A-5A Fuse ]
 (Drive Motors L + R)                   │                                 │
                                        ▼                         ┌───────┴───────┐
                              [ Autoro Single ESC ]               ▼               ▼
                              (Mower Motor)               [ Mini560 Pro ]  [ Mini560 Pro ]
                                                           (For Pi 4B)     (Electronics)
                                                                  │               │
                                                                  ▼               ▼
                                                          [ Pi 4B (5V) ]   [ ESP32/Sens ]
```

### 🔀 Data & Signal Flow
```text
=================================================================================
                      DATA & SIGNAL FLOW (ROS 2 & SENSORS)
=================================================================================

 BASE STATION (Stationary in garden/house):
 [ 230V -> 5V ] ──> [ Quectel LC29H (BS) ] ──> [ E32 LoRa Tx ] ──( 868 MHz Radio )──┐
                          │                                                       │
                     (Harxon Ant.)                                                │
                                                                                  │
──────────────────────────────────────────────────────────────────────────────────│
 ROVER / ROBOT:                                                                   │
                     (Harxon Ant.)                                                │
                          │                                                       │
 [ EBYTE E32 LoRa Rx ] ───┴──> [ Quectel LC29H (DA) ]                             │
                                       │                                          │
                                  (USB / NMEA)                                    │
                                       ▼                                          │
 [ Pi Camera IMX219 ] ──(CSI Cable)──> [ Raspberry Pi 4B ] <──────────────────────┘
 [ BNO085 IMU ] ───────(I2C - Pin 3,5)─>   (ROS 2 / Nav2)
 [ 2x VL53L5X ToF ] ───(I2C + XSHUT)──>      │
                                             │ (USB Serial - micro-ROS @ 921600 baud)
                                             ▼
                                    [ ESP32 Drive MCU ]
                                             │
                                       (CAN-bus / TWAI)
                                             │
                                ┌────────────┴────────────┐
                                ▼                         ▼
                       [ Autoro Dual ESC ]       [ Autoro Single ESC ]
                       (Wheels L+R Encoder)       (Mower Telemetry)
```

---

## 3. Hardware Wiring Reference & Pinouts

### ESP32 to VESC (CAN-bus via SN65HVD230 Transceiver 3.3V)
*   `ESP32 3.3V`  -> `Transceiver VCC`
*   `ESP32 GND`   -> `Transceiver GND`
*   `ESP32 GPIO 5`-> `Transceiver TX`
*   `ESP32 GPIO 4`-> `Transceiver RX`
*   `Transceiver CAN H & L` -> `VESC 1` -> `VESC 2` *(Daisy chained)*

### Orange Pi 5 Pro to USB Devices
*   `GXIVISION Stereo Camera` -> `USB 3.0 Port`
*   `ESP32` -> `USB 2.0 Port`
