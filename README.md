# ThumbDay ⌨️

ThumbDay is a custom split wireless keyboard featuring a 38-key layout, powered by the **Seeed Studio XIAO BLE** microcontroller and running **ZMK Firmware**.

This repository is a self-contained project package that includes everything needed to build, configure, and maintain the keyboard.

---

## 📁 Repository Structure (フォルダ構成)

- [**`config/`**](file:///home/aoi3187/dev/ThumbDay/config) & [**`boards/`**](file:///home/aoi3187/dev/ThumbDay/boards): ZMK Firmware configurations.
  - The keymap template is defined in [**`boards/shields/thumbday/thumbday.keymap`**](file:///home/aoi3187/dev/ThumbDay/boards/shields/thumbday/thumbday.keymap) (configured in standard QWERTY layout).
- [**`hardware/3d-cad/`**](file:///home/aoi3187/dev/ThumbDay/hardware/3d-cad): 3D modeling files for cases, plates, and accessories.
- [**`hardware/pcb-cad/`**](file:///home/aoi3187/dev/ThumbDay/hardware/pcb-cad): KiCad circuit schematic and PCB design files.
- [**`docs/`**](file:///home/aoi3187/dev/ThumbDay/docs): Documentation, including the [**Build Guide (組み立て手順)**](file:///home/aoi3187/dev/ThumbDay/docs/build-guide.md).
- [**`BOM.md`**](file:///home/aoi3187/dev/ThumbDay/BOM.md): Bill of Materials (必要な部品表と購入先).

---

## 🛠️ Specifications (主な仕様)

- **Layout**: Split, column-staggered layout (38 keys total).
- **Controller**: Seeed Studio XIAO BLE (nRF52840-based bluetooth microcontroller).
- **Firmware**: ZMK Firmware (wireless-first, BLE connection, battery level monitoring).
- **Switches**: MX / Choc hot-swap socket compatible.

---

## 🚀 How to Get Started (何からはじめるか)

1. Check the [**BOM.md**](file:///home/aoi3187/dev/ThumbDay/BOM.md) to gather all the required components.
2. Design or order your PCB using files from [**`hardware/pcb-cad/`**](file:///home/aoi3187/dev/ThumbDay/hardware/pcb-cad).
3. 3D-print your case using files from [**`hardware/3d-cad/`**](file:///home/aoi3187/dev/ThumbDay/hardware/3d-cad).
4. Follow the [**Build Guide**](file:///home/aoi3187/dev/ThumbDay/docs/build-guide.md) to assemble your keyboard.
5. Customize your keymap by editing [**`thumbday.keymap`**](file:///home/aoi3187/dev/ThumbDay/boards/shields/thumbday/thumbday.keymap) and building it using ZMK.