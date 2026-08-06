# Franka GraspNet Reproduction Guide

这个仓库不是原始 `graspnet-baseline` 的直接镜像，而是一个已经改造成 **Franka FR3 + eye-in-hand 相机 + GraspNet / FoundationStereo** 的本地复现工程。

这份 README 只讲一件事：

如何把当前仓库在本地完整复现起来，并且知道每个脚本、每个相机配置、每个抓取模式到底在做什么。

---

## 1. 项目目标

这个项目的目标是完成下面两类能力：

1. 离线或半在线地查看点云、抓取候选、预抓取位姿。
2. 连接真实 Franka FR3，让机械臂基于相机观测执行 6-DoF 抓取。

当前仓库支持两条视觉链路：

1. **RealSense RGB-D + GraspNet**
2. **RealSense IR 双目 / ZED 双目 + FoundationStereo + GraspNet**

当前仓库也支持两类相机：

1. `realsense`
2. `zed` / `zedmini`

相机选择逻辑在 [franka_graspnet/camera_factory.py](/home/mscape/franka-graspnet/franka_graspnet/camera_factory.py)。

---

## 2. 仓库结构

最重要的目录和文件如下：

- [scripts/](/home/mscape/franka-graspnet/scripts)  
  所有可直接运行的 demo 入口。
- [franka_graspnet/realsense.py](/home/mscape/franka-graspnet/franka_graspnet/realsense.py)  
  RealSense RGB-D 相机封装。
- [franka_graspnet/stereo_realsense.py](/home/mscape/franka-graspnet/franka_graspnet/stereo_realsense.py)  
  RealSense IR 双目封装，用于 FoundationStereo。
- [franka_graspnet/zed_camera.py](/home/mscape/franka-graspnet/franka_graspnet/zed_camera.py)  
  ZED / ZED Mini RGB-D 与双目封装。
- [franka_graspnet/graspnet_infer.py](/home/mscape/franka-graspnet/franka_graspnet/graspnet_infer.py)  
  点云构建、平面过滤、GraspNet 推理、抓取筛选。
- [franka_graspnet/franka_controller.py](/home/mscape/franka-graspnet/franka_graspnet/franka_controller.py)  
  Franka 机械臂控制、手眼外参、抓取执行。
- [scripts/franky_graspnet_rs_demo.py](/home/mscape/franka-graspnet/scripts/franky_graspnet_rs_demo.py)  
  当前最常用的真实抓取入口，支持验证、预览、只移动到抓取点上方等模式。
- [scripts/franky_graspnet_fs_demo.py](/home/mscape/franka-graspnet/scripts/franky_graspnet_fs_demo.py)  
  FoundationStereo 抓取入口。
- [scripts/franky_pregrasp_tune.py](/home/mscape/franka-graspnet/scripts/franky_pregrasp_tune.py)  
  抓取点上方人工微调脚本，用于诊断手眼/TCP 偏差。

---

## 3. 已验证环境

这是当前仓库代码实际对应的环境假设：

- Ubuntu 22.04
- CUDA 12.4
- Python 3.12
- PyTorch 2.6.0
- Open3D
- Franka 控制库：`franky-control`
- 相机：
  - Intel RealSense D435 / D435i
  - ZED Mini / ZED

如果你的环境和这里差得太多，尤其是下面这些项：

- Python 版本
- Torch 版本
- CUDA 版本
- RealSense SDK / pyrealsense2
- ZED SDK / pyzed

那么先不要急着跑机器人，先只做 `startup_check` 和点云验证。

---

## 4. 环境安装

### 4.1 创建 conda 环境

建议直接使用独立环境，例如：

```bash
source /home/mscape/miniconda3/etc/profile.d/conda.sh
conda create -n franka_grasp python=3.12 -y
conda activate franka_grasp
```

### 4.2 安装 PyTorch

当前仓库默认按 CUDA 12.4 对齐：

