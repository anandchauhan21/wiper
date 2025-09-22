# USB Wipe Scripts

Python utilities for **safely and securely erasing USB drives** across Linux, Windows, and macOS.

⚠️ **WARNING**:  
These scripts can **irreversibly destroy data**.  
Double-check device paths/numbers before running. Always test on a spare USB first.

---

## Features
- Detects removable USB drives automatically (per OS).
- Built-in **confirmation prompts** to prevent accidents.
- Supports:
  - Quick format (fast, removes partitions/filesystem).
  - Full overwrite with zeros/random (slow but more secure).
  - OS-native secure erase commands (`blkdiscard`, `diskutil secureErase`, `diskpart clean all`, `cipher /w`).
- Cross-platform scripts:
  - `linux_usb_wipe.py`
  - `windows_usb_wipe.py`
  - `macos_usb_wipe.py`

---

## Requirements

### Linux
- Python 3
- Utilities: `lsblk`, `parted`, `mkfs.exfat`, `dd`, `blkdiscard` (optional)

### macOS
- Python 3
- `diskutil` (built into macOS)

### Windows
- Python 3
- Run as **Administrator**
- Uses built-in tools: `diskpart`, `cipher`, PowerShell

---

