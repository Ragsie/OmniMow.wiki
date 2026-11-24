# Configuration (`omnimow.env` and `robot.env`)

The settings are read from three files, in this order. A value in a later file wins:

| File | Contents | Who changes it |
|------|----------|----------------|
| `system_setup/omnimow.env` | **The defaults** (Worx Landroid M600 Plus). Linked to `/etc/omnimow/omnimow.env` | The project. **Do not edit it on the mower**: a software update replaces it with the release's version |
| `/etc/omnimow/robot.env` | **This mower's own values**: its measurements, other cameras, your fork, a training server ... | You, with `configure_robot.sh` or an editor. Outside the repository, so **software updates never touch it** |
| `/etc/omnimow/hardware.env` | The hardware `host_setup.sh` found (platform, cameras, AI model) | `host_setup.sh`. Do not edit it: set the values in `robot.env`; they are only found automatically while they are `auto` |

They are loaded by the containers (`env_file`, all but `app_backend` and `rosbridge_websocket`), by `host_setup.sh`, by `update_model.sh` and by
`update_software.sh`. `robot.env` only needs the settings that differ from `omnimow.env`; everything it
leaves out keeps following the defaults of new releases. The tables below show every setting and its
default in `omnimow.env`; to change one, put it in `robot.env`.

> Mowers installed before `robot.env` existed: values you changed in `omnimow.env` are moved to
> `robot.env` automatically the next time `host_setup.sh` or a software update runs, and
> `omnimow.env` is restored.

## Your own robot (`configure_robot.sh`)

On the first installation from a terminal, `host_setup.sh` asks which robot it is set up for:

```
OmniMow robot setup - saved in /etc/omnimow/robot.env (software updates keep it)
  1) Worx Landroid M600 Plus - the defaults in omnimow.env, nothing to measure
  2) My own robot - enter its measurements
```

With **2** it asks for the measurements in **centimetres**, measured from the middle between the two
drive wheels (where the robot turns). Enter keeps the value in brackets, and `0,40` works as well as
`0.40`:

| Question | Setting |
|----------|---------|
| Track width (centre of the left to centre of the right drive wheel) | `OMNIMOW_TRACK_WIDTH` |
| Body length in front of / behind the drive wheel axle, body width | `OMNIMOW_FOOTPRINT` |
| Cutting width | `OMNIMOW_CUT_WIDTH` |
| Extra distance Nav2 keeps from obstacles (more when the blade is at the edge) | `OMNIMOW_NAV2_INFLATION_RADIUS` |
| Camera height, distance in front of the axle, tilt in degrees, lens distance in mm, upside down | `OMNIMOW_CAMERA_HEIGHT_Z`, `_OFFSET_X`, `_PITCH_Y`, `_BASELINE`, `_UPSIDE_DOWN` |
| CAN IDs of the drive VESCs, blade ERPM | `OMNIMOW_VESC_LEFT_ID` / `_RIGHT_ID`, `OMNIMOW_CUTTER_ERPM` |

Worked out from the answers: the Nav2 outline (`OMNIMOW_FOOTPRINT`), the circle around it
(`OMNIMOW_ROBOT_RADIUS`), the inflation (robot radius + the extra distance) and the distance to the lawn
edge during automatic mapping (`OMNIMOW_EDGE_DISTANCE` = half the width + 8 cm). With the Worx
measurements this gives the default outline, inflation and edge distance.

Without a terminal (a software update from the app, cloud-init) nothing is asked and the defaults are
used.

### Changing something later

```bash
cd ~/omnimow
sudo bash system_setup/host_setup.sh --configure                 # the questions again, then apply
sudo bash system_setup/configure_robot.sh                        # only the questions
sudo bash system_setup/configure_robot.sh --set OMNIMOW_SLAM_MODE=localization OMNIMOW_CAMERA_HEIGHT_Z=0.12
sudo bash system_setup/configure_robot.sh --show                 # what robot.env sets
sudo nano /etc/omnimow/robot.env                                 # or edit it: copy the line from omnimow.env
```

Any setting from `omnimow.env` can go in `robot.env`, not only the measurements.

### Applying a change

