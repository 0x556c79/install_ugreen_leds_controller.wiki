# Command-Line Flags and Examples

**Wiki Navigation**: [Home](Home) | [Configuration](Configuration) | **Flags** | [Migration Guide](Migration)

---

This page documents all available command-line options for the installer (v2.0.0+).

---

## Core Options

### `-h, --help`

Display help message with all available options.

```bash
./install_ugreen_leds_controller.sh --help
```

### `-v <version>`

Specify TrueNAS version explicitly (format: X.Y.Z or X.Y.Z.W).

```bash
./install_ugreen_leds_controller.sh -v 24.10.0 --use-current-dir
```

If not specified, version is auto-detected from `/etc/version`.

---

## Persistent Directory Options

### `--persist-dir <path>`

Specify explicit persistent storage directory.

```bash
./install_ugreen_leds_controller.sh --persist-dir /mnt/tank/apps/ugreen/leds_controller
```

### `--use-current-dir`

Use current working directory as base for creating `leds_controller/` folder.

```bash
cd /mnt/tank/apps/ugreen
./install_ugreen_leds_controller.sh --use-current-dir
# Creates: /mnt/tank/apps/ugreen/leds_controller/
```

**Recommended for most installations.**

### `--pool-path <pool/dataset/folder>`

Specify ZFS pool path under `/mnt/` for persistent storage.

```bash
./install_ugreen_leds_controller.sh --pool-path tank/apps/ugreen
# Creates: /mnt/tank/apps/ugreen/leds_controller/
```

---

## Automation Options

### `--yes`

Non-interactive mode - assume 'yes' to all prompts.

**⚠️ CRITICAL for TrueNAS Init Scripts!**

```bash
./install_ugreen_leds_controller.sh --use-current-dir --yes
```

This flag is **required** when using the installer in TrueNAS Init/Shutdown Scripts.

### `--dry-run`

Show actions without making changes. Safe for testing.

```bash
./install_ugreen_leds_controller.sh --use-current-dir --dry-run
```

**Recommended**: Always test with `--dry-run` first on production systems.

### `--force`

Allow destructive actions - resets configuration to defaults.

```bash
./install_ugreen_leds_controller.sh --use-current-dir --force
```

**⚠️ WARNING**: This discards your custom configuration! Use only when intentionally resetting to defaults.

---

## Practical Examples

### Example 1: Initial Installation (Interactive)

```bash
# Navigate to desired location
cd /mnt/tank/apps

# Run installer - will prompt for directory choice
sudo bash install_ugreen_leds_controller.sh
```

### Example 2: Initial Installation (Non-Interactive)

```bash
cd /mnt/tank/apps/ugreen
sudo bash install_ugreen_leds_controller.sh --use-current-dir --yes
```

### Example 3: TrueNAS Init Script Command

```bash
# This is what you put in TrueNAS UI Init/Shutdown Scripts
/mnt/tank/apps/leds_controller/install_ugreen_leds_controller.sh --yes
```

**Critical**: The `--yes` flag ensures the installer runs without prompts on boot.

### Example 4: Dry-Run Test

```bash
# Preview what would happen without making changes
cd /mnt/tank/apps
sudo bash install_ugreen_leds_controller.sh --use-current-dir --dry-run
```

### Example 5: Specify Explicit Path

```bash
sudo bash install_ugreen_leds_controller.sh \
  --persist-dir /mnt/tank/apps/ugreen/leds_controller \
  --yes
```

### Example 6: Force Reset to Defaults

```bash
# Back up config first!
sudo cp /mnt/tank/apps/leds_controller/ugreen-leds.conf \
        /mnt/tank/apps/leds_controller/ugreen-leds.conf.backup

# Reset to defaults
sudo bash install_ugreen_leds_controller.sh --use-current-dir --force
```

### Example 7: Specify TrueNAS Version

```bash
# Useful if auto-detection fails or for testing
sudo bash install_ugreen_leds_controller.sh \
  -v 24.10.0 \
  --use-current-dir \
  --yes
```

---

## Common Use Cases

### First-Time Installation on TrueNAS Scale

