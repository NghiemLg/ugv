# UGV ROS2 Project

A complete ROS 2 Humble simulation package for an Unmanned Ground Vehicle (UGV) with differential drive control, featuring IMU, 3D LiDAR, and a 2-axis gimbal camera.

## Table of Contents
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Project Structure](#project-structure)
- [Quick Start](#quick-start)
- [Launch Files](#launch-files)
- [Configuration](#configuration)
- [Control the Robot](#control-the-robot)
- [Sensor Data](#sensor-data)
- [Troubleshooting](#troubleshooting)

---

## Features

### Robot Platform
- **4-wheel differential drive** (mecanum/skid-steer capable)
- Chassis: 0.5m × 0.3m × 0.15m
- Wheel radius: 0.1m, separation: 0.25m

### Sensors
- **IMU**: Mounted on top of chassis
- **3D LiDAR**: Ouster OS0-32 equivalent (32 channels, 50m range, 360° FOV)
- **RGB-D Camera**: 2-axis gimbal (±90° yaw, ±45° pitch)

### Control System
- **ros2_control** integration with Gazebo Harmonic
- **diff_drive_controller** for velocity commands
- **joint_state_broadcaster** for joint feedback

---

## Prerequisites

### System Requirements
- **OS**: Ubuntu 22.04 LTS
- **ROS 2**: Humble Hawksbill
- **Gazebo**: Harmonic (gz-harmonic)

### Install ROS 2 Humble
```bash
# If not already installed
sudo apt update && sudo apt install ros-humble-desktop
```

### Install Gazebo Harmonic
```bash
sudo apt update
sudo apt install gz-harmonic
```

### Install Required ROS 2 Packages
```bash
sudo apt install \
  ros-humble-ros-gz-sim \
  ros-humble-ros-gz-bridge \
  ros-humble-ros2-control \
  ros-humble-ros2-controllers \
  ros-humble-diff-drive-controller \
  ros-humble-joint-state-broadcaster \
  ros-humble-robot-state-publisher \
  ros-humble-joint-state-publisher-gui \
  ros-humble-xacro \
  ros-humble-rviz2
```

### Install gz_ros2_control (from source if needed)
```bash
cd ~/nlg_ws/src
git clone https://github.com/ros-controls/gz_ros2_control -b humble
cd ~/nlg_ws
rosdep install --from-paths src --ignore-src -r -y
colcon build --packages-select gz_ros2_control
```

---

## Installation

### Clone and Build
```bash
# Navigate to workspace
cd ~/nlg_ws/src

# Clone this repository (if not already present)
# git clone <your-repo-url>

# Install dependencies
cd ~/nlg_ws
rosdep install --from-paths src --ignore-src -r -y

# Build the package
colcon build --packages-select ugv

# Source the workspace
source install/setup.bash
```

---

## Project Structure

```
ugv/
├── CMakeLists.txt
├── package.xml
├── config/
│   └── diff_drive.yaml          # Controller configuration
├── description/
│   ├── ugv.urdf.xacro            # Main robot description
│   ├── ugv_core.xacro            # Chassis and wheels
│   ├── sensors.xacro             # IMU, LiDAR, camera
│   ├── materials.xacro           # Visual colors
│   └── robot_parameters.xacro    # Dimensions and positions
└── launch/
    ├── display.launch.py         # RViz visualization only
    ├── rsp.launch.py             # Robot state publisher
    └── launch_sim.launch.py      # Full Gazebo simulation
```

---

## Quick Start

### 1. Visualize in RViz (No Simulation)
```bash
ros2 launch ugv display.launch.py
```
- Opens RViz2 + joint_state_publisher_gui
- Manually move joints with sliders
- Good for checking URDF correctness

### 2. Launch Gazebo Simulation
```bash
# Terminal 1: Full simulation
ros2 launch ugv launch_sim.launch.py
```

This will:
- Start Gazebo Harmonic
- Spawn the UGV robot
- Load controllers (diff_drive_controller, joint_state_broadcaster)
- Start robot_state_publisher with `use_sim_time:=true`

---

## Launch Files

### `display.launch.py`
**Purpose**: Visualize robot in RViz without physics simulation

**Usage**:
```bash
ros2 launch ugv display.launch.py
```

**Nodes launched**:
- `robot_state_publisher`: Publishes TF tree from URDF
- `joint_state_publisher_gui`: Manual joint control
- `rviz2`: 3D visualization

---

### `rsp.launch.py`
**Purpose**: Launch robot_state_publisher only (used by other launch files)

**Usage**:
```bash
ros2 launch ugv rsp.launch.py use_sim_time:=true
```

**Arguments**:
- `use_sim_time` (default: `false`): Use Gazebo clock when `true`

---

### `launch_sim.launch.py`
**Purpose**: Complete Gazebo simulation with controllers

**Usage**:
```bash
ros2 launch ugv launch_sim.launch.py
```

**What it does**:
1. Launches `rsp.launch.py` with `use_sim_time:=true`
2. Starts Gazebo Harmonic with empty world
3. Spawns robot from `/robot_description` topic
4. Loads `diff_drive_controller` after spawn completes
5. Loads `joint_state_broadcaster` after spawn completes

---

## Configuration

### Controller Configuration (`config/diff_drive.yaml`)

```yaml
controller_manager:
  ros__parameters:
    update_rate: 50  # Hz

    diff_drive_controller:
      type: diff_drive_controller/DiffDriveController

    joint_state_broadcaster:
      type: joint_state_broadcaster/JointStateBroadcaster

diff_drive_controller:
  ros__parameters:
    left_wheel_names: ["fl_wheel_joint", "rl_wheel_joint"]
    right_wheel_names: ["fr_wheel_joint", "rr_wheel_joint"]
    wheel_separation: 0.25
    wheel_radius: 0.1
    # ...
```

### Robot Parameters (`description/robot_parameters.xacro`)
Modify dimensions and sensor positions:
```xml
<xacro:property name="chassis_length" value="0.5"/>
<xacro:property name="chassis_width"  value="0.3"/>
<xacro:property name="wheel_radius"   value="0.1"/>
<!-- Sensor positions -->
<xacro:property name="lidar_z" value="${chassis_height + 0.3}"/>
```

---

## Control the Robot

### Check Available Controllers
```bash
ros2 control list_controllers
```

Expected output:
```
diff_drive_controller[diff_drive_controller/DiffDriveController] active
joint_state_broadcaster[joint_state_broadcaster/JointStateBroadcaster] active
```

### Send Velocity Commands
```bash
# Move forward at 0.5 m/s
ros2 topic pub --once /diff_drive_controller/cmd_vel geometry_msgs/msg/Twist \
  "{linear: {x: 0.5, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.0}}"

# Rotate counter-clockwise
ros2 topic pub --once /diff_drive_controller/cmd_vel geometry_msgs/msg/Twist \
  "{linear: {x: 0.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.5}}"

# Stop
ros2 topic pub --once /diff_drive_controller/cmd_vel geometry_msgs/msg/Twist \
  "{linear: {x: 0.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.0}}"
```

### Use Teleop Keyboard
```bash
# Install if not already available
sudo apt install ros-humble-teleop-twist-keyboard

# Run teleop (remap to controller topic)
ros2 run teleop_twist_keyboard teleop_twist_keyboard \
  --ros-args --remap cmd_vel:=/diff_drive_controller/cmd_vel
```

**Controls**:
- `i`: Forward
- `k`: Stop
- `,`: Backward
- `j`: Turn left
- `l`: Turn right
- `q`/`z`: Increase/decrease speed

---

## Sensor Data

### Check Topics
```bash
ros2 topic list
```

Key topics:
- `/odom`: Odometry from diff_drive_controller
- `/joint_states`: Wheel positions/velocities
- `/tf`, `/tf_static`: Transform tree

### Visualize TF Tree
```bash
# Install if needed
sudo apt install ros-humble-rqt-tf-tree

# View transforms
ros2 run rqt_tf_tree rqt_tf_tree
```

### View in RViz
```bash
# Terminal 2 (while simulation is running)
rviz2
```

Add displays:
- **RobotModel**: Shows URDF
- **TF**: Shows coordinate frames
- **Odometry**: Path visualization

---

## Troubleshooting

### Issue: `PackageNotFoundError: package 'ugv' not found`
**Solution**:
```bash
cd ~/nlg_ws
colcon build --packages-select ugv
source install/setup.bash
```

---

### Issue: `No such file or directory: ugv.urdf.xacro`
**Solution**: Check that `ugv.urdf.xacro` is installed:
```bash
ls ~/nlg_ws/install/ugv/share/ugv/ugv.urdf.xacro
```

If missing, ensure `CMakeLists.txt` has:
```cmake
install(
  DIRECTORY config/ launch/ description/
  DESTINATION share/${PROJECT_NAME}/
)
```

---

### Issue: `The 'type' param was not defined for 'diff_drive_controller'`
**Solution**: Ensure `diff_drive.yaml` has controller types:
```yaml
controller_manager:
  ros__parameters:
    diff_drive_controller:
      type: diff_drive_controller/DiffDriveController
```

---

### Issue: Robot falls through ground in Gazebo
**Solution**: Ensure `world_to_base` joint places robot at correct height:
```xml
<joint name="world_to_base" type="fixed">
  <origin xyz="0 0 ${wheel_radius}" rpy="0 0 0"/>
</joint>
```

---

### Issue: Controllers not loading
**Check**:
```bash
# Verify gz_ros2_control plugin loaded
gz sim -v 4

# Check controller_manager is running
ros2 node list | grep controller_manager
```

---

## Advanced Usage

### Add Custom World
Modify `launch_sim.launch.py`:
```python
launch_arguments={'gz_args': '-r /path/to/custom_world.sdf'}.items()
```

### Tune Controller Gains
Edit `config/diff_drive.yaml`:
```yaml
diff_drive_controller:
  ros__parameters:
    wheel_separation_multiplier: 1.05  # Adjust if robot drifts
    left_wheel_radius_multiplier: 1.0
    right_wheel_radius_multiplier: 1.0
```

### Record Bag File
```bash
ros2 bag record -a  # Record all topics
ros2 bag record /odom /joint_states /tf  # Record specific topics
```

---

## Resources

- [ROS 2 Humble Docs](https://docs.ros.org/en/humble/)
- [Gazebo Harmonic](https://gazebosim.org/docs/harmonic)
- [ros2_control](https://control.ros.org/humble/index.html)
- [diff_drive_controller](https://control.ros.org/humble/doc/ros2_controllers/diff_drive_controller/doc/userdoc.html)

---

## License

TODO: Add your license here

## Contributors

- nlg@todo.todo

---

## Changelog

### v0.0.0 (Initial Release)
- Basic 4-wheel differential drive robot
- IMU, 3D LiDAR, gimbal camera sensors
- Gazebo Harmonic simulation support
- ros2_control integration