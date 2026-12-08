# Uart_Pin 协议 v2（1ms 时间轴）

- 时间：2026-11-29
- 固件版本：`FW=2.0`
- 传输：USB CDC，115200 8N1（USB CDC 实际忽略波特率）
- 行结束：`\n`；`\r\n` 兼容
- 命令大小写不敏感
- 单条应答一行，`OK ...` 或 `ERR <code> <message>`

---

## 1. 命令总表

| 命令 | 参数 | 说明 |
|---|---|---|
| `HELP` / `?` | 无 | 列出命令 |
| `CAPS` | 无 | 能力查询 |
| `STATE` | 无 | 8 通道状态 + 时间轴状态 |
| `SET` | `<ch> 1\|0\|IN\|OFF` | 手动设置通道，停止时间轴 |
| `MODE` | `<ch> OFF\|OUT\|IN` | 设置通道方向，停止时间轴 |
| `PULSE` | `<ch> <1..60000>` | 手动低脉冲，停止时间轴 |
| `TOGGLE` | `<ch> <high_ms> <low_ms>` | 永续翻转；`TOGGLE CHn OFF` 停止 |
| `AUX` | `<0\\|1> ON\\|OFF` | 控制 SY6280 5V / 3.3V 负载开关 |
| `Q` | `<ch> <delay> <width> <level>` | 追加一条时间轴 entry |
| `CONFIRM` | 无 | 从 t=0 开始执行时间轴 |
| `CLEAR` | 无 | 停止、清空 entries、所有通道 OFF |
| `SAFE` | 无 | 停止时间轴、所有通道 OFF |

通道写法：`0..7` 或 `CH0..CH7`。

---

## 2. 通道模式

### `MODE CHn OFF|OUT|IN`

- `OFF`：GPIO 输入（无上下拉），LED 熄灭，`STATE` token `O`
- `OUT`：推挽输出，初始电平 0，LED 红/绿
- `IN`：GPIO 输入（无上下拉），LED 蓝，`STATE` token `I0`/`I1`

应答：

```text
OK MODE CH0=OUT
```

`MODE` 会停止正在运行的时间轴。

### `SET CHn 1|0|IN|OFF`

兼容旧命令：

| 参数 | 等价模式 | `STATE` token |
|---|---|---|
| `1` / `ON` / `HIGH` | OUT 高 | `1` |
| `0` / `OFF_LOW` / `LOW` | OUT 低 | `0` |
| `IN` / `INPUT` | IN | `I0` / `I1` |
| `OFF` / `O` / `NONE` | OFF | `O` |

应答原样回显参数：

```text
SET CH0 ON   -> OK CH0=ON
SET CH1 LOW  -> OK CH1=LOW
```

`SET` 会停止正在运行的时间轴。

---

## 3. 时间轴 entry

### `Q CHn <delay_ms> <width_ms> <level>`

| 参数 | 范围 | 含义 |
|---|---|---|
| `delay_ms` | 0..65535 | 从 `CONFIRM` 的 t=0 起算的绝对时间 |
| `width_ms` | 0..65535 | 0 = 一直保持；>0 = 脉冲宽度 |
| `level` | 0/1 | 该 entry 的目标电平 |

规则：

1. `Q` 自动把该通道切到 `OUT` 模式。
2. `Q` 只是追加配置，不会立即执行；必须 `CONFIRM`。
3. 多个 entry 可以属于同一通道，按 `delay_ms` 排序执行。
4. `width_ms > 0` 时：
   - 到 `delay_ms` 输出 `level`
   - 到 `delay_ms + width_ms` 输出**相反电平**
5. `width_ms == 0` 时：
   - 到 `delay_ms` 输出 `level`
   - 一直保持，直到后续 entry / `CLEAR` / `SAFE`
6. `Q` 会停止当前运行中的时间轴，并重新进入配置状态。
7. 最多 64 条 entry。

应答：

```text
OK Q CH0 D=100 W=200 L=1 N=3
```

`N` 是当前 entry 总数。

错误：

- `ERR 2 BADARG`：参数非法
- `ERR 4 FULL`：entry 已满 64 条

### `CONFIRM`

- 至少需要 1 条 entry，否则 `ERR 3 EMPTY`
- 从 t=0 开始执行
- 有 entry 的通道会先被置为 `OUT` 0
- 时间轴运行期间 `STATE` 返回 `RUN=1`