```bash
pip install torch==2.6.0 torchvision==0.21.0 --index-url https://download.pytorch.org/whl/cu124
```

### 4.3 安装基础 Python 依赖

```bash
pip install -r requirements.txt
pip install setuptools==78.0.1
```

[requirements.txt](/home/mscape/franka-graspnet/requirements.txt) 当前内容很精简，主要包括：

- `tensorboard`
- `numpy`
- `scipy`
- `open3d`
- `Pillow`
- `tqdm`

### 4.4 安装 Franka 控制依赖

```bash
pip install franky-control
```

如果这里安装失败，通常是 `libfranka` 相关系统依赖没有对上，需要先保证本机 Franka 控制环境是正常的。

### 4.5 安装 RealSense 依赖

```bash
pip install pyrealsense2
```

注意：

- `pyrealsense2` 能装上，不等于相机一定能稳定出帧。
- 真正稳定与否，要靠后面的 `startup_check` 以及实际点云验证确认。

### 4.6 安装 PointNet2 / knn / graspnetAPI

```bash
cd pointnet2
python setup.py install
cd ..

cd knn
python setup.py install
cd ..

cd graspnetAPI
pip install .
cd ..
```

### 4.7 安装 FoundationStereo 依赖

如果你要跑 FoundationStereo 链路，再额外安装：

```bash
pip install -r requirements_fs.txt
```

[requirements_fs.txt](/home/mscape/franka-graspnet/requirements_fs.txt) 当前包括：

- `omegaconf`
- `transformations`
- `timm`
- `einops`
- `huggingface-hub`
- `xformers==0.0.29.post2`

---

## 5. 模型权重准备

### 5.1 GraspNet 权重

仓库默认使用：

- `checkpoints/graspnet/checkpoint-rs.tar`
- `checkpoints/graspnet/checkpoint-kn.tar`

### 5.2 FoundationStereo 权重

仓库默认示例路径：

- `checkpoints/foundation_stereo/11-33-40/model_best_bp2.pth`

推荐整理成如下结构：

```text
checkpoints/
├── foundation_stereo
│   ├── 11-33-40
│   │   ├── cfg.yaml
│   │   └── model_best_bp2.pth
│   └── 23-51-11
│       ├── cfg.yaml
│       └── model_best_bp2.pth
└── graspnet
    ├── checkpoint-kn.tar
    └── checkpoint-rs.tar
```

如果权重路径不对，最先报错的通常是：

- `torch.load(...)` 找不到 checkpoint
- FoundationStereo 初始化失败

---

## 6. 相机配置逻辑

### 6.1 当前支持的相机类型

入口脚本都通过 [franka_graspnet/camera_factory.py](/home/mscape/franka-graspnet/franka_graspnet/camera_factory.py) 加载相机参数。

可选值：

- `--camera_type realsense`
- `--camera_type zed`
- `--camera_type zedmini`

默认是：

```bash
--camera_type realsense
```

### 6.2 RealSense RGB-D 逻辑

[franka_graspnet/realsense.py](/home/mscape/franka-graspnet/franka_graspnet/realsense.py) 当前逻辑不是死绑一个 profile，而是：

1. 先尝试“仓库想要的请求配置”
2. 如果拿不到可用深度，再自动回退到设备上真实同时支持的 color/depth 公共 profile

重点：

- 颜色流格式：`rgb8`
- 深度流格式：`z16`
- 默认对齐：`depth -> color`
- 启动后会检查深度帧是否“真的有可用深度”，不是只看是否成功打开 pipeline

这也是为什么你可能看到类似这样的日志：

```text
Opened camera: Intel RealSense D435 serial: 419522070665 profile: common_640x480_30
```

或者：

```text
Opened camera: Intel RealSense D435 serial: 419522070665 profile: requested
```

或者别的 fallback 名称。

### 6.3 RealSense IR 双目逻辑

