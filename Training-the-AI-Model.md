# Training the AI model

Requires a configured [training server](Training-Server).

There are two ways to train:

* **A. Automatic (recommended):** `mlops_master.py` runs the whole loop. The mower's uncertain images are
  auto-annotated every night, you approve them, and training and export start by themselves.
* **B. Manual:** you train with Ultralytics yourself and export with `export.py`.

---

## Step 0: The first dataset

The first model has to be trained on a starter dataset. Without a model, the mower cannot find
"uncertain" images yet.

1. **Collect images** from the mower's camera at the height and angle where it is mounted (about 10 cm
   above the ground, looking forward). Images from a phone at knee height do not look like what the
   mower sees.
   * Record with the mower: save images from the `/stereo/left/image_rect_color/compressed` topic (that is
     exactly the image the model gets), and put the JPEGs in `incoming_raw/`.
   * Variety: sun, shade, overcast, dew, morning and evening, short and long grass, different seasons.
   * With and without dogs, poo, toys, trees/bushes, walls/fences and pavement.
   * A few hundred images is a good start. The more examples of the rare classes (poo, toys), the better.
2. **Put them in `incoming_raw/`** and let auto-annotation make suggestions (see step 1), or annotate them
   yourself in AnyLabeling / Label Studio / Roboflow in YOLO-seg format.
3. Put about **10-20 % in `dataset/valid/`** and the rest in `dataset/train/`.
   **The validation images are also used as calibration images for INT8 quantization**, so they must be
   representative of what the mower sees.

### YOLO-seg label format

One `.txt` per image with the same name (`img_123.jpg` → `img_123.txt`). One line per polygon:

```
<class-id> x1 y1 x2 y2 x3 y3 ...
```
Coordinates are normalized to 0-1 relative to the image width/height. Example:
```
1 0.000000 0.512000 0.998000 0.498000 1.000000 1.000000 0.000000 1.000000
3 0.441000 0.702000 0.468000 0.695000 0.479000 0.731000 0.447000 0.738000
```

---

## A. Automatic pipeline (`mlops_master.py`)

### Step 1: Auto-annotation (every evening at 23:00)

`run_auto_annotation()` goes through every image in `incoming_raw/`:

1. **Grounding DINO Base** (`IDEA-Research/grounding-dino-base`) finds boxes from text prompts for each
   class (threshold 0.22 / text 0.20, so small and partly hidden objects in the grass are caught too):

   | Class | Prompts |
   |-------|---------|
   | 0 Animal | dog, puppy, canine, cat, kitten, feline, pet |
   | 1 Grass | lawn, green grass, turf, mowed grass |
   | 2 Pavement | concrete slab, paving stones, patio tiles, sidewalk, cobblestone |
   | 3 Poop | dog feces, dog poop, animal droppings, dark feces on grass, poop on lawn |
   | 4 Toy | dog toy, cloth toy, plush toy, frisbee, ball, stuffed animal |
   | 5 Tree | tree trunk, bush, shrub, plant pot |
   | 6 Wall | brick wall, wooden fence, black wooden fence, building facade, shed wall |

2. **Batched NMS** (torchvision, IoU 0.45) removes duplicate boxes within the same class.
3. **SAM ViT-B** produces a precise mask for each box.
4. **Mask subtraction:** all obstacles (animal, poo, toy, tree, wall) are subtracted from the grass and
   pavement masks, so the grass gets holes exactly where the obstacles are. This gives sharp lawn edges.
5. The masks are turned into YOLO polygons (islands smaller than 25 px are dropped).
6. Image and label are moved to `review/images/` and `review/labels/`.

To run it right away instead of waiting until 23:00:
```bash
cd /home/jovyan/work/export_setup
python -c "import mlops_master; mlops_master.run_auto_annotation()"
```

### Step 2: Review (you)

Auto-annotation is a **suggestion** and makes mistakes (e.g. a leaf that becomes poo, or a cat that
becomes a toy). Always review before training:

