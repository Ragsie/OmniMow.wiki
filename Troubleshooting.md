# Troubleshooting

Always start with the install log and the container logs:

```bash
less /var/log/omnimow-install.log
COMPOSE="docker compose -f $HOME/omnimow/system_setup/docker-compose.yml"
$COMPOSE ps
$COMPOSE logs --tail 200 <service>
```
or Portainer at `https://<mower-ip>:9443`.

## NPU / AI model (`depth_fusion`)

| Symptom | Cause / fix |
|---------|-------------|
| Mission state `PAUSED: No AI vision (is depth_fusion running?) - waiting` | `depth_fusion` sends no `/vision/hazard` (container down, no model, inference errors). The blade stays off until it is back: check its log |
| `Model not found: /models/... - waiting for a deployed model...` | No model installed. `sudo omnimow-update-model`, or `host_setup.sh --model FILE`. The newest release with a model must carry the file for this hardware (`.bin` on the Radxa, `.onnx` on x86). See [Deploying](Deploying-the-AI-Model) |
| `The model could not be created on the NPU ... openSessionForPriority failed / 0x72` | A system problem, not the model. FastRPC cannot open a session on the cDSP. Check the items below |
| `WARNING: no fastrpc_shell_unsigned_3 from the host` | The DSP files are missing on the host (`/usr/share/qcom/.../dsp/cdsp`). Install the image's DSP/FastRPC packages |
| `Could not load model ...` after a new model | The model was built with a newer QNN SDK than the mower's `qai-appbuilder` (2.51.40), for the wrong `dsp_arch`/`soc_model`, or the file is corrupt. The old model keeps running |
| `Inference failed: Expected a detection and a prototype output` | The model is not a segmentation model (`-seg`) |
| `Cannot infer number of classes ...` | Unexpected output format. Check the `Model outputs:` line in the log |
| Wrong class names in `/vision/detections` | `CLASS_NAMES` does not match the training `CLASS_MAP`. See [Custom classes](Custom-Classes) |
| No `obstacle_points`, but detections arrive | No matching depth (`with matching depth` is 0 in the log), or no `camera_info`. Check `stereo_vision` |

Check the NPU on the host:
```bash
cat /sys/class/remoteproc/remoteproc*/name /sys/class/remoteproc/remoteproc*/state   # cdsp: running
ls -l /dev/fastrpc-* /dev/dma_heap/*
systemctl status cdsprpcd
groups    # must include fastrpc, dmaheap, video, render (log out and in / reboot after host_setup)
fastrpc_test v68    # if installed: must pass before QNN can work
journalctl -b | grep -i fastrpc
```

## Cameras (`stereo_vision`)

| Symptom | Fix |
|---------|-----|
| `found 0 of 2 USB cameras` during the installation | Plug in both USB cameras and run `host_setup.sh` again. Check with `ls -l /dev/v4l/by-path/` |
| The wrong cameras are used (USB instead of MIPI or the other way round) | See `/etc/omnimow/hardware.env`. Set `OMNIMOW_CAMERA_BACKEND` yourself (`sudo bash ~/omnimow/system_setup/configure_robot.sh --set OMNIMOW_CAMERA_BACKEND=v4l2`) and run `host_setup.sh` again |
| `cam -l` finds 0 or 1 camera | Reboot after `host_setup.sh`. systemd-boot image: pick "OmniMow cameras" in the boot menu. Radxa OS: enable both IMX219 overlays in `rsetup`. Check the ribbon cables (CAM2 = right, CAM3 = left) |
| The board does not boot with the camera entry | Pick the normal entry in the boot menu and run `sudo /usr/local/lib/omnimow/camera/install_camera_dtb.sh --remove` |
| The cameras don't open with `LIBCAMERA_SOFTISP_MODE=gpu` | `sudo bash ~/omnimow/system_setup/configure_robot.sh --set LIBCAMERA_SOFTISP_MODE=cpu` and run `host_setup.sh` again |
| `Left and right camera are swapped` | MIPI: swap `OMNIMOW_CAMERA_ID_LEFT` and `_RIGHT`, or fix `OMNIMOW_CAMERA_UPSIDE_DOWN`. USB: swap the two USB plugs |
| The calibration keeps failing | See `/opt/omnimow/calibration/status.json`. Print the board at 100 %, hold it still and cover the whole image. See [Stereo calibration](Stereo-Calibration) |
| Poor depth / obstacles in the wrong place | Recalibrate. Check `OMNIMOW_CAMERA_HEIGHT_Z`, `_OFFSET_X` and `_PITCH_Y` |
| Image size error at start-up | `OMNIMOW_CAMERA_WIDTH/HEIGHT`, `OMNIMOW_AI_IMAGE_WIDTH` or GPU scaling changed after the calibration. Recalibrate |

