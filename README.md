# mymcXTRA — Modern PlayStation 2 Memory Card Suite

[![Total Downloads](https://shields.io/github/downloads/ps2oldgamer/mymcXTRA/latest/total?label=Latest%20Downloads&color=brightgreen)](https://github.com/ps2oldgamer/mymcXTRA/releases)


[![Latest Release](https://shields.io/badge/GitHub-mymcXTRA-181717?logo=github)](https://github.com/ps2oldgamer/mymcXTRA/releases/latest)
[![View on GitHub](https://shields.io/badge/GitHub-mymcXTRA-181717?logo=github)](https://github.com/ps2oldgamer/mymcXTRA)

> **Quick Links:** [Download Latest Release](https://github.com/ps2oldgamer/mymcXTRA/releases/latest) | [All Releases](https://github.com/ps2oldgamer/mymcXTRA/releases)

mymcXTRA is a standalone Windows GUI utility built for managing PlayStation 2 memory card files, converting card formats, and previewing 3D save icons — with zero legacy Python or Visual C++ runtime dependencies. PS2 memory card, hard drive, and FMCB management options. — Built to replace juggling half a dozen legacy CLI tools and broken Python dependencies.


Available as either a standard Windows installer or a zero-setup portable .exe.

v1.5.0 Portable Edition

https://www.virustotal.com/gui/file/bff43a2439fdb5cdedd39fc2dbe4290441c9f311cfc45a2d0cd37d5b29f29f12
SHA-256: bff43a2439fdb5cdedd39fc2dbe4290441c9f311cfc45a2d0cd37d5b29f29f12

v1.5.0 Installer

https://www.virustotal.com/gui/file/292b44d3f4a049f92509ee96fae5dc9ca048747c1c811468d277249edb454b26
SHA-256: 292b44d3f4a049f92509ee96fae5dc9ca048747c1c811468d277249edb454b26

v1.4.1 Portable Edition

https://www.virustotal.com/gui/file/b7b6fac09cca7e7d12a0bdccf75a646c06e4d102de795320a749b486c5a936eb
SHA-256: b7b6fac09cca7e7d12a0bdccf75a646c06e4d102de795320a749b486c5a936eb

v1.4.1 Installer

https://www.virustotal.com/gui/file/2f1196da79f642f4d3d7ca34da5651ed37746d04c7f2a9d5b8563d1c57a60834
SHA-256: 2f1196da79f642f4d3d7ca34da5651ed37746d04c7f2a9d5b8563d1c57a60834

👉 **[Download the Latest Release Here](../../releases)**

![mymcXTRA Main Interface](mymcXTRA.png)

---

## ✨ Key Features

* **Blank Card Creation:** Generate formatted, empty memory cards for `.ps2`, `.mc2`, `.mcd`, and `.bin`.
* **Working `.max` & `.psu` Save Support:** Import and export individual game saves in EMS (`.psu`) and Action Replay MAX (`.max`) formats—including **fully working `.max` export**.
* **Real-Time 3D Icon Viewport:** Smooth multi-frame animated 3D save icons with alpha-blended textures, frontal depth lighting, and fluid mouse drag/orbit controls.
* **Thread-Safe & Portable:** Memory-buffered file handling prevents Windows file-lock errors in a single ~50MB executable.
* **Full Format Conversion:** Convert seamlessly across all standard PS2 memory card image formats.
* **Modern Hardware Support:** Manage image files directly for MemCard PRO2 and SD2PSX.
* **Granular Save Editing:** Import, export, and delete individual files inside specific save folders—not just whole .psu/.max containers.
* **Region Conversion:** Convert saves across regions (e.g., PAL ↔ NTSC).
* **FMCB Image Customization:** Edit FreeMcBoot menus and inject .elf homebrew directly into FMCB card images.
* **PS2 HDD & OPL Access:** Browse and manage files on PS2 hard drives and OPL partitions.
* **Batch Folder Scanning:** List the contents of every memory card image in a directory at once.

---

If mymcXTRA saved you from juggling multiple PS2 tools, please consider leaving a ⭐ at the top of the repo. Because there are so many older mymc forks around, stars are the best way to help other PS2, PCSX2, and MemCard PRO2 users find this version.

---

![mymcXTRA Save Inspection & 3D Preview](mymcXTRA2.png)

![mymcXTRA FreeMcBoot Editor & File Manager](mymcXTRA3.png)

![mymcXTRA HDD Manager](mymcXTRA4.png)

![mymcXTRA OPL Folder Manager](mymcXTRA5.png)

* **Built-In FreeMcBoot (FMCB) Menu Manager:** Edit `FREEMCB.CNF` menu slots and positions directly inside the app—inject `.elf` homebrew from your PC straight into `APPS` or link existing `.elf` files on the card with zero manual config editing.
* **Batch GameID Folder & Card Migration Manager:** Built for MemCard PRO2, sd2psXtd, and PSxMemCard Gen2 users—extract all memory card images out of nested GameID subfolders (removing empty folders automatically), batch-convert them between `.mc2`, `.mcd`, and `.bin`, and auto-sort GameID files back into matching GameID folders in one click.
* **Save Region Changer:** Convert game save regions directly within the utility.
* **Built-In PS2 HDD Support:** Access PS2 formatted drives to import, export and delete game ISOs directly and manage the OPL partition e.g. add cover art or VMCs. [Experimental]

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

Built from original, updated PD mymc files and clean-room modules with no GPL or copyleft dependencies. Released as **freeware for personal, non-commercial use**. You may redistribute the original, unmodified package free of charge; decompiling, modifying, or hosting behind paywalls/paid shorteners is prohibited. Provided "as is" without warranty. See `License.txt` for full terms. Built with AI assistance.
