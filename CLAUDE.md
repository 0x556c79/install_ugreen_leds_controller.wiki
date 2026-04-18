# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This is the **GitHub Wiki** for the [`install_ugreen_leds_controller`](https://github.com/0x556c79/install_ugreen_leds_controller) project — a single-file Bash installer that deploys the `ugreen_leds_controller` kernel module and systemd services on TrueNAS Scale.

The wiki contains only markdown documentation — no code, no build system, no tests.

## Wiki Structure

| File | Content |
|------|---------|
| `Home.md` | Overview, Quick Start, TrueNAS Init Script setup, verification, troubleshooting |
| `Flags.md` | All CLI flags with examples and best practices |
| `Migration.md` | Step-by-step guide for upgrading from v1.x (files in `/usr/bin`) to v2.x (persistent directory) |

A `Configuration.md` page is referenced throughout but does not yet exist in this repo.

## Internal Link Convention

Wiki pages link to each other using bare page names (not `.md` extensions), e.g. `[Flags](Flags)` and `[Migration Guide](Migration)`. GitHub Wiki renders these as inter-page links. Do not add `.md` extensions to internal links.

## Current Version

The installer is at **v2.0.0**. Key v2.0.0 architectural shift: all files moved from system paths (`/usr/bin`, `/lib/modules`) to a persistent ZFS pool directory (`/mnt/<POOL>/<PATH>/leds_controller/`) to support TrueNAS Scale's read-only `/usr` filesystem.

## Navigation Header

Every page starts with a navigation bar in this format:

```markdown
**Wiki Navigation**: [Home](Home) | [Configuration](Configuration) | [Flags](Flags) | [Migration Guide](Migration)
```

The current page's link is bolded (not a link). Keep this header consistent across all pages.
