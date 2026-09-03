For at sikre en succesfuld replikering eller opgradering af OmniMow-robotten, er her den komplette, detaljerede og professionelle **Bill of Materials (BOM)** over samtlige anvendte hardwarekomponenter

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
| **Power & Logic** | DC/DC 5v converter | 3 | Steps down battery voltage (12-28V) to clean 5V/3.3V. | [Link](https://www.aliexpress.com/item/1005005986412127.html) |
| **Power & Logic** | 230V to 5V USB Power Supply | 1 | Permanent power supply for the indoor base station. | - |
| **Power** | YOUME 5200mAh LiPo 5S 18,5V XT60 | 1 | Main battery power for the robot. | [Link](https://www.aliexpress.com/item/1005009973865436.html) |
| **Power & Logic** | Daly Smart BMS 60A | 1 | Battery Management System for safe charging/discharging. | [Link](https://www.aliexpress.com/item/1005010106629071.html) |
| **Safety** | 40A Car Relay + Blade Fuse Holder | 1 | Hardware E-Stop (cuts main power when Worx shield is hit). | - |
| **Cables & Plugs** | XT60 + 12-14 AWG Silicone Wire | 1 | High-current power distribution from battery to motors. | - |
| **Cables & Plugs** | Dupont / JST Wires (24-26 AWG) | 1 | Signal lines and data connections (UART, TX/RX, I2C). | - |
| **Enclosure** | IP65/IP67 Plastic Junction Box | 1 | Waterproof housing for the outdoor base station electronics. | - |
| **Navigation** | 8MP IMX219 Binocular Camera | 1 | Camera module used for visual navigation/obstacle detection. | [Link](https://www.aliexpress.com/item/1005006368329357.html?spm=a2g0o.order_list.order_list_main.10.59e71802k666IK) |
| **Navigation** | BNO085 IMU | 1 | 9-axis motion sensor for accurate heading and odometry. | [Link](https://www.aliexpress.com/item/1005008036466921.html) |
| **Logic** | ESP32 Microcontroller | 2 | Low-level hardware controller (VESC communication & sensors). | [Link](https://www.aliexpress.com/item/1005009127564554.html) |
| **Logic** | SN65HVD230 CAN Communication Module | 3 | ESP TWAI Can bus converter. | [Link](https://www.aliexpress.com/item/1005009260778505.html) |
| **Logic** | Radxa Dragon Q6A | 1 | The central brain running ROS 2, Nav, video processing and yolo image recognition | [link](https://www.aliexpress.com/item/1005010224206962.html?spm=a2g0o.order_list.order_list_main.5.59e71802k666IK) |
| **Tools / Test** | CP2102 USB-to-UART Adapter | 1 | Used for initial PC configuration of GPS and LoRa modules. | [Link](https://www.aliexpress.com/item/1005008880984585.html) |

### Hardware Selection Notes

1. Storage (SD Card Warning): An A2/U3 MicroSD card can be used for initial testing, but it is prone to I/O bottlenecks and filesystem corruption during sudden power cuts or heavy Docker/ROS 2 logging.

2. Recommended Storage: An NVMe SSD or eMMC module is strongly recommended for long-term stability and reliability.

3. Main Brain (SBC): The Radxa Dragon Q6A was selected due to its integrated M.2 slot and dedicated NPU for AI offloading.

4. Architecture Alternative: A small Mini PC (e.g., Intel N100) or an SBC with integrated M.2 is preferred over a Raspberry Pi setup, as the Pi requires too many add-on HATs (for NVMe, CAN-bus, etc.), increasing wiring clutter and failure points.

---