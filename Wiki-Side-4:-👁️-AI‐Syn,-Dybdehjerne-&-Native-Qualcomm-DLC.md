### 4.1 GXIVISION Stereo IMX219 & Virtuelt LiDAR Scan
Det primære visuelle organ på OmniMow er et **GXIVISION Binocular MIPI CSI-kameramodul** udstyret med to **Sony IMX219 kamerasensorer**. 
*   **Billedbehandling:** De to kildebilleder (venstre og højre) streames direkte ind i ROS 2-noden `stereo_node.py` over Radxa Dragon Q6A's dobbelte hardware-ISP.
*   **Dybdeberegning:** Ved hjælp af blokmatching og epipolar-geometri beregnes et detaljeret 3D-dybdebillede i realtid.
*   **Det Virtuelle LiDAR-scan (`/scan`):** For at gøre OmniMow fuldt kompatibel med standard ROS 2 navigation (Nav2), transformeres dybdebilledet til et virtuelt 2D laserscan. Noden tager en vandret skive af 3D-punktskyen i klipperhøjde (f.eks. 5 cm til 30 cm over jorden) og beregner de præcise afstande til forhindringer. Dette laserscan publiceres på `/scan` og danner grundlag for robottens undvige- og ruteplanlægning.

### 4.2 ONNX vs. Native Qualcomm DLC (Hexagon NPU)
Tidligere kørte OmniMows AI-segmentering via ONNX Runtime med Qualcomm QNN Execution Provider. For at opnå den absolut maksimale ydeevne og energieffektivitet er systemet blevet migreret til **Native Qualcomm SNPE SDK Python API**, som indlæser en præ-compileret **Qualcomm DLC (Deep Learning Container)**-model.

| Karakteristik | ONNX Runtime (QNN EP) | Native Qualcomm SNPE (DLC) |
|---|---|---|
| **Kompilering** | Sker delvist dynamisk ved runtime | Præ-compileret direkte til Hexagon instruktioner |
| **Hardware Binding** | Generisk driveroversættelse | Direkte binding til DSP/HTP (Hexagon Tensor Processor) |
| **Latency** | Medium (15-25 ms) | Ultra-lav (8-12 ms) |
| **Strømforbrug** | Standard | Minimalt (NPU'en kører med ekstremt lav varmeudvikling) |
| **Kvantiserings-understøttelse** | Standard W8A8 | Præcis, hardware-optimeret INT8 med dedikeret kalibrering |

### 4.3 Python Implementation: `depth_fusion_node.py`
Denne ROS 2 node modtager kamerabilledet, udfører YOLOv26-seg instans-segmentering direkte på Radxa Dragon Q6A's **12 TOPS Hexagon NPU** vha. det native Qualcomm SNPE API, og publicerer en segmenteringsmaske, så robotten ved præcis, hvor der er græs, og hvor der er ufarbare forhindringer [cite: 8, 16, 18].

```python
# Udsnit af den native Qualcomm SNPE implementation i depth_fusion_node.py
import rclpy
from rclpy.node import Node
import cv2
import numpy as np

try:
    import snpe
    HAS_SNPE = True
except ImportError:
    HAS_SNPE = False

class DepthFusionNode(Node):
    def __init__(self):
        super().__init__('depth_fusion_node')
        self.declare_parameter('model_path', '/models/OmniMowAI-seg_int8.dlc')
        self.model_path = self.get_parameter('model_path').get_parameter_value().string_value
        
        if HAS_SNPE:
            try:
                # Byg den native Qualcomm SNPE eksekveringstråd
                builder = snpe.SNPEBuilder(self.model_path)
                
                # Tving eksekveringen over på Hexagon NPU (DSP) for maksimal ydeevne
                builder.set_runtime_processor(snpe.Runtime.DSP)
                self.snpe_runtime = builder.build()
                self.get_logger().info("Qualcomm Hexagon NPU (12 TOPS) accelereret native SNPE session startet!")
            except Exception as e:
                self.get_logger().error(f"Fejl ved oprettelse af native SNPE session: {str(e)}")
```

---