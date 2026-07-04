# ThumbDay ⌨️

> [!WARNING]
> **Work In Progress (工事中)**
> This repository is currently under construction. Hardware design files (PCB schematics and 3D CAD files) are currently placeholders and will be updated soon.
> (現在、3D-CADデータおよび回路CADデータは準備中のため、仮ファイルを置いています。順次アップデート予定です。)

ThumbDay is a custom wireless split keyboard featuring a compact layout (36 keys + 2 rotary encoders), powered by the **Seeed Studio XIAO BLE** microcontroller and running **ZMK Firmware**.

This repository contains the complete package for building, configuring, and maintaining the keyboard, including hardware requirements, CAD directions, and firmware configurations.

---

## 📁 Repository Structure (フォルダ構成)

- [**`config/`**](file:///home/aoi3187/dev/keyboards/ThumbDay/config) & [**`boards/`**](file:///home/aoi3187/dev/keyboards/ThumbDay/boards): ZMK Firmware configurations.
  - The keymap template is defined in [**`boards/shields/thumbday/thumbday.keymap`**](file:///home/aoi3187/dev/keyboards/ThumbDay/boards/shields/thumbday/thumbday.keymap) (configured in standard QWERTY layout with JIS symbol support).
- [**`hardware/3d-cad/`**](file:///home/aoi3187/dev/keyboards/ThumbDay/hardware/3d-cad): 3D modeling files for cases, plates, and accessories.
- [**`hardware/pcb-cad/`**](file:///home/aoi3187/dev/keyboards/ThumbDay/hardware/pcb-cad): KiCad circuit schematic and PCB design files.
- [**`docs/`**](file:///home/aoi3187/dev/keyboards/ThumbDay/docs): Documentation, including the [**Build Guide (組み立て手順)**](file:///home/aoi3187/dev/keyboards/ThumbDay/docs/build-guide.md).
- [**`BOM.md`**](file:///home/aoi3187/dev/keyboards/ThumbDay/BOM.md): Bill of Materials (必要な部品表と購入先).

---

## 🛠️ Specifications (主な仕様)

- **Layout**: Split, column-staggered layout (36 keys + 2 rotary encoders).
- **Controller**: Seeed Studio XIAO BLE (nRF52840-based Bluetooth microcontroller).
- **Power Source**: Single AA (単3) or AAA (単4) battery per side, stepped up to 3.3V via a boost converter module.
- **Power Control**: On/off slide switch (no physical reset switch; bootloader is entered via shorting reset pads).
- **Firmware**: ZMK Firmware (wireless-first, BLE connection, battery level monitoring).
- **Switch Compatibility**:
  - Supports MX 5-pin switches.
  - Supports Kailh Choc V2 switches (except variants with 3 metal pins).
  - *Note: Sockets are hot-swappable.*
- **Footprint Options**: Dual-use footprints supporting either an EC11 rotary encoder OR a TRRS jack (TRRS operation is unofficial and not guaranteed).

---

## 🚀 How to Get Started (何からはじめるか)

1. Check the [**BOM.md**](file:///home/aoi3187/dev/keyboards/ThumbDay/BOM.md) to gather all the required components.
2. Design or order your PCB using files from [**`hardware/pcb-cad/`**](file:///home/aoi3187/dev/keyboards/ThumbDay/hardware/pcb-cad).
3. 3D-print your case using files from [**`hardware/3d-cad/`**](file:///home/aoi3187/dev/keyboards/ThumbDay/hardware/3d-cad).
4. Follow the [**Build Guide**](file:///home/aoi3187/dev/keyboards/ThumbDay/docs/build-guide.md) to assemble your keyboard.
5. Customize your keymap by editing [**`thumbday.keymap`**](file:///home/aoi3187/dev/keyboards/ThumbDay/boards/shields/thumbday/thumbday.keymap) and building it using ZMK.