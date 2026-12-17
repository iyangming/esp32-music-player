# MusicPlayer — ESP32 便携音乐播放器（硬件工程）

基于 **ESP32-WROOM-32E** 的便携音乐播放器主板，使用 **嘉立创 EDA 专业版**（`.eprj3` 文件夹化工程格式）设计，2 层 PCB，72.0 × 48.0 mm，全部器件单面顶贴。

## 硬件规格

| 模块 | 关键器件 | 说明 |
| --- | --- | --- |
| 主控 | ESP32-WROOM-32E-N4 | Wi-Fi / 蓝牙，双核 240 MHz |
| 供电输入 | USB-C（16P）+ USBLC6-2SC6 ESD 保护 | CC1/CC2 5.1k 下拉取 5 V |
| 充电 | TP4056（RPROG=2 kΩ，约 0.6 A）+ 红/绿 LED | VBUS / 电池经 SS14 肖特基汇流 |
| 稳压 | ME6211C33M5G-N（3.3 V / 500 mA） | 输入输出各 10 µF + 100 nF |
| 电池检测 | 100k/100k 分压 + RC 滤波 → IO36 | 电量 ADC 采样 |
| USB 转串口 | CH340C（3.3 V 免晶振） | 3.3 V 供电，TXD/RXD 接 IO34/IO35 |
| 自动下载 | S8050 ×2 | RTS# → EN，DTR# → IO0 |
| 外部 Flash | W25Q128JVSIQ（128 Mbit） | HSPI，CS=IO17 |
| 存储 | microSD 卡座（VSPI） | CS=IO5 |
| 显示 | 1×8 2.54 排母 SPI TFT 接口 | 背光由 IO16 经 S8550 高边开关控制 |
| 音频 | MAX98357A I2S 功放 + 扬声器接口 | SD_MODE 由 IO22 控制 |
| 按键 | 上一曲 / 下一曲 / 播放 / 音量+ / 音量− | MCU 内部上拉 |

### ESP32 引脚分配

| 引脚 | 网络 | 引脚 | 网络 |
| --- | --- | --- | --- |
| IO36 | VBAT_ADC | IO15 | LCD_CS |
| IO39 | BTN_PLAY | IO2 | LCD_DC |
| IO34 | BTN_VOLP | IO0 | BOOT |
| IO35 | BTN_VOLM | IO4 | LCD_RST |
| IO32 | BTN_PREV | IO16 | LCD_BL |
| IO33 | BTN_NEXT | IO17 | FLASH_CS |
| IO25 | I2S_LRCK | IO5 | SD_CS |
| IO26 | I2S_BCLK | IO18 | SD_SCK |
| IO27 | I2S_DOUT | IO19 | SD_MISO |
| IO14 | HSPI_SCK | IO23 | SD_MOSI |
| IO12 | HSPI_MISO | IO22 | AMP_SD |
| IO13 | HSPI_MOSI | RXD0 / TXD0 | UART_RX / UART_TX |

## 工程结构

```
project/
├── MusicPlayer/
│   ├── MusicPlayer.eprj3      # 工程索引与元数据
│   ├── eprj3-intro.md         # .eprj3 文件夹化工程格式说明
│   ├── sch/Schematic1_1/      # 原理图（6 个图页，.esch2 + 设计配置 .ecfg）
│   ├── pcb/PCB1.epcb2         # PCB 源文件（2 层，274 焊盘，51 网络）
│   └── panel/Panel1.epan2     # 面板文件
├── .gitignore
└── .gitattributes
```

## 打开方式

1. 用 **嘉立创 EDA 专业版** 客户端（设计时版本 4.1.128，v41.2.1 以上）打开 `MusicPlayer/MusicPlayer.eprj3` 所在的 `MusicPlayer` 文件夹；
2. 原理图、PCB、面板分别在 `sch/`、`pcb/`、`panel/` 下，可直接编辑；
3. 工程文件为逐行 JSON 记录（`.esch2` / `.epcb2` / `.epan2`），便于脚本与 AI 工具读写和做版本对比。

## 设计状态

- 原理图：6 个图页、61 个器件、51 个网络，导出网表与设计逐网络一致；
- PCB：72.0 × 48.0 mm，2 层，全部器件顶面，未布线 0，DRC 0 违规，顶/底 GND 铺铜；
- 制造文件（Gerber、钻孔、BOM、坐标、STEP、PDF 等）由工程另行导出，不纳入本仓库。

## License

TBD