应答：

```text
OK CONFIRM N=3
```

### `CLEAR`

- 停止时间轴
- 清空所有 entry
- 所有通道回到 `OFF`
- `N=0`，`RUN=0`

应答：

```text
OK CLEAR
```

### `SAFE`

- 停止时间轴
- 所有通道回到 `OFF`
- **保留** entry 配置
- `RUN=0`

应答：

```text
OK SAFE
```

### `TOGGLE CHn <high_ms> <low_ms>` / `TOGGLE CHn OFF`

永续翻转，不受时间轴 entry 限制：

```text
TOGGLE CH4 500 500     -> 高 500ms / 低 500ms，永久翻转
TOGGLE CH4 OFF         -> 停止永续翻转，通道回到 OFF
```

规则：

1. `high_ms` / `low_ms` 范围 `1..65535`
2. 启动时立刻输出高电平
3. 自动把通道切到 `OUT`
4. 启动永续翻转会停止时间轴和手动脉冲
5. `status` 中 `TG` 位图表示哪些通道正在永续翻转
6. `SET` / `MODE` / `PULSE` 会停止**该通道**的永续翻转
7. `Q` / `CONFIRM` / `CLEAR` / `SAFE` 会停止**所有**永续翻转

应答：

```text
OK TOGGLE CH4 H=500 L=500
OK TOGGLE CH4=OFF
```

### `AUX <0|1> ON|OFF`

控制两路 SY6280AAC 负载开关：

```text
AUX 0 ON      -> PF0 / EN0 高 -> U1 输出 VOUT_5
AUX 1 ON      -> PF1 / EN1 高 -> U4 输出 VOUT_3V3
AUX 0 OFF     -> PF0 / EN0 低 -> 5V 负载关闭
AUX 1 OFF     -> PF1 / EN1 低 -> 3.3V 负载关闭
```

规则：

1. `0` = 5V 负载开关，`1` = 3.3V 负载开关
2. 也接受 `AUX 0 1` / `AUX 0 0`
3. `RN5 4K7` 把 EN0/EN1 下拉，默认关闭
4. `CLEAR` / `SAFE` 会同时关闭两路
5. `STATE` 的 `AUX` 位图表示当前状态：bit0=5V，bit1=3.3V

应答：

```text
OK AUX0=ON
OK AUX1=OFF
```

---

## 4. 状态查询

### `CAPS`

```text
OK CH=8 FW=2.0 QMAX=64 DMAX=65535 WMAX=65535 TMAX=65535 AUX=2
```

| 字段 | 含义 |
|---|---|
| `CH=8` | 通道数 |
| `FW=2.0` | 固件版本 |
| `QMAX=64` | 最大 entry 数 |
| `DMAX=65535` | delay 最大值 |
| `WMAX=65535` | width 最大值 |
| `TMAX=65535` | 永续翻转高/低时间最大值 |
| `AUX=2` | 负载开关数量 |

### `STATE`

```text
OK <CH0> <CH1> ... <CH7> RUN=<0|1> T=<ms> N=<count> TG=<hex mask> AUX=<hex mask>
```

示例：

```text
OK 1 0 I1 O O O O O RUN=1 T=2389 N=4 TG=10 AUX=01
```

| token | 含义 |
|---|---|
| `1` | 输出高 |
| `0` | 输出低 |
| `I0` / `I1` | 输入低/高 |
| `O` | OFF/未使用 |

| 字段 | 含义 |
|---|---|
| `RUN` | 时间轴是否运行 |
| `T` | 当前/最后一次时间轴时间，单位 ms |
| `N` | 固件中配置的 entry 总数 |
| `TG` | 永续翻转位图，bit0=CH0 … bit7=CH7 |
| `AUX` | 负载开关位图，bit0=5V，bit1=3.3V |

注意：

- `width=0` 的 hold entry 会让 `RUN=1` 持续，直到 `SAFE`/`CLEAR`/手动命令。
- 手动 `SET` / `MODE` / `PULSE` 会停止时间轴，但不清空 entries。
- `TG` 非 0 表示对应通道正在永续翻转。
- `AUX` 非 0 表示对应 SY6280 负载开关已打开。

---

## 5. 时序示例

