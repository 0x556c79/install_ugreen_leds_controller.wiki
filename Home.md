# UGREEN LED Controller Installer

**Wiki Navigation**: **Home** | [Configuration](Configuration) | [Flags](Flags) | [Migration Guide](Migration)

This Wiki contains installation details, configuration reference, and troubleshooting tips for the `install_ugreen_leds_controller` project.

Single-file Bash installer that deploys the `ugreen_leds_controller` kernel module, helper scripts, and systemd services with support for persistent storage on read-only systems.

---

## What's New

### v2.0.9 (2026-04-18)
✅ **Kernel Module Version Fallback** - If the `.ko` for your exact TrueNAS version isn't published yet, the installer automatically tries earlier patch versions within the same `YY.MM` release train (e.g. `25.04.2` → `25.04.1` → `25.04.0`). A warning block is logged when a fallback is used.

### v2.0.6 (2026-02-22)
✅ **`ugreen-netdevmon-multi`** - Replaced per-interface `ugreen-netdevmon@<iface>` services with a single `ugreen-netdevmon-multi.service` that auto-detects all physical ethernet interfaces (`eth*`, `enp*`, `eno*`, `enx*`). No interface selection prompt. Legacy per-interface instances are removed automatically on reinstall.

### v2.0.4 (2026-02-22)
✅ **`--uninstall` Flag** - Fully removes all installed components in 9 steps. Works with `--dry-run` and `--yes`. No internet required.

### v2.0.3 (2026-01-07)
✅ **TrueNAS 25.10.x (Goldeye) Support** - Added Goldeye release train support.

### v2.0.2 (2024-11-08)
✅ **Dynamic Version Detection** - Fetches supported TrueNAS versions from GitHub API at runtime; falls back to a hardcoded list if the API is unavailable.

### v2.0.0 (2024-11-08)
✅ **Read-Only Filesystem Support** - Works on TrueNAS Scale with read-only `/usr` (Nvidia drivers)  
✅ **Persistent Directory Storage** - All files stored on writable ZFS pool location  
✅ **Version Tracking** - Smart downloads only when TrueNAS version changes  
✅ **Auto-Recovery** - Survives TrueNAS updates with Init Script setup  
✅ **Configuration Migration** - Automatically preserves existing settings  

