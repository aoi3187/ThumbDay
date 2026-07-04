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
- This board uses **SMD Chip type (チップタイプ) diodes** (SOD-123 package).
- Pay close attention to the **polarity** (direction) of the diodes. The bar/line printed on the diode body must align with the line/mark on the PCB silkscreen.
- Solder one pad first, place the diode with tweezers, heat the joint to secure it, then solder the other pad.

### 2. Hotswap Sockets (ソケットのハンダ付け)
- Apply solder to one pad first.
- Slide the socket into place while heating the solder.
- Solder the other side.
- Make sure the socket lies completely flat against the PCB.

### 3. Rotary Encoder or Optional TRRS Jack (エンコーダーのハンダ付け)
- Solder the EC11-compatible rotary encoder on the thumb cluster of each half.
- *Alternative*: The PCB footprint can physically fit a TRRS jack instead of the encoder, but note that TRRS operation is not officially guaranteed or supported in this revision.

### 4. Controller Board (XIAO BLE) & Slide Switch (コントローラーとスイッチの取り付け)
- Solder pin headers to the PCB, then mount the Seeed Studio XIAO BLE.
- Ensure the controller is oriented correctly according to the PCB marking (USB port pointing outwards).
- Solder the slide switch for power (battery ON/OFF).

### 5. 3.3V Boost Module & Battery Box (昇圧モジュールと電池ボックスの接続)
- Solder the **3.3V Boost Converter Module** to the PCB or wire it between the battery box and the controller.
- Connect the red (+) and black (-) leads from the AA/AAA battery box to the input of the 3.3V boost module.
- Connect the boosted 3.3V output to the battery pads on the PCB or the XIAO BLE.
- **WARNING**: Ensure correct polarity (positive/negative) at every stage to avoid damaging the controller or boost module.
- Secure the battery box and boost module inside or under the case.

### 6. Inter-board Connection (分割基板の接続)
- **Solder Headers**: Solder the 6-pin PH headers (`B6B-PH-K-S`) onto both the main PCB and the thumb cluster PCB.
- **Assemble Cable**: Cut 6 wires (AWG24) to length (about 10-15cm), strip the ends, crimp the PH contacts (`SPH-002T-P0.5L`) onto the wires, and insert them into the `PHR-6` housings on both ends.
  * *Tip*: Using different colored wires helps prevent cross-wiring.
- **Connect**: Connect the two sub-boards using the assembled cable. Ensure the pin order matches exactly (Pin 1 to Pin 1, Pin 2 to Pin 2, etc.) to prevent electrical short circuits.

### 7. Switches & Keycaps (スイッチ・キーキャップの装着)
- Snap switches into the switch plate first, then insert them into the hot-swap sockets on the PCB.
- Verify that no switch pins are bent before pushing them into the sockets.
- Mount the keycaps.

---

## Firmware Flashing (ファームウェアの書き込み)

Because this board does not feature a dedicated physical reset switch, use the following method to enter bootloader mode:

1. Connect the left half (Central) to your computer using a USB cable.
2. **Enter Bootloader**: Press the tiny reset switch on the Seeed Studio XIAO BLE board twice quickly. (Alternatively, you can short the reset pads (`RST` and `GND`) twice quickly using tweezers.)
3. The board should now appear as a USB mass storage drive on your computer.
4. Drag and drop the left side firmware `.uf2` file into the drive.
5. Repeat the same steps for the right half (Peripheral) using the right side `.uf2` file.
