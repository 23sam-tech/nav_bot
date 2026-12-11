# Differential Drive Robot Simulation, Mapping and Navigation

## Overview

This project demonstrates the simulation of a differential drive mobile robot using ROS 2 Humble and Ignition Gazebo Fortress. It integrates robot modelling, sensor simulation, environment mapping using SLAM Toolbox, localization using AMCL and autonomous point-to-point navigation using Nav2.

## Technology Stack

| Component | Technology |
|---|---|
| Operating System | Ubuntu 22.04 LTS |
| ROS Distribution | ROS 2 Humble |
| Simulator | Ignition Gazebo Fortress |
| Robot Modelling | URDF/Xacro |
| Visualization | RViz2 |
| Mapping | SLAM Toolbox |
| Localization | AMCL |
| Navigation | Nav2 |
| Communication | ROS-Gazebo Bridge |

## Features

- Differential drive robot with LiDAR, IMU and wheel odometry.
- Physics-based simulation and sensor integration.
- Real-time occupancy grid mapping.
- Map saving and reuse for localization.
- Autonomous path planning and obstacle avoidance.
- Point-to-point navigation using Nav2.

## Installation

Install ROS 2 Humble and the required dependencies:

```bash
sudo apt update
sudo apt install -y \
  ros-humble-ros-gz \
  ros-humble-xacro \
  ros-humble-robot-state-publisher \
  ros-humble-rviz2 \
  ros-humble-slam-toolbox \
  ros-humble-navigation2 \
  ros-humble-nav2-bringup \
  ros-humble-teleop-twist-keyboard \
  python3-colcon-common-extensions
```

## Build the Workspace

From the repository root:

```bash
source /opt/ros/humble/setup.bash
rosdep install --from-paths src --ignore-src -r -y
colcon build --symlink-install
source install/setup.bash
```

Source ROS 2 and the workspace in every new terminal.

## 1. Launch Simulation

```bash
ros2 launch turtlebot_gazebo sim.launch.py
```

This launches the Gazebo environment, robot model, sensors and ROS-Gazebo bridge.

## 2. Mapping

Start SLAM Toolbox:

```bash
ros2 launch turtlebot_gazebo mapping.launch.py
```

Control the robot using keyboard teleoperation:

```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

Explore the environment and visualize the generated map in RViz2.

## 3. Save the Map

From the repository root:

```bash
mkdir -p src/turtlebot_gazebo/maps

ros2 run nav2_map_server map_saver_cli \
  -f src/turtlebot_gazebo/maps/environment \
  --ros-args -p use_sim_time:=true
```

The generated `.yaml` and `.pgm` files are stored in the `maps` directory.

## 4. Localization and Autonomous Navigation

Stop SLAM Toolbox and keyboard teleoperation while keeping the simulation running.

```bash
ros2 launch turtlebot_gazebo navigation.launch.py \
  map:="$(pwd)/src/turtlebot_gazebo/maps/environment.yaml"
```

In RViz2:

1. Set the fixed frame to `map`.
2. Initialize the robot's position using **2D Pose Estimate**.
3. Set a destination using **Nav2 Goal**.
4. Observe autonomous path planning and navigation.

## ROS 2 Topics

| Topic | Description |
|---|---|
| `/cmd_vel` | Velocity commands |
| `/scan` | LiDAR measurements |
| `/imu` | IMU measurements |
| `/odom` | Wheel odometry |
| `/map` | Occupancy grid map |
| `/tf` | Coordinate transformations |
| `/clock` | Simulation time |

## Repository Structure

```text
turtlebot_proj/
├── src/
│   ├── turtlebot_description/
│   │   ├── urdf/
│   │   ├── meshes/
│   │   ├── launch/
│   │   └── rviz/
│   └── turtlebot_gazebo/
│       ├── launch/
│       ├── config/
│       ├── worlds/
│       └── maps/
└── README.md
```

## Conclusion

The project demonstrates a complete autonomous mobile robot simulation workflow, integrating differential drive control, sensor simulation, SLAM-based mapping, localization and autonomous navigation using ROS 2 Humble and Gazebo Fortress.