## Live video (`video_stream`)

| Symptom | Fix |
|---------|-----|
| The app's live view stays black, nothing in the `video_stream` log | The app cannot reach port 8889: phone on another network (guest WiFi, mobile data) or a firewall. The stream only works on the local network or over a VPN |
| `Offer from ... has no video section` | The app build is too old: it does not add a receive-only video transceiver. Update the app |
| `WebRTC connection to ...: failed` | ICE failed: the phone cannot reach the mower's local addresses (e.g. from outside the network without a VPN). Outside the network needs a TURN server |
| "No camera image" in the video | No JPEG from `stereo_vision` for 1 s: the container is down or still waiting for its calibration |
| Video without boxes | `depth_fusion` is not running or has no model, or `OMNIMOW_STREAM_OVERLAY=false` |

## Docker and installation

| Symptom | Fix |
|---------|-----|
| An image fails to build (out of memory) | The script adds 8 GB of swap below 12 GB RAM and builds one image at a time. Check that `/swapfile` is active (`swapon --show`) and that there is enough disk space |
| `permission denied` on `docker` | Log out and in, or reboot (group `docker`) |
| `'docker compose' is missing` | Install `docker-compose-v2` or `docker-compose-plugin` |
| The disk fills up | Log rotation only applies to new containers: `$COMPOSE up -d --force-recreate`. Clean up with `docker system prune` |
| Portainer says "timed out" | `docker restart portainer`, and create the admin user within 5 minutes |
| No screen output / the desktop is gone | On purpose: the board boots without the desktop. Log in over SSH. `OMNIMOW_DESKTOP=true` in `robot.env`, `host_setup.sh` and a reboot bring it back |
| Cannot log in over SSH | Check `systemctl status ssh` on the console (keyboard + screen still give a text login) |

## Testing on a PC with WSL (Windows)

The stack can be tried on an x86 PC in WSL 2 (Ubuntu 24.04), without cameras, NPU or ESP32s.

| Symptom | Fix |
|---------|-----|
| The app finds or reaches nothing | WSL's default network (NAT, a `172.x` address) is only reachable from Windows itself. Turn on **mirrored networking**: in Windows create or edit `%UserProfile%\.wslconfig` with `[wsl2]` and `networkingMode=mirrored`, run `wsl --shutdown` and start WSL again. The stack then has the PC's own LAN address (`ipconfig` in Windows) |
| Still no connection with mirrored networking | Allow the ports through the Windows firewall, in an administrator PowerShell: `New-NetFirewallHyperVRule -Name OmniMow -DisplayName OmniMow -Direction Inbound -VMCreatorId '{40E0AC32-46A5-438A-A0B2-2B479E8F2E90}' -Protocol TCP -LocalPorts 8000,8889,9000,9443` and `New-NetFirewallRule -DisplayName OmniMow -Direction Inbound -Protocol TCP -LocalPort 8000,8889,9000,9443 -Action Allow`. The phone must be on the same WiFi as the PC (not a guest network) |
| Check the backend from Windows | `http://localhost:9000/docs` in a browser on the PC, and `http://<pc-ip>:9000/docs` on the phone |
| Only 4 GB RAM / slow builds | WSL gets half the PC's RAM by default. Add `memory=8GB` under `[wsl2]` in `.wslconfig` |
| `no model from the GitHub releases` | Expected without a model: `depth_fusion` waits. Copy `MowerAIn_seg.onnx` and run `host_setup.sh --model MowerAIn_seg.onnx`. A private repository needs a token in `/etc/omnimow/github_token` |
| Old containers from another project (`Found orphan containers`) | Containers of an earlier setup in the same compose project. They can hold ports or talk on the same ROS network: `docker rm -f <name>` |

## Software updates