[franka_graspnet/stereo_realsense.py](/home/mscape/franka-graspnet/franka_graspnet/stereo_realsense.py) 用于 FoundationStereo 模式。

它会启动：

- IR 左目
- IR 右目
- color
- depth

并做这些事：

- 提取左右 IR 内参
- 构建畸变校正映射
- 对 depth 对齐到 color
- 提供 `IR -> Color` 外参

### 6.4 ZED / ZED Mini 逻辑

[franka_graspnet/zed_camera.py](/home/mscape/franka-graspnet/franka_graspnet/zed_camera.py) 支持：

- RGB-D 模式
- 原生点云预览
- 双目 / 深度模式切换

常用参数包括：

- `--zed_resolution HD720`
- `--zed_depth_mode NEURAL_LIGHT`
- `--zed_min_depth 0.2`
- `--zed_max_depth 3.0`

如果你使用 ZED SDK，需要保证：

- ZED SDK 已安装
- Python API `pyzed.sl` 在当前环境可导入
- 校准文件和 SDK 路径正常

---

## 7. 手眼标定与末端参数

### 7.1 手眼参数存放位置

当前默认手眼参数硬编码在：

[franka_graspnet/franka_controller.py](/home/mscape/franka-graspnet/franka_graspnet/franka_controller.py)

包括两套默认值：

- `DEFAULT_REALSENSE_CAM2GRIPPER_ROTATION`
- `DEFAULT_REALSENSE_CAM2GRIPPER_TRANSLATION`
- `DEFAULT_ZEDMINI_CAM2GRIPPER_ROTATION`
- `DEFAULT_ZEDMINI_CAM2GRIPPER_TRANSLATION`

### 7.2 工具坐标偏移

同一个文件中还定义了：

- `DEFAULT_TOOL_IN_EE`
- `DEFAULT_GRASP_POINT_CORRECTION_IN_EE`

它们分别决定：

1. 夹爪工具点相对于末端法兰的偏移
2. 对抓取点做额外人工修正

### 7.3 运行时微调参数

真实抓取入口支持在命令行临时加偏移：

- `--ee_offset_x_m`
- `--ee_offset_y_m`
- `--ee_offset_z_m`

这 3 个量会在 EE 坐标系中加入修正，适合你在“抓取框看起来对，但机械臂总是偏一点”时做快速补偿。

---

## 8. 推荐复现顺序

强烈建议按下面顺序来，不要一上来直接抓。

### 第一步：只检查环境能否启动

```bash
source /home/mscape/miniconda3/etc/profile.d/conda.sh
conda activate franka_grasp
MPLCONFIGDIR=/tmp/matplotlib python scripts/franky_graspnet_rs_demo.py --startup_check
```

如果你用 ZED Mini：

```bash
MPLCONFIGDIR=/tmp/matplotlib python scripts/franky_graspnet_rs_demo.py --camera_type zedmini --zed_resolution HD720 --startup_check
```

这一步只验证：

- 相机能否打开
- 内参能否读取
- GraspNet 权重能否加载

不会连机器人执行动作。

### 第二步：只看点云和抓取候选，不动机器人

```bash
MPLCONFIGDIR=/tmp/matplotlib python scripts/franky_graspnet_rs_demo.py --validate_only --skip_robot
```

这一步会：

- 采集当前 RGB-D
- 生成点云
- 跑 GraspNet
- 在 Open3D 显示点云和抓取候选
- 在终端打印最优抓取的 `camera_xyz` 和姿态轴

如果你此时点云就是散的，先不要继续抓取。

### 第三步：只移动到抓取点上方

```bash
MPLCONFIGDIR=/tmp/matplotlib python scripts/franky_graspnet_rs_demo.py --dry_run_approach
```

这一步会：

- 抓取预测
- 计算目标位姿
- 只移动到预抓取位姿
- 不下压
- 不闭爪

