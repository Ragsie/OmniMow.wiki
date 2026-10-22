# Testing the AI model

Always test a new model before you publish it. INT8 quantization can cost detections, especially for
small objects like poo and toys.

## 1. On the training server: the PyTorch and ONNX model

```bash
# Validation metrics for the trained model
yolo segment val model=runs/train/worx_segmentation_v2/weights/best.pt data=/home/jovyan/work/data.yaml imgsz=800

# Predictions on images that were not in the training set (results in runs/segment/predict*)
yolo segment predict model=exported_models/MowerAIn_seg.onnx source=/path/to/test_images imgsz=800 conf=0.5
```

## 2. On a PC: the mower's own AI code with ONNX

`depth_fusion` can run an `.onnx` model on the CPU with onnxruntime. That lets you test exactly the pre-
and post-processing the mower uses (`yolo_seg.py`), without a Radxa or an NPU:

```bash
pip install onnxruntime opencv-python numpy
cd ~/omnimow/depth_fusion
python3 - <<'EOF'
import glob, cv2
from npu_model import NpuModel
from yolo_seg import preprocess, decode, class_mask

CLASS_NAMES = ["dog", "grass", "pavement", "poo", "toy", "tree", "wall"]  # as in depth_fusion_node.py
model = NpuModel("/path/to/MowerAIn_seg.onnx")
print("Input:", model.input_shape, "NCHW" if model.nchw else "NHWC")
for path in sorted(glob.glob("/path/to/test_images/*.jpg")):
    img = cv2.imread(path)
    tensor, meta = preprocess(img, model.size, model.nchw)
    outputs = model.infer(tensor)
    dets, protos = decode(outputs, meta, conf_thresh=0.5)
    print(path, [(CLASS_NAMES[d["cls"]], round(d["score"], 2)) for d in dets])
    mask = class_mask(dets, protos, meta, {0, 3, 4, 5, 6})   # obstacles
    cv2.imwrite(path.replace(".jpg", "_mask.png"), mask)
EOF
```

The whole `depth_fusion` container can also be built and run on an amd64 PC (the Dockerfile installs
onnxruntime instead of qai-appbuilder). Set `OMNIMOW_MODEL_PATH=/models/MowerAIn_seg.onnx` and play back
a rosbag with the camera topics.

## 3. On the Radxa: the NPU model without ROS

The same script works directly on the Radxa with the `.bin` file. It needs `qai-appbuilder` for the
host's Python:

```bash
sudo apt install python3-opencv python3-numpy python3-pip
pip3 install --user --break-system-packages qai-appbuilder==2.51.40
```

Add the QNN runtime initialization at the top of the script above:

```python
from npu_model import NpuModel, init_qnn_runtime
init_qnn_runtime()
model = NpuModel("/tmp/MowerAIn_seg_htp_context.bin")
```

Compare with the ONNX results from step 2. If the `.bin` finds clearly fewer objects than the `.onnx` on
the same images, quantization is the problem:
* Use more and more representative calibration images (`--calib_dir`), up to 100-200
* Try `--act_bitwidth 16` (A16W8): better accuracy, but slower

Also look at the NPU speed: `infer` should take a few tens of milliseconds per image.

## 4. On the mower: live

Install the model manually (see [Deploying](Deploying-the-AI-Model#4-install-a-model-manually-without-a-release))
and follow the log:

```bash
docker compose -f ~/omnimow/system_setup/docker-compose.yml logs -f depth_fusion
```

Check:
* `Model loaded on qnn-htp: …` and `Model outputs: […] (7 classes expected: …)`
* FPS and inference time (every 10 seconds)
* The detections live:
  ```bash
  docker exec -it omnimow_depth_fusion bash -c \
    "source /opt/ros/jazzy/setup.bash && ros2 topic echo /vision/detections"
  ```
* The mask (`/vision/segmented_mask`) and the point clouds (`/vision/obstacle_points`,
  `/vision/boundary_points`) in RViz2/Foxglove on a PC on the same network (`ROS_DOMAIN_ID=1`)
* The camera image with the detections drawn on top, in the app: **Live YOLO** (the `video_stream`
  container, see [App and API](App-and-API#live-video-webrtc)). Red boxes are hazards (dog), orange boxes
  are obstacles

### Safety test before publishing
With **the blade removed**:
1. Walk in front of the mower with the dog (or a stuffed dog). `/vision/hazard` must become `true`.
2. Put a fake poo and a toy in the grass. They must show up in `/vision/detections` and as obstacles in
   the costmap.
3. Drive the mower towards a pavement edge. The edge must appear in `/vision/boundary_points`.
