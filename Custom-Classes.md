# Custom classes

To teach the model new objects (e.g. `hose` for garden hoses or `hedgehog` for hedgehogs), or to change
the classes, the class list has to be changed in **four places, in the same order**.

> ⚠️ The class IDs are the position in the list. If the classes are in a different order on the server
> and on the mower, the mower will think, for example, that a dog is grass. **Add new classes at the
> end**, so the existing IDs stay the same.

## 1. Training server: `mlops_master.py` → `CLASS_MAP`

Add the class with text prompts for Grounding DINO:

```python
CLASS_MAP = {
    0: {"name": "Animal",   "prompts": ["dog", "puppy", ...]},
    ...
    6: {"name": "Wall",     "prompts": ["brick wall", ...]},
    7: {"name": "Hose",     "prompts": ["garden hose", "green hose", "coiled hose"]},
    8: {"name": "Hedgehog", "prompts": ["hedgehog", "small spiky animal"]},
}
```

Good prompts are short, concrete English descriptions of how the object looks in your camera.
`review/classes.txt` is updated automatically at start-up.

**Mask subtraction:** auto-annotation subtracts every class **except 1 (Grass) and 2 (Pavement)** from
the grass and pavement masks (`if cid not in [1, 2]`). New obstacle classes therefore become holes in the
grass automatically. If your new class is a *surface* (e.g. `Gravel`), add its ID to that list in both
places in `run_auto_annotation()`.

## 2. Training server: `data.yaml`

```yaml
names:
  0: Animal
  1: Grass
  2: Pavement
  3: Poop
  4: Toy
  5: Tree
  6: Wall
  7: Hose
  8: Hedgehog
```

## 3. Mower: `depth_fusion/depth_fusion_node.py` → `CLASS_NAMES`

```python
CLASS_NAMES = ["dog", "grass", "pavement", "poo", "toy", "tree", "wall", "hose", "hedgehog"]
```

The names are only used in `/vision/detections` and in the log. What matters is the order.

## 4. Mower: what the classes mean

The defaults of the ROS parameters in `depth_fusion_node.py`:

```python
self.declare_parameter('obstacle_classes', [0, 3, 4, 5, 6, 7, 8])   # avoid (Nav2 costmap)
self.declare_parameter('hazard_classes', [0, 8])                    # stop the blade and wait
self.declare_parameter('active_learning_classes', [0, 3, 4, 7, 8])  # save uncertain images
self.declare_parameter('grass_classes', [1])                        # may be mowed
```

| List | Effect |
|------|--------|
| `obstacle_classes` | The mask's pixels become obstacle points (`/vision/obstacle_points`) |
| `hazard_classes` | `/vision/hazard = true` → the blade stops, the mower waits |
| `active_learning_classes` | Uncertain detections (0.20-0.50) are saved for the next training round |
| `grass_classes` | Everything nearby that is **neither** grass nor an obstacle becomes lawn edge |

Then rebuild `depth_fusion`:

```bash
cd ~/omnimow
docker compose -f system_setup/docker-compose.yml build depth_fusion
docker compose -f system_setup/docker-compose.yml up -d depth_fusion
```

## 5. Train and publish

1. Annotate images with the new classes (auto-annotation helps, but review them).
2. Train a new model. When the class list changes, start from `yolo26n-seg.pt` (or an earlier `best.pt`:
   Ultralytics adapts the classification head itself).
3. [Export](Exporting-the-AI-Model), [test](Testing-the-AI-Model) and
   [publish](Deploying-the-AI-Model).

> **Deployment order:** deploy the new `depth_fusion` code first, then the new model.
> Until both are in place, new classes are shown with their ID number instead of their name.

The log confirms that everything matches:
```
Model outputs: [(1, 300, 38), ...] (9 classes expected: dog, grass, ..., hose, hedgehog)
```
