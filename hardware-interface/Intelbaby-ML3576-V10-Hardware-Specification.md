# ML3576 V10 核心板硬件规格书

[English](Intelbaby-ML3576-V10-Hardware-Specification-en.md) | **简体中文**

文件标识：INT-PUB-ML3576-V10-HW-SPEC-01
发布版本：V1.0.0
日期：2026-07-26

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

# ML3576-V10 硬件规格书

## 规格一：4+64 GB

**English Version Specifications**

|ITEM|DESCRIPTION|
| ---- | ---- |
|NAME|ML3576-V10 AI Core Board, 4 GB|
|DDR|4 GB LPDDR4|
|STORAGE|64 GB eMMC, Micro SD ×1, USB Disk|
|CPU|4× Cortex-A72 @ 2.2 GHz + 4× Cortex-A53 @ 2.0 GHz|
|GPU|ARM Mali-G52 MC3  150 GFLOPS|
|VPU|4K@60fps H.265/H.264 Encoder + 4K@120fps Decoder|
|NPU|6 TOPS (Built-in) / 60 TOPS Optional (External NPU Dongle)|
|DISPLAY|MIPI DSI ×1 4K@60 + HDMI 2.1 ×1 4K@60 (HDMI 2.0/1.4 compliant)|
|CAMERA|MIPI CSI x2 4K@30 2×4-lane|
|NET|1000 Mbps LAN ×1 + PCIe Wi-Fi 6 (2.4/5 GHz) + Bluetooth 5.3 (UART, 4 Mbps)|
|AUDIO|Audio Codec + Speaker ×2 （I2S 2.0T 4R3W） + DMIC ×1 + Headset Interface|
|INTERFACE|USB 3.0 OTG/HOST x1 + PCIe 2.0 M.2 NVMe + ML32 MCU Motor Controller + PDM Array Microphone|
|POWER|Type-C 5-28 V, ≥24 W|
|OS|Debian 11 with ROS 2 Humble + Android 14 (AAOS 14 / AOSP 14)|
|OEM|Mefly|
|DIMS|85(L) × 56(W) × 25(H) mm|
|OPTION|PCIe to USB 3.0 ×4, PCIe NPU ×N, USB NPU ×N|
|LIST|Board, Type-C Power & Cable, Dual USB-A Cable, UART Adapter & Cable|

**中文版规格书**

| 项目               | 参数                                                         |
| ------------------ | ------------------------------------------------------------ |
| **型号**           | ML3576-V10 AI 核心板，4 GB                                   |
| **内存**           | 4 GB LPDDR4                                                  |
| **存储**           | 64 GB eMMC、Micro SD ×1、USB 闪存盘                          |
| **处理器**         | 4× Cortex-A72 @ 2.2 GHz + 4× Cortex-A53 @ 2.0 GHz            |
| **图形处理器**     | ARM Mali-G52 MC3 150 GFLOPS                                  |
| **视频处理器**     | 4K@60fps H.265/H.264 编码器 + 4K@120fps 解码器               |
| **神经网络处理器** | 6 TOPS（内置）/ 60 TOPS 可选（外置 NPU 算力棒）              |
| **显示**           | MIPI DSI ×1 4K@60 + HDMI 2.1 ×1 4K@60（兼容 HDMI 2.0/1.4）   |
| **摄像头**         | MIPI CSI ×2 4K@30 2×4-lane                                   |
| **网络**           | 1000 Mbps 网口 ×1 + PCIe Wi-Fi 6（2.4/5 GHz）+ 蓝牙 5.3（UART，4 Mbps） |
| **音频**           | 音频编解码 + 扬声器 ×2 （I2S 2.0T 4R3W） + 数字麦克风 ×1 + 耳机接口 |
| **接口**           | USB 3.0 OTG/HOST ×1 + PCIe 2.0 M.2 NVMe + ML32 MCU 电机控制器 + PDM 阵列麦克风 |
| **电源**           | Type-C 5–28 V，≥24 W                                         |
| **操作系统**       | Debian 11 搭载 ROS 2 Humble + Android 14（AAOS 14 / AOSP 14） |
| **制造商**         | 弥狸坊 Mefly                                                 |
| **尺寸**           | 85(长) × 56(宽) × 25(高) mm                                  |
| **扩展选项**       | PCIe 转 USB 3.0 ×4、PCIe NPU ×N、USB NPU ×N                  |
| **配件清单**       | 主板、Type-C 电源及线缆、双 USB-A 线缆、UART 转接板及线缆    |


