# Joystick-Gimbal（飞行摇杆凸轮云台）

基于 okulele 的开源云台（Gimbal）设计改进而来。

[演示视频（YouTube）](https://www.youtube.com/watch?v=j4P-fnCBcqE&feature=emb_title)

---

## 物料清单（BOM）与说明

### 轴承
- `6802zz` 轴承 × 4
- `685zz` 轴承 × 12

### 螺丝与螺母
- M5 × 20mm（十字/内六角）× 4
- M5 × 25mm（沉头/内六角）× 6
- M5 × 25mm（十字/内六角）× 3
- M5 × 35mm（十字/内六角）× 4
- M5 × 30mm（十字/内六角）× 1
- M5 螺母 × 18

### 传感器与电子部分
- **位置传感器**：传感器有多种可选方案，作者本人使用的是 **SS495A** 线性霍尔传感器，每轴搭配 2 颗 **5 × 5mm** 钕铁硼磁铁（双轴共 4 颗）。
- **主控与采集板**：底座外壳（`housing_body`）内预留了 `60mm` 宽的 PCB 安装槽位。作者个人将其用于放置一块洞洞板，上面焊接了 **ADS1115**（16 位 ADC）和运行 [ArduinoJoystickLibrary](https://github.com/MHeironimus/ArduinoJoystickLibrary) 的 **Arduino Pro Micro**。
- **握把接口**：`gimbal_lever_arm`（摇杆连杆）的螺纹尺寸与安装规格按 **Thrustmaster Warthog（图马思特猪杆）** 底座设计，可直接适配。
- **航插/连接器**：可以搭配类似这种 5/6 针 Mini DIN 接口（与 Warthog 握把匹配）：[AliExpress 参考链接](https://www.aliexpress.com/item/32848194244.html?spm=a2g0o.productlist.0.0.fdb0b70bCX6qXf&algo_pvid=4f3cc640-867a-458b-b886-f0e44da538c7&algo_expid=4f3cc640-867a-458b-b886-f0e44da538c7-18&btsid=2100bddd16176244921795739e2b2e&ws_ab_test=searchweb0_0,searchweb201602_,searchweb201603_)

---

## MCU 选型对比与建议

除了原作者使用的 **Arduino Pro Micro（5V）+ ADS1115** 之外，国内 DIY 复现还可以根据需求选择以下三种主流 MCU 方案：

| 方案 | 推荐型号 | 核心优势（利） | 局限与注意事项（弊） | 适用人群 |
| :--- | :--- | :--- | :--- | :--- |
| **STM32** | **STM32F103C8T6**<br>（Blue Pill 蓝板） | 1. **零代码开箱即用**：配合开源 **FreeJoy** 固件，PC 端图形化配置轴、死区、滤波与校准。<br>2. **12 位 ADC 较干净**：底噪低、线性度好，通常无需外接 ADS1115。<br>3. **扩展性强**：FreeJoy 原生支持 Warthog 握把按键（CD4021 移位寄存器）。 | 1. 仅支持**有线 USB**，无无线功能。<br>2. 逻辑电平为 3.3V，搭配 5V 传感（如 `SS495A`）需注意分压，或改用 3.3V 兼容霍尔（如 `49E`）。 | **追求稳定省心、想最快飞起来的玩家（最推荐）** |
| **ESP32** | **ESP32-S3**<br>（勿选 C6 / 原版） | 1. **原生 USB-OTG + 蓝牙双模**：插线可做标准 USB HID 摇杆，也可做 BLE 无线。<br>2. **生态丰富**：Arduino / ESP-IDF 资料多，适合加屏幕、RGB 等扩展玩法。 | 1. **必须选 S3（或 S2）**：ESP32-C6 与原版 ESP32 **无硬件 USB-OTG**，无法做有线 USB HID 摇杆。<br>2. **片内 ADC 底噪偏大、两端非线性**：建议外接 **ADS1115** 或在软件中做重度平均滤波。<br>3. 需自己编写/维护固件代码。 | **熟悉 Arduino/ESP-IDF、需要蓝牙或自定义扩展的开发者** |
| **海思星闪** | **WS63 / Hi3863** | 1. **13 位高精度 ADC**：内置 6 路 13-bit ADC（0.3V~3.3V），分辨率优于普通 12 位 MCU。<br>2. **星闪（SLE 1.0）超低延迟**：抗干扰强、轮询率高，适合打造低延迟真无线摇杆。<br>3. 集成 USB、Wi-Fi 6、BLE 与星闪多模。 | 1. **开发门槛高**：无现成“摇杆图形化固件”，需基于海思 FBB SDK / OpenHarmony 用 C 语言自行编写 ADC 采样、SLE 通信与 HID 描述符。<br>2. **PC 端通常需两块板子**：若电脑无原生星闪网卡，需一块装底座做发射端、另一块插电脑当 USB Dongle 接收器。<br>3. 无线模式需额外配置锂电池与充电电路。 | **硬核嵌入式开发者、想折腾星闪无线外设技术的玩家** |

> **传感器电平匹配提示**：
> 原项目推荐的 `SS495A` 典型供电为 4.5V~10.5V（适合 5V 主控如 Pro Micro）；若选用 **STM32 / ESP32-S3 / 海思 WS63** 等 3.3V 系统，建议直接替换为支持 3.0V~6.5V 宽压的 **SS49E / OH49E** 线性霍尔（同为 TO-92 封装，可无损卡入原模型槽位），或改用数字磁编码器（如 `AS5600` / `TLE5010`）。

---

## 仓库文件说明

> 为避免破坏 SolidWorks 装配体（`.SLDASM`）的引用关系，CAD 源文件与 STL 模型保留原有英文文件名，以下为各文件中文对照说明：

### 3D 打印文件（`STLs/` 与根目录）
| 文件名 | 说明 |
| :--- | :--- |
| `housing_body.STL` | 底座外壳主体（含 60mm 宽 PCB 槽位） |
| `gimbal_plate.STL` | 云台固定底板 |
| `gimbal_frame_cam_side.STL` | 云台外框架（凸轮侧） |
| `gimbal_frame_pot_side_2.STL` | 云台外框架（传感器/电位器侧） |
| `gimbal_core_non_pot_side.STL` | 云台核心内框（非传感器侧） |
| `gimbal_core_pot_side.STL` | 云台核心内框（传感器侧） |
| `gimbal_core_bearing_carrier_non_pot_side.STL` | 核心轴承座（非传感器侧） |
| `gimbal_core_bearing_carrier_pot_side_2.STL` | 核心轴承座（传感器侧） |
| `gimbal_cam.STL` / `gimbal_cam2.STL` | 回中凸轮（Cam） |
| `gimbal_lever_arm.STL` | 摇杆连杆（适配 Warthog 握把螺纹） |
| `grip_nut.STL` | 握把固定螺母 |

### SolidWorks CAD 源文件（根目录）
- `gimbal_assembly.SLDASM`：云台总装配体
- `gimbal_core_assembly.SLDASM`：云台核心子装配体
- 其余 `.SLDPRT` 文件为对应零件的 SolidWorks 源模型（`strainrelief.SLDPRT` 为线缆应力消除/走线固定件）

---

## 开源协议

本项目基于 **GNU General Public License v3.0 (GPL-3.0)** 开源，详见 [LICENSE.txt](LICENSE.txt)（保留英文原文以保持法律效力）。
