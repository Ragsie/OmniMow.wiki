# Training server

The AI model is **not** trained or exported on the mower, but on an x86_64 server with an NVIDIA GPU.
The code lives in the **[export_setup](https://github.com/Ragsie/export_setup)** repository:

| File | Contents |
|------|----------|
| `mlops_master.py` | The self-running MLOps pipeline: auto-annotation (Grounding DINO + SAM) at 23:00, a watchdog that starts training once you have approved images, and the export to the NPU afterwards |
| `export.py` | The export chain `.pt` → ONNX → INT8 QNN → x86_64 `.so` → Hexagon `.bin`. Can also be run on its own |

## Requirements

| | Minimum / tested |
|---|---|
| CPU / OS | x86_64 Linux. The QNN tools only exist for `x86_64-linux-clang` |
| GPU | NVIDIA with CUDA. Tested: GTX 1660 (6 GB), `batch=8` at 800 × 800 |
| RAM | 16 GB+ (Grounding DINO + SAM + training) |
| Disk | 20 GB+ for the dataset, model weights and exports |
| Python | 3.12 recommended (the QNN Python tools are run with `/usr/bin/python3.12` if it exists, otherwise with the same Python as the script) |
| Qualcomm AI Runtime (QAIRT / QNN) SDK | Linux x86_64. The version must match the mower's `qai-appbuilder` (see below) |

The tested setup is a Jupyter container (user `jovyan`) on a TrueNAS server with the working folder
`/home/jovyan/work`. All paths in `mlops_master.py` are relative to `BASE_DIR = "/home/jovyan/work"`.
If you run elsewhere, change `BASE_DIR` at the top of the file and `--out_dir` in `export.py`.

## 1. Folder layout

`mlops_master.py` creates the folders itself at start-up:

```
/home/jovyan/work/
├── data.yaml                    # dataset description for YOLO (you create it, see below)
├── incoming_raw/                # uncertain images from the mower (NFS share)
├── review/
│   ├── classes.txt              # the class list for AnyLabeling (written automatically)
│   ├── images/                  # auto-annotated images waiting for you
│   └── labels/
├── dataset/
│   ├── train/images, train/labels   # approved training data (the watchdog starts training from here)
│   └── valid/images, valid/labels   # validation data. Also used as calibration images for INT8
├── model_weights/               # sam_vit_b_01ec64.pth (downloaded automatically)
├── runs/train/worx_segmentation_v2/weights/best.pt
└── exported_models/             # MowerAIn_seg.onnx, MowerAIn_seg_htp_context.bin, …
```

## 2. Get the code

```bash
cd /home/jovyan/work
git clone https://github.com/Ragsie/export_setup.git
cd export_setup
```

`mlops_master.py` imports `export.py` (`from export import export_pipeline`), so the two files must be in
the same folder and the script must be started from there.

## 3. Python environment

```bash
# PyTorch with CUDA (pick the command that matches your driver on pytorch.org)
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu121

# Training and export
pip install ultralytics onnx onnxslim opencv-python numpy

# The MLOps pipeline (auto-annotation, schedule, watchdog)
pip install transformers schedule watchdog
pip install git+https://github.com/facebookresearch/segment-anything.git
```

Check the GPU:
```bash
python -c "import torch; print(torch.cuda.is_available(), torch.cuda.get_device_name(0))"
```

On first use, `yolo26n-seg.pt` (Ultralytics), `IDEA-Research/grounding-dino-base` (Hugging Face) and SAM
ViT-B (`sam_vit_b_01ec64.pth`, about 375 MB) are downloaded automatically, so the server needs internet
access.

## 4. Qualcomm QNN SDK

1. Download the **Qualcomm AI Runtime SDK (QAIRT)** for Linux x86_64 from Qualcomm (Qualcomm Software
   Center / Qualcomm AI Hub, requires a free Qualcomm account).
2. Unpack it, e.g. to `/opt/qcom/qnn` or `/home/jovyan/work/qnn`.
3. Install the SDK's dependencies (clang/libc++ for `qnn-model-lib-generator` and Python packages for the
   converter). The SDK has its own check scripts in `bin/`:
   ```bash
   export QNN_SDK_ROOT=/opt/qcom/qnn
   sudo bash $QNN_SDK_ROOT/bin/check-linux-dependency.sh
   python3.12 $QNN_SDK_ROOT/bin/check-python-dependency
   ```
