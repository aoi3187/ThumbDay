# Bill of Materials (部品表)

Below is the list of components required to build the **ThumbDay** keyboard.

## Main Components (主要パーツ)

| Component | Qty (数量) | Notes (備考) | Link / Reference |
| :--- | :---: | :--- | :--- |
| **PCB (基板)** | 1 set | Left & Right halves | Ordered via JLCPCB, PCBWay, etc. |
| **Switch Plate (プレート)** | 1 set | Optional but recommended | 3D printed or FR4 plate |
| **Controller (XIAO BLE)** | 2 | Seeed Studio XIAO BLE (nRF52840) | [[117341] Seeed XIAO BLE nRF52840](https://akizukidenshi.com/catalog/g/g117341/) |
| **3.3V Boost Module** | 2 | Steps up battery voltage to 3.3V (1 per side) | [[116116] XCL103使用3.3V出力昇圧コンバーター](https://akizukidenshi.com/catalog/g/g116116/) |
| **Battery Holder (単3/単4)** | 2 | AA or AAA battery box with pins/leads (1 per side) | [[100308] 電池ボックス 単3×1本](https://akizukidenshi.com/catalog/g/g100308/) or [[102670] 電池ボックス 単4×1本](https://akizukidenshi.com/catalog/g/g102670/) |
| **AA or AAA Battery (乾電池)** | 2 | Single AA (単3) or AAA (単4) alkaline or NiMH battery per side | Local purchase |
| **Rotary Encoder (EC11)** | 2 | EC11 compatible rotary encoder (1 per side)<br>*Note: Footprint can physically fit a TRRS jack instead, but TRRS operation is not officially guaranteed.* | Mounted on thumb clusters |
| **MX/Choc Switches** | 36 | MX 5-pin or Choc V2 switches.<br>**WARNING**: Choc switches with 3 metal pins are NOT compatible. | Select linear/tactile/clicky |
| **Hotswap Sockets** | 36 | MX or Choc hot-swap sockets | Match the switch type chosen above |
| **Diodes (SMD)** | 38 | SOD-123 chip type (チップタイプ) surface mount diodes | 36 for switches + 2 for encoder switches |
| **Slide Switch (電源スイッチ)** | 2 | Power ON/OFF switch (1 per side) | [[115370] スライドスイッチ ISH-1260-HA-G](https://akizukidenshi.com/catalog/g/g115370/) |
| **Keycaps** | 36 | Keycaps matching the chosen switches | Column-staggered / split layout |
| **Rubber Feet** | 4-8 | Anti-slip feet | Placed under bottom case |

## Hardware / Case Parts (ネジ・ケース類)

| Part | Qty | Size / Specification | Notes |
| :--- | :---: | :--- | :--- |
| **M2 Screws** | ~10 | M2 x 4mm / 6mm | For securing plate & case |
| **M2 Standoffs** | ~5 | M2 x 4mm / 6mm | Standoff spacer |
| **3D Printed Case** | 1 set | Top & Bottom shells | Printed from 3D CAD files |
