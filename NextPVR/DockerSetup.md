# NextPVR Migration & Home Server UPS Reference Notes

Practical reference notes for migrating a standalone Linux NextPVR instance into Docker and configuring network-wide graceful shutdowns with `apcupsd`.

---

## 1. Running NextPVR in Docker

Migrating NextPVR from a dedicated laptop (such as a Toshiba Satellite C665) onto a primary home server consolidates hardware while keeping Freeview / DVB-T recording capabilities intact.

### Prerequisites on the Docker Host

1. **Verify DVB Tuner Detection:**
   Plug in your USB DVB-T tuner(s) and confirm `/dev/dvb` appears on the host:
   ```bash
   ls -la /dev/dvb
   dmesg | grep -i dvb
   ```
2. **Check GPU Device (Optional, for Hardware Transcoding):**
   ```bash
   ls -la /dev/dri
   ```
3. **Create Persistent Directories:**
   ```bash
   mkdir -p /opt/nextpvr/config /srv/recordings
   ```

### `docker-compose.yml` Template

```yaml
services:
  nextpvr:
    image: nextpvr/nextpvr_amd64:latest
    container_name: nextpvr
    restart: unless-stopped
    environment:
      - TZ=Pacific/Auckland
    ports:
      - "8866:8866"
    volumes:
      - /opt/nextpvr/config:/config
      - /srv/recordings:/recordings
    devices:
      - /dev/dvb:/dev/dvb
      # Uncomment below if using Intel QuickSync / VAAPI hardware transcoding:
      # - /dev/dri:/dev/dri
```

### Starting and Managing the Container

```bash
# Start in detached mode
docker compose up -d

# View live logs
docker compose logs -f nextpvr

# Pull updates and recreate
docker compose pull && docker compose up -d
```

- **Web UI Access:** `http://<server-ip>:8866` (default login is typically `admin` / `password` on a fresh setup—change immediately).
- **Migrating Existing Config:** Stop NextPVR on the old machine, copy the contents of `/var/opt/nextpvr` (and any existing recordings) into `/opt/nextpvr/config` and `/srv/recordings`, then update recording folder paths inside the NextPVR web settings if needed.

---

## 2. `apcupsd` Master / Slave Network Shutdowns

Use `apcupsd` on the primary server connected via USB to the UPS (**Master**), and configure other LAN machines (**Slaves**) to poll it over the network and shut down cleanly before battery exhaustion.

### Master Server Configuration (`/etc/apcupsd/apcupsd.conf`)

Install `apcupsd` (`sudo apt install apcupsd`) and configure the USB connection and network information server (NIS):

```ini
UPSNAME home-ups
UPSCABLE usb
UPSTYPE usb
DEVICE

# Enable network server so slave machines can poll this host
NETSERVER on
NISIP 0.0.0.0
NISPORT 3551

# Shutdown thresholds (adjust to suit UPS runtime)
BATTERYLEVEL 15
MINUTES 5
```

Enable and restart the service:

```bash
# On Debian/Ubuntu, ensure ISCONFIGURED=yes in /etc/default/apcupsd
sudo sed -i 's/ISCONFIGURED=no/ISCONFIGURED=yes/' /etc/default/apcupsd
sudo systemctl enable --now apcupsd
apcaccess status
```

### Slave Machine Configuration (`/etc/apcupsd/apcupsd.conf`)

Install `apcupsd` on each secondary machine (Linux or Windows) and point it at the Master server's IP on port `3551`:

```ini
UPSNAME home-ups
UPSCABLE ether
UPSTYPE net
DEVICE <MASTER_SERVER_IP>:3551

# Poll interval in seconds
POLLTIME 10

# Slave shuts down earlier than Master so Master stays up until Slaves finish
BATTERYLEVEL 25
MINUTES 8
```

- **Tip:** Set `BATTERYLEVEL` and `MINUTES` higher on Slave machines than on the Master server so secondary machines power down first while the Master remains online to broadcast status.
- **BIOS Setting:** On servers and retired laptops without working internal batteries, enable **Restore on AC Power Loss** (or *Power On after Power Loss*) in BIOS so machines automatically boot back up once mains power returns.

---

## 3. Useful Linux Hardware & Battery Commands

Quick built-in commands for auditing older hardware before retiring or repurposing it:

```bash
# Read exact manufacturer and model name without root
cat /sys/class/dmi/id/sys_vendor /sys/class/dmi/id/product_name /sys/class/dmi/id/product_version

# Detailed system and motherboard model via dmidecode
sudo dmidecode -t system | grep -E "Manufacturer|Product Name|Version|Serial Number"
sudo dmidecode -t baseboard | grep -E "Manufacturer|Product Name|Version"

# Quick battery status and percentage (no extra packages)
cat /sys/class/power_supply/BAT*/status /sys/class/power_supply/BAT*/capacity

# Full battery health and capacity check via upower
upower -i $(upower -e | grep BAT) | grep -E "state|percentage|energy|voltage|present"
```
