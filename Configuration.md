# Configuration (`omnimow.env`)

All configuration lives in one place: `system_setup/omnimow.env`. The file is linked to
`/etc/omnimow/omnimow.env` and loaded by the containers (`env_file`), by `host_setup.sh`, by
`update_model.sh`, by `update_software.sh` and when building the ESP32 firmware.

`host_setup.sh` also writes `/etc/omnimow/hardware.env` with the hardware it found (platform, cameras,
AI model). The containers read it **after** `omnimow.env`. Do not edit it: set the values in
`omnimow.env` instead; they are only found automatically while they are `auto` there.

Your changes in `omnimow.env` are kept when the mower installs a software update from the app: they are
merged with the new settings of the release (see [Installation](Installation#how-the-mower-updates)).

After a change:

```bash
sudo bash ~/omnimow/system_setup/host_setup.sh     # recommended, or:
docker compose -f ~/omnimow/system_setup/docker-compose.yml up -d --force-recreate <service>
```

## Hardware and host

| Variable | Default | Description |
|----------|---------|-------------|
| `OMNIMOW_PLATFORM` | `auto` | `auto` finds the board: `radxa` (Dragon Q6A, AI on the NPU), `x86` (mini PC, AI on the CPU), `pi` (Raspberry Pi, not tested, AI on the CPU, USB cameras only). Or set one yourself (also `generic`) |
| `OMNIMOW_DESKTOP` | `false` | `false`: the board boots without the desktop (GNOME), which leaves its RAM and CPU to the stack. `true`: boot into the desktop again. Takes effect after running `host_setup.sh` and a reboot |

## Chassis and motors

| Variable | Default | Description |
|----------|---------|-------------|
| `OMNIMOW_TRACK_WIDTH` | `0.40` | Track width (m). Also used by the ESP32 Drive firmware |
| `OMNIMOW_ROBOT_RADIUS` | `0.28` | Robot radius (m) for the collision zone |
| `OMNIMOW_FOOTPRINT` | rectangle | Robot outline for Nav2 (m, x forward, y left) |
| `OMNIMOW_NAV2_INFLATION_RADIUS` | `0.48` | Safety margin in the costmap. Larger than usual because the blade sits on the right-hand side |
| `OMNIMOW_VESC_LEFT_ID` / `_RIGHT_ID` | `1` / `2` | VESC CAN IDs |

## Camera

| Variable | Default | Description |
|----------|---------|-------------|
| `OMNIMOW_CAMERA_BASELINE` | `0.06` | Nominal baseline. Only used to sanity-check the calibration |
| `OMNIMOW_CAMERA_HEIGHT_Z` / `_OFFSET_X` / `_PITCH_Y` | `0.10` / `0.25` / `0.0` | Camera mounting (see [Hardware](Hardware)) |
| `OMNIMOW_CAMERA_BACKEND` | `auto` | `auto`: two USB cameras (`v4l2`) when they are plugged in, otherwise the Radxa's MIPI cameras (`libcamera`). Or set `libcamera`, `gstreamer` (v4l2src) or `v4l2` (e.g. USB cameras) |
| `OMNIMOW_CAMERA_ID_LEFT` / `_RIGHT` | device tree paths | libcamera IDs (`cam -l`). Swap them if the calibration reports "Left and right camera are swapped" |
| `OMNIMOW_CAMERA_UPSIDE_DOWN` | `true` | The camera pair is mounted upside down. **Recalibrate after changing it** |
| `OMNIMOW_CAMERA_DEVICE_LEFT` / `_RIGHT` | empty | Only for `gstreamer`/`v4l2`, e.g. `/dev/video2` / `/dev/video3`. Empty: USB cameras are found by the USB port they are in (`/dev/v4l/by-path/...`). If left and right are swapped, swap the USB plugs |
| `OMNIMOW_CAMERA_SENSOR_WIDTH` / `_HEIGHT` | `1920` / `1080` | Sensor format when GPU scaling is off |
| `OMNIMOW_CAMERA_FORMAT` | empty | Empty = the camera chooses. `NV12` on Radxa OS (Qualcomm camera stack) |
| `LIBCAMERA_SOFTISP_MODE` | `gpu` | Debayer on the Adreno GPU (3-5 ms) or `cpu` (12-25 ms) |
| `OMNIMOW_CAMERA_GPU_SCALE` | `true` | The GPU scales the whole sensor frame (1640×1232 binned, full field of view). Requires 4:3. **Recalibrate after changing it** |
| `OMNIMOW_CAMERA_FPS` | `30` | Camera frame rate. Higher keeps left and right frames closer in time |

## Stereo and calibration

| Variable | Default | Description |
|----------|---------|-------------|
| `OMNIMOW_CAMERA_WIDTH` / `_HEIGHT` | `640` / `480` | Resolution for stereo and calibration |
| `OMNIMOW_AI_IMAGE_WIDTH` | `800` | Width of the colour image for the AI. 800 = the model's input size |
| `OMNIMOW_STEREO_NUM_DISPARITIES` | `96` | More gives a shorter minimum distance but costs time |
| `OMNIMOW_STEREO_MODE` | `3way` | `3way` (fastest), `sgbm` or `hh4` |
| `OMNIMOW_STEREO_FPS` | `10` | Stereo frames per second |
| `OMNIMOW_STEREO_THREADS` | `4` | OpenCV threads |
| `OMNIMOW_CALIB_BOARD_COLS` / `_ROWS` / `_SQUARE` | `10` / `7` / `0.025` | Checkerboard inner corners and square size (m) |
| `OMNIMOW_CALIB_SAMPLES` | `30` | Number of views for the calibration |
| `OMNIMOW_CALIB_MODEL` | `rational` | Lens model: `rational` (8 coefficients) or `standard` (5) |
| `OMNIMOW_CALIB_STILL_PX` | `0.5` | The board must be still (pixels) before a view is taken |

## SLAM, AI and mowing

| Variable | Default | Description |
|----------|---------|-------------|
| `OMNIMOW_SLAM_MODE` | `mapping` | `mapping` extends the map, `localization` only localizes (use it once the map is complete) |
| `OMNIMOW_AI_GRASS_BOUNDARY` | `true` | Mark everything that is not grass as an obstacle (AI lawn edge) |
| `OMNIMOW_CUT_WIDTH` / `OMNIMOW_MOW_OVERLAP` | `0.18` / `0.03` | Cutting width and overlap between stripes (m) |
| `OMNIMOW_MOW_EDGE_MARGIN` | `0.0` | Distance from the zone edge to the mower's centre on perimeter passes |
| `OMNIMOW_MOW_PERIMETER_PASSES` | `1` | Number of perimeter passes before the stripes |
| `OMNIMOW_CUTTER_ERPM` | `25000` | Blade speed in ERPM. **Check it for your motor** |
| `OMNIMOW_MOW_BATTERY_RETURN` / `_RESUME` | `0.25` / `0.95` | Go home below 25 %, resume above 95 % |
| `OMNIMOW_MOW_HAZARD_CLEAR_SEC` | `5` | Seconds without a dog in view before mowing resumes |
| `OMNIMOW_EDGE_DISTANCE` | `0.28` | Distance to the lawn edge during automatic mapping |
| `OMNIMOW_AUTO_MAP_MAX_MIN` | `60` | Maximum time for one automatic mapping loop (min) |

Docking (has defaults in the code and can be added to `omnimow.env`):
`OMNIMOW_DOCK_STAGING_X` / `_Y` / `_YAW` (staging pose in front of the charging station on the map),
`OMNIMOW_DOCK_SPEED` (`0.05` m/s), `OMNIMOW_DOCK_MAX_DISTANCE` (`2.0` m).

## Live video (app)

| Variable | Default | Description |
|----------|---------|-------------|
| `OMNIMOW_STREAM_PORT` | `8889` | Port of `video_stream`. The app connects to `ws://<mower-ip>:8889/webrtc`, so only change it together with the app |
| `OMNIMOW_STREAM_OVERLAY` | `true` | Draw the AI detections (box, class, score) on the image |

## Software updates

| Variable | Default | Description |
|----------|---------|-------------|
| `OMNIMOW_SOFTWARE_REPO` | `Ragsie/OmniMow` | GitHub repository whose newest release the mower offers as an update in the app. **Point it at your own fork** |
| `OMNIMOW_SOFTWARE_CHECK_MIN` | `60` | Minutes between checks for a new release |

## Portainer

| Variable | Default | Description |
|----------|---------|-------------|
| `OMNIMOW_PORTAINER` | `true` | Install Portainer CE |
| `OMNIMOW_PORTAINER_PORT` | `9443` | HTTPS port |

## AI model and training

| Variable | Default | Description |
|----------|---------|-------------|
| `OMNIMOW_MODEL_REPO` | `Ragsie/OmniMow` | GitHub repository whose newest release with a model the model is fetched from. **Point it at your own repository if you train your own model** |
| `OMNIMOW_MODEL_ASSET` | `MowerAIn_seg_htp_context.bin` | File name of the release asset for the Radxa NPU (QNN context binary) |
| `OMNIMOW_MODEL_ASSET_ONNX` | `MowerAIn_seg.onnx` | File name of the release asset for the CPU (x86, Raspberry Pi) |
| `OMNIMOW_MODEL_CHECK_MIN` | `60` | Minutes between checks for a new model |
| `OMNIMOW_NFS_SERVER_IP` | empty | IP of the training server. Empty = images are kept locally |
| `OMNIMOW_NFS_SHARE` | `/mnt/nfs/omnimow_raw` | NFS share mounted on `/opt/omnimow/incoming_raw` |

Each mower installs the file that suits its hardware, so attach both to a release.

If your model or software repository is private, put a GitHub token with read access in `/etc/omnimow/github_token`:

```bash
echo "github_pat_xxx" | sudo tee /etc/omnimow/github_token > /dev/null
sudo chmod 600 /etc/omnimow/github_token
```

See [Deploying the AI model](Deploying-the-AI-Model).
