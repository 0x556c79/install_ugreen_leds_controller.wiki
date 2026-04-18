# Migration Guide: Upgrading to Persistent Directory Support

**Wiki Navigation**: [Home](Home) | [Configuration](Configuration) | [Flags](Flags) | **Migration Guide**

---

## Overview

This guide helps you migrate from the standard installation (files in `/usr/bin` and `/lib/modules`) to the new persistent directory structure that supports read-only filesystems.

## What Changed?

### Before (Standard Installation)

```
/usr/bin/
├── ugreen-diskiomon
├── ugreen-netdevmon
├── ugreen-probe-leds
└── ugreen-power-led

/lib/modules/<kernel>/extra/
└── led-ugreen.ko

/etc/ugreen-leds.conf
```

### After (Persistent Directory Installation)

```
/mnt/<POOL>/<PATH>/leds_controller/
├── .version
├── led-ugreen.ko
├── install_ugreen_leds_controller.sh
├── ugreen_leds_controller/
└── scripts/
    ├── ugreen-diskiomon
    ├── ugreen-netdevmon
    ├── ugreen-netdevmon-multi
    ├── ugreen-probe-leds
    └── ugreen-power-led

/etc/ugreen-leds.conf (unchanged)
```

### Key Benefits of Migrating

- ✅ Works on systems with read-only `/usr` filesystem
- ✅ Survives TrueNAS updates without re-installation
- ✅ Automatic version tracking (no unnecessary downloads)
- ✅ Easy integration with TrueNAS Init Scripts
- ✅ All files in one persistent location

---

## Migration Steps

### Step 1: Backup Current Configuration

```bash
# Backup your current configuration
sudo cp /etc/ugreen-leds.conf /etc/ugreen-leds.conf.backup
echo "Configuration backed up to /etc/ugreen-leds.conf.backup"
```

### Step 2: Stop Running Services

```bash
# Stop all ugreen services
sudo systemctl stop ugreen-diskiomon.service
sudo systemctl stop ugreen-netdevmon-multi.service 2>/dev/null || true
sudo systemctl stop ugreen-netdevmon@*.service 2>/dev/null || true  # legacy per-interface instances
sudo systemctl stop ugreen-power-led.service 2>/dev/null || true

# Verify stopped
systemctl list-units 'ugreen-*' --all
```

### Step 3: Download New Installer

```bash
# Navigate to your desired persistent location
cd /mnt/<POOL>/<DATASET>/<FOLDER>

# Download the updated installer
curl -sSL -o install_ugreen_leds_controller.sh \
  https://raw.githubusercontent.com/0x556c79/install_ugreen_leds_controller/main/install_ugreen_leds_controller.sh

# Make executable
chmod +x install_ugreen_leds_controller.sh
```

### Step 4: Run New Installer

Choose one of the following methods:

#### Option A: Use Current Directory

```bash
cd /mnt/<POOL>/<DATASET>/<FOLDER>
sudo bash install_ugreen_leds_controller.sh --use-current-dir
```

#### Option B: Specify Pool Path

```bash
sudo bash install_ugreen_leds_controller.sh --pool-path <POOL>/<DATASET>/<FOLDER>
```

#### Option C: Interactive

```bash
sudo bash install_ugreen_leds_controller.sh
# Follow prompts to select persistent directory
```

### Step 5: Verify Migration

```bash
# Check persistent directory created
ls -la /mnt/<POOL>/<PATH>/leds_controller/

# Expected output:
# .version
# led-ugreen.ko
# install_ugreen_leds_controller.sh
# ugreen_leds_controller/
# scripts/

# Check configuration preserved
cat /etc/ugreen-leds.conf

# Verify services updated
grep ExecStart /etc/systemd/system/ugreen-*.service
# Should show paths to persistent directory

# Check services running
systemctl status ugreen-diskiomon.service
systemctl status ugreen-netdevmon-multi.service

# Verify module loaded
lsmod | grep led_ugreen
```

### Step 6: Clean Up Old Files (Optional)

After confirming everything works, you can remove old installation files:

```bash
# Remove old scripts from /usr/bin
sudo rm -f /usr/bin/ugreen-diskiomon
sudo rm -f /usr/bin/ugreen-netdevmon
sudo rm -f /usr/bin/ugreen-probe-leds
sudo rm -f /usr/bin/ugreen-power-led

# Remove old kernel module
sudo rm -f /lib/modules/$(uname -r)/extra/led-ugreen.ko

# Update depmod
sudo depmod

echo "Old files removed"
```

**Note**: Keep these files if you want to maintain backward compatibility or if you're unsure about the migration.

---

## Post-Migration Configuration

### Add to TrueNAS Init Scripts

For automatic startup after reboot:

