# 对 iorgane 智能水杯的分析

## 硬件

Ble 芯片：CC2540

猜测主控为 STM32 系列

### 传感器

- 重力传感器，用于获取水量
  - 针脚定义（猜测）：
    - 黑：Pwr+
    - 白：Pwr-
    - 红：Data+
    - 绿：Data-
- LCD
  - 似乎为0.96寸
  - 24 Pin
- 温度传感器 +　电容按键
  - 针脚定义（猜测）
    - 温度传感器 3 pins
    - 电容按键 2 pin

## 软件

目前在网上找到了两个版本的 Android APP

- [yjrcup.apk](https://files.catbox.moe/lolvkb.apk)
  - MD5: c668d0c3bddcef725a40bd4c0a8ff8c1
  - 未混淆
  - 有些 BLE 指令无法工作
- [com.example.iorgane_3.0_3.apk](https://files.catbox.moe/2dpc79.apk)
  - MD5: e1d4f8ce4ebca4f4ad54f5f4f272dfd9
  - 大部分已混淆
  - 无法通过 ADB 启动 `ActSetting` Activity

由于运营公司倒闭，APP 内无法注册，但是可使用 ADB 直接运行 `ActSetting` Activity（仅在 yjrcup.apk 成功），这样可以进行绑定水杯等操作。