# Uart_Pin

AT32F425F8P7 八通道 USB IO 控制板及配套上位机发布仓库。

Uart_Pin 主要用于 USB 设备自动上下电、DAP-Link 复位/重连、通道 IO 测试、
UART 透传和 ADC 电压采集。上位机通过 USB CDC 连接板子，可完成通道控制、
时间轴编排、串口桥接、2812 灯效配置和固件 USB 升级。

本仓库是**发布仓库**，只提供：

- 各版本上位机 exe
- 设计原理图
- 指令协议文档

不提供固件源码和上位机源码；需要二次开发时请参考原理图和协议文档自行实现。

## 硬件概要

- MCU：AT32F425F8P7，TSSOP20
- 8 路 IO：CH0..CH7，对应 PA0..PA7
- 2 路负载开关：
  - AUX0 = 5V0
  - AUX1 = 3V3
- 10 颗 WS2812 状态灯
- USB CDC ACM，设备模式
- CH0..CH7 支持数字输入/输出和 0..3.3V 模拟输入
- CH2/CH3 可切换为 UART 桥接
- SWD 调试接口

> 模拟输入范围是 0..3.3V，不能直接接 5V。

## 下载与文件结构

```text
README.md
exe/
  UartPin_Host_v1.3.0.exe
docs/
  Uart_Pin_Schematic_v1.0_P1.png
  Uart_Pin_Protocol_v2.md
```

当前版本：

- 上位机：`v1.3.0`
- 应用固件：`v2.3`

## 上位机使用

1. 在 Windows 10/11 64-bit 上运行 `exe/UartPin_Host_v1.3.0.exe`
2. 用 USB-C 线连接 Uart_Pin 板子
3. 上位机会自动扫描并连接 Uart_Pin 应用端口
4. 找不到时可以在 `连接 → 刷新端口` 后手动选择端口

主要功能：

- 通道控制：关闭、数字输入、模拟输入、固定输出、脉冲输出、循环输出
- 时间轴：添加和编辑 entry，按时间顺序执行 IO 动作
- 串口助手：UART 透传、FRAME 桥接、方向切换
- 2812 配置：输出/输入/关闭/AUX 颜色和全局亮度
- 固件更新：通过 USB 更新应用固件，不需要 DAP-Link

## USB 固件更新

打开：

```text
工具 → 固件更新
```

更新流程：

- 应用固件 bin 和版本号已经打包在 exe 中，不需要手动选择文件
- 连接后如果设备固件版本低于 exe 内置版本，会提示升级
- 升级时自动进入 Bootloader、擦除应用区、分包写入并校验 CRC32
- 升级完成后自动重启、读取新版本并自动重连
- 进度条到 100% 且检测到新版本即表示成功，不弹完成窗口

如果升级中途断电，设备会停留在 Bootloader，重新上电后可以再次升级。

## 历史版本

| 版本 | 应用固件 | 更新内容 |
|---|---|---|
| `v1.3.0` | `v2.3` | 初始公开发布：8 通道 IO/ADC、时间轴、UART 桥接、2812 配置、USB OTA 固件更新 |

## 文档

- [设计原理图](docs/Uart_Pin_Schematic_v1.0_P1.png)
- [指令协议](docs/Uart_Pin_Protocol_v2.md)

## 项目博客

[Uart_Pin 项目介绍](https://bigpig.ongridea.com/x06k7n)

## 安全说明

- 上电默认所有 CH 为 OFF，两路 AUX 默认关闭
- 不确定外部接线时先发送 `SAFE` 或 `CLEAR`
- 模拟输入不得超过 3.3V
- 给外部 USB 设备上下电时，需要外部 USB 使能模块，不能用 GPIO 直接承担设备电流