| Symptom | Fix |
|---------|-----|
| The app never shows an update | Is there a published release (not a draft or pre-release)? `sudo omnimow-update-software --check` and `cat /opt/omnimow/software_update.json`. The app only learns about it while it is connected to the mower |
| `Could not read the latest release` | No network, or a private repository without `/etc/omnimow/github_token` |
| `The mower is busy` | The update is refused while the mower mows or drives. Stop it or wait until it is docked |
| `Could not check out <tag>` | Local changes in `~/omnimow` (changes in `omnimow.env` are moved to `robot.env` by themselves). `git -C ~/omnimow status`, commit or discard them |
| `Installing <tag> failed` | See `/var/log/omnimow-update.log`. Fix it and install again, or go back: `git -C ~/omnimow checkout <old tag> && sudo bash ~/omnimow/system_setup/host_setup.sh` |
| `Could not move the changes in omnimow.env to /etc/omnimow/robot.env` | See `/var/log/omnimow-update.log`. Run `sudo bash ~/omnimow/system_setup/configure_robot.sh --migrate` to see the error |
| A setting changed in `omnimow.env` has no effect | `robot.env` is read after `omnimow.env` and wins. `sudo bash ~/omnimow/system_setup/configure_robot.sh --show`, and change it there |
| My settings were gone after an update | Settings in `omnimow.env` are replaced by the release's defaults; only `/etc/omnimow/robot.env` is kept. Put them there with `configure_robot.sh` |

## ESP32 / micro-ROS

| Symptom | Fix |
|---------|-----|
| `/dev/ttyUSB_esp32_*` does not exist | The serial numbers in `/etc/udev/rules.d/99-omnimow.rules` are still `CHANGE_ME_*`. `sudo udevadm control --reload-rules && sudo udevadm trigger` |
| The agent containers are not running | They are only started with `--profile esp32`, once both devices exist |
| No topics from the ESP32 | The baud rate in `docker-compose.yml` must match the firmware (Drive 921600, Cutter 115200). Never build with `OMNIMOW_DEBUG_SERIAL` for normal operation |
| No ESP32 topics after a restart | The firmware waits until its micro-ROS agent answers: check that the agent containers run (`--profile esp32`, `docker ps`) |
| The motors switch off after half a second | The watchdog: no `/mower/heartbeat`. Check that `app_backend` is running, then restart the drive ESP32 (`sudo omnimow-reset-esp32`, or switch the mower off and on): its emergency stop stays on until then |
| The mower does not drive after a software update | The mower should reboot and restart the ESP32s by itself. Check `journalctl -b -u omnimow-esp32-reset` (are `/dev/ttyUSB_esp32_*` there?). Without an auto-reset circuit on the boards: switch the mower off and on |
| The mower drives too fast or too slow / the odometry drifts | Calibrate `ERPM_PER_MPS` and `OMNIMOW_TRACK_WIDTH` |

## Localization and navigation

| Symptom | Fix |
|---------|-----|
| `No map position yet - is slam/localization running?` | Check `slam` and `localization`. RTAB-Map needs to see enough landmarks (poor light/backlight) |
| The mower "jumps" on the map | Always start from the charging station. Once the map is complete, switch to `OMNIMOW_SLAM_MODE=localization` |
| The mower drives into the beds | Check the zones/exclusions and `OMNIMOW_NAV2_INFLATION_RADIUS`. Turn on `OMNIMOW_AI_GRASS_BOUNDARY` |
| The mower stops for nothing | The AI sees false obstacles: look at `/vision/detections`, and train with more examples of that situation. Long grass in the costmap (passes skipped on an open lawn): raise `OMNIMOW_SCAN_MIN_HEIGHT` (e.g. `0.08`) |

## Training server

| Symptom | Fix |
|---------|-----|
| `CUDA out of memory` | Lower `batch` in `run_training_job()` (e.g. to 4) |
| Training does not start | The watchdog only reacts to files created in or moved into `dataset/train/images` or `labels`. Check that `data.yaml` exists |
| `⚠️ Træning kører allerede` (training already running) | Only one training runs at a time. New files are included in the next round |
| Auto-annotation does not happen | It runs at 23:00 (server time) and only with images in `incoming_raw/`. Run it manually, see [Training](Training-the-AI-Model) |
| `ModuleNotFoundError: export` | Start `mlops_master.py` from the `export_setup/` folder |
| Export errors | See [Exporting the AI model](Exporting-the-AI-Model#export-errors) |