1. Navigate to **System Settings → Advanced → Init/Shutdown Scripts**
2. Click **Add**
3. Configure:
   - **Description**: `UGREEN LED Controller`
   - **Type**: `Command`
   - **Command**: `/mnt/<POOL>/<PATH>/leds_controller/install_ugreen_leds_controller.sh --yes`
   - **When**: `Post Init`
   - **Enabled**: ✓
   - **Timeout**: `10` seconds
4. Click **Save**

### Test Init Script

```bash
# Simulate boot by running the init command
sudo /mnt/<POOL>/<PATH>/leds_controller/install_ugreen_leds_controller.sh --yes

# Verify services started
systemctl status ugreen-diskiomon.service
```

---

## Migration Scenarios

### Scenario 1: Standard Installation on Writable System

**Current State**: Files in `/usr/bin` and `/lib/modules`, writable filesystems

**Migration**: Follow Steps 1-6 above

**Result**: New persistent directory structure, services updated, old files can be removed

---

### Scenario 2: Installation on Read-Only System (Failing)

**Current State**: Installation failing due to read-only `/usr`

**Migration**:

```bash
# No need to stop services (they're not running)
cd /mnt/<POOL>/<DATASET>/<FOLDER>
sudo bash install_ugreen_leds_controller.sh --use-current-dir
```

**Result**: Successful installation using persistent directory

---

### Scenario 3: Custom Service Modifications

**Current State**: Modified service files with custom ExecStart parameters

**Migration**:

1. Backup modified service files:

   ```bash
   sudo cp /etc/systemd/system/ugreen-*.service /tmp/
   ```

2. Run new installer
3. Manually merge custom modifications:

   ```bash
   sudo nano /etc/systemd/system/ugreen-diskiomon.service
   # Update paths but preserve custom parameters
   ```

4. Reload services:

   ```bash
   sudo systemctl daemon-reload
   sudo systemctl restart ugreen-diskiomon.service
   ```

---

### Scenario 4: Multiple Network Interfaces

**Current State**: Running multiple `ugreen-netdevmon@<iface>` per-interface services (v1.x or early v2.x)

**What changes**: Since v2.0.6, the installer uses `ugreen-netdevmon-multi.service` which auto-detects all physical ethernet interfaces (`eth*`, `enp*`, `eno*`, `enx*`) and monitors the one with the highest active link speed. There is no interface selection prompt. Legacy `ugreen-netdevmon@<iface>` instances are **automatically stopped and removed** during reinstall — you do not need to remove them manually.

**Migration**:

```bash
# Simply run the new installer — it removes legacy per-interface services automatically
cd /mnt/<POOL>/<DATASET>/<FOLDER>
sudo bash install_ugreen_leds_controller.sh --use-current-dir
```

**Result**: `ugreen-netdevmon-multi.service` is enabled and started. All previously running `ugreen-netdevmon@<iface>` instances are cleaned up automatically.

---

## Verification Checklist

After migration, verify:

- [ ] Persistent directory exists and contains all required files
- [ ] `/etc/ugreen-leds.conf` preserved with your settings
- [ ] Services reference persistent directory paths
- [ ] `ugreen-diskiomon.service` is running
- [ ] `ugreen-netdevmon-multi.service` is running
- [ ] Kernel module `led-ugreen` is loaded
- [ ] LED devices visible in `/sys/class/leds/`
- [ ] LEDs responding to disk activity
- [ ] Network LED responding to network activity
- [ ] Version file created with current TrueNAS version

---

## Troubleshooting

### Issue: Services Failed to Start

**Symptoms**: `systemctl status` shows services as failed

**Solution**:

```bash
# Check service file paths
grep ExecStart /etc/systemd/system/ugreen-*.service

# Verify scripts exist at those paths
ls -la /mnt/<POOL>/<PATH>/leds_controller/scripts/

# Check permissions
ls -l /mnt/<POOL>/<PATH>/leds_controller/scripts/ugreen-*
# Should be executable (rwxr-xr-x)

# Fix permissions if needed
sudo chmod +x /mnt/<POOL>/<PATH>/leds_controller/scripts/*

# Restart services
sudo systemctl daemon-reload
sudo systemctl restart ugreen-diskiomon.service
```

---

### Issue: Module Not Loading

**Symptoms**: `lsmod | grep led_ugreen` shows nothing

**Solution**:

```bash
# Check if module file exists
ls -la /mnt/<POOL>/<PATH>/leds_controller/led-ugreen.ko

# Try loading manually
sudo insmod /mnt/<POOL>/<PATH>/leds_controller/led-ugreen.ko

# Check kernel logs for errors
sudo dmesg | tail -20

# If module is incompatible, force re-download
sudo rm /mnt/<POOL>/<PATH>/leds_controller/.version
sudo /mnt/<POOL>/<PATH>/leds_controller/install_ugreen_leds_controller.sh --yes
```

