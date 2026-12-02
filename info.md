<p align="center">
  <img src="assets/logo.png" alt="U8S 地冷温控器" width="300">
</p>

# U8S 地冷温控器

将 **U8S（U8Swifi-HDYH1 / U8S-DP）** 直流无刷一体式地冷控制器通过 **Modbus TCP** 接入 Home Assistant，一次配置最多 **8 台设备**。

适配最新版 Home Assistant（2024.x / 2025.x / 2026.x），全 UI 配置，无需改 YAML。

## 包含实体

- **climate**：开关机、制热 / 制冷 / 通风、地暖·地冷预设、6 档风速、5–35℃ 目标温度
- **sensor**：室内温度、室内湿度、外探温度、露点温度
- **binary_sensor**：故障报警（温湿度出错 / 内探出错 / 结露保护）
- climate 属性附带 8 路继电器输出状态与故障明细

## 快速开始

1. HACS 添加本仓库为自定义集成并安装，或手动复制 `custom_components/u8s_climate`
2. 重启 Home Assistant
3. 设置 → 设备与服务 → 添加集成 → 搜索 **U8S**
4. 填写 Modbus TCP 网关 IP、端口（默认 502）、从站地址（如 `1,2,3,4,5,6,7,8`）

## 前提

设备为 RS485 / Modbus RTU（9600, 8N1），需通过 Modbus TCP 网关（设备自带 WiFi 网关或 485 转 WiFi/以太网模块）接入。8 台设备挂同一 485 总线，从站地址分别设为 1–8。
