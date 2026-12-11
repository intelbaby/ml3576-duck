# MLDuck V10 电机控制板硬件规格书

[English](Intelbaby-MLDuck-V10-Hardware-Specification-en.md) | **简体中文**

文件标识：INT-PUB-MLDUCK-V10-HW-SPEC-01
发布版本：V1.0.0
日期：2026-11-01

文件密级：□绝密   □秘密   □内部资料   ■公开

### 免责声明
本文档按"现状"提供，福州贝英特电子科技有限公司（"本公司"，下同）不对本文档的任何陈述、信息和内容的准确性、可靠性、完整性、适销性、特定目的性和非侵权性提供任何明示或暗示的声明或保证。本文档仅作为使用指导的参考。

由于产品版本升级或其他原因，本文档将可能在未经任何通知的情况下，不定期进行更新或修改。

### 商标声明
本文及附件文档中"Intelbaby"、"INT"、"贝英特"均为福州贝英特电子科技有限公司所用。
"Mefly"、"弥狸坊"均为福州弥狸坊网络科技有限公司所用。

本文档可能提及的其他所有注册商标或商标，由其各自拥有者所有。

***版权所有 © 2025-2026 福州贝英特电子科技有限公司***

超越合理使用范畴，非经本公司书面许可，任何单位和个人不得擅自摘抄、复制本文档内容的部分或全部，并不得以任何形式传播。

福州贝英特电子科技有限公司
Fuzhou Intelbaby Eletronic Technology Co.,LTD

地址：福建省福州市高新技术产业开发区高新大道13号宏盛中心C座301
网址：www.intelbaby.top
技术支持邮箱：support@intelbaby.top



<div style="page-break-after: always;"></div>
---

# MLDuck-V10 硬件规格书

## 产品简介

MLDuck-V10 是配套 ML3576 AI 核心板使用的电机控制扩展板（机器鸭控制板）。板内无独立 MCU，全部由 ML3576 经 FPC-0.3-25P 排线直控，承担整机的电池电源管理、舵机半双工串口驱动、语音唤醒、姿态/测距/环境传感与 2.4G 无线预留等功能，并向 ML3576 主板直供 7.4 V 电池电源。

![MLDuck系统框图](image/Intelbaby-MLDuck-V10-System-Diagram.png)

## 规格

**English Version Specifications**

|ITEM|DESCRIPTION|
| ---- | ---- |
|NAME|MLDuck-V10 Motor Control Board (Companion Board for ML3576)|
|INPUT POWER|7.4 V Li-ion Battery (NP-F570, 2600 mAh, 6.0–8.4 V), Resettable Fuse + Reverse-polarity Protection|
|POWER OUTPUT|5 V / 6 A (DC-DC, gated by MCU_POWER_EN) + 3.3 V / 3 A (DC-DC) + 1.8 V / 500 mA (LDO) + 3.3 V Voice Rail (LDO)|
|POWER TO MAINBOARD|Type-C ×1, 7.4 V Battery Direct Feed to ML3576|
|POWER MONITOR|Voltage/Current Monitor IC (I2C4, 2 mΩ Shunt) + Status LED ×1 (1×IO)|
|SERVO UART-A|Serial Bus Servo ×15, Half-duplex UART (UART2), 4–8.4 V, PH2.0-3P ×2 (Backup Servo, 3.7–6 V)|
|SERVO UART-B|Robot Arm Bus Servo, Half-duplex UART (UART7 / UART10), 5264-3AW ×2 (Reserved)|
|VOICE|Offline Voice Wake-up Module, UART10 + GPIO Dual Wake-up, Mic ×1 + Speaker 8Ω 1W (Audio AMP Reserved), 24 MHz OSC|
|IMU|6-axis IMU (Primary, I2C4, VCC 3.3 V / IOVCC 1.8 V) + 6-axis IMU (Backup, I2C4) + UART Header ×2|
|TOF|8×8 TOF Laser Ranging Module (I2C4, 3–5 V, INT/SHUT ×2 GPIO)|
|SENSOR|Temperature & Humidity Sensor (I2C4)|
|RF|2.4 GHz Wireless Transceiver (Reserved, SPI0 3.3 V, 16 MHz OSC, Chip Antenna)|
|MAINBOARD INTERFACE|FPC-0.3-25P ×1: SPI0 (3.3 V) + IRQ ×5, I2C4 (1.8 V/3.3 V Level-shifted), UART2 / UART7 / UART10, CAN1 / GPIO ×2, MCU_POWER_EN|
|DEBUG|USB 4P Programming Port ×1, Test Points ×4|
|CONTROL|No On-board MCU, Directly Controlled by ML3576 (Debian 11 + ROS 2 Humble)|
|OEM|Mefly|
|LIST|Board, FPC-25P Cable, Servo Cables (15 ± 0.5 cm), Mic / Speaker Cables|

