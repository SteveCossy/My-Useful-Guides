This page summarizes the diagnosis and the multi-layered software solution developed to resolve Firefox crashes and hardware throttling on your **HP Spectre x360** running **Ubuntu 26.04 (Resolute Raccoon)**.

---

# System Recovery & Optimization Report: HP Spectre x360
**Issue:** Firefox "Lack of Resources" crashes.
**Root Cause:** The laptop's internal fans have failed. This triggered a firmware "Panic Lock," dropping the CPU frequency to **400MHz**. At this speed, Firefox's internal watchdog timer fails, assuming a resource death, and crashes the process.

---

## 1. Real-Time Monitoring (Mission Control)
Use this command to monitor if your fixes are active.
*   **Command:** 
    ```bash
    watch -n 1 "grep 'cpu MHz' /proc/cpuinfo | head -n 4; echo '---'; sensors | grep 'Package\|Core 0'"
    ```
*   **Target:** Frequency should stay near **3,500,000** (3.5GHz). Temperature should stay below **90°C**.

---

## 2. Manual Overrides
To immediately restore speed and snappiness to Firefox:
*   **Set to Performance:**
    ```bash
    echo performance | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor
    ```
*   **Verify Governor:**
    ```bash
    cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor
    ```

---

## 3. Automation & Persistence
To ensure the laptop is fast when in use but safe when closed, the following automated scripts were implemented.

### A. The Lid Watcher (Persistence)
This script sets the CPU to `powersave` when the lid is closed (preventing heat soak) and `performance` when opened.
*   **File Location:** `~/lid_governor_fix.sh`
*   **Service Location:** `/etc/systemd/system/lid-watcher.service`
*   **Commands to Manage:**
    ```bash
    sudo systemctl enable lid-watcher.service
    sudo systemctl start lid-watcher.service
    ```

### B. The Wake-up Hook (Sleep/Suspend)
Ensures the CPU returns to `performance` mode immediately after the laptop wakes from Suspend.
*   **File Location:** `/lib/systemd/system-sleep/performance_on_wake`
*   **Log for Debugging:** `/tmp/sleep_log.txt`

### C. The Thermal Panic Alarm
Since the fans are silent, this background script monitors the temperature and uses `spd-say` to verbally warn you if the CPU hits **90°C**.
*   **File Location:** `~/temp_watchdog.sh`
*   **Autostart Location:** `~/.config/autostart/temp_watchdog.desktop`
*   **Requirement:** `sudo apt install speech-dispatcher`

---

## 4. Firefox Specific Tuning
Changes made internally to Firefox to reduce CPU load and prevent "Resource" errors.
*   **Tab Unloading:** `about:config` -> `browser.low_commit_space_threshold_mb` set to `2048`.
*   **Video Optimization:** Installed **h264ify** extension (reduces CPU heat during YouTube playback).
*   **Window Management:** If Firefox is "lost" on a phantom monitor, use **`Alt` + `F7`** then **Arrow Keys** to move it back.

---

## 5. Hardware Interrogation (NBFC & EC)
If you wish to continue attempting to "force" the internal fans to spin, these are the relevant tools and locations.
*   **Write Permissions:** Secure Boot must be **Disabled** in BIOS for this to work.
*   **Enable Driver:** `sudo modprobe ec_sys write_support=1`
*   **Persistence:** `/etc/modprobe.d/ec_sys.conf`
*   **NBFC Commands:**
    ```bash
    sudo nbfc start
    sudo nbfc config --set "HP Spectre x360 Convertible 13-ae0xx"
    sudo nbfc set -s 100  # Force 100% fan speed
    ```
*   **Raw Hardware Probe:** `sudo ec_probe monitor` (Watches raw motherboard registers).

---

## 6. Key File Locations Reference

| Component | Path |
| :--- | :--- |
| **CPU Governor Control** | `/sys/devices/system/cpu/cpu*/cpufreq/scaling_governor` |
| **Lid Status** | `/proc/acpi/button/lid/*/state` |
| **System Sleep Hooks** | `/lib/systemd/system-sleep/` |
| **User Autostart** | `~/.config/autostart/` |
| **Systemd Services** | `/etc/systemd/system/` |
| **Hardware Sensors** | `/sys/class/thermal/thermal_zone*/temp` |

---

### Final Summary of Logic:
By locking the CPU into **Performance Mode** via the `lid-watcher` and `sleep-hook`, we eliminated the 400MHz frequency drop that caused Firefox to crash. Because the fans are non-functional, we mitigated the risk of this high-performance mode by installing a **90°C Voice Alarm** and a script that downclocks the CPU to **Powersave Mode** whenever the lid is closed.