1. Open `review/` in **[AnyLabeling](https://github.com/vietanhdev/anylabeling)** (or X-AnyLabeling).
   `review/classes.txt` with the 7 class names is written automatically.
2. Fix polygons, delete wrong ones and add missing ones.
3. Images without relevant objects are welcome (empty labels are valid "negative" examples).
4. **Move** the approved pairs (image + `.txt`) to `dataset/train/images/` and `dataset/train/labels/`
   (and some to `dataset/valid/`).

### Step 3: Training (starts by itself)

A watchdog monitors `dataset/train/images/` and `dataset/train/labels/`. **10 seconds after the last
file** has been moved in (debounce), `run_training_job()` starts. Only one training runs at a time.

Training starts from `yolo26n-seg.pt` (the pretrained COCO weights) with settings for a lawn mower:

| Parameter | Value | Why |
|-----------|-------|-----|
| `imgsz` | 800 | High resolution, so small poo and toys are visible |
| `epochs` / `patience` | 150 / 25 | Stops early if validation stops improving |
| `batch` | 8 | Fits 6 GB of VRAM (GTX 1660). Lower it on "CUDA out of memory" |
| `mosaic` / `close_mosaic` | 1.0 / 15 | Mosaic is turned off for the last 15 epochs |
| `copy_paste` | 0.3 | Copies objects into other images (more rare-class examples) |
| `scale`, `translate`, `degrees` | 0.6, 0.1, 5.0 | Geometric variety, the camera tilts a little on uneven ground |
| `fliplr` / `flipud` | 0.5 / 0.0 | Horizontal flips, never upside down |
| `erasing` | 0.2 | Partly hidden objects |
| `hsv_h`, `hsv_s`, `hsv_v` | 0.015, 0.7, 0.4 | Sun, shade and glare in dew |

Result: `runs/train/worx_segmentation_v2/weights/best.pt` (plus plots, confusion matrix and examples in
the same folder).

### Step 4: Export (starts by itself)

After training, the pipeline calls `export_pipeline()` from `export.py` with:
* `best.pt` as the model
* `dataset/valid/images` as calibration images
* the name `MowerAIn_seg` → **`exported_models/MowerAIn_seg_htp_context.bin`**

Details: [Exporting the AI model](Exporting-the-AI-Model).

### Step 5: Test and publish (you)

The new model is **not** rolled out automatically. [Test it](Testing-the-AI-Model), and
[publish it as a GitHub release](Deploying-the-AI-Model) once you are happy with it.

---

## B. Manual training

```bash
cd /home/jovyan/work
yolo segment train model=yolo26n-seg.pt data=data.yaml imgsz=800 epochs=150 patience=25 batch=8 \
     project=runs/train name=my_model mosaic=1.0 close_mosaic=15 copy_paste=0.3 scale=0.6 \
     erasing=0.2 degrees=5.0 translate=0.1 fliplr=0.5 flipud=0.0 hsv_h=0.015 hsv_s=0.7 hsv_v=0.4
```

or in Python:

```python
from ultralytics import YOLO
model = YOLO("yolo26n-seg.pt")
model.train(data="/home/jovyan/work/data.yaml", imgsz=800, epochs=150, batch=8, device=0)
```

To continue training an existing model on new images (fine-tuning), start from its weights instead of
`yolo26n-seg.pt`:

```python
model = YOLO("runs/train/worx_segmentation_v2/weights/best.pt")
```

Then export with `export.py` (see [Exporting the AI model](Exporting-the-AI-Model)).

---

## Evaluating the model

```bash
yolo segment val model=runs/train/worx_segmentation_v2/weights/best.pt data=/home/jovyan/work/data.yaml imgsz=800
```

Look especially at:
* **mAP50 (Mask)** for `Animal`, `Poop` and `Toy`. These are the ones that protect the dog and the blade.
* **Confusion matrix:** is `Poop` confused with `Grass`? Then collect more examples.
* **Recall for Animal:** a dog that is missed is worse than a false alarm.

Try the model on new images:
```bash
yolo segment predict model=runs/train/worx_segmentation_v2/weights/best.pt source=/path/to/images imgsz=800 conf=0.5
```

## Tips

* **Quality over quantity:** 300 well-annotated images from your own garden beat 3,000 random ones.
* **Balance:** if there are few examples of poo and toys, add more (that is what active learning is set
  up to find).
* **Keep the validation set fixed:** so you can compare model versions fairly.
* **Keep `best.pt` for every release**, so you can fine-tune further or go back.
