# Command-Line Flags and Examples

**Wiki Navigation**: [Home](Home) | [Configuration](Configuration) | **Flags** | [Migration Guide](Migration)

---

This page documents all available command-line options for the installer (v2.0.9+).

---

## Core Options

### `-h, --help`

Display help message with all available options.

```bash
./install_ugreen_leds_controller.sh --help
```

### `-v <version>`

Specify TrueNAS version explicitly (format: `X.Y.Z` or `X.Y.Z.W`).

```bash
./install_ugreen_leds_controller.sh -v 24.10.0 --use-current-dir
./install_ugreen_leds_controller.sh -v 25.04.0.1 --use-current-dir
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

Allow destructive actions. Specifically:

1. **Re-clones** the `ugreen_leds_controller` repository in the persistent directory (removes existing clone and re-downloads).
2. **Ignores** any existing config in `${PERSIST_DIR}/ugreen-leds.conf` and `/etc/ugreen-leds.conf`, falling back to the template.

```bash
./install_ugreen_leds_controller.sh --use-current-dir --force
```

**⚠️ WARNING**: This discards your custom configuration and re-clones the repo. Back up your config first.

---

## Uninstallation

### `--uninstall`

Fully remove all installed components in 9 steps:

1. Stop and disable all `ugreen-*` systemd services
2. Remove systemd service files from `/etc/systemd/system/`
3. Reload systemd daemon
4. Unload kernel modules (`led-ugreen`, `ledtrig-netdev`, `ledtrig-oneshot`, `i2c-dev`)
5. Remove `/etc/modules-load.d/ugreen-led.conf`
6. Remove kernel module from `/lib/modules/*/extra/`
7. Remove scripts from `/usr/bin/`
8. Remove `/etc/ugreen-leds.conf`
9. Optionally delete the persistent directory (interactive confirmation unless `--yes`)

**No internet required** — uninstall skips all GitHub API calls and exits before any version detection or download logic.

```bash
# Preview what will be removed (no changes made)
sudo bash install_ugreen_leds_controller.sh --uninstall --dry-run

# Interactive uninstall (prompts before deleting persistent directory)
sudo bash install_ugreen_leds_controller.sh --uninstall

# Non-interactive uninstall (deletes everything, including persistent directory)
sudo bash install_ugreen_leds_controller.sh --uninstall --yes
```

If you decline the persistent directory deletion during interactive mode, the uninstall completes with all system components removed but the persistent directory preserved.

The `--persist-dir` flag is respected during uninstall if you installed to a non-standard location:

```bash
sudo bash install_ugreen_leds_controller.sh \
  --uninstall \
  --persist-dir /mnt/tank/custom/leds_controller \
  --yes
```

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

### Example 6: Force Reset (Re-clone + Config Reset)

```bash
# Back up config first!
sudo cp /mnt/tank/apps/leds_controller/ugreen-leds.conf \
        /mnt/tank/apps/leds_controller/ugreen-leds.conf.backup

# Force: re-clones repo AND resets config to template defaults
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
| `-v` | `<version>` | Set TrueNAS version (X.Y.Z or X.Y.Z.W) | Override auto-detect |
| `--persist-dir` | `<path>` | Explicit directory | Specific location |
| `--use-current-dir` | None | Use current dir | **Most common** |
| `--pool-path` | `<path>` | ZFS pool path | Specify pool location |
| `--uninstall` | None | Remove all components | Clean removal |
| `--yes` | None | Non-interactive | **Init Scripts** |
| `--dry-run` | None | Preview only | Testing |
| `--force` | None | Re-clone repo + reset config | Fresh start |

---

## Best Practices

1. **Always use `--yes` in Init Scripts** - Required for automated execution
2. **Test with `--dry-run` first** - See what will happen before committing
3. **Use `--use-current-dir`** - Simplest and most predictable method
4. **Document your command** - Keep note of which persistent directory you chose
5. **Don't use `--force` casually** - It re-clones the repo AND discards your configuration
6. **Use `--uninstall --dry-run` before uninstalling** - Preview all 9 removal steps first

---

## Related Documentation

- [Home](Home) - Overview and TrueNAS Init Script setup
- [Configuration](Configuration) - Config file management and priority system
- Main [README](https://github.com/0x556c79/install_ugreen_leds_controller/blob/main/README.md) and this Wiki

---

**Version**: 2.0.9  
**Last Updated**: 2026-04-18

---

**Navigation**: [← Back to Home](Home) | [Configuration Guide →](Configuration)
