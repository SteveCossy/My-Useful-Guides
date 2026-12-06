# Windows 11 Clean Install Guide: HP EliteBook 8560p

## Overview
The HP EliteBook 8560p (2nd Gen Intel Core) features an early, experimental implementation of UEFI that frequently fails to boot modern GPT Windows installations. To ensure a reliable boot from the internal SSD, Windows 11 must be installed using **Legacy BIOS** mode paired with an **MBR** partition scheme, and the SSD must be completely wiped using `diskpart` prior to installation.

---

## 1. Prerequisites
* **Windows 11 ISO:** Official 64-bit disk image downloaded from Microsoft. https://www.microsoft.com/en-us/software-download/windows11
* **Rufus:** Latest standard version from [rufus.ie](https://rufus.ie).
* **USB Flash Drive:** Minimum capacity is the size of the ISO (8.4 gig in Dec 2026, all existing data will be erased).

---

## 2. Create the Bootable USB (Rufus)
1. Plug the USB drive into a working PC and launch **Rufus**.
2. **Device:** Select your USB flash drive.
3. **Boot selection:** Click **SELECT** and choose your Windows 11 ISO file.
4. **Partition scheme:** Change from GPT to **MBR**. *(Target system will automatically change to `BIOS or UEFI`).*
5. Click **START**.
6. In the **Windows User Experience** pop-up window, check:
   * **Remove requirement for 4GB+ RAM, Secure Boot and TPM 2.0**
   * *(Optional)* Remove requirement for an online Microsoft account
7. Click **OK** to save settings and **OK** again to format and write the USB drive.

---

## 3. Configure EliteBook 8560p BIOS Settings
1. Power on the laptop and repeatedly press **F10** to enter BIOS Setup.
2. Navigate to **System Configuration > Boot Options**:
   * Uncheck **UEFI Boot Mode** (set to **Legacy** boot mode).
3. Navigate to **System Configuration > Device Configurations**:
   * Ensure **SATA Device Mode** is set to **AHCI**.
4. Press **F10** (or navigate to **Exit > Save Changes and Exit**) to save and reboot.

---

## 4. Wipe the SSD & Install Windows 11
> **Important:** Simply deleting partitions inside the graphical Windows Setup menu leaves behind residual partition table data (such as leftover GPT headers) that prevents Legacy bootloaders from initializing properly. Use `diskpart` to fully clean the drive.

1. Insert the Rufus USB drive, power on the laptop, and press **F9** repeatedly to open **Boot Device Options**.
2. Select your **USB Flash Drive** (under Legacy boot sources) to start Windows Setup.
3. On the initial Windows Setup screen (language/keyboard selection), press **Shift + F10** to open the Command Prompt.
4. Run the following commands one by one to wipe the SSD and initialize it cleanly:
   ```cmd
   diskpart
   list disk
   select disk 0
   clean
   convert mbr
   exit
   exit
   ```
   *(Note: Verify in `list disk` that `disk 0` is your internal SSD before running `clean`.)*
5. Proceed through the Windows Setup wizard (**Install Now** > **Custom: Install Windows only**).
6. Select the **Unallocated Space** on Drive 0 and click **Next** to let Windows automatically create the required Legacy/MBR system partitions and complete the installation.

---

## 5. Create a local account (because Rufus script doesn't)
Stop at the 'Create a MS Account' section ...
1. Open a command prompt with SHIFT F10 or maybe FN SHIFT F10
2. Run the command
   ```cmd
   start ms-cxh:localonly
   ```
   Then press Enter
4. Enter user details as requested

---

## 6. Other Software to add
1. https://www.google.com/chrome/
2. https://support.hp.com/hr-en/drivers/closure/hp-elitebook-8560p-notebook-pc/5056949


https://kupu.maori.nz/about/macrons-keyboard-setup
