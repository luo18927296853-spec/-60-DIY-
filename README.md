# 猫耳桌面墨水屏

基于 **ESP32-C3** 与 **4.2 英寸黑白电子纸**的桌面信息终端。设备以 USB 供电运行，通过同一局域网内的手机浏览器管理待办。仓库包含 Arduino 固件、硬件接线、供电方案以及可编辑的外壳模型。

## 系统架构

| 层级 | 实现 |
| --- | --- |
| 显示 | 400 × 300 黑白面板，经 SPI 驱动。使用 GxEPD2 兼容驱动和 U8g2 中文字库 |
| 时间与日历 | 通过 NTP 获取网络时间，按北京时间显示。公历与农历在设备端换算，农历数据表覆盖 2024–2050 年 |
| 天气 | 通过心知天气逐日预报接口获取长沙天气与最高、最低温度 |
| 交互 | ESP32-C3 提供局域网网页，可编辑八条待办、切换完成状态及修改人物对话框 |
| 数据持久化 | 使用 Preferences 将待办、完成状态与对话框文字写入设备闪存 |
| 机械结构 | 两件式 PLA 猫耳壳，包含偏置显示开窗、后盖定位边、底部 USB 走线槽 |

主界面按整分钟更新时间，同时切换人物眼睛状态。睁眼显示对话框，闭眼显示 ZZZ。调试时局部刷新曾出现黑屏，因此当前版本采用全屏刷新，刷新瞬间可能闪动。

## 复现步骤

1. 按[硬件与接线记录](docs/build.md)连接 ESP32-C3、墨水屏驱动板与排线。首次调试使用 USB 供电。
2. 在 Arduino IDE 打开[主固件](firmware/desktop_eyes_sleep/desktop_eyes_sleep.ino)，选择 **ESP32C3 Dev Module** 与 **Huge APP** 分区。本项目原型使用 Espressif Arduino-ESP32 4.0-cn。
3. 安装 **GxEPD2、Adafruit GFX Library、ArduinoJson 7、U8g2_for_Adafruit_GFX**。在本机填写 2.4 GHz Wi-Fi 及心知天气配置，验证编译后上传。
4. 等待设备校时。手机连同一个 Wi-Fi，在浏览器输入屏幕所示的 IP 地址，使用 `http://` 访问待办页。
5. 验证显示和交互后，再按毫米、100% 原尺寸切片打印[前壳与后盖](case/)。

## 供电与预算

整机采购**目标低于 60 元人民币**。预算按实际成交价、运费和打印费计算，并根据可复用配件调整。已实测 USB 常插供电。3.7 V 电池配升压模块、5 V 成品小充电宝均已记录接线方案，完整带载测试尚未完成。详见[预算与三种供电教程](docs/power-and-budget.md)。

## 验证范围

- 实机已验证黑白显示、联网校时、心知天气、手机网页编辑与勾选，以及待办状态断电后保留。
- 公开版改用自制像素猫，替换后的固件尚未重新烧录验证。
- 外壳已导出 SolidWorks 原生零件与 STL，修正版开窗尚未实物试装。
- 局域网网页目前没有登录认证。天气请求使用签名，测试版暂未校验服务器证书。仓库中的 Wi-Fi 密码和天气密钥均为占位值。

## 实机排查记录

开发中对 USB 重连、分区容量、无线连接、中文字块和电子纸刷新逐项做了对照测试。详见[工程迭代与故障排查](docs/troubleshooting.md)，其中记录了现象、候选原因、验证方式和处理结果。

## 文件索引

| 路径 | 内容 |
| --- | --- |
| [`docs/build.md`](docs/build.md) | 采购清单、GPIO 接线、点亮排查与装壳 |
| [`docs/power-and-budget.md`](docs/power-and-budget.md) | 材料预算与三种供电方案 |
| [`firmware/desktop_eyes_sleep/`](firmware/desktop_eyes_sleep/) | 主固件，包含网页待办、对话框与整分钟状态切换 |
| [`firmware/desktop_phone_web/`](firmware/desktop_phone_web/) | 静态人物版备用固件 |
| [`docs/troubleshooting.md`](docs/troubleshooting.md) | 实机问题、排查假设和验证结果 |
| [`case/`](case/) | 修正版前壳、配套后盖的 STL 和 SLDPRT |
