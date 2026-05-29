# How to Move Ubuntu to a Different Partition

Moving an existing Ubuntu installation to a new partition requires booting from a Live USB, copying the filesystem, updating the partition identifiers (UUIDs), and reinstalling the GRUB bootloader.

---

## Step 1: Prepare Your Target Partition
1. Boot your computer using an **Ubuntu Live USB** (Select "Try Ubuntu").
2. Open **GParted** from the application menu.
3. Select your drive from the top-right dropdown menu.
4. Ensure your target partition is formatted to `ext4`.
5. Verify the target partition is **larger or equal** to the size of your current data.

---

## Step 2: Copy the Filesystem
1. Open the terminal and identify your source and target partitions:
   ```bash
   lsblk
   ```
   *(e.g., Source = `/dev/nvme0n1p2`, Target = `/dev/sdb1`)*

2. Create mount points and mount both partitions:
   ```bash
   sudo mkdir -p /mnt/source /mnt/target
   sudo mount /dev/nvme0n1p2 /mnt/source
   sudo mount /dev/sdb1 /mnt/target
   ```

3. Copy all files while preserving permissions, attributes, and links:
   ```bash
   sudo rsync -aAXv /mnt/source/* /mnt/target/
   ```

---

## Step 3: Update the UUID in fstab
Because your OS has moved, the unique identifier (UUID) of your root partition has changed. You must update this so the system knows where to boot.

1. Find the new UUID of your target partition:
   ```bash
   sudo blkid /dev/sdb1
   ```
2. Copy the `UUID="..."` string from the output.
3. Open the file system table (`fstab`) of your **new** installation:
   ```bash
   sudo nano /mnt/target/etc/fstab
   ```
4. Replace the old UUID for the root directory (`/`) with your new UUID.
5. Save and exit (Press `Ctrl+O`, `Enter`, then `Ctrl+X`).

---

## Step 4: Reinstall and Update GRUB
You must now use a `chroot` environment to update the bootloader from inside the new partition.

# 1. Mount the main directory first
sudo mount -B /dev /mnt/target/dev

# 2. Mount the dependent directories afterward
```bash
sudo mount -B /dev/pts /mnt/target/dev/pts
sudo mount -B /proc /mnt/target/proc
sudo mount -B /sys /mnt/target/sys
sudo mount -B /run /mnt/target/run
```

1. Bind the temporary system files to your new target partition:
   ```bash
   for i in /dev /dev/pts /proc /sys /run; do sudo mount -B \(i /mnt/target\)i; done
   ```
2. Change root into your new partition:
   ```bash
   sudo chroot /mnt/target
   ```
3. Reinstall GRUB to the drive (replace `sdX` with your target drive letter, e.g., `sdb`):
   ```bash
   grub-install /dev/sdX
   ```
4. Update the GRUB boot configuration:
   ```bash
   update-grub
   ```
5. Exit the chroot environment:
   ```bash
   exit
   ```

---

## Step 5: Reboot
1. Restart your computer.
2. Enter your BIOS/UEFI settings.
3. Change your boot order to prioritize the new drive/partition.
