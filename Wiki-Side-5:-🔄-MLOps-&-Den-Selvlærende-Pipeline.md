### 5.1 Fuldautomatisk Active Learning Loop
OmniMow er udstyret med en fuldstændig **selvlærende MLOps-træningspipeline**, der gør, at klipperens visuelle præcision forbedres dag for dag, helt automatisk.

```
       [ OmniMow Robot klipper haven ]
                     │
       (Tvivlsomme objekter [Conf 20-50%] registreres)
                     │
                     ▼
       [ Gemmer rå kildebilleder lokalt ]
                     │
       (Natlig kørsel: Filer overføres via NFS til TrueNAS)
                     │
                     ▼
        [ TrueNAS MLOps Watchdog Server ]
                     │
       (Automatisk Grounded-SAM auto-annotering)
                     │
                     ▼
     [ Træning af ny YOLOv26-seg model på GPU ]
                     │
       (Eksport til .pt -> .onnx -> .dlc)
                     │
                     ▼
    [ Automatisk trådløs udrulning til robotten ]
```

### 5.2 Modelkonvertering og Eksport-pipeline
Eksport-pipelinen kører automatisk på TrueNAS-serveren, når en ny træning er fuldført:
1.  **Eksport til ONNX:** YOLOv26-seg modellen eksporteres til ONNX med en fast inputstørrelse på **800x800 pixels** (for maksimal detaljegrad under segmenteringen).
2.  **ONNX til DLC:** Qualcomms `snpe-onnx-to-dlc` værktøj kompilerer ONNX-modellen om til en u-kvantiseret float `.dlc`-fil.
3.  **INT8 Kvantisering:** For at modellen kan afvikles på Hexagon NPU'en, skal den kvantiseres til INT8 ved hjælp af `snpe-dlc-quantize`.

### 5.3 Opgraderet INT8-Kalibrering: De 100 Tilfældige Billeders Metode
For at bevare en ekstremt høj præcision i det segmenterede billede (så robotten f.eks. ikke overser en mørk slange eller et lille stykke legetøj i skyggen), kræver INT8-kvantiseringen en kalibreringsfase.
*   **Før:** Pipelinen udtog blot de første 30 sekventielle billeder i datasættet. Dette skabte en alvorlig **"sekventiel bias"**, da billederne typisk var taget lige efter hinanden under nøjagtig samme lysforhold på det samme sted på plænen.
*   **Nu:** Eksport-pipelinen er blevet opgraderet til at udtage **100 helt tilfældige billeder** (via `random.sample`) på tværs af hele det historiske havedatasæt.

```python
# Opdateret kalibrerings-generator i TrueNAS MLOps-scriptet (mlops_master.txt)
import random

image_files = [os.path.join(TRAIN_IMAGES_DIR, f) for f in os.listdir(TRAIN_IMAGES_DIR) if f.lower().endswith(('.png', '.jpg', '.jpeg'))]

if image_files:
    # Udvælg 100 helt tilfældige billeder for optimal lys- og klassevariation
    num_calib = min(100, len(image_files))
    subset = random.sample(image_files, num_calib)
    
    # Generer rå binære float32 kalibreringsfiler normaliseret til [0.0, 1.0]
    for idx, img_path in enumerate(subset):
        img = cv2.imread(img_path)
        img_resized = cv2.resize(img, (800, 800))
        img_rgb = cv2.cvtColor(img_resized, cv2.COLOR_BGR2RGB)
        img_float = img_rgb.astype(np.float32) / 255.0
        
        raw_file = os.path.join(raw_calib_dir, f"calib_{idx}.raw")
        img_float.tofile(raw_file)
```

Denne tilfældige udvælgelse sikrer, at `snpe-dlc-quantize` beregner de absolut mest præcise skaleringsfaktorer (*scale* og *zero-point*) på tværs af alle havens lys- og skyggeforhold, hvilket minimerer præcisionstabet (quantization loss) til næsten 0%!

---