# Bill of Materials (部品表)

Below is the list of components required to build the **ThumbDay** keyboard.

## Main Components (主要パーツ)

| Component | Qty (数量) | Notes (備考) | Link / Reference |
| :--- | :---: | :--- | :--- |
| **PCB (基板)** | 1 set | Left & Right halves | Ordered via JLCPCB, PCBWay, etc. |
| **Switch Plate (プレート)** | 1 set | Optional but recommended | 3D printed or FR4 plate |
| **Controller (XIAO BLE)** | 2 | Seeed Studio XIAO BLE (nRF52840) | [【M-17341】Seeed XIAO BLE nRF52840](https://akizukidenshi.com/catalog/g/g117341/) |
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

## Inter-board Connection (基板間接続パーツ - 分割基板用)

Since each half of the PCB splits into two parts (main board and thumb board), these connector parts are required to link them:

| Component | Qty (数量) | Notes (備考) | Link / Reference |
| :--- | :---: | :--- | :--- |
| **PH Connector Header 6P** | 4 | 6-pin board-mount header (2 per side) | [[112806] B6B-PH-K-S (トップ型 6P)](https://akizukidenshi.com/catalog/g/g112806/) |
| **PH Connector Housing 6P** | 4 | 6-pin plug housing (2 per side) | [[112799] PHR-6 (ハウジング 6P)](https://akizukidenshi.com/catalog/g/g112799/) |
| **PH Connector Contact** | 24 | Crimp contact pins (12 per side)<br>(Pack size options: 10-pack or 100-pack) | [[112837] SPH-002T-P0.5L (100個入)](https://akizukidenshi.com/catalog/g/g112837/) or [[112809] SPH-002T-P0.5L (10個入)](https://akizukidenshi.com/catalog/g/g112809/) |
| **Electronic Wire (AWG24)** | 1 set | Heat-resistant wire for making 6-core cable (10-15cm lengths) | [[110672] 耐熱電子ワイヤー 1m×10色](https://akizukidenshi.com/catalog/g/g110672/) or [[111091] 耐熱電子ワイヤー 黒色 20m](https://akizukidenshi.com/catalog/g/g111091/) |

## Hardware / Case Parts (ネジ・ケース類)

| Part | Qty | Size / Specification | Notes |
| :--- | :---: | :--- | :--- |
| **M2 Screws** | ~10 | M2 x 4mm / 6mm | For securing plate & case |
| **M2 Standoffs** | ~5 | M2 x 4mm / 6mm | Standoff spacer |
| **3D Printed Case** | 1 set | Top & Bottom shells | Printed from 3D CAD files |
