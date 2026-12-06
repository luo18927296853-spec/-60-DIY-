# 猫耳桌面墨水屏

ESP32-C3 驱动 4.2 英寸黑白墨水屏，显示北京时间、公历、农历、长沙天气和八条待办。手机在同一 Wi-Fi 下可以编辑中文待办、勾选和修改人物的对话框。

- [硬件采购、接线及装配记录](docs/build.md)
- [60 元内预算和三种供电教程](docs/power-and-budget.md)
- [当前固件](firmware/desktop_eyes_sleep/desktop_eyes_sleep.ino)
- [无动画的网页待办备用固件](firmware/desktop_phone_web/desktop_phone_web.ino)
- [外壳打印文件与 SolidWorks 零件](case/)

## 烧录与使用

1. Arduino IDE 选 ESP32C3 Dev Module，项目此前使用 Espressif Arduino-ESP32 4.0-cn 及 Huge APP 分区。
2. 安装 GxEPD2、Adafruit GFX Library、ArduinoJson 7、U8g2_for_Adafruit_GFX。
3. 打开当前固件，在本机填 2.4 GHz Wi-Fi 名称、密码及心知天气公钥和私钥。保持仓库里的占位值。
4. 用 USB 验证、上传。启动后等小板联网校时，手机连同一 Wi-Fi，在浏览器输入屏幕显示的 IP，前缀为 http://。
5. 网页可逐条保存、勾选或清空待办。文字与勾选状态保存在设备上，实物已通过重启测试。每条最多 20 字节。对话框最多 12 个字，留空保存可隐藏。

时钟在整分钟更新，人物交替睁眼与闭眼。闭眼显示 ZZZ。局刷试验导致黑屏，当前用全刷，切换仍可能闪动或有轻微残影。农历使用板载 2024–2050 年月表。网页供本地网络使用，没有登录；天气签名版尚未校验 TLS 证书。共享网络上不要填写敏感待办。

## 版本记录

USB 点亮 → 黑白版 Hello → 联网时钟与排版 → 心知天气 → BLE 英文和中文测试 → 双栏待办及完成进度 → 手机网页和断电保存 → 农历与可编辑对话框 → 整分钟睁闭眼与 ZZZ → 猫耳壳建模与开窗修正。

公开版固件使用自制几何像素猫。原始参考图及其衍生位图未随项目打包。


