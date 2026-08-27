This guide provides a complete, step-by-step process for configuring your Orange Pi 5 Pro to run its operating system from an M.2 SATA SSD.

## ⚠️ Important Hardware Notice for Orange Pi 5 Pro
Unlike some other Orange Pi models, the **Orange Pi 5 Pro does not come with a pre-installed SPI Flash chip by default**. 
This means the board cannot boot entirely from the M.2 slot on its own. **You will always need a MicroSD card (or eMMC module) installed to hold the bootloader (`/boot`).** However, the entire Root File System (the OS, your apps, and your data) will run from the blazing-fast M.2 SATA SSD.

## 🛠️ Prerequisites
*   **Orange Pi 5 Pro** board.
*   **M.2 SATA SSD** (Ensure it is a SATA drive. The M-Key slot supports both NVMe and SATA, but this guide focuses on SATA).
*   **MicroSD Card** (8GB or larger) for the bootloader.
*   **Power Supply** (5V/5A USB-C is highly recommended).
*   Your preferred OS Image (e.g., [Armbian](https://www.armbian.com/orangepi-5-pro/) or [Joshua Riek's Ubuntu for Rockchip](https://github.com/Joshua-Riek/ubuntu-rockchip)).
*   A PC with [BalenaEtcher](https://balena.io/etcher) or [Rufus](https://rufus.ie/) installed.

---

## 📝 Step-by-Step Instructions

### Step 1: Flash the OS to your MicroSD Card
1. Download your preferred OS image for the Orange Pi 5 Pro.
2. Insert your MicroSD card into your PC.
3. Open BalenaEtcher or Rufus, select the downloaded `.img` or `.img.xz` file, select your MicroSD card, and click **Flash!**
4. Once the flash and validation are finished, safely eject the MicroSD card.

### Step 2: Initial Boot and Hardware Setup
1. Insert the newly flashed MicroSD card into your Orange Pi 5 Pro.
2. Install your M.2 SATA SSD into the **M.2 M-Key slot** on the bottom of the board and secure it with the mounting screw.
3. Connect your network cable (optional), monitor, and keyboard.
4. Plug in the power supply to boot up.
5. Complete the initial OS setup (create a username, set a password, and connect to Wi-Fi if needed).

### Step 3: Verify the M.2 SATA SSD is Detected
Open a terminal and list your block devices to ensure the system recognizes your SATA SSD:
```bash
lsblk
```
*You should see your MicroSD card (usually named `mmcblk0`) and your M.2 SATA drive (usually named `sda` or `sdb`). Take note of the SATA drive's name.*

> **Troubleshooting Note:** If your SATA drive doesn't show up in `lsblk` on certain Orange Pi OS/Ubuntu builds, you might need to enable the SATA device tree overlay. You can typically do this by editing `/boot/orangepiEnv.txt` (or `/boot/firmware/orangepiEnv.txt`), adding `overlays=ssd-sata`, and rebooting. In Armbian, you can enable `rk3588-ssd-sata` via `sudo armbian-config` under System -> Hardware.

### Step 4: Transfer the Root File System to the SSD
The easiest and most reliable way to migrate your OS is by using the built-in configuration tools available in most Rockchip Linux distributions.

1. In your terminal, launch the installation tool with root privileges:
   ```bash
   sudo armbian-install
   ```
   *(Note: If you are using official Orange Pi OS, use `sudo orangepi-config` instead and navigate to System settings).*
2. Select the option to **Install to/Update bootloader on SATA/NVMe/USB**.
3. When prompted for the boot strategy, select:
   **"Boot from SD - system on SATA, USB or NVMe"**
4. Choose your M.2 SATA SSD (e.g., `/dev/sda`) from the list of available target drives.
5. Select `ext4` as the filesystem format.
6. Confirm the operation. The script will format the SSD and clone your entire OS. This will take a few minutes.

### Step 5: Reboot and Finalize
Once the script confirms the transfer was successful:
1. Exit the configuration tool.
2. Reboot the system:
   ```bash
   sudo reboot
   ```
> **CRITICAL:** Do NOT remove the MicroSD card! It must remain in the board to jump-start the boot process and hand it off to the SATA SSD.

### Step 6: Verify the Setup
After the board reboots, open a terminal and run the block list command again:
```bash
lsblk
```
You should now see that the main mount point `/` (the root filesystem) is located on your M.2 SATA drive partition (e.g., `sda1`), and only the boot partition (`/boot` or `/boot/efi`) is mounted from the MicroSD card (`mmcblk0p1`). 

🎉 **Congratulations!** Your Orange Pi 5 Pro is now running its OS from the M.2 SATA SSD, providing significantly faster read/write speeds, better longevity, and improved overall system responsiveness!