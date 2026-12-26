<div align="center">
  <img src="assets/banner.svg" width="100%" alt="Xing Dong — Embedded Systems, Robotics, Linux" />
</div>

<div align="center">

[![STM32](https://img.shields.io/badge/STM32-FreeRTOS-03234B?style=for-the-badge&logo=stmicroelectronics&logoColor=white)](#)
[![ROS](https://img.shields.io/badge/ROS1%20%2F%20ROS2-22314E?style=for-the-badge&logo=ros&logoColor=white)](#)
[![eBPF](https://img.shields.io/badge/eBPF-CO--RE-FF9900?style=for-the-badge&logo=linux&logoColor=white)](#)
[![Linux](https://img.shields.io/badge/Linux-Jetson%20Nano-FCC624?style=for-the-badge&logo=linux&logoColor=black)](#)
[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](#)
[![C++](https://img.shields.io/badge/C%2B%2B17-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)](#)

</div>

<h1 align="center">Hey, I'm Xing Dong</h1>

<p align="center">
  <b>Mechatronics Engineering (2027)</b> · I build embedded systems that can be measured, reproduced, and explained.<br/>
  STM32 / FreeRTOS · ROS1 / ROS2 · Jetson Nano · Linux eBPF · jetrover autonomy
</p>

---

## What I'm building

<table>
<tr>
<td width="50%" valign="top">

### 🚀 JetRover Autonomy
<img src="assets/nav_route.png" alt="JetRover autonomy" width="100%" />

**ROS1 · Jetson Nano · 2D LiDAR · AMCL · DWA**

- 10 × 4 waypoint runs: **95% targets**, **80% full missions**
- **0.15 m** endpoint error · 4.6 m loop with **0.58 m** open-loop odom drift
- Solved TF conflict, TEB narrow-corridor deadlock, `/scan_front` costmap
- [Repository →](https://github.com/xingd5478-ctrl/jetrover-autonomy) · [Live site →](https://xingd5478-ctrl.github.io/jetrover-autonomy/)

</td>
<td width="50%" valign="top">

### 🧭 STM32 + JetRover IMU
**FreeRTOS · 100 Hz · six-axis**

- **5 FreeRTOS tasks**, 40-byte frame + CRC16
- 2 h / **720k frames**; Allan variance / R-Q mapping
- JetRover: 100 Hz self + 50 Hz car IMU; E0–E5/E7
- 90° heading PID: **0.03° overshoot**, 3.97 s settling
- [Early STM32 repo →](https://github.com/xingd5478-ctrl/STM32-MPU6050-System) · JetRover dual-IMU E0–E5/E7: graduation project (2026)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🛡️ eBPF Robot Safety
**C/eBPF · Go · Linux · CO-RE**

- loop / serial / sched runtime monitoring
- sched tracepoint **CO-RE**; 46/46 verification tests
- 100 Hz simulated loop benchmark: fault **5 critical / P95 7.3 ms**
- CPU pinning isolation: **0 events**
- [Repository →](https://github.com/xingd5478-ctrl/ebpf-robot-safety)

</td>
<td width="50%" valign="top">

### 🎛️ Open-source control
**Simulink · MATLAB · MIT**

- **93★ / 19 forks** Simulink control tutorial
- 43 bilingual lessons + 12 reusable control blocks
- PID / LQR / Kalman / EKF / MPC / sliding mode
- [Repository →](https://github.com/xingd5478-ctrl/simulink-control-tutorial)

</td>
</tr>
</table>

---

## How I work

```mermaid
flowchart LR
    A["STM32<br/>FreeRTOS · 100 Hz"] --> B["Frames<br/>0xBADD · CRC16"]
    B --> C["ROS<br/>ROS1 / ROS2"]
    C --> D["Jetson Nano<br/>AMCL · DWA · LiDAR"]
    E["Linux"] --> F["eBPF<br/>CO-RE · ring buffer"]
    F --> G["Go collector<br/>HTTP API"]
    D --> H["Measured results<br/>failures + limits"]
    G --> H
```

- **Measure the real thing.** Logs, CSVs, camera/tape checks, not just demos.
- **Keep the failure cases.** Run 09/10 planning failures, magnetometer failure, yaw unobservable.
- **Write evidence.** Every big number lives in a CSV/JSON or a test log.
- **Explain the boundary.** No “physical E-stop” unless it is physically true.

---

## Now

- **2027.01 onwards:** available for full-time internship
- **Target:** robotics base software / Linux systems / embedded software / sensor validation
- **Current work:** JetRover navigation + dual-IMU validation + eBPF runtime observability
- **Open source:** 100+ stars across repositories as of Dec 2026, including **93★ / 19 forks** Simulink tutorial

---

## Links

<p>
  <a href="https://github.com/xingd5478-ctrl?tab=repositories"><img src="https://img.shields.io/badge/GitHub-Repositories-181717?style=for-the-badge&logo=github&logoColor=white" alt="Repositories"></a>
  <a href="https://xingd5478-ctrl.github.io/vibe-lab"><img src="https://img.shields.io/badge/Portfolio-vibe--lab-22C55E?style=for-the-badge&logo=githubpages&logoColor=white" alt="Portfolio"></a>
  <a href="mailto:1462134726@qq.com"><img src="https://img.shields.io/badge/Email-1462134726%40qq.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
</p>

<p align="center">
  <i>“The interesting part is not making it move — it is knowing how and why it moves.”</i>
</p>