<div style="page-break-after: always;"></div>
## 规格二：8+128 GB

**English Version Specifications**

| ITEM      | DESCRIPTION                                                  |
| --------- | ------------------------------------------------------------ |
| NAME      | ML3576-V10 AI Core Board, 8 GB                               |
| DDR       | 8 GB LPDDR4                                                  |
| STORAGE   | 128 GB eMMC, Micro SD ×1, USB Disk                           |
| CPU       | 4× Cortex-A72 @ 2.2 GHz + 4× Cortex-A53 @ 2.0 GHz            |
| GPU       | ARM Mali-G52 MC3  150 GFLOPS                                 |
| VPU       | 4K@60fps H.265/H.264 Encoder + 4K@120fps Decoder             |
| NPU       | 6 TOPS (Built-in) / 60 TOPS Optional (External NPU Dongle)   |
| DISPLAY   | MIPI DSI ×1 4K@60 + HDMI 2.1 ×1 4K@60 (HDMI 2.0/1.4 compliant) |
| CAMERA    | MIPI CSI x2 4K@30 2×4-lane                                   |
| NET       | 1000 Mbps LAN ×1 + PCIe Wi-Fi 6 (2.4/5 GHz) + Bluetooth 5.3 (UART, 4 Mbps) |
| AUDIO     | Audio Codec + Speaker ×2 （I2S 2.0T 4R3W） + DMIC ×1 + Headset Interface |
| INTERFACE | USB 3.0 OTG/HOST x1 + PCIe 2.0 M.2 NVMe + ML32 MCU Motor Controller + PDM Array Microphone |
| POWER     | Type-C 5-28 V, ≥24 W                                         |
| OS        | Debian 11 with ROS 2 Humble + Android 14 (AAOS 14 / AOSP 14) |
| OEM       | Mefly                                                        |
| DIMS      | 85(L) × 56(W) × 25(H) mm                                     |
| OPTION    | PCIe to USB 3.0 ×4, PCIe NPU ×N, USB NPU ×N                  |
| LIST      | Board, Type-C Power & Cable, Dual USB-A Cable, UART Adapter & Cable |

**中文版规格书**

| 项目               | 参数                                                         |
| ------------------ | ------------------------------------------------------------ |
| **型号**           | ML3576-V10 AI 核心板，8 GB                                   |
| **内存**           | 8 GB LPDDR4                                                  |
| **存储**           | 128 GB eMMC、Micro SD ×1、USB 闪存盘                         |
| **处理器**         | 4× Cortex-A72 @ 2.2 GHz + 4× Cortex-A53 @ 2.0 GHz            |
| **图形处理器**     | ARM Mali-G52 MC3 150 GFLOPS                                  |
| **视频处理器**     | 4K@60fps H.265/H.264 编码器 + 4K@120fps 解码器               |
| **神经网络处理器** | 6 TOPS（内置）/ 60 TOPS 可选（外置 NPU 算力棒）              |
| **显示**           | MIPI DSI ×1 4K@60 + HDMI 2.1 ×1 4K@60（兼容 HDMI 2.0/1.4）   |
| **摄像头**         | MIPI CSI ×2 4K@30 2×4-lane                                   |
| **网络**           | 1000 Mbps 网口 ×1 + PCIe Wi-Fi 6（2.4/5 GHz）+ 蓝牙 5.3（UART，4 Mbps） |
| **音频**           | 音频编解码 + 扬声器 ×2 （I2S 2.0T 4R3W）+ 数字麦克风 ×1 + 耳机接口 |
| **接口**           | USB 3.0 OTG/HOST ×1 + PCIe 2.0 M.2 NVMe + ML32 MCU 电机控制器 + PDM 阵列麦克风 |
| **电源**           | Type-C 5–28 V，≥24 W                                         |
| **操作系统**       | Debian 11 搭载 ROS 2 Humble + Android 14（AAOS 14 / AOSP 14） |
| **制造商**         | 弥狸坊 Mefly                                                 |
| **尺寸**           | 85(长) × 56(宽) × 25(高) mm                                  |
| **扩展选项**       | PCIe 转 USB 3.0 ×4、PCIe NPU ×N、USB NPU ×N                  |
| **配件清单**       | 主板、Type-C 电源及线缆、双 USB-A 线缆、UART 转接板及线缆    |
