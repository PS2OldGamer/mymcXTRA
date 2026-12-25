# mymcXTRA — Modern PlayStation 2 Memory Card Suite

[![Total Downloads](https://shields.io/github/downloads/ps2oldgamer/mymcXTRA/latest/total?label=Latest%20Downloads&color=brightgreen)](https://github.com/ps2oldgamer/mymcXTRA/releases)


[![Latest Release](https://shields.io/badge/GitHub-mymcXTRA-181717?logo=github)](https://github.com/ps2oldgamer/mymcXTRA/releases/latest)
[![View on GitHub](https://shields.io/badge/GitHub-mymcXTRA-181717?logo=github)](https://github.com/ps2oldgamer/mymcXTRA)

> **Quick Links:** [Download Latest Release](https://github.com/ps2oldgamer/mymcXTRA/releases/latest) | [All Releases](https://github.com/ps2oldgamer/mymcXTRA/releases)

mymcXTRA is a modernized, standalone freeware utility (~50MB portable) built for managing PlayStation 2 memory card files, converting card formats, and previewing 3D save icons—with zero legacy Python or Visual C++ runtime dependencies.

Install version:

v1.4.1
https://www.virustotal.com/gui/file/2f1196da79f642f4d3d7ca34da5651ed37746d04c7f2a9d5b8563d1c57a60834
SHA-256: 2f1196da79f642f4d3d7ca34da5651ed37746d04c7f2a9d5b8563d1c57a60834

Portable versions:

v1.4.1
https://www.virustotal.com/gui/file/05d8d529fbcb1e596ecd3cdefef59e1803d8f06a34054dbb858af6d1059aff6e
SHA-256: 05d8d529fbcb1e596ecd3cdefef59e1803d8f06a34054dbb858af6d1059aff6e

v1.4.0
https://www.virustotal.com/gui/file/807f5a0f773b6471aaa564dd68748b9cc45c36cddf7167b5c95746a9482936bf
SHA-256: 807f5a0f773b6471aaa564dd68748b9cc45c36cddf7167b5c95746a9482936bf

v1.3.0
https://www.virustotal.com/gui/file/4e9a57253cd925dff24ea20e87cbe53e669dbc78ea8c0591e15fef3156557942
SHA-256: 4e9a57253cd925dff24ea20e87cbe53e669dbc78ea8c0591e15fef3156557942

Note: Because this utility is unsigned freeware, Windows SmartScreen may show a 'Windows protected your PC' prompt on first run—you can verify the SHA256 checksum above against the VirusTotal report. 

All necessary files are included and unpacked into a temporary folder when run. Some antivirus packages mark this as suspicious behaviour.

👉 **[Download the Latest Release Here](../../releases)**

![mymcXTRA Main Interface](mymcXTRA.png)

---

## ✨ Key Features

* **Universal Card Conversion:** Convert cleanly between **`.ps2`** (PCSX2), **`.mc2`** (MemCard PRO2), **`.mcd`** (SD2PSX), and **`.bin`** (OPL / raw dumps).
* **Blank Card Creation:** Generate formatted, empty memory cards for `.ps2`, `.mc2`, `.mcd`, and `.bin`.
* **Working `.max` & `.psu` Save Support:** Import and export individual game saves in EMS (`.psu`) and Action Replay MAX (`.max`) formats—including **fully working `.max` export**.
* **Deep Folder & File Inspection:** Double-click any save directory to view internal filenames, `icon.sys`, icon assets, and exact byte sizes, with right-click options to import, export, or delete individual files.
* **Real-Time 3D Icon Viewport:** Smooth multi-frame animated 3D save icons with alpha-blended textures, frontal depth lighting, and fluid mouse drag/orbit controls.
* **Thread-Safe & Portable:** Memory-buffered file handling prevents Windows file-lock errors in a single ~50MB executable.

![mymcXTRA Save Inspection & 3D Preview](mymcXTRA2.png)

![mymcXTRA FreeMcBoot Editor & File Manager](mymcXTRA3.png)

* **Built-In FreeMcBoot (FMCB) Menu Manager:** Edit `FREEMCB.CNF` menu slots and positions directly inside the app—inject `.elf` homebrew from your PC straight into `APPS` or link existing `.elf` files on the card with zero manual config editing.
* **Batch GameID Folder & Card Migration Manager:** Built for MemCard PRO2, sd2psXtd, and PSxMemCard Gen2 users—extract all memory card images out of nested GameID subfolders (removing empty folders automatically), batch-convert them between `.mc2`, `.mcd`, and `.bin`, and auto-sort GameID files back into matching GameID folders in one click.
* **Save Region Changer:** Convert game save regions directly within the utility.

---

## 🚀 Quick Start & Common Workflows

### 1. Migrate Cards Between MemCard PRO2, sd2psXtd & PSxMemCard Gen2
1. Open the **File Manager** tab and point it at your main folder containing GameID subfolders to pull all card images into one place and clean up empty folders.
2. Batch-convert the extracted card images between **`.mc2`**, **`.mcd`**, and **`.bin`**.
3. Switch to the **Auto-Sort / Folder Builder** tab to select your converted GameID files and automatically recreate matching GameID folders with each file sorted inside.

### 2. Configure a FreeMcBoot Card for MemCard PRO2 or sd2psXtd
1. Open an existing **8MB** FreeMcBoot memory card image (`.ps2`, `.mc2`, `.mcd`, or `.bin`). *(Keep FMCB boot images at 8MB for full compatibility.)*
2. Click the **FMCB Editor** button to assign OSD menu slots and inject `.elf` apps (such as **OPL-MMCE** or **wLaunchELF**) straight into `APPS`, or link existing `.elf` files on the card.
3. Export as `.mcd` to `MemoryCards/PS2/BOOT/BootCard.mcd` (**sd2psXtd**) or as `.mc2` to `PS2/MemoryCard1/MemoryCard1-1.mc2` (**MemCard PRO2**).

---

## 🎮 Supported Formats

* **`.ps2`** — Read, Write, Convert & Create Blank (PCSX2 / AetherSX2 / NetherSX2)
* **`.mc2`** — Read, Write, Convert & Create Blank (MemCard PRO2)
* **`.mcd`** — Read, Write, Convert & Create Blank (SD2PSX / emulators)
* **`.bin`** — Read, Write, Convert & Create Blank (OPL / raw dumps)
* **`.psu`** — Import & Export Single Saves (wLaunchELF / uLaunchELF)
* **`.max`** — Import & Export Single Saves (**Working `.max` export** for Action Replay MAX & GameFAQs archives)

---

## 💻 System Requirements

* **OS:** Windows 10 or Windows 11 (64-bit)
* **Graphics:** OpenGL 3.3 or higher

---

## 📜 Heritage, Credits & License

* **Original Format Decoder:** Ross Ridge (`mymc`)
* **Modern Engine, Multi-Format Layer & 3D Viewport:** M Wiggins AKA Wigs (`mymcXTRA` Developers)

Built from original, updated PD mymc files and clean-room modules with no GPL or copyleft dependencies. Released as **freeware for personal, non-commercial use**. You may redistribute the original, unmodified package free of charge; decompiling, modifying, or hosting behind paywalls/paid shorteners is prohibited. Provided "as is" without warranty. See `License.txt` for full terms.