---

### Issue: LEDs Not Working

**Symptoms**: Services running but LEDs not responding

**Solution**:

```bash
# Check LED devices
ls -la /sys/class/leds/

# Check configuration
cat /etc/ugreen-leds.conf

# Check service logs
sudo journalctl -u ugreen-diskiomon.service -n 50
sudo journalctl -u ugreen-netdevmon-multi.service -n 50

# Verify disk serial detection
sudo /mnt/<POOL>/<PATH>/leds_controller/scripts/ugreen-probe-leds

# Restart services
sudo systemctl restart ugreen-diskiomon.service
```

---

### Issue: Configuration Lost

**Symptoms**: `/etc/ugreen-leds.conf` reverted to defaults

**Solution**:

```bash
# Restore from backup
sudo cp /etc/ugreen-leds.conf.backup /etc/ugreen-leds.conf

# Restart services
sudo systemctl restart ugreen-diskiomon.service
sudo systemctl restart ugreen-netdevmon-multi.service
```

---

## Rollback Instructions

If you need to revert to the old installation:

### Step 1: Stop New Installation Services

```bash
sudo systemctl stop ugreen-diskiomon.service
sudo systemctl stop ugreen-netdevmon-multi.service
sudo systemctl disable ugreen-diskiomon.service
sudo systemctl disable ugreen-netdevmon-multi.service
```

### Step 2: Restore Old Service Files

```bash
# If you backed them up
sudo cp /tmp/ugreen-*.service /etc/systemd/system/
sudo systemctl daemon-reload
```

### Step 3: Restore Old Scripts (if removed)

```bash
# Re-copy from persistent directory or re-clone repo
cd /tmp
git clone https://github.com/miskcoo/ugreen_leds_controller.git
sudo cp /tmp/ugreen_leds_controller/scripts/ugreen-* /usr/bin/
sudo chmod +x /usr/bin/ugreen-*
```

### Step 4: Restore Configuration

```bash
sudo cp /etc/ugreen-leds.conf.backup /etc/ugreen-leds.conf
```

### Step 5: Start Old Services

```bash
sudo systemctl enable ugreen-diskiomon.service
sudo systemctl start ugreen-diskiomon.service
# For v1.x rollback only — re-enable per-interface service
sudo systemctl enable ugreen-netdevmon@<interface>
sudo systemctl start ugreen-netdevmon@<interface>
```

---

## Frequently Asked Questions

### Q: Will migration affect my current LED configuration?

**A**: No. Your `/etc/ugreen-leds.conf` is preserved during migration.

---

### Q: Can I keep both old and new installations?

**A**: Technically yes, but not recommended as they'll conflict. The new installer will update service files to use persistent directory paths.

---

### Q: What happens to old files after migration?

**A**: Old files remain in `/usr/bin` and `/lib/modules` but are no longer used. You can safely remove them after verifying the new installation works.

---

### Q: Do I need to migrate if `/usr` is writable?

**A**: Not required, but recommended for:

- Consistency across TrueNAS updates
- Easier management (all files in one location)
- Future-proofing against read-only filesystems

---

### Q: Can I migrate without stopping services?

**A**: Not recommended. Services should be stopped to ensure clean migration and prevent conflicts.

---

### Q: How do I migrate if I have custom startup scripts?

**A**:

1. Note your current startup method
2. Migrate as normal
3. Update your custom scripts to use the new persistent directory paths
4. Or use TrueNAS Init Scripts feature instead

---

### Q: What if migration fails partway through?

**A**: The installer has cleanup mechanisms. If it fails:

1. Check error messages
2. Verify persistent directory is writable
3. Check network connectivity (for module download)
4. Re-run with `--force` flag if needed
5. Follow rollback instructions if necessary

---

## Getting Help

If you encounter issues during migration:

1. **Check Logs**: Review installer output and system logs
2. **Verify Environment**: Ensure persistent directory is on a mounted ZFS pool
3. **Test Manually**: Try loading module and running scripts manually
4. **Consult Wiki**: Visit the [project Wiki](https://github.com/0x556c79/install_ugreen_leds_controller/wiki)
5. **Report Issues**: Open an issue on GitHub with:
   - TrueNAS version
   - Migration steps attempted
   - Error messages
   - Output of verification commands

---

## Summary

Migration to the persistent directory structure is straightforward and provides significant benefits for TrueNAS Scale systems. The process preserves your configuration and can be rolled back if needed.

**Recommended Timeline**: Migrate during a maintenance window when you can afford brief service downtime.

**Estimated Time**: 10-15 minutes for standard migration

**Risk Level**: Low (configuration preserved, rollback available)

---

**Navigation**: [← Back to Home](Home) | [Configuration Guide →](Configuration)
