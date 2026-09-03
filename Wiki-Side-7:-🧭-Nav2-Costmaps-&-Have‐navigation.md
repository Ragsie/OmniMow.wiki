### 7.1 Regulated Pure Pursuit (RPP) Tuning
Til den aktive rute- og svingstyring anvender OmniMow **Regulated Pure Pursuit (RPP)**, som er den absolutte industristandard til udendørs robotter. RPP er blevet finjusteret til det asymmetriske Worx Landroid chassis:
*   **Max Hastighed (`desired_linear_vel`):** Sat til **0,38 m/s** for at sikre optimal klippekvalitet og maksimal kontrol.
*   **Dynamisk Lookahead (`lookahead_dist`):** Sat til **0,5 meter** (med en minimumsgrænse på **0,25 meter** i skarpe sving nær bede). Dette giver en ekstremt reaktiv, men blød og glidende indstyring mod ruten.
*   **Kognitiv Hastighedsreduktion (`cost_scaling_factor`):** Sat til en høj værdi på **12,0**. Dette gør, at robotten automatisk sætter farten markant ned i god tid, hvis den nærmer sig et område med høj cost (f.eks. tæt på en græskant eller en registreret genstand på dybdekameraet), hvilket sikrer rolige og kontrollerede undvigemanøvrer.

### 7.2 Globale og Lokale Costmaps
Navigationen anvender et to-lags costmap-system, som opdateres i realtid ud fra robottens sensorer:

```
                  ┌──────────────────────────────┐
                  │   Stereovision Dybdehjerne   │
                  └──────────────┬───────────────┘
                                 │
                     (Virtuelt Laserscan /scan)
                                 │
                                 ▼
              ┌──────────────────────────────────────┐
              │ Obstacle Layer (Hindringskortlægning)│
              └──────────────────┬───────────────────┘
                                 │
                     (Inflation-Radius: 0.35m)
                                 │
                                 ▼
            ┌──────────────────────────────────────────┐
            │ Costmap (Globale og Lokale Rute-grid)    │
            └──────────────────────────────────────────┘
```

*   **Static Layer:** Det globale kort over haven (defineret ud fra din oprindelige haveopmåling).
*   **Obstacle Layer (Forhindringskortlægning):** Både det globale og lokale costmap abonnerer direkte på det virtuelle laserscan på `/scan` emnet. Hindringer registreres i realtid op til **2,2 meter** foran robotten.
*   **Inflation Layer:** For at sikre, at robotten aldrig strejfer havemøbler, buske eller bedkanter under vendinger, anvendes en **inflation-radius på 0,35 meter** i kombination med en cost-skaleringsfaktor på **8,0**. Dette skaber en perfekt, usynlig sikkerhedsmargen på ca. 7–10 cm ud over klipperens faktiske fysiske radius, hvilket sikrer fuldstændig kollisionsfri kørsel!

---