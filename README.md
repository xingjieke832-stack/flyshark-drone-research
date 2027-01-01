<div align="center">

<img src="assets/project-hero.svg" alt="Flyshark · UAV research and autonomous navigation" width="100%" />

# Flyshark 无人机自主导航研究

**视觉惯性定位 · 飞控通信 · 路径规划 · 自主导航**

[阶段成果](#阶段成果与实验验收)　·　[技术栈](#技术栈--tech-stack)　·　[系统架构](#系统架构)　·　[仿真复现](#仿真复现入口)

</div>

大学生创新创业训练项目。以 Flyshark / Fast-Drone-250 的 ROS1 参考工程为复刻基础，围绕视觉定位、飞控通信和自主导航建立可重复的验证路径。

**成果速览**

- **源码基线与模块索引**：已记录原始归档 SHA-256，梳理相机、定位、规划、控制与单机仿真的关键入口。
- **30 天复现实验计划**：覆盖 ROS1 基础、EGO-Planner 仿真、D430 / IMU 数据和 VINS-Fusion 定位，配有实操手册与验收记录。
- **5 项初始研究任务**：把源码追踪、环境检查、发布订阅、单机仿真及硬件核查转化为可追踪的工程任务。

[源码基线](仓库创建与维护/03_源码基线与依赖.md) · [30 天实验计划](一个月项目推进计划/01_30天推进计划.md) · [实验任务](https://github.com/xingjieke832-stack/flyshark-drone-research/issues)

## 技术栈 · Tech stack

**无人机参考工程与导航**

![ROS1 Noetic](assets/badges/ros1.svg) ![PX4](assets/badges/px4.svg) ![MAVROS](assets/badges/mavros.svg) ![RealSense D435](assets/badges/realsense.svg) ![VINS-Fusion](assets/badges/vins-fusion.svg) ![EGO-Planner](assets/badges/ego-planner.svg)

**工程环境**

![Ubuntu](assets/badges/ubuntu.svg) ![Git](assets/badges/git.svg) ![Bash](assets/badges/bash.svg)

**后续研究与学习方向**

![ROS2 Jazzy](assets/badges/ros2.svg) ![ORB-SLAM3](assets/badges/orb-slam3.svg) ![Autonomous Navigation](assets/badges/navigation.svg) ![Obstacle Avoidance](assets/badges/avoidance.svg) ![Person Following](assets/badges/following.svg)

## 系统架构

<p align="center"><img src="assets/architecture.svg" alt="Flyshark 参考工程数据流：D435 与飞控 IMU 进入 VINS-Fusion，位姿和深度输入 EGO-Planner，轨迹指令经控制接口返回 MAVROS" width="100%" /></p>

<details>
<summary>展开 Mermaid 架构说明</summary>


```mermaid
flowchart LR
    D430[D430 相机] -->|双目红外| RS[RealSense ROS]
    RS -->|图像| V[VINS-Fusion]
    PX[PX4 飞控] -->|MAVLink| MR[MAVROS]
    MR -->|IMU| V
    RS -->|深度| E[EGO-Planner]
    V -->|位姿| E
    E -->|轨迹与位置指令| C[控制接口]
    C --> MR
    S[单机仿真] -->|仿真里程计与环境| E
```

</details>

该图整理了参考工程的数据流，真机接口和具体话题须在对应环境中核对。

## 阶段成果与实验验收

<p align="center"><img src="assets/research-progress.svg" alt="已完成源码基线校验、30 天研究计划和 5 个初始 GitHub 任务的工程准备" width="100%" /></p>

- **源码基线已整理。** 已记录原始 Flyshark 归档 SHA-256，定位启动脚本、规划管理、仿真、视觉定位与控制模块入口。详见 [源码基线与参考依赖](仓库创建与维护/03_源码基线与依赖.md)。
- **30 天可复现实验计划。** 包含 ROS 发布订阅、单机仿真、相机出图、IMU 频率、VINS 定位及 ROS2 入门；已配套 [实操手册](一个月项目推进计划/02_实操手册.md) 和 [源码地图](一个月项目推进计划/03_源码地图与参考资料.md)。
- **项目任务管理。** 已建立 5 项初始研究任务和 [实验验收记录](一个月项目推进计划/04_进度与验收记录.md)，用于后续保存轨迹、日志、频率测量及实物设备证据。

当前仓库展示的是已整理并核对的工程准备成果。仿真运行、定位性能和实机飞行指标待实际测量后更新。

## 当前状态

| 模块 | 已知状态 | 下一项可验证成果 |
| --- | --- | --- |
| 硬件 | 飞控（MicoAir743 V2 / PX4 1.15.4）、D430（`VID_8086&PID_0AD4`，USB 3.2、固件 5.12.7.191，无 RGB）、香橙派 5 已安装到位，电机电调装配及遥控设备待推进 | 香橙派 5 机载部署与实际尺寸复核 |
| ROS1 | Ubuntu 20.04.6 LTS + ROS1 Noetic 虚拟机已跑通，已配置 `realsense2_camera 2.3.2`、`mavros 1.20.0`、`VINS-Fusion`、`ego_planner` | 发布订阅基础练习与参数对比 |
| EGO-Planner | 单机随机森林仿真已跑通（RViz 选点轨迹已验证） | `map/obs_num` 参数对比与 3 次重复尝试记录 |
| 视觉定位 | D430 双目红外/深度 30.03–30.05 Hz + 飞控 IMU 190 Hz + VINS-Fusion 15.00 Hz 位姿已实测跑通，并录存 14.7 s 同步 `rosbag` | 香橙派 5 端复测与离线回放评估 |
| ROS2 / ORB-SLAM3 | 申报研究方向，尚待独立评估与验证 | Jazzy 入门实验、定位接口对照 |
| 人物跟随 | 后续研究需求 | 目标定义、离线或仿真验证方案 |

状态依据工作区已有一个月计划，运行结果仍待实测。进展以实际日志、截图和测试记录为准。

## 仿真复现入口

在已按[实操手册](一个月项目推进计划/02_实操手册.md)建立的 ROS1 Noetic 仿真工作空间中，先确认包路径，再启动官方单机仿真：

```bash
source /opt/ros/noetic/setup.bash
source "$HOME/flyshark_sim_ws/devel/setup.bash"
unset ROS_IP ROS_HOSTNAME
export ROS_MASTER_URI=http://localhost:11311
rospack find ego_planner
roslaunch ego_planner single_run_in_sim.launch
```

在 RViz 中选择有效目标，配合 `rostopic list`、里程计与轨迹话题核对消息链路。仿真环境搭建、参数对比和验收要求见[实操手册](一个月项目推进计划/02_实操手册.md)及[实验记录](一个月项目推进计划/04_进度与验收记录.md)。以上为参考工程的复现入口，实际运行结果尚待记录。

## 从哪里开始

- [30 天推进计划](一个月项目推进计划/01_30天推进计划.md) — 每日目标与提交证据。
- [实操手册](一个月项目推进计划/02_实操手册.md) — 环境、ROS、仿真、相机和定位实验。
- [源码地图](一个月项目推进计划/03_源码地图与参考资料.md) — 本地文件与上游参考资料对应关系。
- [进度与验收记录](一个月项目推进计划/04_进度与验收记录.md) — 真实进度、实验结果及问题清单。
- [项目开发目录](项目开发/README.md) — 后续团队自主编写的代码、仿真扩展及配置。
- [仓库维护指南](仓库创建与维护/00_仓库创建说明.md) — 本次创建过程及 Git 工作方法。
- [GitHub 任务清单](https://github.com/xingjieke832-stack/flyshark-drone-research/issues) — 已创建 5 项初始研究任务，逐项记录进展。

本地原始资料位于 `Flyshark_drone无人机资料/Flyshark_drone无人机资料/`。仓库内的源码地图包含指向这些本地资料的链接，在线浏览时可根据路径定位到本地工作区。上游链接见[参考基线与依赖](仓库创建与维护/03_源码基线与依赖.md)。

## 研究推进原则

1. 先跑通 ROS1 Noetic 参考工程的单机仿真，记录实际环境和版本。
2. 在工作台上验证 D430、IMU 和定位输出，建立可复现实验资料。
3. 在独立环境中学习 ROS2 Jazzy，对照定位、规划和控制接口后逐步推进申报路线。
4. 每次只调整一个有明确目的的模块或参数，保存修改记录、测试结果和可回退的 Git 提交。

本仓库为公开研究仓库。引用与改动第三方源码时保留其许可证、版权和来源说明，原始参考包在本地管理。

---

<p align="center"><sub><a href="https://github.com/xingjieke832-stack">xiaoxin · 项目作品集</a>　·　<a href="assets/badges/ATTRIBUTION.md">徽章来源</a></sub></p>
