iorgane 智能水杯是通过 BLE 与手机通信。

以下是通过对 APP 逆向以及一些 BLE 工具进行分析。

# Overview

## Service

该水杯共有4个 Service：

| UUID | 描述 | 说明 |
| --- | --- | --- |
| 00001800-0000-1000-8000-00805f9b34fb | Generic Access | BLE 标准实现 |
| 00001801-0000-1000-8000-00805f9b34fb | Generic Attribute | BLE 标准实现 |
| **0000fff0-0000-1000-8000-00805f9b34fb** | | 关键服务，与杯子相关指令与信息都在这个 Service 上 |
| f000ffc0-0451-4000-b000-000000000000 | TI SensorTag OvertheAir Download | TI 实现 |

## Characteristic

以下仅阐述 UUID 为 `0000fff0-0000-1000-8000-00805f9b34fb` 服务中的 Characteristic

| UUID | 描述 |
| --- | --- |
| 0000fff4-0000-1000-8000-00805f9b34fb | NOTIFY, READ |
| 0000fff5-0000-1000-8000-00805f9b34fb | WRITE |

# 指令分析

以下数据皆为字节数组格式，英文字符表示变量名

## 来自 `yjrcup.apk` 的分析

### 设定计划喝水量（猜测）

发送数据：`[83, 73, a, b]`
- `a = ml & 255`
- `b = (ml >> 8) & 255`
- `ml` 为计划喝水量

### 设定时间

逆向代码：

```java
// 数据体
byte[] data = new byte[6];
data[0] = 83;
data[1] = 84;
TimeUtils.intToBytes((int) ((System.currentTimeMillis() / 1000) + 28800), data, 2);

public static void intToBytes(int n, byte[] array, int offset) {
 array[offset] = (byte) (n & 255);
 array[offset + 1] = (byte) ((n >> 8) & 255);
 array[offset + 2] = (byte) ((n >> 16) & 255);
 array[offset + 3] = (byte) ((n >> 24) & 255);
}
```

### 设定闹钟

### 设定参数

### 绑定杯子

输入数据：`[83, 74] + num`
- num 同样也是字节数组，由字符串转换得到（`.getBytes()`），猜测为手机号

### 电量

输入数据：`[83, 70]`

但在测试中，NOTIFY 并没有返回数据，而是返回了 `SH0`，大概率为杯子问题。

### 设置名称

输入数据：`[66, 78, 43] + name`
- name 为字符串转换得到的字节数组

测试中，杯子对此无反应

### 校准水杯

输入数据：`[83, -90]`
- 杯子为空杯时，校准重力传感器

## 对 `com.example.iorgane_3.0_3.apk` 分析

关键文件在 `com.example.iorgane.service.BleService`

### 主动同步水杯

输入数据：`[83, 68]`

### 应答水杯

输入数据：`[83, 69]`

### 取消饮水提醒

输入数据：`[83, 66, 00, 00, 00, 00]`

### 用户解绑（猜测，大概率不是）

输入数据：`[83, 75] + username`
- `username` 为字符串转换的字符数组，用户名 