```bash
sudo bash ~/omnimow/system_setup/host_setup.sh     # recommended, or:
docker compose -f ~/omnimow/system_setup/docker-compose.yml up -d --force-recreate <service>
```

Platform, cameras, desktop, Portainer, training server and the update intervals need `host_setup.sh`.

* **Track width or VESC IDs** changed: [flash the drive ESP32](ESP32-Firmware) again, they are built
  into its firmware.
* **Camera mounting** changed (upside down, lens distance, GPU scaling): delete the calibration and
  [recalibrate](Stereo-Calibration).

## Hardware and host

| Variable | Default | Description |
|----------|---------|-------------|
| `OMNIMOW_PLATFORM` | `auto` | `auto` finds the board: `radxa` (Dragon Q6A, AI on the NPU), `x86` (mini PC, AI on the CPU), `pi` (Raspberry Pi, not tested, AI on the CPU, USB cameras only). Or set one yourself (also `generic`) |
| `OMNIMOW_DESKTOP` | `false` | `false`: the board boots without the desktop (GNOME), which leaves its RAM and CPU to the stack. `true`: boot into the desktop again. Takes effect after running `host_setup.sh` and a reboot |

## Chassis and motors

| Variable | Default | Description |
|----------|---------|-------------|
| `OMNIMOW_TRACK_WIDTH` | `0.40` | Track width (m). Only used by the ESP32 Drive firmware, built in when it is flashed |
| `OMNIMOW_ROBOT_RADIUS` | `0.28` | Robot radius (m). `mowing_control` keeps the keepout zone this far (+5 cm) inside the lawn edge |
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
| `OMNIMOW_CAMERA_UPSIDE_DOWN` | `false` | `true`: the camera pair is mounted upside down. **Recalibrate after changing it** |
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
| `OMNIMOW_SCAN_MIN_HEIGHT` | `0.05` | Lowest point (m above the ground) the virtual LiDAR counts as an obstacle for Nav2. Raise it (e.g. `0.08`) if long grass shows up as obstacles and passes are skipped |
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

## Docking

| Variable | Default | Description |
|----------|---------|-------------|
| `OMNIMOW_DOCK_STAGING_DISTANCE` | `1.0` | Distance (m) in front of the dock where Nav2 stops before the slow approach. The dock's position is found by the mower itself (`/opt/omnimow/dock.json`, see [Docking](Mapping-and-Mowing#4-docking)) |
| `OMNIMOW_DOCK_SPEED` | `0.05` | Speed (m/s) of the slow approach |
| `OMNIMOW_DOCK_MAX_DISTANCE` | `2.0` | The approach stops after this many metres without charging current |
| `OMNIMOW_DOCK_STAGING_X` / `_Y` / `_YAW` | empty | Only to fix the staging pose by hand (map metres, radians, all three). Empty: found automatically |

## Live video (app)

| Variable | Default | Description |
|----------|---------|-------------|
| `OMNIMOW_STREAM_PORT` | `8889` | Port of `video_stream`. The app connects to `ws://<mower-ip>:8889/webrtc`, so only change it together with the app |
| `OMNIMOW_STREAM_OVERLAY` | `true` | Draw the AI detections (box, class, score) on the image |

## Software updates

| Variable | Default | Description |
|----------|---------|-------------|
| `OMNIMOW_SOFTWARE_REPO` | empty | GitHub repository (`owner/name`) whose newest release the mower offers as an update in the app. **Empty: the repository the mower was installed from** (the origin of the clone in `~/omnimow`, e.g. `Ragsie/OmniMow` or your fork). Set it to take the updates from another repository |
| `OMNIMOW_SOFTWARE_CHECK_MIN` | `60` | Minutes between checks for a new release |

## Portainer

| Variable | Default | Description |
|----------|---------|-------------|
| `OMNIMOW_PORTAINER` | `true` | Install Portainer CE |
| `OMNIMOW_PORTAINER_PORT` | `9443` | HTTPS port |

## AI model and training

| Variable | Default | Description |
|----------|---------|-------------|
| `OMNIMOW_MODEL_REPO` | empty | GitHub repository whose newest release with a model the model is fetched from. **Empty: the same repository as the software updates.** Set it if your models are published in another repository |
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
