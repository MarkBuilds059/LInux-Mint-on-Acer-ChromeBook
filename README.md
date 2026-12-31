# Acer Chromebook 315 — Linux Mint Conversion

![Linux Mint](https://img.shields.io/badge/Linux_Mint-87CF3E?style=for-the-badge&logo=linuxmint&logoColor=white)
![Firmware](https://img.shields.io/badge/Firmware-MrChromebox-blue?style=for-the-badge)
![Desktop](https://img.shields.io/badge/Desktop-XFCE-2284F2?style=for-the-badge&logo=xfce&logoColor=white)
![Status](https://img.shields.io/badge/Status-Operational-success?style=for-the-badge)

complete replacement of ChromeOS with Linux Mint XFCE
on an Acer Chromebook 315.

---

## 📷 Hardware Preview

<img width="300" alt="IMG_2502" src="https://github.com/user-attachments/assets/4231d3f1-b65b-41c4-83b3-764c4e9a9747" />
<!-- Insert Chromebook photograph here -->

## 🖥️ Linux Mint Desktop

<<img width="300" alt="IMG_2501" src="https://github.com/user-attachments/assets/bb396950-98f8-4766-9739-5e44a0fee3df" />
!-- Insert Linux Mint desktop screenshot here -->

---

## 📋 Project Overview

The objective of this project was to convert a Chromebook
into a fully functional, general-purpose Linux laptop.

---

## ⚙️ Hardware Specifications

| Component | Specification |
|---|---|
| Manufacturer | Acer |
| Device | Chromebook 315 |
| Model | CB315-4H |
| Board Codename | MAGMA |
| Original Operating System | ChromeOS |
| Current Operating System | Linux Mint |
| Desktop Environment | XFCE |
| Custom Firmware | MrChromebox |
| Installation Media | 16GB USB Drive |
| USB Creation Software | Rufus |

---

## 🧰 Tools & Equipment

### Hardware

- Acer Chromebook 315 CB315-4H
- 16GB USB flash drive
- Precision screwdriver
- Jumper wire
- Chromebook charger
- Windows computer

### Software

- Linux Mint XFCE
- MrChromebox Firmware
- Rufus
- Linux Terminal

---

## 🚀 Project Objectives

- [x] Replace ChromeOS completely
- [x] Install custom firmware
- [x] Create bootable Linux installation media
- [x] Install Linux Mint XFCE
- [x] Establish a functional Linux desktop
- [x] Verify hardware compatibility
- [x] Test battery-powered operation
- [ ] Resolve battery-only startup issue

---
# 🛠️ Complete Installation Guide

This guide documents the process of replacing ChromeOS
with Linux Mint XFCE on an Acer Chromebook 315 CB315-4H
using MrChromebox UEFI Full ROM firmware.

> [!WARNING]
> This process permanently replaces the original firmware
> and erases existing operating system data.
>
> Incorrect firmware installation can render your
> Chromebook unbootable.
>
> Only perform this conversion on a personally owned,
> unmanaged device. Back up all important files first.

---

## Step 1 — Required Equipment

### Hardware

- Acer Chromebook 315 CB315-4H
- 16GB USB flash drive
- Separate USB drive for firmware backup
- Windows computer
- Precision Phillips screwdriver
- Plastic opening tool
- Jumper wire
- Chromebook charger
- Internet connection

### Software & Documentation

| Resource | Link |
|---|---|
| Linux Mint XFCE | [Download](https://linuxmint.com/download.php) |
| Rufus | [Download](https://rufus.ie/) |
| MrChromebox | [Website](https://mrchromebox.tech/) |
| Firmware Utility | [Documentation](https://docs.mrchromebox.tech/docs/fwscript.html) |
| Supported Devices | [Compatibility List](https://docs.mrchromebox.tech/docs/supported-devices.html) |
| Developer Mode | [Instructions](https://docs.mrchromebox.tech/docs/boot-modes/developer.html) |
| Firmware Write Protection | [Documentation](https://docs.mrchromebox.tech/docs/firmware/wp/disabling.html) |
| MAGMA Jumper Location | [Reference Photo](https://docs.mrchromebox.tech/images/wp/magma_wp_jumper.jpg) |
| Firmware Installation | [Instructions](https://docs.mrchromebox.tech/docs/firmware/flashing-firmware.html) |
| UEFI Boot Menu | [Documentation](https://docs.mrchromebox.tech/docs/firmware/booting.html) |
| Linux Mint Installation | [Official Guide](https://linuxmint-installation-guide.readthedocs.io/en/latest/) |
| Firmware Recovery | [Recovery Guide](https://docs.mrchromebox.tech/docs/reverting/) |

---

## Step 2 — Verify Chromebook Compatibility

Before modifying any hardware, verify the exact Chromebook
model and motherboard codename.

### This Project's Configuration

| Property | Value |
|---|---|
| Manufacturer | Acer |
| Model | CB315-4H |
| Board Codename | MAGMA |
| Security Chip | CR50 |
| Hardware WP Method | Jumper |
| UEFI Full ROM Support | Yes |
| Target Operating System | Linux Mint XFCE |

Open Chrome and navigate to:

```text
chrome://system
```

Locate the hardware identification information (`HWID`)
and compare it with the supported devices list.

[Check Supported Devices](https://docs.mrchromebox.tech/docs/supported-devices.html)

> [!IMPORTANT]
> Different Acer Chromebook 315 models can have completely
> different motherboards. Do not rely on the product name alone.

---

## Step 3 — Create the Bootable Linux Mint USB

This step is performed on a separate Windows computer.

### Download Linux Mint

1. Visit https://linuxmint.com/download.php
2. Select the XFCE edition.
3. Choose a download mirror.
4. Download the 64-bit ISO file.
5. Verify the downloaded ISO.

### Verify the ISO Using PowerShell

Open PowerShell and navigate to your Downloads folder.

```powershell
Set-Location "$HOME\Downloads"
```

Calculate the SHA256 checksum.

```powershell
Get-FileHash -Path .\linuxmint*.iso -Algorithm SHA256
```

Compare the resulting checksum with the SHA256 value
published by Linux Mint for your exact ISO.

[Official ISO Verification Guide](https://linuxmint-installation-guide.readthedocs.io/en/latest/verify.html)

### Create the USB Using Rufus

1. Download Rufus from https://rufus.ie/
2. Insert the 16GB USB drive.
3. Launch Rufus.
4. Select the correct USB device.
5. Click SELECT.
6. Locate the downloaded Linux Mint ISO.
7. Leave the automatically selected settings at their defaults.
8. Click START.
9. Confirm that the selected USB drive can be erased.
10. Wait until Rufus displays READY.
11. Safely eject the USB drive.

Keep this USB drive separate from your firmware backup.

---

## Step 4 — Enable Developer Mode

> [!WARNING]
> Enabling Developer Mode erases locally stored user data.

1. Completely shut down the Chromebook.
2. Hold the following keys:

```text
ESC + REFRESH + POWER
```

3. Wait for the ChromeOS recovery screen.
4. Press:

```text
CTRL + D
```

5. Confirm enabling Developer Mode using the on-screen prompt.
6. Allow the Chromebook to reset and restart.
7. Wait for the Developer Mode warning screen.
8. Press `CTRL + D` to continue booting.
9. Connect to Wi-Fi during ChromeOS setup.

[Developer Mode Documentation](https://docs.mrchromebox.tech/docs/boot-modes/developer.html)

---

## Step 5 — Access the Motherboard

1. Completely shut down the Chromebook.
2. Disconnect the charger.
3. Remove all connected USB devices.
4. Place the Chromebook upside down on a clean,
   nonconductive work surface.
5. Remove the bottom cover screws.
6. Carefully release the plastic clips using a plastic
   opening tool.
7. Lift the bottom cover.
8. Locate and disconnect the internal battery connector.

Avoid damaging the battery, ribbon cables, and motherboard
components.

### Motherboard Overview

<!-- Insert original motherboard photograph here -->

---

## Step 6 — Firmware Write Protection

The MAGMA motherboard uses a hardware write-protection
jumper that must be addressed before installing UEFI
Full ROM firmware.

### Official Jumper Reference

![MAGMA Write Protection Jumper](https://docs.mrchromebox.tech/images/wp/magma_wp_jumper.jpg)

[View Full Resolution Reference](https://docs.mrchromebox.tech/images/wp/magma_wp_jumper.jpg)

### Jumper Procedure

1. Confirm that the charger and internal battery are
   disconnected.
2. Compare the physical motherboard with the official
   MAGMA reference photograph.
3. Identify the two designated write-protection contacts.
4. Temporarily bridge the designated contacts using
   an appropriate jumper.
5. Ensure the jumper cannot contact any surrounding
   components or move during reassembly.
6. Reconnect the internal battery.
7. Reassemble the Chromebook before powering it on.

Do not use an AI-generated motherboard photograph to
identify electrical contacts.

> [!CAUTION]
> Connecting incorrect motherboard contacts can permanently
> damage the device. Stop if the motherboard layout does
> not match the reference photograph.

[Official Write Protection Instructions](https://docs.mrchromebox.tech/docs/firmware/wp/disabling.html)

---

## Step 7 — Open the ChromeOS Developer Terminal

1. Connect the charger.
2. Turn on the Chromebook.
3. Press `CTRL + D` at the Developer Mode screen.
4. Wait for the ChromeOS login screen.
5. Press:

```text
CTRL + ALT + F2
```

On most Chromebook keyboards, F2 is the forward-arrow
key on the top row.

At the login prompt, enter:

```text
chronos
```

Press Enter.

No password is normally required.

You should now have access to the VT2 developer terminal.

> [!NOTE]
> Modern ChromeOS versions require the firmware utility
> to be run from VT2 instead of the Crosh or Linux
> development environment terminal.

---

## Step 8 — Verify Write Protection Status

Run the following command:

```bash
crossystem wpsw_cur
```

### Expected Output

```text
0
```

| Output | Meaning |
|---|---|
| 0 | Hardware write protection is disabled |
| 1 | Hardware write protection is enabled |

Additional security chip information can be viewed with:

```bash
sudo gsctool -a -w
```

If hardware write protection is still enabled, stop and
verify the hardware configuration before proceeding.

The MrChromebox Firmware Utility handles the necessary
software write-protection configuration during flashing.

---

## Step 9 — Download the MrChromebox Firmware Utility

Ensure the Chromebook has an active internet connection.

Run the following command from the VT2 terminal:

```bash
cd; curl -LOf https://mrchromebox.tech/firmware-util.sh && sudo bash firmware-util.sh
```

### Command Explanation

| Command | Purpose |
|---|---|
| `cd` | Navigate to the home directory |
| `curl` | Download the firmware utility |
| `-L` | Follow redirects |
| `-O` | Preserve the original filename |
| `-f` | Fail on HTTP errors |
| `sudo` | Run with administrative privileges |
| `bash` | Execute the downloaded script |

The MrChromebox Firmware Utility menu should appear.

Verify the displayed board name, firmware type, and
write-protection status.

[Official Firmware Utility Documentation](https://docs.mrchromebox.tech/docs/fwscript.html)

---

## Step 10 — Install UEFI Full ROM Firmware

> [!WARNING]
> Keep the Chromebook connected to reliable external
> power throughout the entire flashing process.

1. Locate the option labeled:

```text
Install/Update UEFI Full ROM Firmware
```

2. Select the corresponding menu option.
3. Confirm that the detected device is correct.
4. Read all displayed warnings.
5. Connect the separate firmware backup USB drive.
6. Accept the option to back up the original firmware.
7. Select the correct backup device.
8. Wait for the backup to finish.
9. Confirm the firmware installation.
10. Allow the utility to download, write, and verify
    the firmware.
11. Wait for the successful installation message.
12. Select the shutdown option from the utility menu.

### Important Firmware Backup

Keep multiple copies of the original firmware backup.

Recommended storage locations:

- Separate USB drive
- Personal computer
- Private cloud storage

Do not upload the original firmware backup to a public
GitHub repository because it may contain device-specific
identifiers.

> [!CAUTION]
> If flashing fails, do not shut down or restart the
> Chromebook. Follow the firmware utility's recovery
> instructions while the system is still running.

[Official Firmware Flashing Guide](https://docs.mrchromebox.tech/docs/firmware/flashing-firmware.html)

---

## Step 11 — Remove the Temporary Jumper

After confirming the firmware installation succeeded:

1. Completely power off the Chromebook.
2. Disconnect external power.
3. Remove the bottom cover.
4. Disconnect the internal battery.
5. Remove the temporary jumper wire.
6. Inspect the motherboard for loose conductive material.
7. Reconnect the battery securely.
8. Reinstall the bottom cover and screws.

Removing the hardware jumper does not necessarily
re-enable all software firmware protections.

---

## Step 12 — Boot From the Linux Mint USB

1. Insert the prepared Linux Mint USB drive.
2. Connect the charger.
3. Power on the Chromebook.
4. Allow up to a minute for the initial firmware boot.
5. Press `ESC` when the MrChromebox boot screen appears.
6. Select Boot Menu.
7. Select the USB flash drive.
8. Select Start Linux Mint.
9. Wait for the live desktop to load.

### Live Environment Testing

Before installing, test the following:

- Keyboard
- Trackpad
- Wi-Fi
- Display
- Audio
- USB ports
- Battery detection

[UEFI Boot Documentation](https://docs.mrchromebox.tech/docs/firmware/booting.html)

---

## Step 13 — Install Linux Mint XFCE

1. Double-click Install Linux Mint.
2. Select your preferred language.
3. Select your keyboard layout.
4. Connect to Wi-Fi if available.
5. Select multimedia codecs if desired and offered.
6. Select the automated installation or
   Erase disk and install Linux Mint option.
7. Carefully identify the Chromebook's internal storage.
8. Confirm the selected disk can be erased.
9. Select your time zone.
10. Create a username and password.
11. Begin installation.
12. Wait for installation to complete.
13. Restart the computer.
14. Remove the USB drive when prompted.
15. Press Enter if prompted.

Linux Mint should now boot directly from internal storage.

> [!WARNING]
> Selecting an entire-disk installation permanently
> deletes existing partitions on the selected drive.

[Official Linux Mint Installation Guide](https://linuxmint-installation-guide.readthedocs.io/en/latest/install.html)

---

# 🐧 Post-Installation Configuration

## Step 14 — Update Linux Mint

Open the terminal using:

```text
CTRL + ALT + T
```

Refresh the package repositories.

```bash
sudo apt update
```

Install available package upgrades.

```bash
sudo apt upgrade
```

Restart after updates are complete.

```bash
sudo reboot
```

---

## Step 15 — Install Useful System Utilities

The following packages are optional but useful for
hardware diagnostics and development.

```bash
sudo apt install curl wget git htop inxi lm-sensors pciutils usbutils upower
```

| Package | Purpose |
|---|---|
| curl | File transfers |
| wget | Downloading files |
| git | Version control |
| htop | Resource monitoring |
| inxi | System information |
| lm-sensors | Temperature monitoring |
| pciutils | PCI hardware information |
| usbutils | USB hardware information |
| upower | Battery and power information |

---

## Step 16 — Verify System Information

### Complete System Overview

```bash
inxi -Fz
```

### Operating System

```bash
cat /etc/os-release
```

### Kernel Version

```bash
uname -r
```

### Processor

```bash
lscpu
```

### RAM

```bash
free -h
```

### Storage

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
```

### Available Disk Space

```bash
df -h
```

### Graphics Hardware

```bash
inxi -G
```

### Audio Hardware

```bash
inxi -A
```

### Network Hardware

```bash
inxi -N
```

### USB Devices

```bash
lsusb
```

### PCI Devices

```bash
lspci
```

### Temperature Sensors

```bash
sensors
```

### Resource Monitoring

```bash
htop
```

Press F10 to exit htop.

---

## Step 17 — Battery Diagnostics

Display available power devices.

```bash
upower -e
```

Display detailed power information.

```bash
upower -d
```

Display battery-specific information.

```bash
upower -i "$(upower -e | grep -m1 battery)"
```

Check available power supply devices.

```bash
ls /sys/class/power_supply/
```

Check battery capacity.

```bash
cat /sys/class/power_supply/BAT*/capacity
```

Check charging status.

```bash
cat /sys/class/power_supply/BAT*/status
```

Check current boot warnings and errors.

```bash
journalctl -b -p warning
```

These commands help document battery behavior while
Linux is running. They cannot independently diagnose
a failure that occurs before the firmware starts.

---

## Step 18 — Performance Testing

### Measure Boot Time

```bash
systemd-analyze
```

### Identify Slow Startup Services

```bash
systemd-analyze blame
```

### Check Memory Usage

```bash
free -h
```

### Check System Load

```bash
uptime
```

### Record Desktop Performance

| Test | Result |
|---|---|
| Boot Time | Pending |
| Idle RAM Usage | Pending |
| Available Storage | Pending |
| Battery Runtime | Pending |
| Idle CPU Temperature | Pending |

---

# 🔧 Common Problems & Solutions

| Problem | Recommended Action |
|---|---|
| Firmware utility cannot download | Verify internet connection and system date |
| sudo unavailable | Confirm you are using VT2 |
| Write protection enabled | Verify board-specific documentation |
| Firmware flashing error | Do not restart; follow recovery instructions |
| Black screen after flashing | Allow time for initial firmware startup |
| USB drive missing | Reinsert the USB drive or try another port |
| UEFI shell appears | Enter the firmware boot menu |
| Linux installer cannot find storage | Check storage detection using lsblk |
| No audio | Check audio devices and Chromebook Linux compatibility |
| Wi-Fi unavailable | Check network hardware and Driver Manager |
| Battery not detected | Inspect battery information using upower |
| Requires charger to boot | Investigate firmware and hardware power initialization |

---

# ⚠️ Known Issue — Battery Startup

My converted Chromebook currently requires external
power to initiate startup.

After Linux Mint finishes booting, the charger can be
disconnected and the laptop continues operating normally
using the internal battery.

### Current Workaround

1. Connect the charger.
2. Turn on the Chromebook.
3. Wait for Linux Mint to load.
4. Disconnect the charger.
5. Continue using the laptop on battery power.

### Current Status

| Function | Result |
|---|---|
| Startup with charger | ✅ Working |
| Startup without charger | ❌ Not working |
| Battery-powered operation | ✅ Working |
| Disconnect charger after startup | ✅ Working |

The underlying cause is currently unconfirmed.

---

# 🆘 Recovery Resources

If something goes wrong, consult the appropriate
recovery documentation before attempting additional
firmware modifications.

- [MrChromebox Recovery Documentation](https://docs.mrchromebox.tech/docs/reverting/)
- [MrChromebox Firmware Utility](https://docs.mrchromebox.tech/docs/fwscript.html)
- [MrChromebox Supported Devices](https://docs.mrchromebox.tech/docs/supported-devices.html)
- [Linux Mint Forums](https://forums.linuxmint.com/)
- [Chrultrabook Community](https://forum.chrultrabook.com/)

Restoring ChromeOS after a Full ROM conversion generally
requires restoring compatible stock firmware before using
ChromeOS recovery media.

---

# 📚 Additional Resources

- [Linux Mint](https://linuxmint.com/)
- [Linux Mint Documentation](https://linuxmint-installation-guide.readthedocs.io/)
- [Rufus](https://rufus.ie/)
- [MrChromebox](https://mrchromebox.tech/)
- [MrChromebox Documentation](https://docs.mrchromebox.tech/)
- [XFCE](https://xfce.org/)
- [Coreboot](https://www.coreboot.org/)
- [ChromiumOS](https://www.chromium.org/chromium-os/)

---

# 👤 Author

[MarkBuilds059](https://github.com/MarkBuilds059)


# 🔍 Hardware Compatibility

| Component | Status |
|---|---|
| Display | ✅ Working |
| Keyboard | ✅ Working |
| Trackpad | ✅ Working |
| Wi-Fi | ✅ Working |
| Audio | ✅ Working |
| USB Ports | ✅ Working |
| Internal Storage | ✅ Working |
| Battery Operation | ✅ Working |
| Startup With Charger | ✅ Working |
| Startup Without Charger | ❌ Known Issue |

The laptop is functional for normal battery-powered use
after startup.

---

# ⚠️ Known Issues

## Battery-Only Startup Failure

### Description

The Chromebook currently requires an external power
connection to initiate startup.

Once Linux Mint has booted, the charger can be disconnected
and the laptop continues operating normally using its
internal battery.

### Current Behavior

| Condition | Result |
|---|---|
| Power on without charger | ❌ Does not boot |
| Power on with charger | ✅ Boots successfully |
| Disconnect charger after boot | ✅ Continues running |
| Normal battery-powered use | ✅ Working |
| Cold boot using battery only | ❌ Does not boot |

### Temporary Workaround

1. Connect the Chromebook charger.
2. Press the power button.
3. Allow Linux Mint to boot.
4. Disconnect the charger.
5. Continue using the laptop on battery power.

### Potential Areas for Investigation

- Embedded Controller (EC) behavior
- Firmware power initialization
- Battery connection
- Motherboard power management
- Battery detection during startup

The exact cause has not yet been confirmed.

**Issue Status:** Open

---

# 🔧 Troubleshooting & Development Challenges

## Firmware Write Protection

One of the major challenges involved understanding the
Chromebook's hardware and firmware write protection
mechanisms.

This required researching motherboard identification,
firmware compatibility, and hardware configuration.

## Custom Firmware Compatibility

Installing a conventional Linux operating system required
a compatible firmware environment capable of supporting
the installation media and internal storage.

## Operating System Replacement

The original ChromeOS installation was completely replaced
with Linux Mint XFCE, allowing the Chromebook to operate
as a standalone Linux laptop.

## Power Management

The remaining challenge is identifying why the device
requires external power during startup despite functioning
normally on battery power after booting.

---

# 📊 Before & After

| Feature | Before | After |
|---|---|---|
| Operating System | ChromeOS | Linux Mint XFCE |
| Firmware | Stock Chromebook | MrChromebox |
| Desktop Environment | ChromeOS | XFCE |
| Package Management | ChromeOS Environment | APT |
| Primary OS | ChromeOS | Native Linux Mint |
| System Customization | ChromeOS Settings | Linux Desktop Configuration |
| Battery Startup | Original configuration | External power required |

---

# 🧠 Skills Developed

- Computer disassembly and reassembly
- Motherboard component identification
- Firmware configuration
- Hardware troubleshooting
- Operating system installation
- Bootable USB creation
- Linux terminal navigation
- Storage management
- Hardware compatibility testing
- Power management diagnostics
- Technical documentation

---

# 📈 Future Improvements

- [ ] Resolve battery-only startup issue
- [ ] Document complete system specifications
- [ ] Record boot times
- [ ] Benchmark CPU performance
- [ ] Measure idle RAM usage
- [ ] Measure battery life
- [ ] Test suspend and resume functionality
- [ ] Document firmware version
- [ ] Add additional motherboard photographs
- [ ] Add Linux desktop screenshots

---

# 📚 Resources

| Resource | Link |
|---|---|
| Linux Mint | [Official Website](https://linuxmint.com/) |
| Linux Mint Installation Guide | [Documentation](https://linuxmint-installation-guide.readthedocs.io/) |
| MrChromebox | [Official Website](https://mrchromebox.tech/) |
| MrChromebox Documentation | [Documentation](https://docs.mrchromebox.tech/) |
| Rufus | [Official Website](https://rufus.ie/) |
| XFCE | [Official Website](https://xfce.org/) |
| Chromebook Linux Community | [Chrultrabook](https://chrultrabook.com/) |

---

# ⚠️ Disclaimer

This repository documents a personal hardware and software
conversion project performed on an Acer Chromebook 315.

Firmware modifications and operating system replacement
can result in data loss or permanent hardware damage.

Compatibility varies between Chromebook models. Always
verify device-specific documentation and back up important
files before attempting modifications.

This documentation reflects my individual project experience.

---

## 👤 Author

[MarkBuilds059](https://github.com/MarkBuilds059)