See [CHANGELOG](https://github.com/0x556c79/install_ugreen_leds_controller/blob/main/CHANGELOG.md) for the complete release history.

---

## Quick Start

### For TrueNAS Scale (Read-Only Filesystem)

```bash
# 1. Navigate to persistent location
cd /mnt/<POOL>/<DATASET>/<FOLDER>

# 2. Download installer
curl -sSL -o install_ugreen_leds_controller.sh \
  https://raw.githubusercontent.com/0x556c79/install_ugreen_leds_controller/main/install_ugreen_leds_controller.sh

# 3. Run installer
sudo bash install_ugreen_leds_controller.sh --use-current-dir

# 4. Configure TrueNAS Init Script (see below)
```

### For Traditional Systems (Writable Filesystem)

```bash
# Download and run
curl -sSL -o install_ugreen_leds_controller.sh \
  https://raw.githubusercontent.com/0x556c79/install_ugreen_leds_controller/main/install_ugreen_leds_controller.sh

sudo bash install_ugreen_leds_controller.sh --use-current-dir
```

---

## ⚠️ CRITICAL: TrueNAS Init Script Setup

**The LED controller does NOT survive reboots automatically.** You MUST configure a TrueNAS Init Script to run the installer on every boot.

### Why This Is Required

TrueNAS Scale doesn't automatically start custom services after reboot. The installer must run on each boot to:

- Reload the kernel module
- Ensure services are configured correctly
- Handle TrueNAS version changes automatically

### Setup Instructions

1. **Navigate to TrueNAS UI**:
   - System Settings → Advanced → Init/Shutdown Scripts

2. **Click "Add"**

3. **Configure**:

   | Field | Value |
   |-------|-------|
   | **Description** | UGREEN LED Controller |
   | **Type** | Command |
   | **Command** | `/bin/bash /mnt/<POOL>/<PATH>/leds_controller/install_ugreen_leds_controller.sh --yes` |
   | **When** | Post Init |
   | **Enabled** | ✓ (checked) |
   | **Timeout** | 10 seconds |

4. **Click "Save"**

### Example

If you installed to `/mnt/tank/apps/`, the command would be:

```bash
/mnt/tank/apps/leds_controller/install_ugreen_leds_controller.sh --yes
```

### What Happens on Boot

1. TrueNAS runs the Init Script after system initialization
2. Installer checks version (skips download if unchanged)
3. Loads kernel module from persistent directory
4. Configures and starts services
5. LEDs become active

**First boot**: ~10-15 seconds (if version changed)  
**Subsequent boots**: ~3-5 seconds (reuses existing files)

---

## Installation Methods

### Interactive (Recommended for First Install)

```bash
cd /mnt/tank/apps
sudo bash install_ugreen_leds_controller.sh
# Prompts for persistent directory location
```

### Use Current Directory

```bash
cd /mnt/tank/apps/ugreen
sudo bash install_ugreen_leds_controller.sh --use-current-dir
# Creates leds_controller/ in current directory
```

### Specify Pool Path

```bash
sudo bash install_ugreen_leds_controller.sh --pool-path tank/apps/ugreen
# Creates /mnt/tank/apps/ugreen/leds_controller/
```

### Non-Interactive (For Init Scripts)

```bash
sudo /mnt/tank/apps/leds_controller/install_ugreen_leds_controller.sh --yes
# No prompts, reuses existing files
```

---

## Persistent Directory Structure

After installation:
```
/mnt/<POOL>/<PATH>/leds_controller/
├── .version                          # TrueNAS version tracker
├── led-ugreen.ko                     # Kernel module
├── install_ugreen_leds_controller.sh # Installer (for Init Script)
├── ugreen_leds_controller/           # Cloned repository
└── scripts/                          # Helper scripts
    ├── ugreen-diskiomon
    ├── ugreen-netdevmon
    ├── ugreen-netdevmon-multi
    ├── ugreen-probe-leds
    └── ugreen-power-led

/etc/ugreen-leds.conf                 # Configuration (always writable)
```

---

## Wiki Pages

### Essential Reading

- **[Configuration](Configuration)** - Configuration priority system, file locations, and workflow
- **[Flags](Flags)** - Command-line options and examples
- **[Migration Guide](Migration)** - Upgrading from v1.x standard installation
- **[Troubleshooting](#troubleshooting)** - Common issues and solutions (see below on this page)

### Quick Links

- **Installation Options**: See commands above
- **TrueNAS Integration**: Init Script setup [see Critical section above][critical-truenas-init-script-setup]
- **Configuration Changes**: Edit `/mnt/<POOL>/<PATH>/leds_controller/ugreen-leds.conf`
- **Force Update**: `rm /mnt/<POOL>/<PATH>/leds_controller/.version`

---

## Verification

### Check Installation

```bash
# Check files
ls -la /mnt/tank/apps/leds_controller/

# Check services
systemctl status ugreen-diskiomon.service
systemctl status ugreen-netdevmon-multi.service

# Check module loaded
lsmod | grep led_ugreen

# Check version tracking
cat /mnt/tank/apps/leds_controller/.version
```

### Test Init Script

```bash
# Run manually to test
sudo /mnt/tank/apps/leds_controller/install_ugreen_leds_controller.sh --yes

# Should complete quickly and show:
# - Version check
# - Using existing files (if version unchanged)
# - Services started
```

---

## Migration from v1.x

If you have an existing standard installation:

1. **Run new installer** - Your `/etc/ugreen-leds.conf` is automatically preserved
2. **Configure Init Script** - Essential for auto-start on reboot
3. **Optional cleanup** - Remove old files: `rm -f /usr/bin/ugreen-* /lib/modules/*/extra/led-ugreen.ko`

See [Migration Guide](Migration) for detailed step-by-step instructions and troubleshooting.

---

## Troubleshooting

### Quick Reference

This section covers the most common issues encountered during initial setup and operation.

**For specific scenarios:**

- **Migration issues**: See [Migration Guide](Migration) - Troubleshooting section
- **Configuration problems**: See [Configuration](Configuration) - Troubleshooting section
- **General installation**: See examples below

---

### LEDs Not Working After Reboot

**Cause**: Init Script not configured

**Solution**: Follow the "TrueNAS Init Script Setup" section above

### Module Not Loading

```bash
# Check if module exists
ls -lh /mnt/tank/apps/leds_controller/led-ugreen.ko

# Try manual load
sudo insmod /mnt/tank/apps/leds_controller/led-ugreen.ko

# Check kernel logs
sudo dmesg | tail -20
```

### Services Not Starting

```bash
# Check service file paths
grep ExecStart /etc/systemd/system/ugreen-*.service

# Should point to persistent directory, e.g.:
# /mnt/tank/apps/leds_controller/scripts/ugreen-diskiomon

# If wrong, re-run installer
sudo /mnt/tank/apps/leds_controller/install_ugreen_leds_controller.sh --yes
```

---

## Command-Line Options

| Option | Description |
|--------|-------------|
| `--persist-dir <path>` | Explicit persistent storage directory |
| `--use-current-dir` | Use current directory for leds_controller/ |
| `--pool-path <path>` | Specify ZFS pool path under /mnt/ |
| `--yes` | Non-interactive mode (for Init Scripts) |
| `--dry-run` | Preview actions without changes |
| `--force` | Re-clone repo and reset config to template defaults |
| `--uninstall` | Fully remove all installed components |
| `-v <version>` | Specify TrueNAS version (X.Y.Z or X.Y.Z.W) |
| `-h` | Show help |

See [Flags](Flags) for detailed examples.

---

## Uninstallation

Use `--uninstall` to fully remove the controller. The process runs 9 steps:

1. Stop and disable all `ugreen-*` systemd services
2. Remove systemd service files from `/etc/systemd/system/`
3. Reload systemd daemon
4. Unload kernel modules (`led-ugreen`, `ledtrig-netdev`, `ledtrig-oneshot`, `i2c-dev`)
5. Remove `/etc/modules-load.d/ugreen-led.conf`
6. Remove kernel module from `/lib/modules/*/extra/`
7. Remove scripts from `/usr/bin/`
8. Remove `/etc/ugreen-leds.conf`
9. Optionally delete the persistent directory (prompts for confirmation unless `--yes`)

**No internet required** — uninstall skips all GitHub API calls.

```bash
# Preview what will be removed (safe)
sudo bash install_ugreen_leds_controller.sh --uninstall --dry-run

# Interactive uninstall (confirms before deleting persistent directory)
sudo bash install_ugreen_leds_controller.sh --uninstall

# Non-interactive uninstall (deletes everything including persistent directory)
sudo bash install_ugreen_leds_controller.sh --uninstall --yes
```

See [Flags](Flags) for more uninstall examples.

---

## Support & Resources

- **Repository**: <https://github.com/0x556c79/install_ugreen_leds_controller>
- **Original Project**: <https://github.com/miskcoo/ugreen_leds_controller>
- **Issues**: Report bugs via GitHub [Issues](https://github.com/0x556c79/install_ugreen_leds_controller/issues/new/choose)
- **Documentation**: Main [README](https://github.com/0x556c79/install_ugreen_leds_controller/blob/main/README.md) and this Wiki

---

## License & Disclaimers

- Licensed under the project LICENSE
- Use at your own risk
- Tested on UGREEN DXP8800 Plus NAS with TrueNAS Scale 24.04.x, 24.10.x, 25.04.x, 25.10.x (v2.0.9)

---

## Key Takeaways

1. **Init Script is REQUIRED** - LEDs won't survive reboot without it
2. **Persistent directory** - All files stored on writable ZFS pool
3. **Automatic migration** - Existing configs preserved
4. **Version tracking** - Only downloads when needed
5. **--yes flag** - Essential for Init Script automation
6. **--uninstall** - Clean removal of all components (use `--dry-run` first)

**Start here**: Install to persistent directory → Configure Init Script → Reboot to verify