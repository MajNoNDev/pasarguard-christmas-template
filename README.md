# MajNonDev — PasarGuard Subscription Page Template

[English](README.md) | [فارسی](README.fa.md)

A Christmas-themed subscription page template for [PasarGuard](https://github.com/PasarGuard/panel), with dark/light mode and Persian/English language support.

[![Preview](https://img.shields.io/badge/Preview-View_Screenshot-e63950?style=for-the-badge)](preview.svg)

## Preview

[![Preview](preview.svg)](preview.svg)

<p align="center">
  <img src="preview-mobile.svg" alt="Mobile preview" width="300">
</p>

The installer is a single self-contained script: the full template is embedded inside `install.sh`, so no extra downloads are needed during installation.

## One-line install

Run this on your PasarGuard server as root:

```bash
bash <(curl -Ls https://raw.githubusercontent.com/MajNoNDev/pasarguard-christmas-template/main/install.sh)
```

Or download and run it manually:

```bash
curl -LO https://raw.githubusercontent.com/MajNoNDev/pasarguard-christmas-template/main/install.sh
sudo bash install.sh
```

## Menu

```text
1 - Temporary Install
2 - Uninstall & Restore Previous
3 - Set Logo Image (Link or File Path)
4 - Set Branding (Name, Subtitle, Color)
0 - Exit
-------------MajNoNDev-------------
```

### 1 - Temporary Install

If you already have a custom templates folder (`CUSTOM_TEMPLATES_DIRECTORY`) and/or a custom subscription template path (`SUBSCRIPTION_PAGE_TEMPLATE`) in `.env`, the installer keeps both exactly as they are and installs inside your custom folder at your custom path; it only fills in a default for a setting that is missing. Before changing anything it snapshots your exact `.env` file and your exact current template file (only on the first run, so re-installing never overwrites the original backup), verifies the installed file and `.env` values afterwards, and automatically rolls back to exactly how things were if anything fails. PasarGuard is then restarted with `docker compose up -d --force-recreate` (120 second limit; the template change is saved before the restart, so the script always finishes even if the restart is slow). A saved logo image (option 3) and branding (option 4) are re-applied automatically on every install.

Note: if an admin has their own subscription template (`sub_template`) set in the panel, or `disable_sub_template` is on for them, this template will not apply to that admin's users.

### 2 - Uninstall & Restore Previous

Restores exactly what you had before the first install: your previous template file (custom or otherwise) is put back byte-for-byte and your `.env` is restored byte-for-byte, including your custom `CUSTOM_TEMPLATES_DIRECTORY` and `SUBSCRIPTION_PAGE_TEMPLATE` values. If there was no previous template file, the MajNonDev template is removed and the panel default page returns. If no MajNonDev backup exists, option 2 changes nothing. PasarGuard is restarted afterwards.

### 3 - Set Logo Image (Link or File Path)

Changes the shield logo next to the brand title at the top of the page. Enter either:

- A **direct image link**, used as-is:

  ```text
  https://example.com/logo.png
  ```

- Or a **path to an image file on the server** (PNG, JPG, JPEG, WebP, GIF, SVG or ICO, max 5 MB). The file is embedded into the template, so it keeps working even if the original file is deleted:

  ```text
  /root/logo.png
  ```

- Or type `default` to restore the default shield logo.

The chosen logo is saved and re-applied automatically whenever you install or update the template with option 1.

### 4 - Set Branding (Name, Subtitle, Color)

Sets the brand title at the top of the page, the subtitle under it (Persian and English) and the primary color. Press Enter to keep the current value, or type `default` to reset it.

The brand name and subtitles may contain the `{username}` variable, which is replaced with each user's subscription name — for example `MajNoN - {username}` shows as `MajNoN - ali123` on that user's page. If no brand name is set, the title shown is the username itself.

The chosen branding is saved and re-applied automatically whenever you install or update the template with option 1.

### 0 - Exit

Closes the installer without making any changes.

## Command-line usage

```bash
sudo bash install.sh              # Interactive menu
sudo bash install.sh install      # Temporary Install
sudo bash install.sh restore      # Uninstall & Restore Previous
sudo bash install.sh logo         # Set Logo Image (Link or File Path)
sudo bash install.sh logo https://example.com/logo.png   # Set logo from a direct link
sudo bash install.sh logo /root/logo.png                 # Set logo from a local file
sudo bash install.sh logo default                        # Restore the default shield logo
sudo bash install.sh branding                            # Set Branding (Name, Subtitle, Color)
bash install.sh --dry-run         # Preview only - change nothing
bash install.sh --help            # Show usage help
```

## Optional environment variables

| Variable | Default |
| --- | --- |
| `PASARGUARD_DIR` | `/opt/pasarguard` |
| `TEMPLATE_DIR` | `/var/lib/pasarguard/templates/subscription` |
| `ENV_FILE` | `$PASARGUARD_DIR/.env` |
| `BACKUP_DIR` | `/var/lib/pasarguard/.majnondev-backup` |
| `MAJNONDEV_DRY_RUN=1` | Same as `--dry-run` |
| `MAJNONDEV_NO_RESTART=1` | Skip the automatic panel restart |
| `NO_COLOR=1` | Disable colored output |

Example with a custom panel location:

```bash
PASARGUARD_DIR=/path/to/pasarguard sudo -E bash install.sh
```

## Features

- Dark and light mode with a theme toggle (Christmas decorations in both)
- Persian (Vazirmatn font) and English (Outfit font) language toggle
- Custom brand logo from a direct image link or a local image file (menu option 3), plus branding name/subtitle/color (menu option 4)
- Christmas decorations with transparent-background graphics and snowfall
- User status, traffic usage, remaining volume and expiry countdown
- Subscription link with copy button and QR code
- Config list with country flags, per-config copy and QR code, plus copy-all
- App download links per platform (Android, iOS, Windows, macOS, Linux, Apple TV, Android TV) with add-subscription buttons
- Announcement popup and support link from the panel settings
- Account details: last online, account creation date, admin username and traffic reset strategy

## Requirements

- A PasarGuard panel installation
- Root access on the server (`sudo`)
- `bash` and `base64` (pre-installed on most Linux distributions)
- `python3` or `perl` (only for applying a custom profile link or logo image)

---

-------------MajNoNDev-------------
