# 2026 嵌入式竞赛 · 无人机移动起降基站

2026 全国大学生嵌入式芯片与系统设计竞赛 · 团队项目

这是一个基于 RK3588 / ELF2 的无人机移动起降基站。平台使用麦克纳姆轮底盘，可实时建图、按目标点导航，并在遥控端集中显示无人机遥测数据。

**我的职责是 ROS 2 建图与导航、Qt 触控上位机、STM32 底盘运动开发。**

## 比赛视频

[![移动基站实车进行 Nav2 导航，点击观看完整比赛视频](./demo-cover.jpg)](./competition-demo.mp4)

[播放完整视频（2 分 58 秒）](./competition-demo.mp4) · [下载 MP4](https://raw.githubusercontent.com/Mind2Real11/embedded-competition-2026/main/competition-demo.mp4)

| 时间 | 演示内容 |
| --- | --- |
| 00:15 | 远程控制、实时建图和地图保存 |
| 00:45 | Nav2 目标点导航、绕障和实车跟踪 |
| 01:35 | Qt 遥测监控与交互 |
| 02:30 | 团队联合演示无人机与移动起降平台 |

## 我的贡献

| 模块 | 我负责的开发 | 演示中的结果 |
| --- | --- | --- |
| **ROS 2 建图与导航** | 在车端 ELF2 集成 Cartographer 2D 和 Nav2 MPPI，通过 ROS 2–MQTT 桥接下发 `/cmd_vel`，接入里程计和 IMU 反馈。 | 实车生成并保存地图，接收目标点并绕障行驶。 |
| **Qt 触控上位机** | 在遥控端 ELF2 使用 Qt 6 WebEngine 加载本地界面，以 WebChannel 连接 C++ 后端，接入星闪串口遥测。 | 在触摸屏显示温湿度、CO₂、颗粒物、气压及设备状态。 |
| **STM32 底盘运动** | 开发四麦克纳姆轮的速度解算与执行逻辑，通过 ESP32 网关接收连续速度指令，并处理停止命令与状态反馈。 | 实车支持前后、横移、旋转和复合运动，为 Nav2 提供全向底盘。 |

![Qt 遥测监测页，显示环境数据和串口状态](./qt-telemetry.jpg)

## 系统架构

```mermaid
flowchart LR
    N["车端 ELF2<br/>ROS 2 · Cartographer · Nav2"]
    M["MQTT 与串口网关<br/>ESP32"]
    S["底盘控制<br/>STM32 · 麦克纳姆轮"]
    Q["遥控端 ELF2<br/>Qt 6 · WebEngine · C++"]
    T["无人机遥测<br/>星闪串口"]
    N <-->|速度指令与状态反馈| M
    M <-->|UART| S
    T --> Q
    classDef software fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef hardware fill:#dcfce7,stroke:#15803d,color:#14532d
    class N,Q software
    class M,S,T hardware
```

[查看技术摘要](./technical-overview.md) · [返回个人作品集](https://github.com/Mind2Real11)
