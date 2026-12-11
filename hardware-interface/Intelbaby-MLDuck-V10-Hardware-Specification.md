# MLDuck V10 Motor Control Board Hardware Specification

**English** | [简体中文](Intelbaby-MLDuck-V10-Hardware-Specification.zh-CN.md)

Document ID: INT-PUB-MLDUCK-V10-HW-SPEC-01
Release Version: V1.0.0
Date: 2026-11-01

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

# MLDuck-V10 Hardware Specification

## Product Overview

MLDuck-V10 is a motor control expansion board (duck control board) designed as a companion to the ML3576 AI core board. The board has no dedicated MCU; everything is controlled directly by the ML3576 through an FPC-0.3-25P ribbon cable. It handles whole-robot battery power management, half-duplex serial servo driving, voice wake-up, posture/ranging/environment sensing, and reserved 2.4G wireless functions, and feeds 7.4 V battery power directly to the ML3576 main board.

![MLDuck system diagram](image/Intelbaby-MLDuck-V10-System-Diagram.png)

## Specifications

**Specifications**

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

<div style="page-break-after: always;"></div>

## Appendix: ML3576–MLDuck Hardware Connection

MLDuck connects to J4 (MCU CONNECTOR, FPC-0.3HF-25PWBH10) on the ML3576 via FPC-0.3-25P (J3), and also supplies battery power directly to the ML3576 through Type-C. The interface signals are as follows:

| Signal Group | Signal | Level | MLDuck Destination |
| ------ | ---- | ---- | ------------- |
| SPI0 | SPI0_CS0/CLK/MOSI/MISO_M0_MCU | 3.3 V | 2.4G wireless transceiver (reserved) |
| Interrupt | SPI_IRQ_MCU1–5 | 1.8 V | Voice wake-up GPIO, IMU interrupts, battery LED, TOF interrupt, etc. |
| I2C4 | I2C4_SCL/SDA_M2 | 1.8 V ↔ 3.3 V level-shifted | TOF module, temperature & humidity, power monitoring, primary/backup IMU |
| UART2 | UART2_TX/RX_M0 | 1.8 V ↔ 5 V TTL | Servo bus A (serial bus servos ×15) |
| UART7 | UART7_TX/RX_M0 | 1.8 V ↔ 5 V TTL | Servo bus B (robot arm bus servos) |
| UART10 | UART10_TX/RX_M1 | 1.8 V ↔ 5 V TTL | Voice wake-up module + robot arm servo (reserved) |
| CAN1 | CAN1_TX/RX_M2 (CANH/CANL_CON) | — | Multiplexed as GPIO for TOF module INT / SHUT |
| Power Control | MCU_POWER_EN | — | 5 V main power switch enable |
| Power | VBUS_TypeC_Power | 7.4 V | Direct battery feed to the ML3576 main board via Type-C |

Note: Except for the four SPI signals at 3.3 V, all other FPC interface signals are at 1.8 V. I2C4 and each UART are adapted to 3.3 V / 5 V peripherals through level-shifting circuits on the MLDuck board.