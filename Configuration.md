# Configuration

**Wiki Navigation**: [Home](Home.md) | **Configuration** | [Flags](Flags.md) | [Migration Guide](MIGRATION.md)

---

This page documents configuration file management in the adapted installer for TrueNAS Scale systems with persistent directory support.

## Overview

The installer uses a **3-tier priority system** to manage configuration files, automatically preserving user settings during migrations and updates. Configuration is handled through simple file copying (not merging) to ensure clarity and predictability.

---

## Configuration Priority Order

The installer determines which configuration to use based on the following priority:

```
┌─────────────────────────────────────────────────────────────────┐
│                    Configuration Priority                        │
└─────────────────────────────────────────────────────────────────┘

Priority 1: Persistent Directory Config (Highest)
    ↓
    ${PERSIST_DIR}/ugreen-leds.conf
    └─ If exists and not --force: USE THIS
       └─ Copy to /etc/ugreen-leds.conf
    
    ↓ (if not found)

Priority 2: System Config (Migration)
    ↓
    /etc/ugreen-leds.conf
    └─ If exists and not --force: MIGRATE THIS
       ├─ Copy to ${PERSIST_DIR}/ugreen-leds.conf
       └─ Keep in /etc/ugreen-leds.conf

    ↓ (if not found)

Priority 3: Template (New Installation)
    ↓
    ${CLONE_DIR}/scripts/ugreen-leds.conf
    └─ Use repository template
       ├─ Copy to ${PERSIST_DIR}/ugreen-leds.conf
       └─ Copy to /etc/ugreen-leds.conf
```

---

## File Locations

### Primary Configuration (Read by Services)
```
/etc/ugreen-leds.conf
```
This is the configuration file that systemd services read at runtime. It's kept in sync with your persistent directory config.

### Persistent Configuration (Master Copy)
```
${PERSIST_DIR}/ugreen-leds.conf
```
Example: `/mnt/tank/apps/leds_controller/ugreen-leds.conf`

This is your **master configuration** in the persistent directory. Edit this file for permanent changes that survive reboots and reinstalls.

