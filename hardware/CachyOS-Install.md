# CachyOS Dual-Boot Setup Guide & Checklist: Gaming & Digital Art Edition

A complete, step-by-step installation guide and printable/checkable GitHub checklist tailored for dual-booting **CachyOS (KDE Plasma)** alongside **Windows 11** on dedicated NVMe drives, configured for **Steam (Wizard101)**, **Clip Studio Paint**, and a **GAOMON PD156PRO** pen display.

---

## Hardware Bill of Materials (Reference)

| Component | Model / Part Code | Role in Build |
| :--- | :--- | :--- |
| **Motherboard** | ASUS PRIME B650M-A WIFI II-CSM (`MBDASU26517`) | AM5 Micro-ATX; 2x M.2 2280 Key M slots (`M.2_1` PCIe 5.0 x4, `M.2_2` PCIe 4.0 x4) |
| **Primary SSD (`M.2_1`)** | Crucial E100 1TB NVMe PCIe 4.0 x4 (`HDDCRU30120`) | Existing Windows 11 installation (kept untouched) |
| **Secondary SSD (`M.2_2`)** | Western Digital PC SN720 256GB NVMe PCIe 3.0 x4 (`SDAPNTW-256G`) | Dedicated CachyOS Linux drive |
| **Graphics Card** | Gigabyte NVIDIA GeForce RTX 5060 WINDFORCE 8GB GDDR7 | Blackwell GPU (2-slot, 1x 8-pin PCIe power; uses `nvidia-open` kernel modules) |
| **Pen Display** | GAOMON PD156PRO (15.6" FHD, AP50 Pen, 9 keys + dial) | Digital art display for Clip Studio Paint |

---

## Build Day Master Checklist

### Phase 1: Test & Prep the 256GB WD SSD in Windows 11
- [ ] **Power down & unplug** the PC, then flip the PSU switch off.
- [ ] **Install the WD PC SN720 256GB** into the bottom **`M.2_2`** slot (below the PCIe x16 GPU slot) at a ~30° angle and secure with the M.2 screw. *(Leave the Crucial E100 1TB in `M.2_1` for now.)*
- [ ] **Boot into Windows 11** and run **CrystalDiskInfo** (free Standard Edition) on the 256GB WD drive:
  - [ ] Confirm **Health Status** = **Good** (blue).
  - [ ] Confirm **Critical Warning** = `00` and **Media and Data Integrity Errors** = `0`.
- [ ] *(Optional, Thorough)* Run a **Read** or **Write/Erase** surface block scan on the 256GB WD drive using the free portable **Victoria for Windows** utility.
- [ ] **Disable Windows Fast Startup / Hibernation** so NTFS partitions are never locked when rebooting into Linux—open **PowerShell / Command Prompt as Administrator** and run:
  ```powershell
  powercfg /H off
  ```

### Phase 2: Prepare Installation Media & Isolate Windows
- [ ] **Download the CachyOS Desktop Edition ISO** from [cachyos.org](https://cachyos.org/).
- [ ] **Flash the ISO to an 8GB+ USB stick** using **Rufus** or **balenaEtcher**.
- [ ] **Shut down Windows completely**, unplug the PC, and temporarily **remove the Crucial E100 1TB** from the top **`M.2_1`** slot (place it on an anti-static surface).
- [ ] Confirm **only the WD PC SN720 256GB** is installed in `M.2_2` before powering on.

### Phase 3: ASUS UEFI BIOS & CachyOS Installation
- [ ] **Enter BIOS** by pressing **Del** or **F2** on startup:
  - [ ] Set **Boot -> Secure Boot -> OS Type** to **Other OS** (disables Secure Boot for `nvidia-open` kernel modules).
  - [ ] Confirm **Advanced -> PCI Subsystem Settings -> Above 4G Decoding** and **Re-Size BAR Support** are **Enabled**.
  - [ ] Press **F10** to save and reboot.
- [ ] **Boot the CachyOS USB** by pressing **F8** at the ASUS logo and choosing the UEFI USB entry.
- [ ] **Connect to Ethernet or Wi-Fi** on the live desktop and click **Launch Installer**:
  - [ ] **Bootloader:** Select **GRUB**.
  - [ ] **Desktop Environment:** Select **KDE Plasma**.
  - [ ] **Storage / Partitions:** Select **Erase Disk** on the **256GB WD PC SN720** (`nvme0n1`) with the default **Btrfs** filesystem.
  - [ ] Confirm CachyOS hardware detection (`chwd`) selects the **`linux-cachyos-nvidia-open`** driver packages for the RTX 5060.
- [ ] **Complete the installation** and shut down the PC.

### Phase 4: Reconnect Windows 11 & Enable Dual-Boot GRUB Menu
- [ ] **Unplug the PC** and reinstall the **Crucial E100 1TB** into the top **`M.2_1`** slot.
- [ ] **Verify cables:** Ensure the RTX 5060 8-pin power cable is fully seated, and plug both the primary monitor and **GAOMON PD156PRO** HDMI cables into the **RTX 5060** outputs (not the motherboard).
- [ ] **Boot into CachyOS** (use **F8** at the ASUS logo to select the WD drive if Windows boots first, then set the WD drive as Boot Option #1 in BIOS).
- [ ] **Verify RTX 5060 drivers** in **Konsole**:
  ```bash
  nvidia-smi
  ```
- [ ] **Add Windows 11 to the GRUB boot menu** in **Konsole**:
  ```bash
  sudo pacman -S os-prober
  sudo sed -i 's/#GRUB_DISABLE_OS_PROBER=false/GRUB_DISABLE_OS_PROBER=false/' /etc/default/grub
  sudo grub-mkconfig -o /boot/grub/grub.cfg
  ```
- [ ] Confirm `Found Windows Boot Manager` appears in the output.

### Phase 5: Steam & Wizard101 Setup
- [ ] **Install CachyOS Gaming Meta-Package:** Open **CachyOS Hello** -> **Apps/Tweaks** -> click **Install Gaming packages** (installs Steam, `Proton-CachyOS`, Vulkan, and Wine dependencies).
- [ ] **Install `cabextract`** in **Konsole** (required for Clip Studio Paint):
  ```bash
  sudo pacman -S cabextract
  ```
- [ ] **Configure Steam Compatibility:**
  - [ ] Open **Steam** -> **Settings -> Compatibility**.
  - [ ] Enable **Enable Steam Play for all other titles** and select **Proton-CachyOS**.
- [ ] **Install & Configure Wizard101 (Steam Version):**
  - [ ] Install **Wizard101** directly from the Steam Library.
  - [ ] Right-click **Wizard101** -> **Properties -> General -> Launch Options** and paste:
    ```text
    WINE_NO_OPEN_FILE_SEARCH="Wizard101/NA/Data" PROTON_USE_WOW64=1 PROTON_USE_NTSYNC=1 DXVK_FRAME_RATE=60 %command%
    ```
  - [ ] Launch Wizard101 once to let the launcher patch and verify smooth frame pacing.

### Phase 6: GAOMON PD156PRO & Clip Studio Paint Setup
- [ ] **Connect the GAOMON PD156PRO** (HDMI to RTX 5060 + USB to motherboard). *(Do not install OpenTabletDriver—KDE Plasma 6 handles GAOMON displays natively via `hid-uclogic`.)*
- [ ] **Arrange Display:** Open **System Settings -> Display & Monitor** and set the GAOMON PD156PRO to **Extended** mode at `1920x1080 @ 60Hz`.
- [ ] **Configure Pen & Express Keys:** Open **System Settings -> Drawing Tablet**:
  - [ ] Set **Target Display** strictly to the **GAOMON PD156PRO** (not *All Screens*).
  - [ ] Click **Calibrate** and tap the crosshairs on the tablet screen with the AP50 stylus.
  - [ ] Tune pen tip pressure sensitivity and map the 9 left express keys + dial to Clip Studio Paint shortcuts (e.g., `Ctrl+Z`, `[` / `]` brush size, zoom).
- [ ] **Install Clip Studio Paint via `CSPenguin-Installer`** in **Konsole**:
  ```bash
  git clone https://github.com/parka6060/CSPenguin-Installer.git
  cd CSPenguin-Installer
  ./install.sh
  ```
- [ ] **Pick CSP version** (**5.0.4** or **4.1.0**) during the installer prompt and sign in to verify the WebView2 login and Asset Store panels render properly.
- [ ] **Enable `.clip` File Thumbnails:** Open **Dolphin** -> hamburger menu -> **Configure -> Configure Dolphin -> Interface -> Previews** -> tick **Clip Studio Paint File** -> **OK** -> restart Dolphin.

---

## Quick Maintenance & Troubleshooting Reference

* **Refresh CSP patches or KWin window rules after a KDE Plasma update:**
  ```bash
  cd ~/CSPenguin-Installer
  ./install.sh --update
  ./kwin-rules.sh
  ```
* **Update CachyOS packages & NVIDIA open drivers:**
  ```bash
  sudo pacman -Syu
  ```
* **Emergency Windows 11 Fallback:** Reboot and choose **Windows Boot Manager** in GRUB (or press **F8** during boot).
