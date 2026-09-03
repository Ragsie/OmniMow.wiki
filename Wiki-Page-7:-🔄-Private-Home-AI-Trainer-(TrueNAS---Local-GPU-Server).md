To establish complete local data privacy and avoid expensive cloud-GPU subscription fees, OmniMow utilizes a **Private Home AI Trainer** hosted on a local TrueNAS or Ubuntu Home Server.

### 7.1 Server System Minimum Specifications
*   **Operating System:** TrueNAS Scale (with Docker virtualization enabled) or Ubuntu Server 22.04 / 24.04 LTS.
*   **GPU Hardware:** Dedicated NVIDIA CUDA-capable GPU. Minimum **NVIDIA GTX 1660 Super** (6GB VRAM); recommended **NVIDIA RTX 3060 / 4060** (12GB VRAM) for parallel batch operations.
*   **Software Stack:** NVIDIA Container Toolkit, PyTorch 2.x with CUDA 12.x support, Qualcomm SNPE SDK v2.16+, Grounded-Segment-Anything dependencies.

### 7.2 Zero-Shot Auto-Annotation Pipeline (Grounded-SAM)
When the robot dumps a raw image (confidence range: 20-50%) to the TrueNAS NFS watch folder, the python-based TrueNAS MLOps Watchdog triggers an automated, zero-shot annotation sequence:

1.  **Object Detection (Gros-Dino):** The Python script passes the image to the **Grounded-DINO** neural network with a broad prompt tag: `TEXT_PROMPT = "grass; pavement; dog; poop; toy; wire; stone"`. Grounded-DINO evaluates the image and returns precise 2D bounding boxes.
2.  **Instance Segmentation (SAM):** These bounding boxes are handed directly to **Segment Anything Model (SAM)**. SAM extracts pixel-perfect, detailed instance segmentation masks from the bounding boxes.
3.  **Boundary Correction via NumPy Mask Subtraction:** To prevent the robot from clipping flower beds or colliding with lawn toys, the pipeline automatically calculates navigable limits. 
    Let $M_{	ext{grass}}$ be the binary mask for grass, and $M_{	ext{obstacle\_union}}$ be the union of all identified obstacle masks (e.g., poop, toy, wire, stone). The navigable terrain is strictly computed as:

    $$M_{	ext{navigable}} = M_{	ext{grass}} \cap 
eg M_{	ext{obstacle\_union}}$$

    In Python, this is executed efficiently via vectorized NumPy operations:

    ```python
    # Vectorized boundary subtraction
    mask_obstacle_union = np.logical_or.reduce([masks[obs] for obs in obstacles_detected])
    mask_navigable_grass = np.logical_and(mask_grass, np.logical_not(mask_obstacle_union))
    ```

    This removes the obstacle area from the grass map with millimeter precision, creating the perfect labels for YOLOv26-seg training.

### 7.3 YOLOv26-seg Training Setup on Local GPU
When the user reviews the auto-annotated images on their local PC (via AnyLabeling) and moves them to the training pool, the training loop is triggered:

```yaml
# YOLOv26-seg training hyperparameters (args.yaml)
task: segment
mode: train
model: yolov26-seg.yaml
data: /dataset/data.yaml
epochs: 150
imgsz: 800
batch: 8
device: 0               # Selects the local NVIDIA CUDA GPU
optimizer: SGD
lr0: 0.01
momentum: 0.937
weight_decay: 0.0005
mosaic: 1.0             # Inject heavy data augmentations for robust outdoor lighting
scale: 0.5
translate: 0.1
hsv_h: 0.015
hsv_s: 0.7
hsv_v: 0.4
```

### 7.4 Qualcomm DLC INT8 Export and Kvantization
Once training is complete, the `best.pt` weights are compiled to run natively on the Qualcomm Hexagon NPU:

```
  [ best.pt ] ──► (yolo export format=onnx imgsz=800) ──► [ OmniMowAI-seg.onnx ]
                                                                 │
  [ Float DLC ] ◄── (snpe-onnx-to-dlc -i OmniMowAI-seg.onnx) ◄───┘
        │
        ▼
  (snpe-dlc-quantize --input_list calib_raw.txt --output OmniMowAI-seg_int8.dlc)
        │
        ▼
  [ OmniMowAI-seg_int8.dlc ]
```

#### The "100 Random Images" Calibration Method:
To quantize the model from 32-bit float to high-speed 8-bit integer (INT8) without degrading its ability to detect small objects under shadows, the quantization engine (`snpe-dlc-quantize`) requires a representative calibration dataset.
*   **The Issue of Sequential Bias:** Older methods took the first 30 sequential frames. This introduced a severe "time/light/location bias", as those frames were often captured sequentially in a single spot of the yard with static lighting.
*   **The Solution:** The TrueNAS script uses Python's `random.sample` to extract **100 completely random, historical training images** across different seasons, hours, and lawn locations. These are normalized to `[0.0, 1.0]` and exported as raw binary floating-point (`.raw`) files.

This ensures the quantization algorithm calculates the absolute best scale factors and zero-points for every network layer, maximizing the NPU accuracy on the Hexagon DSP!

### 7.5 Automated Wireless Deployment Script
Once the `OmniMowAI-seg_int8.dlc` file has been compiled on TrueNAS, a post-training script executes an automated deployment over your home Wi-Fi directly to the robot mower:

```bash
#!/bin/bash
# automated_deploy.sh - Runs on TrueNAS AI Server

ROBOT_IP="192.168.1.150"
ROBOT_USER="radxa"
MODEL_NAME="OmniMowAI-seg_int8.dlc"
LOCAL_PATH="/mnt/Meta-pool/yolo_training/export/OmniMowAI-seg_int8.dlc"
REMOTE_PATH="/models/"

echo "🚀 Deploying new AI model to OmniMow at ${ROBOT_IP}..."

# Ping check to ensure mower is docked/online
if ! ping -c 1 -W 2 "$ROBOT_IP" > /dev/null; then
    echo "❌ Robot is offline (mowing or powered off). Aborting deployment."
    exit 1
fi

# Securely copy the new model directly to the robot
scp "$LOCAL_PATH" "${ROBOT_USER}@${ROBOT_IP}:${REMOTE_PATH}${MODEL_NAME}"

if [ $? -eq 0 ]; then
    echo "✅ Model successfully deployed! Restarting high-level ROS 2 vision service..."
    # Force Docker Compose to restart the depth_fusion container on the robot
    ssh "${ROBOT_USER}@${ROBOT_IP}" "docker compose -f /home/radxa/omnimow/docker-compose.yml restart depth_fusion"
    echo "🎉 AI Brain successfully updated and live!"
else
    echo "❌ Deployment failed during SSH file transfer."
    exit 1
fi
```

---