4. `export.py` looks for the SDK in this order: `--qnn_root`, the `QNN_SDK_ROOT` environment variable,
   then `/home/jovyan/work/qnn`, `/home/jovyan/work/snpe/qnn`, `/home/jovyan/work/snpe`,
   `/opt/qcom/qnn`, `/opt/qcom/snpe`.

The following must exist in the SDK:
```
bin/x86_64-linux-clang/qnn-onnx-converter
bin/x86_64-linux-clang/qnn-model-lib-generator
bin/x86_64-linux-clang/qnn-context-binary-generator
lib/x86_64-linux-clang/libQnnHtp.so
lib/x86_64-linux-clang/libQnnHtpNetRunExtensions.so
```

> ⚠️ **Version:** The mower runs the QNN runtime from `qai-appbuilder==2.51.40`
> (`ARG QAI_APPBUILDER_VERSION` in `depth_fusion/Dockerfile`). Use a QAIRT SDK of the **same or an older**
> version, otherwise the mower cannot load the `.bin` file. If you use a newer SDK, raise
> `QAI_APPBUILDER_VERSION` and rebuild `depth_fusion`.

## 5. `data.yaml`

`mlops_master.py` expects `/home/jovyan/work/data.yaml`. The names and their order must match
`CLASS_MAP`:

```yaml
path: /home/jovyan/work/dataset
train: train/images
val: valid/images

names:
  0: Animal
  1: Grass
  2: Pavement
  3: Poop
  4: Toy
  5: Tree
  6: Wall
```

## 6. NFS: images from the mower

The mower saves uncertain images in `/opt/omnimow/incoming_raw`. Make that folder the server's
`incoming_raw/` by sharing it over NFS:

**On the server** (or in TrueNAS: *Shares → NFS*): share the folder that is `/home/jovyan/work/incoming_raw`
inside the container (in the tested setup `/mnt/Meta-pool/yolo_training/incoming_raw`), with write access
for the mower's IP. With a plain Linux NFS server:

```bash
# /etc/exports
/mnt/Meta-pool/yolo_training/incoming_raw  192.168.1.50(rw,sync,no_subtree_check,all_squash,anonuid=1000,anongid=100)
sudo exportfs -ra
```

**On the mower** (`/etc/omnimow/robot.env`):
```bash
OMNIMOW_NFS_SERVER_IP="192.168.1.100"
OMNIMOW_NFS_SHARE="/mnt/Meta-pool/yolo_training/incoming_raw"
```
and run `sudo bash ~/omnimow/system_setup/host_setup.sh` again. The share is mounted with
`x-systemd.automount` and `nofail`, so the mower still boots when the server is off.

Without NFS (`OMNIMOW_NFS_SERVER_IP=""`) the images stay on the mower's SSD, and you can fetch them
manually:
```bash
rsync -av omnimow@<mower-ip>:/opt/omnimow/incoming_raw/ /home/jovyan/work/incoming_raw/
```

## 7. Start the pipeline

```bash
cd /home/jovyan/work/export_setup
python mlops_master.py
```

```
🤖 OmniMow MLOps Pipeline Startet!
🌙 Kl. 23:00 Plan: Grounded-SAM scanner '/home/jovyan/work/incoming_raw' -> '/home/jovyan/work/review'
⚡ Træning Trigger: Auto-starter YOLOv26-seg træning, når du flytter godkendte filer til '/home/jovyan/work/dataset/train/images'
```
(The script's own messages are in Danish.)

Keep it running in the background, e.g. in `tmux`/`screen`, as a systemd service or as the container's
start command.

Next: [Training the AI model](Training-the-AI-Model).