这是最关键的“手眼 / TCP 对位检查”步骤。

### 第四步：真实抓取

```bash
MPLCONFIGDIR=/tmp/matplotlib python scripts/franky_graspnet_rs_demo.py
```

---

## 9. 主要入口脚本说明

### 9.1 `scripts/graspnet_demo.py`

纯 GraspNet 示例，不接真实相机和机器人。

### 9.2 `scripts/fs_demo.py`

纯 FoundationStereo 示例。

### 9.3 `scripts/graspnet_rs_demo.py`

RealSense / ZED 的点云抓取候选演示，不控制 Franka。

### 9.4 `scripts/fs_rs_demo.py`

RealSense IR / ZED 双目 + FoundationStereo 的深度估计演示。

### 9.5 `scripts/graspnet_fs_rs_demo.py`

FoundationStereo + GraspNet 的组合演示，不控制 Franka。

### 9.6 `scripts/franky_graspnet_rs_demo.py`

当前最重要的真实抓取入口。

支持：

- `--startup_check`
- `--validate_only`
- `--skip_robot`
- `--dry_run_approach`
- `--pregrasp_preview`
- `--workspace_crop`
- `--plane_remove`
- `--min_grasp_height_m`

### 9.7 `scripts/franky_graspnet_fs_demo.py`

FoundationStereo 版本的真实抓取入口。

### 9.8 `scripts/franky_pregrasp_tune.py`

当你发现“抓取框位置看着对，但机器人总是偏一点”时，用它最合适。  
它会让机器人先停在抓取点上方，然后允许你通过键盘微调末端位置，并把最终补偿保存成 JSON。

---

## 10. `franky_graspnet_rs_demo.py` 常用参数

下面这些参数是当前工程里最常用、最值得理解的。

### 10.1 基础运行参数

- `--checkpoint_path`  
  GraspNet 权重路径。
- `--num_point`  
  送进网络的采样点数，默认 `20000`。
- `--num_view`  
  GraspNet 视角数，默认 `300`。
- `--collision_thresh`
- `--angle_threshold_deg`
- `--voxel_size`

### 10.2 点云过滤参数

- `--max_depth_m`  
  超过此深度的点直接丢弃。  
  对 RealSense，脚本里默认会把 `1.5` 自动放宽到 `3.0`。
- `--plane_remove` / `--no-plane_remove`  
  是否移除主支撑平面。
- `--plane_dist_thresh`  
  平面拟合的 RANSAC 阈值。
- `--min_grasp_height_m`  
  抓取点中心必须高于支撑平面至少这么多。
- `--workspace_crop`  
  是否使用预设矩形工作区裁剪。

### 10.3 真实抓取诊断参数

- `--pregrasp_preview`
- `--pregrasp_preview_ms`
- `--dry_run_approach`
- `--approach_offset_m`
- `--skip_robot`
- `--validate_only`

### 10.4 末端修正参数

- `--ee_offset_x_m`
- `--ee_offset_y_m`
- `--ee_offset_z_m`

### 10.5 相机参数

- `--camera_type`
- `--fps`
- `--rs_serial`
- `--zed_serial`
- `--zed_resolution`
- `--zed_depth_mode`
- `--zed_min_depth`
- `--zed_max_depth`

### 10.6 分辨率参数

当前 RGB-D demo 默认：

```bash
--width 1280 --height 720
```

但 RealSense 真正最终跑哪个 profile，仍然由设备支持能力决定。

---

## 11. 点云和抓取是如何生成的

### 11.1 RealSense RGB-D 路径

在 [franka_graspnet/realsense.py](/home/mscape/franka-graspnet/franka_graspnet/realsense.py) 中：

1. 打开 `color + depth`
2. 将 `depth` 对齐到 `color`
3. 取出 `rgb_image` 与 `depth_image`

在 [scripts/franky_graspnet_rs_demo.py](/home/mscape/franka-graspnet/scripts/franky_graspnet_rs_demo.py) 中：

