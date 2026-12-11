## Automated SSD Test Rig Script (`ssd_rig_test.sh`)

To streamline testing drives over an M.2-to-SATA-to-USB adapter chain, `ssd_rig_test.sh` automates pre-test S.M.A.R.T. checks, destructive capacity/surface verification (`f3`), kernel `dmesg` error monitoring, and post-test S.M.A.R.T. comparisons.

### Prerequisites

Install the required command-line utilities on Debian/Ubuntu:

```bash
sudo apt update && sudo apt install -y smartmontools f3
```

### Usage

Make the script executable once:

```bash
chmod +x ssd_rig_test.sh
```

Run a **full surface write and read verification** (formats the drive as `ext4`, fills every megabyte with test files via `f3write`, and verifies every sector via `f3read`):

```bash
sudo ./ssd_rig_test.sh /dev/sdX
```

Run a **fast probe** using `--fast` (skips formatting and runs `f3probe --destructive --time-ops` to quickly verify real capacity and controller stability in under a minute):

```bash
sudo ./ssd_rig_test.sh --fast /dev/sdX
```

> [!CAUTION]
> Both modes are **destructive** and will permanently erase all data on the target drive. Always double-check your target device identifier with `lsblk` before confirming the prompt.

### Built-in Safety Checks & Output

* **Boot & Mount Protection:** Automatically aborts if the target device is your OS root drive or if the drive (or any of its partitions) is currently mounted.
* **Explicit Confirmation:** Displays the target drive's model, serial number, capacity, and transport interface (`lsblk`), requiring you to type `YES` before touching the disk.
* **Dual Timestamped Reports:** Automatically saves both a raw `.log` text file and a GitHub-ready `.md` Markdown report in your current directory, transferring file ownership back to your regular user account when finished.
