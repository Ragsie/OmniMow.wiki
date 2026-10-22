# Installation

All the mower software is installed with one script: `system_setup/host_setup.sh`. It prepares the
Radxa (NPU access, cameras, Docker, AI model) and builds and starts the whole ROS 2 stack. You can run
the script again at any time, e.g. after you have changed `omnimow.env`.

## Requirements

* **Radxa Dragon Q6A** with one of the tested images:
  * `rafaelwms/ubuntu-26.04.1-dragon-q6a` (mainline kernel, FastRPC preinstalled, systemd-boot)
  * Radxa OS (Ubuntu 24.04)
* A user account on the board (the one you log in with) with `sudo`
* Network (Ethernet or WiFi)
* Preferably an NVMe SSD and at least 30 GB of free space: the images are built locally the first time
* The cameras connected to **CAM2 (right)** and **CAM3 (left)**
* The ESP32s are **not** required to install. The stack runs without them, and the micro-ROS agents are
  started automatically once both are connected and configured

## 1. Install with one command

On a brand-new board (the script clones the repository into `~/omnimow` and continues from there):

```bash
curl -fsSL https://raw.githubusercontent.com/Ragsie/testing/test-setup/system_setup/host_setup.sh | sudo bash
```

Or from a clone you made yourself:

```bash
git clone https://github.com/Ragsie/testing.git ~/omnimow
cd ~/omnimow
sudo bash system_setup/host_setup.sh --reboot
```

> The repository and branch the script clones are set at the top of `host_setup.sh` (`REPO_URL`,
> `REPO_BRANCH`). If you have forked the project, point them at your own fork.

### Options

| Flag | Meaning |
|------|---------|
| `--model FILE\|URL` | Install this model instead of the newest GitHub release. It is only replaced by a release published later |
| `--reboot` | Reboot at the end. Needed once for the new groups and the cameras' device tree |
| `--user NAME` | The account to set up. Otherwise found automatically (the one that ran sudo, or the one logged in on the screen) |

The first installation takes a long time (FusionCore, libcamera, RTAB-Map and Nav2 are built from
source). Everything is logged to `/var/log/omnimow-install.log`.

## 2. What the script does

| Step | Contents |
|------|----------|
| **1/8 Configuration** | Links `system_setup/omnimow.env` to `/etc/omnimow/omnimow.env` and loads it |
| **2/8 Packages** | `curl git udev can-utils v4l-utils nfs-common device-tree-compiler`, FastRPC (keeps the package family the image ships), libcamera and GStreamer tools |
| **3/8 NPU access** | Starts `cdsprpcd`/`adsprpcd`, creates udev rules for `/dev/fastrpc-*` and `/dev/dma_heap/*` and adds the user to `fastrpc`, `dmaheap`, `video` and `render` |
| **4/8 Hardware** | **Cameras:** on systemd-boot images a board `.dtb` with the two IMX219s is built, plus an extra boot menu entry "OmniMow cameras" (redone for every new kernel). On Radxa OS the cameras must be enabled in `rsetup`. **ESP32:** udev rule `/etc/udev/rules.d/99-omnimow.rules`. Disables ModemManager and puts the CPU/GPU in performance mode at every boot |
| **5/8 Docker** | Installs Docker + Compose, log rotation (10 MB × 3) and **Portainer** on port 9443 |
| **6/8 Data and AI model** | Creates `/opt/omnimow/{models,incoming_raw,calibration,maps}`, installs `omnimow-update-model` and a systemd timer, and fetches the newest model from the GitHub release. Mounts the training server's NFS share if configured |
| **7/8 Build and start** | Adds 8 GB of swap below 12 GB RAM, pulls and builds the images **one at a time** and starts every container that was built |
| **8/8 Status** | Shows remoteproc state, `/dev/fastrpc-*`, the number of cameras, `docker compose ps` and any warnings |

## 3. Reboot

```bash
sudo reboot
```

After the reboot the stack starts by itself (`restart: unless-stopped`).

On **systemd-boot images** "OmniMow cameras" is now the default boot menu entry. If the board does not
boot with it, pick the normal entry in the boot menu and run:

```bash
sudo /usr/local/lib/omnimow/camera/install_camera_dtb.sh --remove
```

On **Radxa OS:** `sudo rsetup` → *Overlays* → enable **"Enable Radxa Camera 8M 219 on CAM2"** and
**"... on CAM3"**, then reboot.

## 4. Check the installation

```bash
# Cameras (should show 2)
cam -l

# NPU
ls -l /dev/fastrpc-*
cat /sys/class/remoteproc/remoteproc*/state     # cdsp must be "running"

# Containers
docker compose -f ~/omnimow/system_setup/docker-compose.yml ps

# The AI model
cat /opt/omnimow/models/model_version.json
docker compose -f ~/omnimow/system_setup/docker-compose.yml logs -f depth_fusion
```

In the `depth_fusion` log you should see `Model loaded on qnn-htp: ...` and then, every 10 seconds, a
line with FPS and inference time.

Portainer: open `https://<mower-ip>:9443` and **create the admin user within 5 minutes**. Otherwise
Portainer locks itself (`docker restart portainer`, and try again).

## 5. Calibrate the cameras

On first boot `stereo_vision` waits for a calibration. See [Stereo calibration](Stereo-Calibration).

## 6. Connect the ESP32s

1. Flash the firmware (see [ESP32 firmware](ESP32-Firmware)).
2. Find the USB serial number of each ESP32:
   ```bash
   udevadm info -a -n /dev/ttyUSB0 | grep '{serial}'
   ```
3. Replace `CHANGE_ME_DRIVE` and `CHANGE_ME_CUTTER` in `/etc/udev/rules.d/99-omnimow.rules`.
4. Run `sudo bash ~/omnimow/system_setup/host_setup.sh` again. When `/dev/ttyUSB_esp32_drive` and
   `/dev/ttyUSB_esp32_cutter` exist, the script also starts the micro-ROS agents (compose profile
   `esp32`).

Manually:
```bash
docker compose -f ~/omnimow/system_setup/docker-compose.yml --profile esp32 up -d
```

## 7. Training server (optional)

To use active learning, set `OMNIMOW_NFS_SERVER_IP` and `OMNIMOW_NFS_SHARE` in `omnimow.env` and run
`host_setup.sh` again. The share is then mounted on `/opt/omnimow/incoming_raw`. See
[Training server](Training-Server).

## Updating the software

```bash
cd ~/omnimow
git pull
sudo bash system_setup/host_setup.sh
```

The images are rebuilt, and only the changed containers are recreated. The AI model is updated
independently of this (see [Deploying the AI model](Deploying-the-AI-Model)).

### Prebuilt images (GHCR)

GitHub Actions (`.github/workflows/docker_build.yml`) builds arm64 images of `stereo_vision`,
`depth_fusion`, `docking_control`, `app_backend`, `rosbridge_websocket` and `video_stream` on every push to `main` and
publishes them as `ghcr.io/<owner>/<repo>/<service>:latest`.

## Useful commands

```bash
COMPOSE="docker compose -f ~/omnimow/system_setup/docker-compose.yml"
$COMPOSE ps                      # status
$COMPOSE logs -f stereo_vision   # log of one container
$COMPOSE restart depth_fusion    # restart one container
$COMPOSE down                    # stop everything
$COMPOSE up -d                   # start everything
```
