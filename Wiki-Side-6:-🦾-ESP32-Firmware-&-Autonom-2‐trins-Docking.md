### 6.1 Drive Controller & Anti-Lawn-Tearing Filter
Den primære ESP32 (`Drive_controller`) styrer robottens fremdrift og retning ved at sende ERPM-kommandoer (Electrical RPM) over CAN-bus til de to Autoro VESC motorstyringer.

For at skåne græsplænen har firmwaren et indbygget **Anti-Lawn-Tearing filter**. Hvis robotten forsøger at foretage et skarpt sving (høj vinkelhastighed) fra stillestående tilstand, vil de to kørehjul normalt rotere i hver sin retning, hvilket flænser græsrødderne op. Filtret detekterer denne situation og tvinger robotten til i stedet at lave et blødt, kørende sving ved at tilføje umautomatisk en lille fremadgående hastighed samt begrænse svinghastigheden:

```cpp
// Anti-Lawn-Tearing filter i Drive_controller firmwaren
if (abs(angular_z) > 0.5 && abs(linear_x) < 0.05) {
    angular_z = (angular_z > 0) ? 0.2 : -0.2; // Begræns svinghastighed
    linear_x = 0.08;                          // Tilføj blid fremadgående bevægelse for at rulle svinget
}
```

### 6.2 Cutter Controller & VESC Overbelastningsbeskyttelse
Klipper-ESP32'eren (`Cutter_controller`) overvåger klippeknivens VESC (ID 3) for overstrøm og blokeringer. Hvis kniven rammer en hård genstand (f.eks. et tykt æble, et stykke tæt legetøj eller en ekstremt tæt græstue), stiger motorstrømmen øjeblikkeligt.

Firmwaren indeholder en aktiv overbelastningstest: Hvis klippehastigheden er sat aktivt, men det faktiske omdrejningstal (ERPM) falder til næsten nul, mens strømstyrken overstiger **15,0 Ampere**, slukker firmwaren omgående for klipperdrevet (ERPM = 0) inden for millisekunder. Den publicerer derefter en fejlkode (`cutter_blocked = true` / statskode `2`) til ROS 2 backend, så robotten kan stoppe op og køre sikkert uden om eller afgive en alarm i appen.

### 6.3 Autonom 2-trins Docking-algoritme
Docking-processen koordineres af ROS 2 noden `docking_node.py` på Radxa-computeren og afvikles asynkront i to skarpe trin:

```
[ Docking anmodet ] ──► [ Trin 1: Nav2 Ruteplanlægning ] ──► [ Ankommet til Staging Pose ]
                                                                     │
[ Docking fuldført ] ◄── [ Ladestrøm >80mA detekteret ] ◄── [ Trin 2: Lige kørsel @ 0.05 m/s ]
```

1.  **Trin 1: Præcis navigation til Staging Pose (RTK-GPS-styret):** 
    Noden sender en navigationsordre to Nav2 Action Serveren om at køre hen til en prædefineret "Staging Pose" (f.eks. 1,5 meter lige foran ladestationen). Robotten navigerer dertil centimeter-præcist ved hjælp af sit EKF-fusede RTK-GPS signal.
2.  **Trin 2: Langsom, kontrolleret indkørsel med lade-detektion:**
    Når robotten ankommer til Staging Pose, stopper den globale navigation. Noden overtager den direkte styring af hjulene og sender en langsom, lige køreordre fremad med en hastighed på kun **0,05 m/s**. Noden lytter nu intensivt på `/battery_state` emnerne fra BMS'en. I det øjeblik Daly BMS'en registrerer en positiv ladestrøm på **over 80 mA** (hvilket indikerer, at ladekontakterne har ramt ladespidserne), stopper noden øjeblikkeligt hjulene.

*   **Sikkerheds-timeout (Maximum Distance Timeout):** Hvis robotten kører mere end den maksimale tilladte distance (f.eks. **2,0 meter** fra Staging Pose) uden at registrere ladespænding eller strøm, tolkes det som et docking-fejlforsøg. Hjulene stoppes omgående for at forhindre, at robotten maser mod ladetårnet eller kører fast.

---