### Template Configuration (Reference Only)
```
${PERSIST_DIR}/ugreen_leds_controller/scripts/ugreen-leds.conf
```
The original template from the [ugreen_leds_controller](https://github.com/miskcoo/ugreen_leds_controller) repository. Use as reference for available options and documentation.

---

## Installation Scenarios

### Scenario 1: Fresh Installation (No Existing Config)

**Situation**: First time running installer, no existing configuration anywhere.

**What Happens**:
1. Uses template from repository
2. Copies template to `${PERSIST_DIR}/ugreen-leds.conf`
3. Copies template to `/etc/ugreen-leds.conf`
4. May prompt for editing (unless `--yes` flag used)

**Result**: Both locations have identical template-based configuration.

```bash
# Example
cd /mnt/tank/apps
sudo bash install_ugreen_leds_controller.sh --use-current-dir

# Creates:
# /mnt/tank/apps/leds_controller/ugreen-leds.conf (from template)
# /etc/ugreen-leds.conf (from template)
```

---

### Scenario 2: Migration from Standard Installation

**Situation**: You have existing `/etc/ugreen-leds.conf` from a standard installation, but no persistent directory yet.

**What Happens**:
1. Detects existing `/etc/ugreen-leds.conf`
2. **Copies it to `${PERSIST_DIR}/ugreen-leds.conf`** (automatic migration)
3. Keeps `/etc/ugreen-leds.conf` unchanged
4. Logs: "Found existing configuration at /etc/ugreen-leds.conf" and "Migrating to persistent directory"

**Result**: Your custom settings are preserved in both locations.

```bash
# Example - You already have customized /etc/ugreen-leds.conf
sudo bash install_ugreen_leds_controller.sh --use-current-dir

# Result:
# /mnt/tank/apps/leds_controller/ugreen-leds.conf (your custom settings)
# /etc/ugreen-leds.conf (unchanged, your custom settings)
```

**Important**: This happens **automatically** - your configuration is preserved!

---

### Scenario 3: Re-running with Existing Persistent Config

**Situation**: Persistent directory config already exists from previous installation.

**What Happens**:
1. Uses existing `${PERSIST_DIR}/ugreen-leds.conf`
2. Copies it to `/etc/ugreen-leds.conf` (overwrites if different)
3. Logs: "Using existing configuration file at ${CONFIG_FILE}"
4. May prompt for editing (unless `--yes` flag used)

**Result**: Persistent directory config becomes the source of truth.

```bash
# Example
sudo /mnt/tank/apps/leds_controller/install_ugreen_leds_controller.sh --yes

# Uses existing:
# /mnt/tank/apps/leds_controller/ugreen-leds.conf (master)
# /etc/ugreen-leds.conf (updated from master)
```

**Important**: The persistent directory config always takes precedence.

---

### Scenario 4: Force Reset with --force

**Situation**: Using `--force` flag to reset configuration to defaults.

**What Happens**:
1. Ignores existing configurations in both locations
2. Uses template from repository
3. Overwrites both locations with fresh template
4. Logs: "No existing configuration found, using template"

**Result**: Fresh start with template configuration.

```bash
# Example
sudo bash install_ugreen_leds_controller.sh --use-current-dir --force

# Overwrites:
# /mnt/tank/apps/leds_controller/ugreen-leds.conf (template)
# /etc/ugreen-leds.conf (template)
```

**⚠️ Warning**: This discards your custom settings! Use only when intentionally resetting to defaults.

---

## Configuration Workflow

### Making Configuration Changes

#### Method 1: Edit Persistent Directory Config (✅ Recommended)

```bash
# 1. Edit the master config
sudo nano /mnt/tank/apps/leds_controller/ugreen-leds.conf

# 2. Apply changes by re-running installer
sudo /mnt/tank/apps/leds_controller/install_ugreen_leds_controller.sh --yes
# This copies to /etc and services are automatically configured
```

**Advantages**:
- Changes persist across reboots
- Survives TrueNAS updates
- Source of truth for your configuration

---

#### Method 2: Edit System Config (⚡ Quick Changes)

```bash
# 1. Edit system config directly
sudo nano /etc/ugreen-leds.conf

# 2. Restart services to apply
sudo systemctl restart ugreen-diskiomon.service
sudo systemctl restart ugreen-netdevmon@*.service

# 3. Make permanent by copying to persistent directory
sudo cp /etc/ugreen-leds.conf /mnt/tank/apps/leds_controller/ugreen-leds.conf
```

**⚠️ Caution**: Next installer run will overwrite `/etc/` with persistent directory version unless you copy changes back!

---

#### Method 3: Make Persistent Directory Match System Config

```bash
# If you edited /etc/ugreen-leds.conf and want to make it permanent:
sudo cp /etc/ugreen-leds.conf /mnt/tank/apps/leds_controller/ugreen-leds.conf

# Verify
diff /etc/ugreen-leds.conf /mnt/tank/apps/leds_controller/ugreen-leds.conf
```

---

## Configuration Sync Behavior

### When Installer Runs

| Priority | Source | Action |
|----------|--------|--------|
| 1 | `${PERSIST_DIR}/ugreen-leds.conf` exists | Copy to `/etc/ugreen-leds.conf` |
| 2 | `/etc/ugreen-leds.conf` exists | Migrate to `${PERSIST_DIR}/ugreen-leds.conf` |
| 3 | Neither exists | Use template for both locations |

### After Reboot (with Init Script)

When configured as a TrueNAS Init Script:

```bash
# TrueNAS runs on boot:
/mnt/.../leds_controller/install_ugreen_leds_controller.sh --yes

# This sequence occurs:
# 1. Checks version (skips download if unchanged)
# 2. Copies ${PERSIST_DIR}/ugreen-leds.conf → /etc/ugreen-leds.conf
# 3. Ensures services reference correct paths
# 4. Starts services
```

**Result**: `/etc/ugreen-leds.conf` always matches persistent directory config on boot.

---

## Best Practices

### ✅ DO

1. **Edit persistent directory config for permanent changes**
   ```bash
   sudo nano /mnt/tank/apps/leds_controller/ugreen-leds.conf
   sudo /mnt/tank/apps/leds_controller/install_ugreen_leds_controller.sh --yes
   ```

2. **Manually back up your config before major changes**
   ```bash
   sudo cp /mnt/tank/apps/leds_controller/ugreen-leds.conf \
           /mnt/tank/apps/leds_controller/ugreen-leds.conf.backup.$(date +%Y%m%d)
   ```

3. **Use template as reference for available options**
   ```bash
   cat /mnt/tank/apps/leds_controller/ugreen_leds_controller/scripts/ugreen-leds.conf
   ```

4. **Test changes with --dry-run**
   ```bash
   sudo /mnt/tank/apps/leds_controller/install_ugreen_leds_controller.sh --dry-run
   ```

5. **Document your customizations**
   - Add comments in your config file explaining custom values
   - Keep a separate notes file if needed

---

### ❌ DON'T

1. **Don't rely on `/etc/ugreen-leds.conf` as permanent storage**
   - It gets overwritten by installer runs
   - Use persistent directory config as master

2. **Don't use `--force` unless you want to discard settings**
   - Only use when intentionally resetting to defaults
   - No automatic backups are created

3. **Don't edit both locations differently**
   - Persistent directory always wins
   - Keep them in sync or edit only persistent directory

4. **Don't forget to restart services after manual `/etc/` edits**
   - Changes to `/etc/ugreen-leds.conf` require service restart
   - Or re-run installer with `--yes` to restart automatically

---

## Backup Recommendations

**The installer does NOT create automatic backups**. If you want backups, create them manually:

### Manual Backup Strategy

```bash
# Before making changes
sudo cp /mnt/tank/apps/leds_controller/ugreen-leds.conf \
        /mnt/tank/apps/leds_controller/ugreen-leds.conf.backup.$(date +%Y%m%d)

# Or create a dedicated backup directory
sudo mkdir -p /mnt/tank/apps/leds_controller/backups
sudo cp /mnt/tank/apps/leds_controller/ugreen-leds.conf \
        /mnt/tank/apps/leds_controller/backups/ugreen-leds.conf.$(date +%Y%m%d_%H%M%S)
```

### Restore from Backup

```bash
# List available backups
ls -lh /mnt/tank/apps/leds_controller/backups/

# Restore specific backup
sudo cp /mnt/tank/apps/leds_controller/backups/ugreen-leds.conf.20241108 \
        /mnt/tank/apps/leds_controller/ugreen-leds.conf

# Apply restored config
sudo /mnt/tank/apps/leds_controller/install_ugreen_leds_controller.sh --yes
```

---

## Troubleshooting Configuration Issues

### Problem: Changes to /etc/ugreen-leds.conf Not Persisting

**Cause**: Persistent directory config overwrites `/etc/` on next installer run.

**Solution**:
```bash
# Copy your /etc changes to persistent directory
sudo cp /etc/ugreen-leds.conf /mnt/tank/apps/leds_controller/ugreen-leds.conf

# Verify they match
diff /etc/ugreen-leds.conf /mnt/tank/apps/leds_controller/ugreen-leds.conf
```

---

### Problem: Configuration Reset to Defaults

**Cause**: Ran installer with `--force` flag or manually deleted config files.

**Solution**:
```bash
# Restore from backup if available
sudo cp /mnt/tank/apps/leds_controller/ugreen-leds.conf.backup \
        /mnt/tank/apps/leds_controller/ugreen-leds.conf

# Or reconfigure from scratch using template as reference
sudo nano /mnt/tank/apps/leds_controller/ugreen-leds.conf
# Copy settings from template and customize
```

---

### Problem: Different Configs in /etc and Persistent Directory

**Cause**: Manual edits to `/etc/` without updating persistent directory.

**Solution**:
```bash
# Check differences
diff /etc/ugreen-leds.conf /mnt/tank/apps/leds_controller/ugreen-leds.conf

# Option 1: Use persistent directory version (recommended)
sudo /mnt/tank/apps/leds_controller/install_ugreen_leds_controller.sh --yes

# Option 2: Make persistent directory match /etc
sudo cp /etc/ugreen-leds.conf /mnt/tank/apps/leds_controller/ugreen-leds.conf
```

---

### Problem: Lost Configuration After Migration

**Cause**: Should not happen with v2.0.0+ (auto-migration implemented).

**Solution**:
```bash
# Check if migration occurred
ls -l /mnt/tank/apps/leds_controller/ugreen-leds.conf

# If missing, manually copy from /etc
sudo cp /etc/ugreen-leds.conf /mnt/tank/apps/leds_controller/ugreen-leds.conf
```

---

## Configuration File Format

### Example Configuration

```bash
# /mnt/tank/apps/leds_controller/ugreen-leds.conf

# Enable disk LEDs
DISK_LEDS=on

# Network device for LED monitoring
NETDEV_LED=eth0

# Power LED blink pattern (options: none, breath, solid)
BLINK_TYPE_POWER=breath

# Disk serial numbers for LED mapping
DISK_SERIAL_1=ABC123
DISK_SERIAL_2=DEF456

# LED brightness (0-255)
LED_BRIGHTNESS=128
```

### Available Options

Refer to the repository template for a complete list of available options and their documentation:

```bash
cat /mnt/tank/apps/leds_controller/ugreen_leds_controller/scripts/ugreen-leds.conf
```

Or view online: [ugreen_leds_controller repository](https://github.com/miskcoo/ugreen_leds_controller)

---

## Quick Reference Commands

```bash
# View persistent config (master copy)
cat /mnt/tank/apps/leds_controller/ugreen-leds.conf

# View system config (used by services)
cat /etc/ugreen-leds.conf

# Compare both configs
diff /etc/ugreen-leds.conf /mnt/tank/apps/leds_controller/ugreen-leds.conf

# Edit persistent config (recommended)
sudo nano /mnt/tank/apps/leds_controller/ugreen-leds.conf

# Apply changes (copies to /etc and restarts if needed)
sudo /mnt/tank/apps/leds_controller/install_ugreen_leds_controller.sh --yes

# Manual backup
sudo cp /mnt/tank/apps/leds_controller/ugreen-leds.conf \
        /mnt/tank/apps/leds_controller/ugreen-leds.conf.backup.$(date +%Y%m%d)

# Restore from backup
sudo cp /mnt/tank/apps/leds_controller/ugreen-leds.conf.backup \
        /mnt/tank/apps/leds_controller/ugreen-leds.conf
sudo /mnt/tank/apps/leds_controller/install_ugreen_leds_controller.sh --yes

# Reset to template (⚠️ WARNING: loses custom settings)
sudo bash install_ugreen_leds_controller.sh --use-current-dir --force
```

---

## Configuration Flow Diagram

```
┌──────────────────────────────────────────────────────────────┐
│  Run Installer                                                │
└────────────────┬─────────────────────────────────────────────┘
                 │
                 ▼
    ┌────────────────────────┐
    │ Check Priority 1:      │
    │ ${PERSIST_DIR}/        │───YES──▶ Copy to /etc/ugreen-leds.conf
    │ ugreen-leds.conf       │
    │ exists?                │
    └────────────┬───────────┘
                 │ NO
                 ▼
    ┌────────────────────────┐
    │ Check Priority 2:      │
    │ /etc/ugreen-leds.conf  │───YES──▶ Migrate to ${PERSIST_DIR}/
    │ exists?                │         and keep in /etc
    └────────────┬───────────┘
                 │ NO
                 ▼
    ┌────────────────────────┐
    │ Priority 3:            │
    │ Use template from      │───────▶ Copy to both locations
    │ repository             │
    └────────────────────────┘
                 │
                 ▼
    ┌────────────────────────┐
    │ Both locations synced  │
    │ ${PERSIST_DIR}/        │ ──▶ Master copy
    │ ugreen-leds.conf       │
    │                        │
    │ /etc/ugreen-leds.conf  │ ──▶ Used by services
    └────────────────────────┘
```

---

## Key Takeaways

1. **Persistent directory config is the master** - Always edit this for permanent changes
2. **Automatic migration** - Existing `/etc/ugreen-leds.conf` is automatically preserved on first install
3. **Simple copy, not merge** - Configuration files are copied wholesale, not merged line-by-line
4. **Priority order** - Persistent Dir → System Config → Template
5. **Init Script safe** - Running installer with `--yes` preserves your settings
6. **Manual backups recommended** - The installer does not create automatic backups
7. **Always synced on boot** - Init Script ensures `/etc/ugreen-leds.conf` matches persistent directory

---

**Version**: 2.0.0  
**Last Updated**: 2024-11-08  
**Related Docs**: [README.md](../README.md), [QUICK_START.md](../QUICK_START.md), [MIGRATION.md](MIGRATION.md)

---

**Navigation**: [← Back to Home](Home.md) | [Flags Guide →](Flags.md)