# Wiki: install_ugreen_leds_controller

This file mirrors the repository README and provides an initial wiki page that can be copied into the GitHub Wiki.

## Overview
See README.md for full usage and examples. This project is a single-file Bash installer (`install_ugreen_leds_controller.sh`) for the `ugreen_leds_controller` project.

## Quick links
- README: https://github.com/0x556c79/install_ugreen_leds_controller/blob/main/README.md
- Main script: `install_ugreen_leds_controller.sh`

## How to convert to a GitHub Wiki page
GitHub Wikis are backed by a separate Git repository at `https://github.com/0x556c79/install_ugreen_leds_controller.wiki.git`.

To publish these pages directly to the GitHub-hosted Wiki from your local machine, run:

```bash
# clone the wiki (create it if it doesn't exist yet)
git clone https://github.com/0x556c79/install_ugreen_leds_controller.wiki.git
cd install_ugreen_leds_controller.wiki
# create a new Home.md with content (or copy this WIKI.md)
cp ../WIKI.md Home.md
git add Home.md
git commit -m "Add initial wiki Home page"
git push origin main
```

If you prefer, you can edit wiki pages via the GitHub web UI by visiting:

https://github.com/0x556c79/install_ugreen_leds_controller/wiki

## Suggested wiki sections
- Home (overview + quick start)
- Configuration (explain `/etc/ugreen-leds.conf` and merge behavior)
- Flags and examples (copy the Options section from README)
- Troubleshooting (systemctl status, kernel module issues)

---
This file was created automatically by an assistant. Feel free to edit or move into the real GitHub Wiki.
