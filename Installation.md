# Installation

All the mower software is installed with one script: `system_setup/host_setup.sh`. It finds out which
hardware it runs on, prepares the board (NPU access, cameras, Docker, AI model), trims the host so the
stack gets its resources, and builds and starts the whole ROS 2 stack. You can run the script again at
any time, e.g. after you have changed `/etc/omnimow/robot.env` (see [Configuration](Configuration)).

## Requirements

* One of these computers (found automatically, see [Supported hardware](#supported-hardware)):
  * **Radxa Dragon Q6A** (the main platform) with one of the tested images:
    * `rafaelwms/ubuntu-26.04.1-dragon-q6a` (mainline kernel, FastRPC preinstalled, systemd-boot)
    * Radxa OS (Ubuntu 24.04)
  * **x86 mini PC** with Ubuntu 24.04 or newer
* A user account on the board (the one you log in with) with `sudo`
* Network (Ethernet or WiFi). The board boots without a desktop after the installation, so you log in
  over **SSH** (`ssh <user>@<mower-ip>`)
* Preferably an NVMe SSD and at least 30 GB of free space: the images are built locally the first time
* The cameras: on the Radxa the MIPI cameras on **CAM2 (right)** and **CAM3 (left)**, or two **USB
  cameras** on any board (plugged in before you run the script)
* The ESP32s are **not** required to install. The stack runs without them, and the micro-ROS agents are
  started automatically once both are connected and configured

## 1. Install with one command

On a brand-new board (the script clones the repository into `~/omnimow` and continues from there):

```bash
curl -fsSL https://raw.githubusercontent.com/Ragsie/OmniMow/main/system_setup/host_setup.sh | sudo bash
```

Or from a clone you made yourself:

```bash
git clone https://github.com/Ragsie/OmniMow.git ~/omnimow
cd ~/omnimow
sudo bash system_setup/host_setup.sh --reboot
```

> The repository and branch the script clones are set at the top of `host_setup.sh` (`REPO_URL`,
> `REPO_BRANCH`). If you have forked the project, point them at your own fork.

### Options

| Flag | Meaning |
|------|---------|
| `--model FILE\|URL` | Install this model instead of the newest GitHub release. It is only replaced by a release published later. The file type must suit the hardware: `.bin` on the Radxa, `.onnx` elsewhere |
| `--reboot` | Reboot at the end. Needed once for the new groups and the cameras' device tree |
| `--configure` | Ask for the robot's measurements again (see [Your own robot](#your-own-robot)) |
| `--user NAME` | The account to set up. Otherwise found automatically (the one that ran sudo, or the one logged in on the screen) |

The first installation takes a long time (FusionCore and libcamera are built from source; RTAB-Map
and Nav2 come as packages). Everything is logged to `/var/log/omnimow-install.log`.

### Your own robot

At the start of the first installation the script asks which robot it is for: **1** the Worx Landroid
M600 Plus (the defaults, nothing to measure) or **2** your own robot. With 2 you enter its measurements in
centimetres: track width, body length in front of and behind the drive wheel axle, width, cutting
width, where the cameras sit and the VESC IDs. Have a tape measure ready.

The answers are saved in `/etc/omnimow/robot.env`, which software updates never change. Run the
questions again with `sudo bash system_setup/host_setup.sh --configure`. Everything about it:
[Configuration](Configuration#your-own-robot-configure_robotsh).

## Supported hardware

The script finds the board and the cameras by itself while `OMNIMOW_PLATFORM` and
`OMNIMOW_CAMERA_BACKEND` are `auto` (the default), and writes what it found to
`/etc/omnimow/hardware.env`. The containers read that file after `omnimow.env` and `robot.env`.

| Platform | Found by | AI model | Cameras |
|----------|----------|----------|---------|
| **Radxa Dragon Q6A** (`radxa`) | `/proc/device-tree/model` | `MowerAIn_seg_htp_context.bin` on the NPU (QNN) | MIPI through libcamera, or two USB cameras if they are plugged in |
| **x86 mini PC** (`x86`) | `uname -m` = `x86_64` | `MowerAIn_seg.onnx` on the CPU (onnxruntime) | Two USB cameras |
| **Raspberry Pi** (`pi`) | `/proc/device-tree/model` | `MowerAIn_seg.onnx` on the CPU | Two USB cameras only. **Not tested** |

* **USB cameras** are named by the USB port they are plugged into (`/dev/v4l/by-path/...`), which stays
  the same between boots. The first port is the left camera. If the calibration reports *"Left and
  right camera are swapped"*, swap the two USB plugs.
* The NPU setup (step 3) and the camera device tree (step 4) only run on the Radxa with MIPI cameras.
* To choose yourself, set `OMNIMOW_PLATFORM` (`radxa`, `x86`, `pi`, `generic`) or
  `OMNIMOW_CAMERA_BACKEND` (`libcamera`, `gstreamer`, `v4l2`) in `robot.env` and run the script again,
  e.g. `sudo bash ~/omnimow/system_setup/configure_robot.sh --set OMNIMOW_CAMERA_BACKEND=v4l2`.

```bash
cat /etc/omnimow/hardware.env    # what the script found
```

## 2. What the script does

| Step | Contents |
|------|----------|
| **1/9 Configuration** | Links `system_setup/omnimow.env` to `/etc/omnimow/omnimow.env`. Moves values changed by hand in `omnimow.env` to `/etc/omnimow/robot.env`, asks for the robot's measurements on the first installation (or with `--configure`) and loads both files. Finds the platform, the AI model and the cameras and writes `/etc/omnimow/hardware.env` |
| **2/9 Packages** | Only what the host needs: `curl git udev openssh-server` (`nfs-common` only with a training server). On the Radxa FastRPC (keeps the package family the image ships) and `libcamera-tools`. Tools older versions installed (`can-utils`, `v4l-utils`, GStreamer) are removed at the end unless something needs them: the containers bring their own |
| **3/9 NPU access** | Radxa only: starts `cdsprpcd`/`adsprpcd`, creates udev rules for `/dev/fastrpc-*` and `/dev/dma_heap/*` and adds the user to `fastrpc`, `dmaheap`, `video` and `render`. Elsewhere only `video` and `render` |
| **4/9 Hardware** | **Cameras (Radxa, MIPI):** on systemd-boot images a board `.dtb` with the two IMX219s is built, plus an extra boot menu entry "OmniMow cameras" (redone for every new kernel). On Radxa OS the cameras must be enabled in `rsetup`. **ESP32:** udev rule `/etc/udev/rules.d/99-omnimow.rules`. Puts the CPU/GPU in performance mode at every boot |
| **5/9 Trimming the host** | Boots **without the desktop** from the next boot (`multi-user.target`; GNOME stays installed, see below). Switches off services the mower does not use: ModemManager (gets in the way of the ESP32s), printing (CUPS), Bluetooth, power-profiles-daemon (overrides performance mode), PackageKit, fwupd, crash reporting (apport, whoopsie, kerneloops), motd-news and snapd. **Security updates stay on.** Starts the SSH server and caps the system journal at 100 MB |
| **6/9 Docker** | Installs Docker + Compose, log rotation (10 MB × 3) and **Portainer** on port 9443 |
| **7/9 Data, AI model and updates** | Creates `/opt/omnimow/{models,incoming_raw,calibration,maps}`, installs `omnimow-update-model` and its timer and fetches the model for this hardware from the newest GitHub release that has one. Installs `omnimow-update-software` and its timer for [software updates from the app](#updating-the-software). Mounts the training server's NFS share if configured |
| **8/9 Build and start** | Adds 8 GB of swap below 12 GB RAM, pulls and builds the images **one at a time** and starts every container that was built. Then deletes replaced image versions, the package cache and packages nothing needs. The Docker build cache is kept, so a rebuild only redoes what changed |
| **9/9 Status** | Shows remoteproc state, `/dev/fastrpc-*`, the number of cameras, `docker compose ps` and any warnings |

### The desktop

The desktop (GNOME) costs RAM and CPU the stack needs, so the board starts without it after the next
reboot. Nothing is uninstalled. To get it back, set `OMNIMOW_DESKTOP=true` in `robot.env`, run the
script again and reboot. Until the reboot a running desktop session is left alone.

## 3. Reboot

```bash
sudo reboot
```

After the reboot the stack starts by itself (`restart: unless-stopped`), and the board runs without the
desktop: log in over SSH.

On **systemd-boot images** "OmniMow cameras" is now the default boot menu entry. If the board does not
boot with it, pick the normal entry in the boot menu and run:

```bash
sudo /usr/local/lib/omnimow/camera/install_camera_dtb.sh --remove
```

On **Radxa OS:** `sudo rsetup` → *Overlays* → enable **"Enable Radxa Camera 8M 219 on CAM2"** and
**"... on CAM3"**, then reboot.

## 4. Check the installation

```bash
# What the script found (platform, cameras, model)
cat /etc/omnimow/hardware.env

# MIPI cameras on the Radxa (should show 2) - USB cameras: ls -l /dev/v4l/by-path/
cam -l

# NPU (Radxa)
ls -l /dev/fastrpc-*
cat /sys/class/remoteproc/remoteproc*/state     # cdsp must be "running"

# Containers
docker compose -f ~/omnimow/system_setup/docker-compose.yml ps

# The AI model
cat /opt/omnimow/models/model_version.json
docker compose -f ~/omnimow/system_setup/docker-compose.yml logs -f depth_fusion
```

In the `depth_fusion` log you should see `Model loaded on qnn-htp: ...` (on the Radxa) or
`Model loaded on onnxruntime-cpu: ...` (x86) and then, every 10 seconds, a line with FPS and inference
time.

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

To use active learning, set `OMNIMOW_NFS_SERVER_IP` and `OMNIMOW_NFS_SHARE` in `robot.env` and run
`host_setup.sh` again. The share is then mounted on `/opt/omnimow/incoming_raw`. See
[Training server](Training-Server).

## Updating the software

New versions of the mower software are published as **GitHub releases made from `main`**. The mower
looks for a new release by itself and the app tells you about it; you install it with one tap.

### Making a release

* **Actions → OmniMow Release → Run workflow** (`.github/workflows/release.yml`). Leave *version* empty
  for `v<year>.<month>.<day>-<run>`, or enter one like `v1.2.0`. Text in *notes* is shown in the app
  above the list of changes, which GitHub generates from the commits since the previous release.
* Or push a tag from main: `git tag v1.2.0 && git push origin v1.2.0`.
* Or make the release by hand on GitHub (*Releases → Draft a new release*, target `main`).

The mower takes its updates from **the GitHub repository it was installed from** (the origin of the
clone in `~/omnimow`): a mower installed from a fork gets the fork's releases. Set
`OMNIMOW_SOFTWARE_REPO` in `robot.env` to use another repository (see
[Configuration](Configuration#software-updates)).

Drafts and pre-releases are ignored. A release without model files is fine: the AI model is updated from
the newest release that **has** one (see [Deploying the AI model](Deploying-the-AI-Model)).

### How the mower updates

1. `omnimow-software-check.timer` runs `omnimow-update-software --check` 3 minutes after boot and then
   every `OMNIMOW_SOFTWARE_CHECK_MIN` minutes (60). It compares the checkout in `~/omnimow` with the
   newest release of the repository the mower was installed from (`OMNIMOW_SOFTWARE_REPO` if set) and
   writes the result to `/opt/omnimow/software_update.json`.
2. `app_backend` sends it to the app (`software_update` in the status). The app shows a notification and
   an update icon (see the app wiki: *Settings and App Updates*).
3. When you tap **Install update**, `app_backend` writes `/opt/omnimow/update_request`, and
   `omnimow-software-update.path` starts `omnimow-update-software --request` on the host. The update is
   refused while the mower mows or drives.
4. The release tag is checked out in `~/omnimow`, including the release's `omnimow.env` with the new
   defaults. **Your settings are in `/etc/omnimow/robot.env` and stay as they are**; values you changed
   in `omnimow.env` itself are moved there first.
5. `host_setup.sh` runs again: changed images are rebuilt and their containers recreated.
6. **The mower reboots by itself.** While the containers restart, the heartbeat from `app_backend` is
   gone, so the drive ESP32 switches off the motor relay and locks its emergency stop: the mower cannot
   drive anywhere while its software changes. After a successful update the board reboots, and before
   the containers start, `omnimow-esp32-reset.service` restarts both ESP32s through their USB serial
   ports. The mower is then ready to drive again; the app reconnects once it is back.

> Restarting the ESP32s uses the boards' auto-reset circuit (RTS → EN, as for flashing). If your boards
> do not have one, switch the mower off and on after an update instead. By hand:
> `sudo omnimow-reset-esp32`.

```bash
sudo omnimow-update-software --check      # look for a new release now
sudo omnimow-update-software --install    # install it from the command line
cat /opt/omnimow/software_update.json     # what the app sees
tail -f /var/log/omnimow-update.log       # log of the last update
```

After an update `~/omnimow` is on the release tag (detached HEAD), not on a branch. For a private
repository put a GitHub token with read access in `/etc/omnimow/github_token` (`chmod 600`).

### By hand

```bash
cd ~/omnimow
git checkout main && git pull    # or: git checkout <tag>
sudo bash system_setup/host_setup.sh
```

After an update from the app the checkout is on a release tag (detached HEAD), where a bare `git pull`
does not work: check out `main` first.

The images are rebuilt, and only the changed containers are recreated.

### Prebuilt images (GHCR)

GitHub Actions (`.github/workflows/docker_build.yml`) builds arm64 images of `stereo_vision`,
`depth_fusion`, `docking_control`, `app_backend`, `rosbridge_websocket` and `video_stream` on every push
to `main` and publishes them as `ghcr.io/<owner>/<repo>/<service>:latest`. The mower does not use them
yet: `docker-compose.yml` builds every image on the mower.

> In a **private** repository (e.g. a private fork) this workflow and the code check
> (`code_check.yml`) only run when you start them (**Actions → … → Run workflow**), so they use no
> Actions minutes by themselves. Public repositories have free minutes and run them on every push.

## Useful commands

```bash
COMPOSE="docker compose -f $HOME/omnimow/system_setup/docker-compose.yml"
$COMPOSE ps                      # status
$COMPOSE logs -f stereo_vision   # log of one container
$COMPOSE restart depth_fusion    # restart one container
$COMPOSE down                    # stop everything
$COMPOSE up -d                   # start everything
```
