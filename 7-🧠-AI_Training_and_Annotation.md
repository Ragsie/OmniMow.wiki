# 🧠 AI Vision: Annotation & Training Guide

**💡 IMPORTANT NOTE:** You do **not** strictly need to set up this training pipeline yourself! 
I will continuously train and upload fresh, improved versions of the YOLO weights to the repository as the project evolves. You can simply download the latest `.rknn` / `.onnx` models from the releases page and drop them onto your mower. 

However, if you want to contribute, have specific obstacles in your garden (like a unique type of toy or a specific breed of pet), or just want to learn how the OpenMow AI Active Learning Loop works, this guide is for you.

---

## 1. The Active Learning Pipeline (Overview)
OpenMow AI looks at the world from a bumper-level perspective (approx. 15 cm off the ground). Standard AI models trained on internet photos often fail at this angle. To solve this, we use a custom **Human-in-the-Loop MLOps pipeline** powered by Grounded-SAM (Grounding DINO + Segment Anything)[cite: 1].

**How the loop works:**
1. **Doubt:** While mowing, if the YOLO model encounters an object with low confidence, the mower saves the image and uploads it to an `incoming_raw/` directory on a local server[cite: 1].
2. **Auto-Annotation:** Every night at 23:00, the server runs a Zero-Shot Vision model (Grounded-SAM) to automatically draw bounding boxes around recognized hazards (dogs, toys, poop, etc.) and moves them to a `review/` folder[cite: 1].
3. **Human Review:** You open the `review/` folder in a tool like AnyLabeling or Label Studio, quickly verify or adjust the boxes, and move the files to the `dataset/train/` folder[cite: 1, 4].
4. **Nightly Training:** If the script detects new images in the dataset folder, it automatically fine-tunes the YOLO model, exports it to ONNX, and compiles it to an INT8 `.rknn` model ready for the NPU[cite: 1].

```text
[ Stereo Vision Node ] (Low Confidence / Edge Case Frame)
        │
        ▼ (Saved via NFS Share)
[ /mnt/local_ai_server/incoming_raw ]
        │
        ▼ (Server Script)
[ Grounded-SAM Auto-Annotation / Label Studio ]
        │
        ▼ (YOLOv8/11 / YOLO26 Training)
[ RKNN Converter (NPU ONNX -> .rknn) ]
        │
        ▼ (Deploy to Mower)
[ OpenMow AI Stereo Node ]

---

## 2. Our Custom Classes
When fine-tuning the model, we replace the standard 80-class COCO head with our own specific garden classes[cite: 4]. The current OpenMow AI dataset uses the following mapping:

* `0`: dog
* `1`: grass
* `2`: pavement
* `3`: poo
* `4`: toy
* `5`: tree
* `6`: wall

---

## 3. The `mlops_master.py` Script
To run this pipeline yourself, you need a machine with a dedicated GPU (Nvidia) and Docker installed. 

This script acts as the "Master Brain". It handles folder creation, `classes.txt` synchronization for your annotation tool, Grounded-SAM auto-annotation, YOLOv8/v11 training, and `.rknn` NPU compilation[cite: 1].

**Create the script:**
```bash
nano /home/jovyan/work/mlops_master.py

## 4. Enabling Image Upload on the Mower

To collect images from the mower:

1. Re-run host_setup.sh and select Option 2 (Local Mode).

2. Provide your NFS server IP and chosen upload directory (e.g., incoming_raw).

3. The stereo_vision container mounts the network share at /mnt/storage and dumps low-confidence detections into /mnt/storage/<RAW_UPLOAD_FOLDER>.

## 5 Annotation via Label Studio
Running Label Studio in Docker
1.
```Bash
docker run -it -d -p 8080:8080 -v $(pwd)/mydata:/label-studio/data heartexlabs/label-studio:latest
Navigate to http://localhost:8080.
```
2. Import raw images from your uploaded incoming_raw directory.

3. Export completed bounding boxes in YOLO Format.

## 6. Exporting & Converting to RKNN (NPU) (only if using orange pi npu chip)
After training the model on your PC/Server with PyTorch/Ultralytics:

1. Export model to ONNX with python:
```python
from ultralytics import YOLO
model = YOLO("openmow_custom.pt")
model.export(format="onnx")
```
2. Convert the ONNX model to RKNN using the rknn-toolkit2 on your PC.

3. Copy the compiled .rknn file to the mower's model directory.
