# ws_livox - Livox 激光雷达 SLAM 工作空间

基于 ROS Noetic 的 Catkin 工作空间，集成 Livox 激光雷达驱动与 FAST-LIO2 紧耦合激光惯性里程计算法，实现实时高精度建图与定位。

## 工程架构

```
ws_livox/
├── src/
│   ├── Livox-SDK/          # Livox SDK 底层通信库 (v2.3.0)
│   ├── livox_ros_driver/   # Livox ROS 驱动节点 (v2.6.0)
│   └── FAST_LIO/           # FAST-LIO2 激光惯性里程计
├── build/                  # Catkin 构建输出（已 gitignore）
├── devel/                  # Catkin 开发空间（已 gitignore）
└── .catkin_workspace       # Catkin 工作空间标记
```

### 数据流

```
Livox LiDAR 设备
    ↓ UDP
Livox-SDK (liblivox_sdk_static.a)
    ↓
livox_ros_driver 节点
    ↓ ROS Topic: /livox/lidar, /livox/imu (CustomMsg 格式)
FAST_LIO fastlio_mapping 节点
    ↓ ROS Topic: /Odometry, /path, /cloud_registered
RViz 可视化 / 导航系统
```

### 组件说明

| 组件 | 功能 | 许可证 |
|------|------|--------|
| **Livox-SDK** | 底层 C/C++ SDK，提供与 Livox LiDAR/Hub 设备的 UDP 通信、命令控制、点云数据接收 | MIT |
| **livox_ros_driver** | ROS 驱动节点，封装 Livox-SDK，将点云数据发布为 ROS 话题，支持 CustomMsg/PointCloud2 格式 | MIT |
| **FAST_LIO** | 紧耦合迭代扩展卡尔曼滤波 LiDAR-Inertial 里程计，使用 ikd-Tree 增量式地图管理 | BSD |

## 环境要求

- **操作系统**: Ubuntu 20.04
- **ROS 版本**: Noetic
- **C++ 标准**: C++14（FAST_LIO）/ C++11（livox_ros_driver, Livox-SDK）
- **依赖库**:
  - PCL >= 1.8
  - Eigen >= 3.3.4
  - Boost >= 1.54

## 安装与编译

### 1. 安装 ROS Noetic

```bash
# 配置 sources.list
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
sudo apt-key adv --keyserver 'hkp://keyserver.ubuntu.com:80' --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654

sudo apt update
sudo apt install ros-noetic-desktop-full

# 环境配置
echo "source /opt/ros/noetic/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

### 2. 安装依赖库

```bash
# PCL, Eigen, Boost 等基础依赖
sudo apt install libpcl-dev pcl-tools libeigen3-dev libboost-all-dev

# ROS 额外依赖
sudo apt install ros-noetic-pcl-ros ros-noetic-pcl-conversions \
    ros-noetic-tf ros-noetic-tf2 ros-noetic-eigen-conversions \
    ros-noetic-geometry-msgs ros-noetic-nav-msgs ros-noetic-sensor-msgs \
    ros-noetic-rosbag ros-noetic-message-generation
