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

## Descriptors


# 指令分析