1. 深度乘 `depth_scale` 转成米
2. 把超出 `max_depth_m` 的深度置 0
3. 送进 `GraspNetInfer.process_realsense_data(...)`

在 [franka_graspnet/graspnet_infer.py](/home/mscape/franka-graspnet/franka_graspnet/graspnet_infer.py) 中：

1. 用内参把深度图反投影成点云
2. 过滤 `depth == 0` 的点
3. 可选工作区裁剪
4. 可选主平面拟合 / 平面移除
5. 采样固定数量点
6. 送给 GraspNet

### 11.2 FoundationStereo 路径

在 [scripts/franky_graspnet_fs_demo.py](/home/mscape/franka-graspnet/scripts/franky_graspnet_fs_demo.py) 中：

1. 读取 RealSense IR 左右目或 ZED 双目
2. FoundationStereo 估计深度
3. 通过 `IR -> Color` 外参投影到颜色相机
4. 构建彩色点云
5. 送 GraspNet

### 11.3 抓取候选筛选逻辑

[franka_graspnet/graspnet_infer.py](/home/mscape/franka-graspnet/franka_graspnet/graspnet_infer.py) 当前筛选顺序是：

1. GraspNet 网络前向推理
2. 碰撞检测
3. NMS 去重
4. 按 score 排序
5. 垂直角筛选
6. 支撑平面高度筛选
7. 保留前 `top_k_grasps`
8. 默认取最优那个作为执行目标

如果高度筛选后一个都不剩，会打印：

```text
[Warning] No grasps remain after support-plane height filtering ...
```

这通常意味着：

- 物体太矮
- 桌面拟合过强
- 当前点云几乎全是桌面
- `min_grasp_height_m` 设得太大

---

## 12. RealSense 复现建议

如果你当前主要用 RealSense，推荐按这组命令先验证：

### 12.1 启动检查

```bash
source /home/mscape/miniconda3/etc/profile.d/conda.sh
conda activate franka_grasp
MPLCONFIGDIR=/tmp/matplotlib python scripts/franky_graspnet_rs_demo.py --startup_check
```

### 12.2 只看点云和抓取

```bash
MPLCONFIGDIR=/tmp/matplotlib python scripts/franky_graspnet_rs_demo.py --validate_only --skip_robot
```

### 12.3 只移动到抓取点上方

```bash
MPLCONFIGDIR=/tmp/matplotlib python scripts/franky_graspnet_rs_demo.py --dry_run_approach
```

### 12.4 正式抓取

```bash
MPLCONFIGDIR=/tmp/matplotlib python scripts/franky_graspnet_rs_demo.py
```

---

## 13. ZED Mini 复现建议

ZED Mini 入口与 RealSense 基本一致，只需要切相机类型：

### 13.1 启动检查

```bash
MPLCONFIGDIR=/tmp/matplotlib python scripts/franky_graspnet_rs_demo.py --camera_type zedmini --zed_resolution HD720 --startup_check
```

### 13.2 原生点云预览

```bash
MPLCONFIGDIR=/tmp/matplotlib python scripts/franky_graspnet_rs_demo.py --camera_type zedmini --raw_cloud_preview --max_depth_m 1.5
```

### 13.3 抓取验证

```bash
MPLCONFIGDIR=/tmp/matplotlib python scripts/franky_graspnet_rs_demo.py --camera_type zedmini --validate_only --skip_robot
```

### 13.4 正式抓取

```bash
MPLCONFIGDIR=/tmp/matplotlib python scripts/franky_graspnet_rs_demo.py --camera_type zedmini
```

---

## 14. 当前验证效果

当前仓库已经记录了两张更贴近真实运行结果的图：

### 14.1 Pre-grasp 预览

<p align="left">
  <img src="./assets/realsense_pregrasp_preview.png" alt="RealSense pregrasp preview" width="100%">
