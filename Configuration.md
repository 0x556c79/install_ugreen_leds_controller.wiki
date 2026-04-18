# Configuration

**Wiki Navigation**: [Home](Home) | **Configuration** | [Flags](Flags) | [Migration Guide](Migration)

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

**Situation**: Using `--force` flag to reset to a clean state.

**What Happens**:

1. **Re-clones** the `ugreen_leds_controller` repository (removes existing clone at `${PERSIST_DIR}/ugreen_leds_controller/` and re-downloads it)
2. Ignores existing configurations in both locations
3. Uses template from the freshly cloned repository
4. Overwrites both config locations with the template

**Result**: Fresh start — new repository clone and template configuration.

```bash
# Back up config first!
sudo cp /mnt/tank/apps/leds_controller/ugreen-leds.conf \
        /mnt/tank/apps/leds_controller/ugreen-leds.conf.backup

# Force reset
sudo bash install_ugreen_leds_controller.sh --use-current-dir --force

# Overwrites:
# /mnt/tank/apps/leds_controller/ugreen-leds.conf (template)
# /etc/ugreen-leds.conf (template)
# Also removes and re-clones /mnt/tank/apps/leds_controller/ugreen_leds_controller/
```

**⚠️ Warning**: This discards your custom settings AND re-clones the repo. Back up your config first.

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
sudo systemctl restart ugreen-netdevmon-multi.service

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

2. **Don't use `--force` unless you want a full reset**
   - It re-clones the repo AND discards your config
   - No automatic backups are created — back up manually first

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

### Configuration File Format

The configuration file format is defined by the upstream `ugreen_leds_controller` project. For the canonical field reference and documentation, view the template directly:

```bash
# View the template (installed with the project)
cat /mnt/tank/apps/leds_controller/ugreen_leds_controller/scripts/ugreen-leds.conf
```

Or view online: [ugreen-leds.conf template](https://github.com/miskcoo/ugreen_leds_controller/blob/master/scripts/ugreen-leds.conf)

**Notable field**: `BLINK_TYPE_POWER=` — when set to a value other than `none`, the installer enables and starts `ugreen-power-led.service`. If this field is absent or set to `none`, the power LED service is not activated.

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

## Version Detection

The installer detects your TrueNAS version at runtime:

1. Reads `/etc/version` using portable `sed` extraction
2. Queries the GitHub API for the list of supported TrueNAS codename directories
3. Probes each codename to find one that contains a build for your version
4. Falls back to a hardcoded codename map if the API is unavailable:

   | Version series | Codename |
   |---------------|----------|
   | `24.04.x` | Dragonfish |
   | `24.10.x` | ElectricEel |
   | `25.04.x` | Fangtooth |
   | `25.10.x` | Goldeye |

Override auto-detection with `-v X.Y.Z` (or `-v X.Y.Z.W` for 4-part versions). Useful when `/etc/version` is missing or when testing a specific build.

---

## Kernel Module Version Fallback

If the pre-built `led-ugreen.ko` for your exact TrueNAS version isn't available on GitHub, the installer automatically tries earlier patch versions within the same `YY.MM` release train — it never crosses major boundaries.

**Example**: Running `25.04.2` but only `25.04.0` is published → downloads `25.04.0`.

A warning block is printed when a fallback is used:

```
==========================================
WARNING: Using fallback kernel module
==========================================

  WARNING: Kernel sources for TrueNAS SCALE 25.04.2 are unavailable.
           Falling back to sources from 25.04.0.
           The kernel module will be built against an older minor release;
           if the kernel ABI has changed, the module may not load correctly.
```

The `.version` file stores the **running** TrueNAS version (not the fallback version), so skip-download logic on the next boot remains correct.

If a fallback module fails to load (kernel ABI mismatch), wait for the upstream project to publish a build for your exact version, then force a re-download:

```bash
sudo rm /mnt/tank/apps/leds_controller/.version
sudo /mnt/tank/apps/leds_controller/install_ugreen_leds_controller.sh --yes
```

---

## Read-Only Filesystem Handling

The installer detects whether `/usr` is mounted read-only by checking mount options for `ro` as a distinct comma-separated option (avoids false positives from options like `errors=remount-ro`).

When `/usr` is read-only:

1. The installer attempts `mount -o remount,rw /usr`
2. If remount succeeds, files are installed to both the persistent directory and system paths normally
3. If remount fails, `READONLY_ROOT=true` is set and the installer skips copying to `/lib/modules/*/extra/` and `/usr/bin/` — all files stay in the persistent directory
4. The kernel module is loaded via `insmod <persistent_path>/led-ugreen.ko` instead of `modprobe`

The installer also attempts to remount `/boot-pool/ROOT/<OS_VERSION>/etc` read-write (needed for `/etc/` writes on some TrueNAS configurations).

**`ugreen-probe-leds` DKMS patching**: The upstream `ugreen-probe-leds` script falls back to `dkms` when `modprobe` fails — but `dkms` is not available on TrueNAS. The installer patches the installed copy to use `insmod <persistent_path>/led-ugreen.ko` instead. This patch is applied at install time and is idempotent.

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

**Version**: 2.0.9  
**Last Updated**: 2026-04-18  
**Related Docs**: [README](https://github.com/0x556c79/install_ugreen_leds_controller/blob/main/README.md), [Migration](Migration)

---

**Navigation**: [← Back to Home](Home) | [Flags Guide →](Flags)
