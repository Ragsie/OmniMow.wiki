# Stereo calibration

Stereo depth, SLAM and the position of AI obstacles all require the two cameras to be calibrated. This
happens **automatically on first boot**: `stereo_vision` waits for a checkerboard and only starts the
normal stereo node once the calibration is saved.

## 1. Print a checkerboard

* **10 × 7 inner corners** (= 11 × 8 squares), **25 mm squares**, A4
* For example from [markhedleyjones.com](https://markhedleyjones.com/projects/calibration-checkerboard-collection)
  (A4, 25 mm squares, 10x7 vertices)
* Print at **100 % scale** (not "fit to page"), measure one square to check, and glue the paper
  completely flat onto cardboard or a board

If you use a different board, set `OMNIMOW_CALIB_BOARD_COLS`, `_ROWS` and `_SQUARE` in `robot.env` (see [Configuration](Configuration)).

## 2. Calibrate

1. Start the mower (or `docker compose ... restart stereo_vision`).
2. Hold the board **0.5-2 m** in front of the mower so that **both** cameras see the whole board.
3. Move it to a new position (left/right, near/far, out into the corners of the image, tilted in
   different directions) and **hold it still for a moment**. A view is taken automatically once the
   board stands still in a new position. The cameras run independently of each other, so a moving board
   would sit in different places in the left and right image.
4. After `OMNIMOW_CALIB_SAMPLES` (30) views the calibration is computed, checked and saved.

Follow along in the log or in the app:

```bash
docker compose -f ~/omnimow/system_setup/docker-compose.yml logs -f stereo_vision
cat /opt/omnimow/calibration/status.json
```

`status.json` goes through the states `waiting_for_board` → `capturing` → `calibrating` → `done`
(or `retrying` / `failed` with a reason). When it is done, it shows the RMS errors (left, right and
stereo), the measured baseline and the focal length.

## Quality checks

The calibration is rejected and retried if

* the RMS error is above `OMNIMOW_CALIB_MAX_RMS` (default 1.0 px)
* the measured baseline is far from `OMNIMOW_CAMERA_BASELINE` (60 mm)
* the left and right cameras are swapped. Then swap `OMNIMOW_CAMERA_ID_LEFT` and `_RIGHT`, or check
  `OMNIMOW_CAMERA_UPSIDE_DOWN`

Tips for a good calibration:
* Good, even light and no glare on the board
* Cover the whole image, including the corners. The `rational` lens model follows the strong
  distortion at the edges of the wide field of view (~72°)
* Use views with a tilted board, not only a board square-on to the camera

## Recalibrate

Needed after changing `OMNIMOW_CAMERA_GPU_SCALE`, `OMNIMOW_CAMERA_UPSIDE_DOWN`, the resolution or the
camera mounting.

* **From the app:** "Recalibrate" (calls `POST /api/calibration/restart`, which moves the old calibration
  to `previous_<date>/`)
* **Manually:**
  ```bash
  sudo rm /opt/omnimow/calibration/left.yaml
  docker compose -f ~/omnimow/system_setup/docker-compose.yml restart stereo_vision
  ```

## Offline calibration

If you have recorded image pairs (`left_XXX.png` / `right_XXX.png`), the calibration can be run on them:

```bash
python3 stereo_vision/calibrate_stereo.py --images <folder> --out <output folder>
```

Without `--out` the result goes to `/calibration`, the folder inside the `stereo_vision` container.
