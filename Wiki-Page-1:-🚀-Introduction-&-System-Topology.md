### 1.1 Project Vision and Evolution
**OmniMow** represents a state-of-the-art, fully open-source, containerized robotic lawnmower platform. Originating from the pioneering **OpenMow** and **NuroMow** movements, OmniMow is engineered on a repurposed commercial **Worx Landroid** chassis. 

Unlike traditional commercial mowers that rely on fragile, physical perimeter wires or expensive, solar-blind hybrid Time-of-Flight (ToF) sensors (which suffer from infrared saturation in direct outdoor sunlight), OmniMow utilizes an **NPU-accelerated binocular stereo vision system** fused with centimeter-accurate **Real-Time Kinematic (RTK) GPS**. This cognitive approach allows the mower to understand its environment, distinguish grass and pavement from lethal obstacles (such as toys, garden hoses, and pets), and navigate complex residential yards with unprecedented safety and efficiency.

### 1.2 System Topology Diagram
OmniMow’s control system is organized in a distributed star-topology, bridging high-level ROS 2 cognitive processing on a Single Board Computer (SBC) with real-time, low-level actuation on dual ESP32 microcontrollers.

```
                  [ 18.5V (5S) Li-Ion Battery ]
                                │
                       [ Daly Smart BMS 5S ]
                                │ (Power & Monitor)
                                ▼
     ┌──────────────────────────────────────────────────┐
     │          [ 40A Automotive Main Relay ]           │
     └─────────────────┬────────────────────────────────┘
                       │ (Power Bus)
         ┌─────────────┴──────────────┬────────────────────────┐
         ▼                            ▼                        ▼
  [ Radxa Dragon Q6A ]       [ ESP32: Drive ]          [ ESP32: Cutter ]
  (Qualcomm QCS6490)         (Micro-ROS Drive)         (Micro-ROS Cutter)
   ├─ MIPI CSI: IMX219 Dual    ├─ CAN-bus (TWAI)         ├─ CAN-bus (TWAI)
   │  Stereo Camera            │  ├─ VESC Left Motor     │  └─ VESC Cutter Motor
   └─ USB: Quectel LC29H RTK   │  └─ VESC Right Motor    └─ UART: Daly BMS
      GPS Receiver             ├─ GPIO: Emergency STOP
                               └─ UART2: Daly BMS
```

### 1.3 Split-Loop Control Architecture
Stewardship of the robot is split between two distinct functional loops:
1.  **High-Level Loop (Radxa Dragon Q6A):** Runs a containerized **ROS 2 Humble LTS** stack on Ubuntu 24.04. The Radxa SBC is equipped with a **Qualcomm QCS6490 SoC** featuring a **12 TOPS Hexagon NPU**. It performs binocular depth block matching, runs native **Qualcomm SNPE (Snapdragon Neural Processing Engine) YOLOv26-seg** instance segmentation in real-time, hosts the Nav2 global and local path planners, and executes a FastAPI WebSocket gateway for the mobile app interface.
2.  **Low-Level Loop (Dual ESP32s):** Two independent ESP32 microcontrollers run real-time C++ firmware integrated with **Micro-ROS Humble** over high-speed USB-Serial (921,600 baud).
    *   **Drive Controller (ESP32 1):** Subscribes to `/cmd_vel` Twist messages, translates velocity vectors into ERPM commands via CAN-bus (using the ESP32 TWAI driver at 500 kbps) to the left and right Autoro VESC 6.7 motor controllers, and manages hardware interrupts for the bumper and physical STOP button.
    *   **Cutter Controller (ESP32 2):** Subscribes to `/cutter/speed`, monitors the cutter blade VESC (ID 3), and implements high-speed overcurrent and physical stall protection.

---