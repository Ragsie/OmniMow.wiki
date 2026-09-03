
### 1.1 Projektets Vision og Evolution
**OmniMow** er et højteknologisk, fuldstændig åbent og containeriseret robotplæneklipperprojekt. Projektet tog oprindeligt sit udspring i **OpenMow** og **NuroMow**-bevægelserne, som demonstrerede, hvordan man kan ombygge en standard kommerciel Worx Landroid klipper til en fuldt autonom ROS 2-styret robot. 

OmniMow adskiller sig markant fra traditionelle robotplæneklippere ved helt at **fravælge kanttråde** (perimeter wires) og upålidelige, hybride ToF (Time-of-Flight) sensorer, der lider under "solskins-fælden" (hvor infrarødt lys mættes af sollys). I stedet er OmniMow udstyret med en avanceret, **NPU-accelereret stereovision-hjerne**, der kombineres med centimeter-præcis **RTK-GPS (Real-Time Kinematic GPS)**. Dette giver klipperen en uovertruffen rumlig forståelse af haven og gør den i stand til at navigere kognitivt uden om forhindringer som legetøj, kæledyr og havebede.

### 1.2 Hardware-blokdiagram og Topologi
OmniMows kontrol- og styresystem er opbygget som en distribueret stjerne-topologi, hvor en kraftfuld Single Board Computer (SBC) fungerer som den centrale hjerne, og to ESP32-mikrocontrollere agerer realtids-aktuatorer og telemetri-opsamlere.

```
                  [ 18.5V (5S) Li-Ion Batteri ]
                               │
                      [ Daly Smart BMS 5S ]
                               │ (Power & Monitor)
                               ▼
     ┌──────────────────────────────────────────────────┐
     │          [ 40A Sikkerheds-Hovedrelæ ]             │
     └─────────────────┬────────────────────────────────┘
                       │ (Power Bus)
         ┌─────────────┴──────────────┬────────────────────────┐
         ▼                            ▼                        ▼
  [ Radxa Dragon Q6A ]       [ ESP32: Drive ]          [ ESP32: Cutter ]
  (Qualcomm QCS6490)         (Micro-ROS Drive)         (Micro-ROS Cutter)
   ├─ MIPI CSI: IMX219 Dual    ├─ CAN-bus (TWAI)         ├─ CAN-bus (TWAI)
   │  Stereo Kamera            │  ├─ VESC Left Motor     │  └─ VESC Cutter Motor
   └─ USB: Quectel LC29H RTK   │  └─ VESC Right Motor    └─ UART: Daly BMS
      GPS Modtager             ├─ GPIO: Nødstop & Bumper
                               └─ UART2: Daly BMS
```

### 1.3 Kontrolsløjfer: SBC og dual ESP32'ere
Systemet er opdelt i to funktionelle lag:
1.  **High-Level Laget (Radxa Dragon Q6A):** Afvikler en containeriseret **ROS 2 Humble**-stak på Ubuntu 24.04. Radxa SBC'en håndterer tunge opgaver såsom stereovision dybdeberegning, realtids YOLOv26 instance segmentation på den integrerede **12 TOPS Hexagon NPU**, Nav2 ruteplanlægning samt API Gateway/WebSocket serveren til mobil-appen.
2.  **Low-Level Laget (Dual ESP32'ere):** To uafhængige ESP32-mikrocontrollere afvikler realtids-firmware med **Micro-ROS Humble** integration over højhastigheds-USB (921.600 baud). De er direkte ansvarlige for:
    *   **Drive Controller:** Modtager `/cmd_vel` hastighedsvektorer, omsætter dem til ERPM-motorstyringskommandoer til de to kørehjul over CAN-bus (VESC) og overvåger fysiske nødstop og bumpers via hardware interrupts.
    *   **Cutter Controller:** Modtager start/stop og hastighed for klippekniven, sender CAN-kommandoer til klipper-VESC'en og overvåger motorstrømmen for omgående at lukke ned ved fysisk blokering.

---