<p align="center">
  <img src="assets/logo.png" alt="U8S 地冷温控器" width="300">
</p>

# U8S 地冷温控器 · Home Assistant 集成（Modbus TCP）

基于《控制器通讯协议.xlsx》（型号 U8Swifi-HDYH1 / U8S-DP，直流无刷一体式 + 485 + WiFi 地冷控制器），通过 **Modbus TCP** 接入 Home Assistant，支持一次配置最多 8 台设备（从站地址 1–8 可任意配置）。

适配最新版 Home Assistant（2024.x / 2025.x / 2026.x），基于 `pymodbus` 3.x，全 UI 配置，无需改 YAML。

## 功能

| 平台 | 实体 | 对应寄存器 |
| --- | --- | --- |
| `climate` | 开关机、制热/制冷/通风、地暖/地冷预设、6 档风速、5–35℃ 设定 | 1, 2, 3, 4 |
| `sensor` | 室内温度、室内湿度、外探温度、露点温度 | 20, 21, 22, 23 |
| `binary_sensor` | 故障报警（内置温湿度出错 / 内探出错 / 结露保护） | 24 |

- climate 属性中附带 8 路继电器输出状态与故障明细
- 温度类寄存器为实测值 ×10（如 31.5℃ 存 315），集成自动换算
- 地址 = 文档「寄存器号」− 1

## 安装

### 方式 A：HACS 自定义仓库（推荐）
1. HACS → 集成 → ⋮ → 自定义仓库
2. 填本仓库地址，类别选「Integration」
3. 搜索 **U8S 地冷温控器** 安装，重启 HA

### 方式 B：手动
把 `custom_components/u8s_climate/` 复制到 HA 配置目录的 `custom_components/` 下，重启 HA。

## 配置

设置 → 设备与服务 → 添加集成 → 搜索 **U8S** → 填写：

- **网关 IP / 主机**
- **Modbus TCP 端口**（默认 502）
- **从站地址**：`1,2,3,4,5,6,7,8`（逗号分隔，按实际填写）
- **轮询间隔**（默认 15 秒）

每台设备会生成 1 个 climate、4 个 sensor、1 个故障 binary_sensor。

## 接入前提

协议为 RS485 / Modbus RTU（9600, 8N1），HA 侧需要一个 **Modbus TCP 入口**：

1. 设备自带 WiFi 已内置 Modbus TCP 网关（监听 502）→ 直接填 IP + 502
2. 用 485 转 WiFi/以太网模块（USR-WIFI232、有人物联网、Elfin 等）把 485 转成 Modbus TCP
3. 串口服务器配置为 TCP Server 模式后接入

> 8 台设备接在同一条 485 总线上，每台设置不同从站地址（1–8），由同一个 Modbus TCP 网关统一转发。

## 模式映射

| HA | 寄存器值 |
| --- | --- |
| off | 开关机 = 0 |
| heat | 1 制热 / 4 地暖 / 5 制热+地暖 |
| cool | 2 制冷 / 6 制冷+地冷 |
| fan_only | 3 通风 |

预设（preset）：标准 / 地暖 / 制热+地暖 / 制冷+地冷
风速（fan_mode）：auto / super_low / low / medium / high / super_high

## 排障

- **cannot_connect**：确认网关 IP/端口可通、502 开放
- **某台设备无数据**：检查从站地址、485 A/B 接线、波特率 9600 8N1
- 故障码：bit0 内置温湿度出错、bit1 内探出错、bit2 结露保护
