# 星火点焊机控制器 V2.0 PCB

> 该 `README.md` 基于 `pcb/Netlist_Ctrl_V2.0_2026-06-27.tel` 网表自动生成，描述 PCB 组件与关键信号。

## 概述

- 文件名: `pcb/Netlist_Ctrl_V2.0_2026-06-27.tel`
- 版本: V2.0
- 生成日期: 2026-06-27
- 说明: 此 PCB 为点焊机控制器主板，包含 MCU、充电管理、电源转换、传感检测和触发输出等功能模块。

## 主要功能模块

- MCU 电源与控制：`MCU_3V3`、`MCU_DIS_2V7`、`MCU_DIS_5V4`
- 5V/15V 电源管理：`VCC_5V0`、`VCC_15V0`、`VCC_DC`、`VCC_IN`
- 充电控制：`CHARGE_EN`、`CHARGE_PWM`、`CHARGE_CUR`
- 焊接触发：`TRIG_OUT`、`FOOT_TRIG`
- 连接检测：`CONNECT_DETECT`
- ADC 采样：`ADC_2V7`、`ADC_5V4`、`ADC_NTC1`、`ADC_NTC2`、`ADC_WELD`
- 过压检测：`OVP`

## 主要元件封装

### 电容器

- 100nF C0603
- 10uF C0603
- 1uF C0603
- 33nF C0603
- 10uF C1206

### 电阻器

- 1.5kΩ R0603
- 100kΩ R0603
- 105kΩ R0603
- 10kΩ R0603
- 10Ω R0603
- 1kΩ R0603
- 2.2Ω R0603
- 220Ω R0603
- 3.24kΩ R0603
- 30.9kΩ R0603
- 4.7kΩ R0603
- 511kΩ R0603
- 78.7kΩ R0603
- 5mΩ R2512

### 电感器

- 22uH SMD 电感
- 15uH 贴片电感

### 连接器

- USB Type-C `USB-C-TH_TYPE-C-6PLCH10_0-073`
- 多通道插针 `HDR-TH_8P-P2_54-V-F-R2-C4-S2_54`
- 多种 2P/3P 端子连接器

### 半导体与模块

- MOSFET / 晶体管封装：`DFN-5`、`SOT-23`、`SOT-23-3`、`SOT-23-5`、`SOT-89`
- 二极管封装：`SMA`、`SOD-123`
- SOP-4/SOP-8 封装芯片
- 贴片发光二极管：`LED0603-RD_BLUE`

## 关键信号网名

- `MCU_3V3`
- `MCU_DIS_2V7`
- `MCU_DIS_5V4`
- `VCC_15V0`
- `VCC_5V0`
- `VCC_DC`
- `VCC_IN`
- `ADC_2V7`
- `ADC_5V4`
- `ADC_NTC1`
- `ADC_NTC2`
- `ADC_WELD`
- `CHARGE_CUR`
- `CHARGE_EN`
- `CHARGE_PWM`
- `CONNECT_DETECT`
- `TRIG_OUT`
- `OVP`

## 关键连接器与端子

- `J1`：主电源或控制信号输入/输出
- `J101`：直流电源输入
- `J201`, `J202`, `J301`, `J302`：多路接口连接
- `J401`~`J404`：外部设备或传感器连接
- `J601`~`J604`：MCU / 传感器 / 外部触发接口
- `USB101`：USB Type-C 接口

## 关键器件说明

- `U203`：SOT-23-5 封装芯片，参与过压保护或电源监测回路。它连接到 `OVP` 过压检测信号，并与 `R208`、`R209`、`R210`、`R211` 一起构成电阻网络，用于保护或参考控制逻辑。

## 备注

- 本文件基于 PCB 网表提取，不包括完整原理图、层叠结构或物料清单（BOM）详细参数。
- 若需进一步制作或调试，建议结合原理图与 PCB 设计文件进行验证。