```

### 3. 克隆工作空间

```bash
git clone <your-repo-url> ws_livox
cd ws_livox
```

### 4. 编译 Livox-SDK

Livox-SDK 需要先单独编译安装，因为 livox_ros_driver 依赖其静态库 `liblivox_sdk_static.a`。

```bash
cd ws_livox/src/Livox-SDK
mkdir -p build && cd build
cmake ..
make -j$(nproc)
sudo make install
```

安装后，头文件位于 `/usr/local/include/livox_sdk.h`，库文件位于 `/usr/local/lib/liblivox_sdk_static.a`。

### 5. 编译 Catkin 工作空间

```bash
cd ws_livox
catkin_make
source devel/setup.bash
```

> **注意**: 首次编译时，livox_ros_driver 的 CMakeLists.txt 会检测 `liblivox_sdk_static.a` 是否已安装。如果未安装，它会尝试自动从 GitHub 克隆 Livox-SDK 并编译。建议按步骤 4 先手动安装以避免网络问题。

## 使用方法

### 方式一：连接真实 Livox LiDAR 设备

#### 步骤 1：配置 LiDAR 设备

编辑 `src/livox_ros_driver/livox_ros_driver/config/livox_lidar_config.json`，填入你的 LiDAR 广播码（broadcast code）：

```json
{
    "lidar_config": [
        {
            "broadcast_code": "你的LiDAR广播码",
            "enable_connect": true,
            "return_mode": 0,
            "coordinate": 0,
            "imu_rate": 0,
            "extrinsic_parameter_source": 0,
            "enable_high_sensitivity": false
        }
    ],
    "timesync_config": {
        "enable_timesync": false,
        "device_name": "/dev/ttyUSB0",
        "comm_device_type": 0,
        "baudrate_index": 2,
        "parity_index": 0
    }
}
```

> 广播码可在 LiDAR 设备底部的标签上找到，格式为 15 位字符，如 `1PQDH5B00100041`。

#### 步骤 2：启动驱动节点（CustomMsg 格式）

FAST-LIO 需要 Livox 自定义消息格式（包含每个点的时间戳），因此必须使用 `livox_lidar_msg.launch`：

```bash
source devel/setup.bash
roslaunch livox_ros_driver livox_lidar_msg.launch
```

#### 步骤 3：启动 FAST-LIO 建图节点

根据你的 LiDAR 型号选择对应的 launch 文件：

| LiDAR 型号 | Launch 文件 | 配置文件 |
|------------|------------|---------|
| Livox Mid-360 | `mapping_mid360.launch` | `mid360.yaml` |
| Livox Avia | `mapping_avia.launch` | `avia.yaml` |
| Livox Horizon | `mapping_horizon.launch` | `horizon.yaml` |
| Ouster OS1-64 | `mapping_ouster64.launch` | `ouster64.yaml` |
| Velodyne VLP-16/32 | `mapping_velodyne.launch` | `velodyne.yaml` |

以 Mid-360 为例：

```bash
# 新终端
source devel/setup.bash
roslaunch fast_lio mapping_mid360.launch
```

### 方式二：使用 Rosbag 离线回放

#### 步骤 1：启动 FAST-LIO 建图节点

```bash
source devel/setup.bash
roslaunch fast_lio mapping_mid360.launch
```

#### 步骤 2：回放 Rosbag

```bash
rosbag play your_bag_file.bag --clock
```

> **注意**: 使用 `--clock` 参数以使用 bag 文件中的仿真时钟，确保时间同步。

### 方式三：使用 LVX 文件

```bash
# 将 LVX 文件转为 Rosbag
roslaunch livox_ros_driver lvx_to_rosbag.launch

# 或直接播放 LVX 文件
roslaunch livox_ros_driver livox_lidar_msg.launch data_src:=1 lvx_file_path:=/path/to/your.lvx
```

## 参数配置

### FAST-LIO 核心参数

配置文件位于 `src/FAST_LIO/config/` 目录下，以 `mid360.yaml` 为例：

```yaml
common:
    lid_topic:  "/livox/lidar2"    # LiDAR 点云话题
    imu_topic:  "/livox/imu"       # IMU 数据话题
    time_sync_en: false            # 外部时间同步开关
    time_offset_lidar_to_imu: 0.0  # LiDAR-IMU 时间偏移

preprocess:
    lidar_type: 1    # 1:Livox, 2:Velodyne, 3:Ouster, 4:MARSIM仿真
    scan_line: 4     # 扫描线数
    blind: 0.5       # 盲区距离(m)

mapping:
    acc_cov: 0.1     # 加速度计协方差
    gyr_cov: 0.1     # 陀螺仪协方差
    b_acc_cov: 0.001 # 加速度计偏差协方差
    b_gyr_cov: 0.001 # 陀螺仪偏差协方差
    fov_degree: 360  # 视场角
    det_range: 100.0 # 最大检测距离(m)
    extrinsic_est_en: false  # 在线外参估计开关
    extrinsic_T: [ -0.011, -0.02329, 0.04412 ]  # IMU-LiDAR 平移外参
    extrinsic_R: [ 1, 0, 0,                      # IMU-LiDAR 旋转外参
                   0, 1, 0,
                   0, 0, 1]

publish:
    path_en:  false               # 发布路径
    scan_publish_en:  true        # 发布点云
    dense_publish_en: true        # 稠密点云发布
    scan_bodyframe_pub_en: true   # 体坐标系点云发布

pcd_save:
    pcd_save_en: true   # PCD 文件保存开关
    interval: -1        # 每个 PCD 文件保存的帧数，-1 表示所有帧保存为一个文件