</p>

### 14.2 点云与抓取候选

<p align="left">
  <img src="./assets/realsense_pointcloud_result.png" alt="RealSense point cloud result" width="100%">
</p>

这些图说明当前工程并不只是“脚本能启动”，而是已经能做到：

- 抓取点回投到图像上
- 点云中显示抓取候选
- 基于真实场景做预抓取验证

---

## 15. 常见问题

### 15.1 `Frame didn't arrive within 5000`

这通常不是单纯代码逻辑错误，而是：

- RealSense 当前没有稳定出帧
- USB 链路不稳
- 相机刚被别的进程占用过
- 当前请求 profile 设备不稳定支持

先做：

1. 关掉所有占用相机的进程
2. 重新插拔相机
3. 重跑 `--startup_check`

### 15.2 `Couldn't resolve requests`

说明当前请求的相机流配置不被设备支持。  
对 RealSense，这通常和：

- 分辨率
- fps
- color/depth 是否同 profile

有关。

### 15.3 点云全是散点

优先排查：

1. 当前帧深度本身是否稳定
2. `max_depth_m` 是否过小
3. 是否开启了过强的工作区裁剪
4. 是否把桌面或大量点过滤掉了
5. 当前相机 profile 是否已经退化到很低质量模式

### 15.4 有点云但没有抓取框

这通常表示：

- 当前帧没有通过过滤的有效 grasp
- 平面高度过滤后候选全空了
- 角度过滤过严
- 点云里主要是桌面，不是物体

### 15.5 抓取框对，但机器人抓偏

这通常不是 GraspNet 本身的问题，而是：

- 手眼外参偏
- TCP / `TOOL_IN_EE` 偏
- 末端修正不够
- 当前抓取姿态约定和物理夹爪方向不一致

优先跑：

```bash
MPLCONFIGDIR=/tmp/matplotlib python scripts/franky_graspnet_rs_demo.py --dry_run_approach
```

再用：

```bash
MPLCONFIGDIR=/tmp/matplotlib python scripts/franky_pregrasp_tune.py
```

做人为微调。

---

## 16. 推荐排障顺序

如果真实抓取不对，不要混着调。按下面顺序查：

1. `startup_check` 是否通过
2. 点云是否清楚
3. 抓取框是否落在物体上
4. `dry_run_approach` 时机器人是否停在目标上方
5. 正式抓取时夹爪是否姿态正确
6. 夹爪闭合逻辑是否满足当前物体

也就是说，先分清问题属于：

1. 相机链路
2. 点云链路
3. 抓取候选链路
4. 手眼/TCP 链路
5. 机械执行链路

---

## 17. 本仓库和原始作者仓库的区别

这份仓库已经不是“直接照抄上游”了，而是加入了很多面向真实机器人调试的本地改造：

- 多相机统一入口
- RealSense 自动 fallback profile
- ZED / ZED Mini 支持
- `startup_check`
- `validate_only`
- `skip_robot`
- `dry_run_approach`
- `pregrasp_preview`
- 桌面平面过滤
- 支撑平面高度过滤
- 手动末端偏移修正
- 键盘微调预抓取位姿

所以复现时请以当前仓库代码为准，不要再按原始 `graspnet-baseline` README 来理解这套工程。

---

## 18. 最后建议

如果你的目标是最快跑通，请用下面顺序：

1. RealSense `--startup_check`
2. `--validate_only --skip_robot`
3. `--dry_run_approach`
4. 正式抓取

如果你的目标是最高点云质量，请先稳定：

1. 相机 profile
2. 深度质量
3. 工作区裁剪
4. 支撑平面过滤阈值

如果你的目标是抓取精度，请重点调：

1. 手眼外参
2. `TOOL_IN_EE`
3. `--ee_offset_*`
4. `franky_pregrasp_tune.py`

这套顺序会比一边改代码一边直接抓要稳得多。
