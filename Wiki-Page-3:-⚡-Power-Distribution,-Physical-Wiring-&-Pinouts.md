### 3.1 The 18.5V (5S) Nominal Battery and Power Bus Philosophy
To maximize efficiency, eliminate step-up heat losses, and ensure complete compatibility with original docking infrastructure, OmniMow implements an **18.5V nominal (5S) Lithium-Ion battery pack** (21.0V max charge):
*   **Direct Charging Integration:** The original Worx Landroid docking station outputs a raw DC voltage of roughly 19.0V to 20.0V. By matching this with a 5S battery pack, the charger can safely charge the battery through the side pins without requiring heavy, heat-generating step-up converters on the robot.
*   **Automotive Safety Relay (40A):** The main battery positive lead runs directly through a heavy-duty **40A automotive SPDT relay**. The relay coil is energized by the 18.5V bus, which is routed through a series chain consisting of the **mechanical latching STOP button** and a **physical front bumper switch**. If either the STOP button is depressed or the bumper collides, the coil circuit is physically broken, instantly disconnecting battery power to the three VESC motor controllers to prevent runaway situations. A separate flyback diode (1N4007) is placed across the relay coil to absorb voltage spikes during disengagement.

```
 [ Battery 18.5V (+) ] ─────► [ Latching STOP Button ] ─────► [ Bumper Microswitch ] ───┐
                                                                                        ▼
 [ Actuators 18.5V (+) ] ◄───── [ Main 40A Relay Pins 30/87 ] ◄────────────────── [ Relay Coil Pin 85 ]
                                                                                        │
                                                                                        ▼
 [ Common GND (-) ] ◄──────────────────────────────────────────────────────────── [ Relay Coil Pin 86 ]
```

*   **Logic Power Regulation:** To isolate the sensitive processors from the high-current motor transients on the power bus, the system utilizes two independent **Mini560 step-down buck regulators** configured to output 5.0V DC (rated at 5A continuous). 
    *   **Regulator 1:** Powers the Radxa Dragon Q6A via USB-C or GPIO Header pins.
    *   **Regulator 2:** Powers both ESP32 microcontrollers and the Quectel GPS module.

### 3.2 ESP32 Drive Controller Schematics and Pinouts
The **Drive Controller ESP32** manages wheel motor actuation, emergency state monitoring, and BMS telemetry.

```
                       ESP32 DRIVE CONTROLLER PINOUT
                     ┌───────────────────────────────┐
                     │          [ USB-Port ]         ├─► Micro-ROS over USB
                     │                               │   (921,600 baud to Radxa)
             Bumper  │ [GPIO 15] ◄── [Bumper Signal] │   (Internal pull-up enabled)
                     │                               │
         BMS UART2   │ [GPIO 16] ◄── [Daly BMS TX]   │   (9600 Baud, 8N1)
         BMS UART2   │ [GPIO 17] ───► [Daly BMS RX]  │
                     │                               │
           CAN TX    │ [GPIO 21] ───► [CAN Trans TX] ├─┐
           CAN RX    │ [GPIO 22] ◄── [CAN Trans RX] ├─┼─► TWAI / CAN Bus (500 kbps)
                     │                               │   ├─ VESC Left Drive  (ID 1)
         Main Relay  │ [GPIO 04] ───► [Relay Gate]   │   └─ VESC Right Drive (ID 2)
                     └───────────────────────────────┘
```

#### Detailed Hardware Connections:
1.  **Daly BMS UART Connection:** Connected to the ESP32 Hardware Serial 2. Pin `GPIO 16` (RX) is wired to the Daly Smart BMS TX pin, and `GPIO 17` (TX) is wired to the Daly Smart BMS RX pin. A 5V-to-3.3V resistor divider is used on the ESP32 RX line for voltage level matching.
2.  **CAN-bus (TWAI) Interface:** Pin `GPIO 21` and `GPIO 22` connect directly to an external **SN65HVD230 CAN Transceiver module**. The transceiver differential lines (`CAN_H` and `CAN_L`) run to the CAN port of both the Left Wheel VESC and Right Wheel VESC. A 120-Ohm termination resistor is soldered across the differential lines at the end of the bus.
3.  **Bumper Latch:** Pin `GPIO 15` is configured with an internal pull-up. The physical front bumper switch is wired between `GPIO 15` and `GND` (Normally Closed configuration for fail-safe wiring). An interrupt is attached to trigger on `FALLING` edge.

### 3.3 ESP32 Cutter Controller Schematics and Pinouts
The **Cutter Controller ESP32** is dedicated purely to mower blade speed control and safety.

```
                      ESP32 CUTTER CONTROLLER PINOUT
                     ┌───────────────────────────────┐
                     │          [ USB-Port ]         ├─► Micro-ROS over USB
                     │                               │   (921,600 baud to Radxa)
           CAN TX    │ [GPIO 21] ───► [CAN Trans TX] ├─┐
           CAN RX    │ [GPIO 22] ◄── [CAN Trans RX] ├─┼─► TWAI / CAN Bus (500 kbps)
                     │                               │   └─ VESC Cutter Motor (ID 3)
                     └───────────────────────────────┘
```

The Cutter Controller uses an identical SN65HVD230 transceiver setup to broadcast ERPM target commands and receive telemetry frames specifically from VESC ID 3.

---