```

### Launch 文件参数

FAST-LIO launch 文件中的关键参数：

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `point_filter_num` | int | 3 | 点云降采样间隔 |
| `max_iteration` | int | 4 | IEKF 最大迭代次数 |
| `filter_size_surf` | double | 0.3 | 平面点体素滤波尺寸 |
| `filter_size_map` | double | 0.3 | 地图体素滤波尺寸 |
| `cube_side_length` | double | 2000 | 局部地图立方体边长(m) |
| `runtime_pos_log_enable` | bool | false | 运行时位姿日志开关 |

### livox_ros_driver 参数

| 参数 | 说明 | 可选值 |
|------|------|--------|
| `xfer_format` | 数据传输格式 | 0: PointXYZRTL, 1: CustomMsg, 2: PointXYZI |
| `data_src` | 数据来源 | 0: 实时 LiDAR, 1: LVX 文件 |
| `publish_freq` | 发布频率(Hz) | 默认 10.0 |
| `multi_topic` | 多话题发布 | 0: 单话题, 1: 多话题 |
| `bd_list` | LiDAR 广播码列表 | 15位字符，逗号分隔 |

## 话题说明

### 订阅话题

| 话题 | 类型 | 说明 |
|------|------|------|
| `/livox/lidar` | `livox_ros_driver/CustomMsg` | Livox 自定义点云消息 |
| `/livox/imu` | `sensor_msgs/Imu` | IMU 数据 |

### 发布话题

| 话题 | 类型 | 说明 |
|------|------|------|
| `/Odometry` | `nav_msgs/Odometry` | 里程计估计 |
| `/path` | `nav_msgs/Path` | 轨迹路径 |
| `/cloud_registered` | `sensor_msgs/PointCloud2` | 配准后的点云 |
| `/laser_cloud_flat` | `sensor_msgs/PointCloud2` | 平面点云 |

## 常见问题

### 1. 编译错误：找不到 `liblivox_sdk_static.a`

确保已按步骤 4 编译安装 Livox-SDK：

```bash
cd ws_livox/src/Livox-SDK/build
sudo make install
```

### 2. 运行时无法连接 LiDAR 设备

- 确认 LiDAR 已上电且网线连接正常
- 确认电脑 IP 已设置为 `192.168.1.50`（Livox 默认网段）
- 确认 `livox_lidar_config.json` 中的 broadcast_code 正确
- 检查防火墙是否阻止了 UDP 通信

### 3. 点云数据为空

- 确认使用了 `livox_lidar_msg.launch`（而非 `livox_lidar.launch`），因为 FAST-LIO 需要 CustomMsg 格式
- 确认 FAST-LIO 配置文件中的 `lid_topic` 和 `imu_topic` 与驱动发布的话题名一致

### 4. Mid-360 话题名不匹配

Mid-360 的点云话题默认为 `/livox/lidar2`（而非 `/livox/lidar`），已在 `mid360.yaml` 中配置。如果使用其他 LiDAR，注意话题名差异。

### 5. PCD 文件保存

FAST-LIO 默认将点云保存到 `src/FAST_LIO/PCD/` 目录。可在配置文件中通过 `pcd_save.pcd_save_en` 控制开关，`pcd_save.interval` 控制每个文件的帧数。

## 支持的 LiDAR 型号

| 型号 | 类型 | 扫描线数 | 视场角 | 检测范围 |
|------|------|---------|--------|---------|
| Livox Mid-360 | 非重复扫描 | 4 | 360° | 100m |
| Livox Avia | 非重复扫描 | 6 | 90° | 450m |
| Livox Horizon | 非重复扫描 | 6 | 100° | 260m |
| Ouster OS1-64 | 重复扫描 | 64 | 180° | 150m |
| Velodyne VLP-16/32 | 重复扫描 | 32 | 180° | 100m |

## 参考资源

- [FAST-LIO2 论文](src/FAST_LIO/doc/Fast_LIO_2.pdf)
- [Livox SDK 文档](src/Livox-SDK/README.md)
- [livox_ros_driver 文档](src/livox_ros_driver/README.md)
- [FAST-LIO GitHub](https://github.com/hku-mars/FAST_LIO)
- [Livox-SDK GitHub](https://github.com/Livox-SDK/livox_sdk)
- [livox_ros_driver GitHub](https://github.com/Livox-SDK/livox_ros_driver)
