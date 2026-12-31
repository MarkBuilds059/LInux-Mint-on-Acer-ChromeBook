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

# 🛠️ Conversion Process

## Phase 1 — Device Identification

Before beginning the conversion, the Chromebook model
and motherboard codename were identified to determine
firmware compatibility.

### Device Information

- Model: Acer CB315-4H
- Board: MAGMA

Identifying the correct motherboard is important because
different Chromebook models can require different firmware
and hardware procedures.

---

## Phase 2 — Hardware Preparation

The Chromebook was disassembled to access the motherboard
and investigate firmware write protection.

This phase involved:

- Removing the bottom cover
- Identifying motherboard components
- Investigating hardware write protection
- Performing the required hardware modification
- Inspecting motherboard connections
- Reassembling the device

### Motherboard

<<img width="300" alt="Clean green motherboard, annotations removed (1)" src="https://github.com/user-attachments/assets/19b722bc-139a-4282-b609-15ade7c6c7f6" />
!-- Insert motherboard photograph here -->

### Hardware Modification   

<img width="300" alt="ChatGPT Image Dec 31, 2026, 02_13_30 PM" src="https://github.com/user-attachments/assets/13e6941a-6287-4761-9b0e-9b789d864f08" />
<!-- Insert hardware modification photograph here -->
Take some wire and strip both ends. Then put each end in one of those holes that are circled in red in the photo above to connect them. Then Secure it with electrical tape cause if the wires fall out or lose connection it wont work.

Hardware modification procedures vary between Chromebook
models. Incorrect connections can permanently damage
the motherboard.

---

## Phase 3 — Custom Firmware

MrChromebox firmware was installed to support booting
and installing a conventional Linux operating system.

### Firmware Objectives

- Enable alternative operating system installation
- Support bootable USB installation media
- Provide a compatible boot environment for Linux Mint

### Firmware Resources

- [MrChromebox Website](https://mrchromebox.tech/)
- [MrChromebox Documentation](https://docs.mrchromebox.tech/)

---

## Phase 4 — Creating Bootable Installation Media

A 16GB USB flash drive was used to create the Linux Mint
installation media.

### Software Used

| Software | Purpose |
|---|---|
| Linux Mint XFCE ISO | Operating system installation |
| Rufus | Bootable USB creation |

### Procedure

1. Download the Linux Mint XFCE ISO.
2. Download and open Rufus on a Windows computer.
3. Insert the 16GB USB flash drive.
4. Select the correct USB device.
5. Select the downloaded Linux Mint ISO.
6. Start the USB creation process.
7. Wait for Rufus to complete.
8. Safely eject the USB drive.

Creating bootable installation media erases existing
data on the selected USB drive.

### Downloads

- [Linux Mint](https://linuxmint.com/download.php)
- [Rufus](https://rufus.ie/)

---

## Phase 5 — Linux Mint Installation

After installing the custom firmware and preparing
the bootable USB drive, Linux Mint XFCE was installed
onto the Chromebook's internal storage.

### Installation Summary

1. Connected the bootable USB drive.
2. Started the Chromebook using external power.
3. Booted into the Linux Mint live environment.
4. Started the Linux Mint installer.
5. Selected the internal storage for installation.
6. Replaced ChromeOS with Linux Mint.
7. Completed the installation.
8. Removed the installation media.
9. Booted into the installed Linux Mint desktop.

### Installation Result

| Item | Result |
|---|---|
| ChromeOS Removal | ✅ Successful |
| Custom Firmware | ✅ Successful |
| USB Boot | ✅ Successful |
| Linux Mint Installation | ✅ Successful |
| Desktop Environment | ✅ Operational |
| Internal Storage Boot | ✅ Successful |

---

## Phase 6 — Post-Installation Configuration

After installation, the operating system and hardware
were tested for functionality.

### Useful System Information Commands

Check operating system information:

```bash
cat /etc/os-release
```

Check kernel version:

```bash
uname -r
```

Check processor information:

```bash
lscpu
```

Check available memory:

```bash
free -h
```

Check storage devices:

```bash
lsblk
```

Check connected USB devices:

```bash
lsusb
```

Check battery information:

```bash
upower -d
```

---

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
