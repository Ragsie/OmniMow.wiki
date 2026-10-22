# Exporting the AI model

The Hexagon v68 NPU in the QCS6490 runs **only quantized models (INT8/INT16)** and only as a **QNN
context binary**. `export.py` from [export_setup](https://github.com/Ragsie/export_setup) does the whole
conversion **offline on the x86_64 server**. The mower just loads the finished `.bin`.

```
best.pt ──[1] Ultralytics──▶ .onnx ──[2] qnn-onnx-converter──▶ .cpp + .bin (INT8 weights)
        ──[3] qnn-model-lib-generator──▶ lib<name>.so (x86_64)
        ──[4] qnn-context-binary-generator + libQnnHtp.so──▶ <name>_htp_context.bin (Hexagon v68)
```

Requires a configured [training server](Training-Server) with the QNN SDK.

## Quick start

```bash
cd /home/jovyan/work/export_setup
python export.py \
    --model /home/jovyan/work/runs/train/worx_segmentation_v2/weights/best.pt \
    --calib_dir /home/jovyan/work/dataset/valid/images \
    --name MowerAIn_seg
```

Result:
```
🎉 FULDFØRT! Din Hexagon NPU Context Binary (.bin) er klar til Radxa Dragon Q6A!
→ /home/jovyan/work/exported_models/MowerAIn_seg_htp_context.bin
```
(The script's own messages are in Danish.)

> **Use `--name MowerAIn_seg`.** Without it, the name is the `.pt` file's name (`best` →
> `best_htp_context.bin`). The mower expects `MowerAIn_seg_htp_context.bin` (`OMNIMOW_MODEL_ASSET`).
> You can also just rename the file before publishing.

## All options

| Flag | Default | Description |
|------|---------|-------------|
| `--model` | (required) | The trained YOLO `.pt` |
| `--calib_dir` | (required) | Folder with **50-200 images** for quantization (e.g. the validation images). At most 100 are used; `.jpg/.jpeg/.png/.bmp` directly in the folder |
| `--imgsz` | `800` | Input size. **Must be the same as in training** |
| `--name` | the `.pt` file's name | Output name (only `A-Z a-z 0-9 _`, other characters become `_`) |
| `--out_dir` | `/home/jovyan/work/exported_models` | Output folder |
| `--qnn_root` | auto | Path to the QNN SDK (otherwise `QNN_SDK_ROOT` or the default paths) |
| `--act_bitwidth` | `8` | `8` = fastest (A8W8). `16` = better accuracy (A16W8), but slower |
| `--dsp_arch` | `v68` | Hexagon architecture (QCS6490 = v68) |
| `--soc_model` | `35` | QNN SoC ID (QCS6490 = 35) |

## What happens in each step

### Preparation: calibration data
The calibration images are checked **before** the slow export. Each image is:
* letterboxed to 800 × 800 with a grey (114) border, **exactly like on the mower** (`yolo_seg.letterbox`)
* converted to RGB float32 0-1 in **NHWC**
* saved as `calib_raw/calib_XXXX.raw`, with the paths written to `input_list.txt`

Quantization measures the value ranges inside the network on these images. **Use images that look like
what the mower sees** (same camera and angle, grass, shadows). Otherwise the INT8 model loses detections.

### Step 1/4: PyTorch → ONNX
```python
YOLO(pt).export(format="onnx", imgsz=800, opset=17, simplify=True)
```
YOLO26 is exported **end-to-end** (NMS-free) by default: outputs `(1, 300, 38)` + mask prototypes
`(1, 32, 200, 200)`. The mower also understands the classic format with NMS on the CPU. To get it, add
`end2end=False` to `model.export(...)` in `export_pt_to_onnx()` in `export.py`. The ONNX file is saved
as `<name>.onnx` and can be used for testing on a PC.

### Step 2/4: ONNX → QNN (quantized)
```bash
qnn-onnx-converter -i MowerAIn_seg.onnx -o qnn_generated_cpp/MowerAIn_seg.cpp \
    --input_list input_list.txt --act_bitwidth 8 --weights_bitwidth 8 --bias_bitwidth 32
```
Produces `MowerAIn_seg.cpp` (the graph) and `MowerAIn_seg.bin` (the quantized weights).

### Step 3/4: QNN C++ → x86_64 shared library
```bash
qnn-model-lib-generator -c qnn_generated_cpp/MowerAIn_seg.cpp -b qnn_generated_cpp/MowerAIn_seg.bin \
    -o exported_models -t x86_64-linux-clang
```
The library is built for **x86_64** (not aarch64), because `qnn-context-binary-generator` runs on the
server and has to `dlopen()` it.

### Step 4/4: Hexagon context binary
The script writes two config files so the binary is compiled for the right NPU:

`htp_config.json`
```json
{
  "graphs":  [{ "graph_names": ["MowerAIn_seg"], "O": 3 }],
  "devices": [{ "dsp_arch": "v68", "soc_model": 35 }]
}
```
`htp_backend_config.json`
```json
{
  "backend_extensions": {
    "shared_library_path": "<QNN_SDK_ROOT>/lib/x86_64-linux-clang/libQnnHtpNetRunExtensions.so",
    "config_file_path": "<out_dir>/htp_config.json"
  }
}
```
and runs:
```bash
qnn-context-binary-generator \
    --model exported_models/x86_64-linux-clang/libMowerAIn_seg.so \
    --backend $QNN_SDK_ROOT/lib/x86_64-linux-clang/libQnnHtp.so \
    --output_dir exported_models \
    --config_file exported_models/htp_backend_config.json \
    --binary_file MowerAIn_seg_htp_context
```
→ `exported_models/MowerAIn_seg_htp_context.bin`

## Output

```
exported_models/
├── MowerAIn_seg.onnx                 # float model (testing on a PC, comparison)
├── MowerAIn_seg_htp_context.bin      # ← THE ONE THAT GOES ON THE MOWER
├── calib_raw/, input_list.txt        # calibration data
├── qnn_generated_cpp/                # QNN C++ graph + quantized weights
├── x86_64-linux-clang/libMowerAIn_seg.so
└── htp_config.json, htp_backend_config.json
```

## Using it from Python

`mlops_master.py` uses the same function after training:

```python
from export import export_pipeline

bin_path = export_pipeline(
    "runs/train/worx_segmentation_v2/weights/best.pt",
    calib_dir="/home/jovyan/work/dataset/valid/images",
    out_dir="/home/jovyan/work/exported_models",
    imgsz=800,
    base_name="MowerAIn_seg",
)   # the path to the .bin, or None on failure
```

## Exporting a different model

`export.py` works with any Ultralytics segmentation model, but remember:

* **Segmentation only:** the mower expects a detection tensor **and** mask prototypes. A plain detection
  model (without `-seg`) gives the error `Expected a detection and a prototype output`.
* **Larger models** (`yolo26s-seg`, `-m`) give better accuracy but lower FPS on the NPU. `n` was chosen
  for real time.
* **A different `imgsz`** works: the mower reads the input size from the model. Then also set
  `OMNIMOW_AI_IMAGE_WIDTH` to the new width so the image is not scaled up.
* **Other classes:** see [Custom classes](Custom-Classes).

## Export errors

| Error | Fix |
|-------|-----|
| `Kunne ikke finde QNN SDK` (QNN SDK not found) | Set `QNN_SDK_ROOT`, or use `--qnn_root` |
| `Ingen billeder fundet i …` (no images found) | `--calib_dir` must point to a folder with images directly in it (not in subfolders) |
| `qnn-onnx-converter` fails with a Python import error | Run the SDK's `check-python-dependency` with `python3.12`. The script runs the Python tools with `/usr/bin/python3.12` if it exists |
| `qnn-model-lib-generator` fails with compile errors | clang/libc++ is missing (`check-linux-dependency.sh`). Conda's `CFLAGS`/`CXXFLAGS`/`LDFLAGS` are already cleared by the script |
| `libQnnHtpNetRunExtensions.so findes ikke` (does not exist) | Wrong or incomplete SDK. Use a QAIRT SDK with the x86_64 HTP backend |
| Op not supported on HTP | Try a newer QAIRT SDK, or export with `end2end=False` |
| The mower says `Could not load model` | Usually a newer QNN SDK than the mower's `qai-appbuilder`. See [AI model: overview](AI-Model-Overview#versions-that-must-match) |

Next: [Testing the AI model](Testing-the-AI-Model) → [Deploying the AI model](Deploying-the-AI-Model).