### 5.1 按一下再松开

```text
MODE CH0 OUT
Q CH0 0 200 1
Q CH0 500 300 0
CONFIRM
```

CH0：

- 0ms：输出 1
- 200ms：回到 0（相反电平）
- 500ms：输出 0
- 800ms：回到 1（相反电平）
- 800ms 后时间轴结束，`RUN=0`

### 5.2 一直保持

```text
Q CH1 300 0 1
CONFIRM
```

CH1：

- 0..300ms：OUT 0
- 300ms 起：输出 1 并一直保持
- `RUN=1`，直到 `SAFE` / `CLEAR` / 手动命令

### 5.3 手动控制

```text
SET CH2 1
PULSE CH2 100
SET CH3 IN
SAFE
```

---

## 6. 错误码

| 应答 | 含义 |
|---|---|
| `ERR 1 BADCMD` | 未知命令 |
| `ERR 2 BADARG` | 参数非法 |
| `ERR 3 EMPTY` | `CONFIRM` 时没有 entry |
| `ERR 4 FULL` | entry 超过 64 条 |

---

## 7. 固件实现说明

- 1ms tick 来自 TMR2
- entry 数组：64 条，每条 8 字节左右
- `CONFIRM` 时按 `delay_ms` 稳定排序
- 同一 tick 内先处理脉冲结束，再处理新 entry
- 同一通道的后续 entry 会覆盖之前的 hold/pulse 状态
- 永续翻转：每通道 `toggle_active/high/low/next/level`，启动时输出高
- `STOP` / `SET` / `MODE` / `PULSE` 停单通道，`Q/CONFIRM/CLEAR/SAFE` 停全部
- `STATE` 的 `TG` 是永续翻转位图
- 8 颗 WS2812 现在全部对应 CH0-CH7，不再占用 CH7 做 USB 状态灯

---

## 8. 上位机映射

GUI 通道页（上方横向板卡 + 右侧 CH0–CH7 + 左下负载开关）：

- `关闭 / 输出 / 输入` -> `MODE CHn ...`
- `0 / 1` -> `SET CHn 0|1`
- `脉冲` -> `PULSE CHn ms`
- `高 / 低 / 永续` -> `TOGGLE CHn high low` 或 `TOGGLE CHn OFF`
- `5V / 3.3V 负载开关` -> `AUX 0/1 ON|OFF`

GUI 时间轴页（板卡保留，右侧波形）：

- 点击 lane 添加 entry
- 编辑 `delay / width / level`
- `确认下发`：
  1. `CLEAR`
  2. 按 delay 排序发送所有 `Q`
  3. `CONFIRM`
  4. 自动刷新 `STATE` 并驱动播放头
- `模拟` 模式用本地 entry 模拟板卡 LED/CH，不访问固件输出

---

## FRAME 桥接（v2.2 新增）

上位机串口助手使用帧化桥接，配置与 UART 数据可以同时存在：

```text
UART ON 115200 SWAP FRAME
OK UART ON BAUD=115200 SWAP=1 FRAME=1
```

透传数据帧：

```text
A5 5A 01 LEN_L LEN_H PAYLOAD CRC8
```

- `01`：USART2 透传数据
- `LEN_L/LEN_H`：小端长度，最大 256 字节
- `CRC8`：多项式 `0x07`，覆盖 type、长度两字节和 payload

配置命令继续使用 ASCII 行（`STATE`、`SET`、`MODE`、`ADC` 等）。上位机只把 CRC 正确的帧载荷显示在串口助手，配置响应进入命令解析/日志。不指定 `FRAME` 时仍保持旧的原始独占桥接模式。


---

## LED 颜色/亮度配置（v2.3 新增）

```text
LED GET
OK LED BRIGHT=128 OUT1=FF0000 OUT0=00FF00 IN=0000FF OFF=000000 AUX=FF0000

LED SET OUT1 00FF00
LED BRIGHT 200
LED SAVE
OK LED SAVE
```

- 颜色使用 RGB 十六进制 `RRGGBB`
- `LED SET` / `LED BRIGHT` 先修改 RAM 并立即刷新
- `LED SAVE` 写入 AT32 内部 Flash，重新上电保持
- `LED RESET` 恢复默认值（需再 `LED SAVE` 才会持久化）
