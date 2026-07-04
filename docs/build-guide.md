# Build Guide (組み立てガイド)

This document describes how to assemble the **ThumbDay** keyboard.

## Prerequisites (組み立てに必要な工具)
- Soldering iron (ハンダゴテ) & Solder (ハンダ)
- Tweezers (ピンセット)
- Flush cutter (ニッパー)
- Multimeter (テスター) (for debugging)

---

## Assembly Steps (組み立て手順)

### 1. Diodes (ダイオードのハンダ付け)
- Pay close attention to the **polarity** (direction) of the diodes.
- The black line on the diode must match the line/mark on the PCB footprint (usually marked with a line or square pad).

### 2. Hotswap Sockets (ソケットのハンダ付け)
- Apply solder to one pad first.
- Slide the socket into place while heating the solder.
- Solder the other side.
- Make sure the socket lies completely flat against the PCB.

### 3. Reset Button & TRRS Jack (リセットスイッチとジャックのハンダ付け)
- Solder the tactile switch (reset button) on each half.
- Solder the TRRS/TRS jack (if using a cable connection between halves; note that for wireless-only setups, this is optional).

### 4. Controller Board (XIAO BLE) (コントローラーの取り付け)
- Prepare the MCU headers or use spring pins (Conthrough) for hotswappable controllers.
- Ensure the controller is oriented correctly according to the PCB marking.
- **Wireless Setup**: Solder the slide switch for power (battery ON/OFF).
- **Battery**: Connect the Li-Po battery to the battery pads on the XIAO BLE. Pay extreme attention to the **positive (+)** and **negative (-)** terminals to avoid short circuiting or fire.

### 5. Switches & Keycaps (スイッチ・キーキャップの装着)
- Snap switches into the switch plate first, then insert them into the hot-swap sockets on the PCB.
- Verify that no switch pins are bent before pushing them into the sockets.
- Mount the keycaps.

---

## Firmware Flashing (ファームウェアの書き込み)

1. Connect the left half (Central) to your computer using a USB cable.
2. Double-tap the reset button to enter bootloader mode (it should appear as a USB mass storage drive).
3. Drag and drop the left side firmware `.uf2` file into the drive.
4. Repeat the same steps for the right half (Peripheral) using the right side `.uf2` file.
