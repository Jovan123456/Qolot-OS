![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)
![Assembly](https://img.shields.io/badge/x86__64%20Assembly-6E4C13?style=for-the-badge&logo=assemblyscript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Make](https://img.shields.io/badge/Make-427819?style=for-the-badge&logo=gnu&logoColor=white)
![GRUB](https://img.shields.io/badge/GRUB-F00000?style=for-the-badge&logo=gnu&logoColor=white)
![Tested with QEMU](https://img.shields.io/badge/Tested%20with-QEMU-FF6600?style=for-the-badge&logo=qemu&logoColor=white)

# Qolot OS

**Qolot OS** is an independent 64-bit operating system built from scratch — its own kernel (**Vexillum**), its own filesystem, its own network stack, with no Linux, Windows or any other OS underneath.

Created by **Jovan Cabrilo** — Kompjuterski Centar Legion.

## Screenshots

<p align="center">
<img src="Qolot%20OS%20-%20Sign%20in.png" width="420"/>
<img src="Qolot%20OS%20-%20Desktop.png" width="420"/>
<img src="Qolot%20OS%20-%20Legionnaire%20AI.png" width="420"/>
<img src="Qolot%20OS%20-%20Paint.png" width="420"/>
</p>

## Features

- Own 64-bit kernel (**Vexillum**), written in C, booted via GRUB
- Own filesystem (**QolotFS**)
- Own TCP/IP network stack with TLS 1.3 (HTTPS)
- Graphical desktop with window manager, dock and 18 built-in themes
- Built-in apps: Terminal, Files, Notes, Mafia Browser, Paint, Task Manager, Settings
- **Legionnaire AI** — a fully local, rule-based assistant (no internet, no cloud, no API keys)
- **Q-Store** — signed app store
- USB (xHCI) support; supports systems with up to 512 GB of RAM
- Local user accounts with admin/privilege levels

## Download

Grab the latest release from the [Releases page](https://github.com/Jovan123456/Qolot-OS/releases).

## Installation

**Option 1 — Virtual machine (fastest, recommended for trying it out)**
1. Install [VirtualBox](https://www.virtualbox.org/) (free).
2. Create a new VM: type "Other/Unknown", 64-bit, at least 512 MB RAM.
3. In Storage settings, attach `qolot_os_demo.iso` as the optical drive and start the VM — the system boots straight in (live mode, nothing is saved after a restart).
4. Optional: to keep saved files/settings between boots, also attach `qolot64_disk_demo_3GB.vdi` as a SATA hard disk.

**Option 2 — Real USB drive (for real hardware)**
1. Extract `qolot_usb_demo_img.zip` to get `qolot_usb_demo.img`.
2. Open [Rufus](https://rufus.ie/), select "DD Image" mode, load the `.img` file, and write it to a USB drive (**this erases the drive**).
3. Boot your PC from that USB (boot menu key, usually F12/F2/Esc).

**Login:** `admin123` / `123`

## About this release — Demo edition

This public build is the **Demo edition**:
- Free 30-day trial window (soft limit — the system keeps working after expiry, it just shows a reminder to download the newest version)
- Binary-only release (no source code included)
- The `aibridge` module (optional outbound AI-bridge networking) is excluded from this build — the built-in Legionnaire AI assistant is fully local and unaffected

## License

Copyright (c) 2026 Kompjuterski Centar Legion — Jovan Cabrilo, CEO. All rights reserved.
See `LICENSE.txt` and `THIRD_PARTY.txt` included with each release for details.