**中文版规格书**

| 项目                | 参数                                                         |
| ------------------- | ------------------------------------------------------------ |
| **型号**            | MLDuck-V10 电机控制板（ML3576 配套扩展板）                   |
| **电源输入**        | 7.4 V 锂电池（NP-F570，2600 mAh，6.0–8.4 V），自恢复保险丝 + 防反接保护 |
| **电源输出**        | 5 V / 6 A（DC-DC 降压，受 MCU_POWER_EN 控制）+ 3.3 V / 3 A（DC-DC 降压）+ 1.8 V / 500 mA（LDO）+ 3.3 V 语音电源（LDO） |
| **主板供电**        | Type-C ×1，7.4 V 电池直供 ML3576                             |
| **电量管理**        | 电压/电流监测芯片（I2C4，2 mΩ 采样电阻）+ 状态指示灯 LED ×1（1×IO） |
| **舵机接口 UART-A** | 串口总线舵机 ×15，半双工串口（UART2），4–8.4 V，PH2.0-3P ×2（备份舵机，3.7–8.4 V） |
| **舵机接口 UART-B** | 机械臂总线舵机，半双工串口（UART7 / UART10），5264-3AW ×2（预留） |
| **语音唤醒**        | 离线语音唤醒模组，UART10 + GPIO 双唤醒，麦克风 ×1 + 喇叭 8Ω 1W（音频功放预留），24 MHz 晶振 |
| **姿态传感**        | 六轴 IMU（主，I2C4，VCC 3.3 V / IOVCC 1.8 V）+ 六轴 IMU（备份，I2C4）+ UART 排针 ×2（备份） |
| **激光测距**        | 8×8 TOF 激光雷达模组（I2C4，3–5 V，INT/SHUT ×2 GPIO）        |
| **环境传感**        | 温湿度传感器（I2C4）                                         |
| **2.4G 无线**       | 2.4 GHz 无线收发芯片（预留，SPI0 3.3 V，16 MHz 晶振，贴片天线） |
| **主板信号接口**    | FPC-0.3-25P ×1：SPI0（3.3 V）+ 中断 ×5、I2C4（1.8 V/3.3 V 电平转换）、UART2 / UART7 / UART10、CAN1 / GPIO ×2、MCU_POWER_EN |
| **调试接口**        | USB 4P 烧录口 ×1、测试点 ×4                                  |
| **控制方式**        | 无板载 MCU，由 ML3576 直控（Debian 11 + ROS 2 Humble）       |
| **制造商**          | 弥狸坊 Mefly                                                 |
| **配件清单**        | 控制板、FPC-25P 排线、舵机线缆（15 ± 0.5 cm）、麦克风/喇叭线缆 |

<div style="page-break-after: always;"></div>
## 附：ML3576 与 MLDuck 硬件连接关系

MLDuck 通过 FPC-0.3-25P（J3）与 ML3576 的 J4（MCU CONNECTOR，FPC-0.3HF-25PWBH10）相连，另经 Type-C 向 ML3576 直供电池电源。接口信号如下：

| 信号组 | 信号 | 电平 | MLDuck 侧去向 |
| ------ | ---- | ---- | ------------- |
| SPI0   | SPI0_CS0/CLK/MOSI/MISO_M0_MCU | 3.3 V | 2.4G 无线收发（预留） |
| 中断   | SPI_IRQ_MCU1–5 | 1.8 V | 语音唤醒 GPIO、IMU 中断、电量 LED、TOF 中断等 |
| I2C4   | I2C4_SCL/SDA_M2 | 1.8 V ↔ 3.3 V 电平转换 | TOF 模组、温湿度、电量监测、主/备 IMU |
| UART2  | UART2_TX/RX_M0 | 1.8 V ↔ 5 V TTL 转换 | 舵机总线 A（串口总线舵机 ×15） |
| UART7  | UART7_TX/RX_M0 | 1.8 V ↔ 5 V TTL 转换 | 舵机总线 B（机械臂总线舵机） |
| UART10 | UART10_TX/RX_M1 | 1.8 V ↔ 5 V TTL 转换 | 语音唤醒模组 + 机械臂舵机（预留） |
| CAN1   | CAN1_TX/RX_M2（CANH/CANL_CON） | — | 复用为 GPIO，接 TOF 模组 INT / SHUT |
| 电源控制 | MCU_POWER_EN | — | 5 V 主电源开关使能 |
| 供电   | VBUS_TypeC_Power | 7.4 V | 经 Type-C 直供 ML3576 主板 |

注：除 4 路 SPI 信号为 3.3 V 外，FPC 接口其余信号均为 1.8 V 电平；I2C4 与各路 UART 在 MLDuck 板上经电平转换电路适配 3.3 V / 5 V 外设。