```bash
# 1. Navigate to pool location
cd /mnt/tank/apps

# 2. Download installer
curl -sSL -o install.sh \
  https://raw.githubusercontent.com/0x556c79/install_ugreen_leds_controller/main/install_ugreen_leds_controller.sh

# 3. Run with dry-run first
sudo bash install.sh --use-current-dir --dry-run

# 4. If dry-run looks good, run for real
sudo bash install.sh --use-current-dir

# 5. Configure TrueNAS Init Script
# Command: /mnt/tank/apps/leds_controller/install_ugreen_leds_controller.sh --yes
```

### Re-running After TrueNAS Update

```bash
# The Init Script handles this automatically, but if running manually:
sudo /mnt/tank/apps/leds_controller/install_ugreen_leds_controller.sh --yes

# If version changed, it will download new module automatically
# If version unchanged, it reuses existing files (fast)
```

### Migrating from Standard Installation

```bash
# If you have existing /etc/ugreen-leds.conf
cd /mnt/tank/apps
sudo bash install_ugreen_leds_controller.sh --use-current-dir

# Your config is automatically migrated to persistent directory
```

### Testing Without System Changes

```bash
# See exactly what the installer would do
sudo bash install_ugreen_leds_controller.sh \
  --use-current-dir \
  --dry-run \
  | less
```

---

## Flag Combinations

### Safe Automated Run (Recommended for Init Scripts)

```bash
/mnt/tank/apps/leds_controller/install_ugreen_leds_controller.sh --yes
```

### Interactive with Specific Path

```bash
sudo bash install_ugreen_leds_controller.sh --pool-path tank/apps/ugreen
# Will prompt for config editing but use specified path
```

### Non-Interactive with Custom Path

```bash
sudo bash install_ugreen_leds_controller.sh \
  --persist-dir /mnt/tank/apps/custom/location/leds_controller \
  --yes
```

### Force Reset (Dangerous)

```bash
# Creates fresh installation, discards all customizations
sudo bash install_ugreen_leds_controller.sh --use-current-dir --force --yes
```

---

## Flags Removed in v2.0.0

The following flags from v1.x are **NO LONGER AVAILABLE**:

- ❌ `--preview-merge <file>` - Removed (config is copied, not merged)
- ❌ `--preview-show` - Removed (use `--dry-run` instead)
- ❌ `--apply` - Removed (no preview system)
- ❌ `--diff-context <n>` - Removed (no diff generation)
- ❌ `--diff-color` - Removed (no diff generation)
- ❌ `--no-clone` - Removed (always clones to persistent directory)
- ❌ `--log-file <path>` - Removed (logs to stdout)

---

## Quick Reference Table

| Flag | Required Args | Purpose | Common Use |
|------|--------------|---------|------------|
| `-h, --help` | None | Show help | Learn about options |
| `-v` | `<version>` | Set TrueNAS version | Override auto-detect |
| `--persist-dir` | `<path>` | Explicit directory | Specific location |
| `--use-current-dir` | None | Use current dir | **Most common** |
| `--pool-path` | `<path>` | ZFS pool path | Specify pool location |
| `--yes` | None | Non-interactive | **Init Scripts** |
| `--dry-run` | None | Preview only | Testing |
| `--force` | None | Reset to defaults | Fresh start |

---

## Best Practices

1. **Always use `--yes` in Init Scripts** - Required for automated execution
2. **Test with `--dry-run` first** - See what will happen before committing
3. **Use `--use-current-dir`** - Simplest and most predictable method
4. **Document your command** - Keep note of which persistent directory you chose
5. **Don't use `--force` casually** - It discards your configuration

---

## Related Documentation

- [Home](Home) - Overview and TrueNAS Init Script setup
- [Configuration](Configuration) - Config file management and priority system
- Main [README](https://github.com/0x556c79/install_ugreen_leds_controller/blob/main/README.md) and this Wiki

---

**Version**: 2.0.0  
**Last Updated**: 2024-11-08

---

**Navigation**: [← Back to Home](Home) | [Configuration Guide →](Configuration)
