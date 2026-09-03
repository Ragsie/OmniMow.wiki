### 3.1 Det Opgraderede 18.5V (5S) Batteridesign
For at maksimere driftstiden, driftssikkerheden og balanceringen af cellerne er OmniMow blevet opgraderet fra et traditionelt 6S batteri til et specialbygget **18,5V nominalt (5S) lithium-ion-batteri** (21,0V fuldt opladet). Dette design passer perfekt til robotten af flere årsager:
*   **Worx Ladestation-kompatibilitet:** Den originale Worx Landroid ladestation leverer en rå ladespænding på ca. 19,0V til 20,0V DC. Ved at anvende et 5S batteri ligger batteriets maksimale spænding (21,0V) lige over ladestationens udgang, hvilket muliggør sikker og direkte opladning uden behov for dyre og støjende step-up spændingskonvertere på robotten.
*   **Maksimal Effektivitet:** Komponenterne (Radxa, VESC'er og relæer) kører med maksimal effektivitet og minimal varmeudvikling ved denne spænding

### 3.2 Daly Smart BMS 5S UART-Protokol
For fuld kontrol og overvågning af batteriets sundhed anvendes en **Daly Smart BMS 5S** med UART-kommunikation. BMS'en overvåger kontinuerligt spændingen på de enkelte celler, den samlede pakkespænding, temperaturer samt ind- og udgående strøm.

Daly BMS anvender en fast **13-byte UART-ramme** (9600 baud, 8N1):
*   **Byte 0:** Start-byte (altid `0xA5`)
*   **Byte 1:** Værtsadresse (typisk `0x40`)
*   **Byte 2:** Kommando ID (f.eks. `0x90` for spænding/strøm, `0x91` for cyklusser, `0x92` for temperatur)
*   **Byte 3:** Data længde (altid `0x08`)
*   **Byte 4-11:** Data bytes
*   **Byte 12:** Checksum (Summen af Byte 0 til 11, afkortet til 8-bit)

### 3.3 C++ Implementation: Asynkron 3-vejs Polling Rotation
For at forhindre, at mikrocontrollerens vigtigste styringsløkker blokerer under ventetid på UART-svar, poller ESP32'eren BMS'en asynkront. Firmwaren implementerer en **3-vejs tidsstyret rotation**, som anmoder om forskellige datasæt hvert sekund:
1.  **Tilstand 0 (`0x90`):** Poller spænding (V), strøm (A) og SOC (%).
2.  **Tilstand 1 (`0x91`):** Poller akkumulerede opladningscyklusser.
3.  **Tilstand 2 (`0x92`):** Poller den maksimale temperatur blandt cellerne.

```cpp
// 3-vejs BMS polling rotation i ESP32 drive_controller loop()
unsigned long now = millis();
if (now - last_bms_request >= BMS_INTERVAL) {
    last_bms_request = now;
    static uint8_t bms_state = 0;
    
    if (bms_state == 0) {
        request_bms_data(0x90); // Hent V, A, %
        bms_state = 1;
    } else if (bms_state == 1) {
        request_bms_data(0x91); // Hent Cyklusser
        bms_state = 2;
    } else {
        request_bms_data(0x92); // Hent Temperatur
        bms_state = 0;
    }
}
``` 

BMS-strømmålingen er essentiel for robottens autonomi: Daly BMS rapporterer opladningsstrøm som en **positiv strømstyrke**. Når robotten kører ind i ladestationen, vil BMS'en registrere en positiv ladestrøm (typisk > 80mA) [cite: 18]. Dette bruges af High-Level systemet som det **ultimative og absolut fejlsikre stoppesignal** for docking-manøvren! 

---