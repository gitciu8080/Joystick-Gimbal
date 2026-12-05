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
