# AI model: overview

OmniMow's AI is a **YOLO26n-seg** model (instance segmentation, Ultralytics), trained on images from your
own garden with an **800 × 800** input. It is quantized to INT8 and compiled into a **QNN context binary**
(`.bin`) that runs on the **Hexagon v68 NPU** of the Radxa Dragon Q6A (QCS6490). On an x86 mini PC the
same model runs as `.onnx` on the CPU (onnxruntime); the export produces both files.

## Classes

The order matters. The class IDs used in training (`CLASS_MAP` in `mlops_master.py` / `data.yaml`)
**must** match `CLASS_NAMES` in `depth_fusion/depth_fusion_node.py`.

| ID | Training (`CLASS_MAP`) | Mower (`CLASS_NAMES`) | Role on the mower |
|----|------------------------|-----------------------|-------------------|
| 0 | Animal | `dog` | **Obstacle + HAZARD** (stops the blade) + active learning |
| 1 | Grass | `grass` | **Grass**: everything else on the ground nearby is "lawn edge" |
| 2 | Pavement | `pavement` | (not grass, so it becomes lawn edge) |
| 3 | Poop | `poo` | **Obstacle** + active learning |
| 4 | Toy | `toy` | **Obstacle** + active learning |
| 5 | Tree | `tree` | **Obstacle** |
| 6 | Wall | `wall` | **Obstacle** |

To change the classes, see [Custom classes](Custom-Classes).

## The whole loop (MLOps)

```
 ┌───────────────────────── The mower (Radxa) ────────────────────────┐
 │ depth_fusion: model on the NPU                                      │
 │   uncertain detection (0.20 ≤ score < 0.50 of dog/poo/toy)          │
 │   → JPEG in /opt/omnimow/incoming_raw  ──── NFS ────┐               │
 │                                                     │               │
 │ omnimow-update-model (systemd timer, hourly) ◀──────┼──── GitHub Release (.bin + .onnx)
 │   → /opt/omnimow/models/…bin → hot reload           │               ▲
 └─────────────────────────────────────────────────────┼───────────────┼─┘
                                                       ▼               │
 ┌──────────────── Training server (export_setup) ─────────────────────┼─┐
 │ 1. 23:00 Grounding DINO + SAM auto-annotate  incoming_raw → review/      │
 │ 2. YOU review and fix the labels (AnyLabeling) and move them to dataset/ │
 │ 3. A watchdog starts YOLO26n-seg training 10 s after the files are moved │
 │ 4. export.py: best.pt → ONNX → INT8 QNN → x86 .so → Hexagon .bin         │
 │ 5. YOU test and publish the .bin + .onnx as a GitHub release ────────────┘
 └──────────────────────────────────────────────────────────────────────────┘
```

| Step | Page |
|------|------|
| Setting up the GPU server, the Python environment and the Qualcomm QNN SDK | [Training server](Training-Server) |
| Dataset, auto-annotation, review and training | [Training the AI model](Training-the-AI-Model) |
| `.pt` → `.bin` for the NPU | [Exporting the AI model](Exporting-the-AI-Model) |
| GitHub release, automatic updates and rollback | [Deploying the AI model](Deploying-the-AI-Model) |
| Checking a new model before rolling it out | [Testing the AI model](Testing-the-AI-Model) |

## How the mower uses the model (`depth_fusion`)

1. Takes the rectified left colour image (`/stereo/left/image_rect_color/compressed`, 800 px wide).
2. **Letterboxes** it to 800 × 800 with a grey (114) border, RGB, float 0-1 (exactly like Ultralytics and
   the calibration data in the export).
3. Runs inference on the NPU through **Qualcomm QAI AppBuilder** (`qai-appbuilder==2.51.40`, HTP backend).
4. Decodes the output. Both formats are supported:
   * **end-to-end** (YOLO26 default, NMS-free): `(1, 300, 6 + 32)` = `x1 y1 x2 y2 score cls coeffs`
   * **classic**: `(1, 4 + nc + 32, N)` with NMS in OpenCV, also when the export splits the head into
     several outputs
   * plus the mask prototypes `(1, 32, 200, 200)` in NCHW or NHWC
5. Builds masks of the obstacle and grass classes, combines them with the **stereo depth** and projects
   them onto the ground in `base_link`.
6. Publishes:
   * `/vision/obstacle_points`: obstacles (up to 4 m) for the Nav2 costmaps and collision monitor
   * `/vision/boundary_points`: nearby ground (up to 2.5 m) that is neither grass nor an obstacle
     (the lawn edge)
   * `/vision/hazard`: `true` while a dog is in view
   * `/vision/detections`: JSON with class, score and box
   * `/vision/segmented_mask`: the obstacle mask (debug)
7. **Active learning:** if there is a detection of a dog, poo or toy with a score between 0.20 and 0.50,
   the image is saved (at most one every 10 seconds) in `/incoming_raw`.

### Parameters (ROS parameters in `depth_fusion_node.py`)

| Parameter | Default | Description |
|-----------|---------|-------------|
| `model_path` | `/models/MowerAIn_seg_htp_context.bin` | `.bin` (NPU) or `.onnx` (CPU, for testing). Set with `OMNIMOW_MODEL_PATH` |
| `confidence_threshold` | `0.50` | Minimum score for a detection |
| `iou_threshold` | `0.45` | NMS (classic format only) |
| `active_learning_threshold` | `0.20` | Lower bound for "uncertain" images |
| `obstacle_classes` | `[0, 3, 4, 5, 6]` | Classes that are obstacles |
| `hazard_classes` | `[0]` | Classes that stop the blade |
| `active_learning_classes` | `[0, 3, 4]` | Classes that trigger active learning |
| `grass_classes` | `[1]` | Classes that are grass |
| `reload_check_sec` | `10.0` | How often to check for a new model file |
| `max_obstacle_range` | `4.0` | Maximum obstacle distance (m) |
| `grass_boundary_range` | `2.5` | Maximum lawn edge distance (m) |

### Hot reload

`depth_fusion` checks every 10 seconds whether the model file has changed (mtime). A new file is loaded
**without a restart**. **If the new model fails to load, the old one keeps running.** The log shows the
output shapes once per model, so you can check them against `CLASS_NAMES`:

```
Model loaded on qnn-htp: /models/MowerAIn_seg_htp_context.bin (input [1, 800, 800, 3], NHWC)
Model outputs: [(1, 300, 38), (1, 200, 200, 32)] (7 classes expected: dog, grass, pavement, poo, toy, tree, wall)
4.9 FPS, 45 ms inference, 80 ms/frame in total; received 10.0 images/s, 10.0 depth/s, 9.8/s with matching depth
```
(The numbers are examples.)

## Versions that must match

| Component | Where | Version |
|-----------|-------|---------|
| Ultralytics | training server | a version that supports YOLO26 (`yolo26n-seg.pt`) |
| Qualcomm AI Runtime (QAIRT/QNN) SDK | training server (builds the `.bin`) | **same as or older than** the mower's runtime |
| `qai-appbuilder` | mower (`depth_fusion/Dockerfile`, `ARG QAI_APPBUILDER_VERSION`) | `2.51.40` (QNN runtime 2.51) |
| Hexagon architecture / SoC | export (`--dsp_arch`, `--soc_model`) | `v68` / `35` (QCS6490) |

A context binary built with a **newer** QNN SDK than the mower's runtime cannot be loaded. In that case,
raise `QAI_APPBUILDER_VERSION` in `depth_fusion/Dockerfile` and rebuild the container.
