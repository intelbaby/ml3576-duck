# ML3576 V10 Core Board Hardware Specification

**English** | [简体中文](Intelbaby-ML3576-V10-Hardware-Specification.zh-CN.md)

Document ID: INT-PUB-ML3576-V10-HW-SPEC-01
Release Version: V1.0.0
Date: 2026-07-26

Document Classification: □ Top Secret   □ Secret   □ Internal   ■ Public

### Disclaimer

This document is provided "as is". Fuzhou Intelbaby Electronic Technology Co., Ltd. ("the Company", hereinafter the same) makes no express or implied representations or warranties regarding the accuracy, reliability, completeness, merchantability, fitness for a particular purpose, or non-infringement of any statements, information, or content in this document. This document is provided solely as a reference for usage guidance.

Due to product version upgrades or other reasons, this document may be updated or modified from time to time without prior notice.

### Trademark Notice

"Intelbaby", "INT", and "贝英特" in this document and its attachments are used by Fuzhou Intelbaby Electronic Technology Co., Ltd.
"Mefly" and "弥狸坊" are used by Fuzhou Mefly Network Technology Co., Ltd.

All other registered trademarks or trademarks mentioned in this document are the property of their respective owners.

***Copyright © 2025-2026 Fuzhou Intelbaby Electronic Technology Co., Ltd.***

Beyond the scope of reasonable use, no entity or individual may excerpt, copy, or reproduce part or all of the content of this document, or distribute it in any form, without the prior written permission of the Company.

Fuzhou Intelbaby Eletronic Technology Co.,LTD

Address: Room 301, Building C, Hongsheng Center, No. 13 Gaoxin Avenue, High-Tech Industrial Development Zone, Fuzhou, Fujian, China
Website: www.intelbaby.top
Support Email: support@intelbaby.top

<div style="page-break-after: always;"></div>
---

# ML3576-V10 Hardware Specification

## Specification 1: 4+64 GB

**Specifications**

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

<div style="page-break-after: always;"></div>

## Specification 2: 8+128 GB

**Specifications**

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