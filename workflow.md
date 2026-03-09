# Lab 4 – Running on Ubuntu

## Prerequisites

- **Ubuntu 22.04** (Jammy Jellyfish)
- **ROS 2 Humble** installed ([install guide](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html))
- **Gazebo Classic** (comes with `ros-humble-gazebo-ros-pkgs`)

## 1. Set Up the ROS 2 Repository

If you haven't already added the ROS 2 apt repository, run these commands first:

```bash
# Ensure locale is set
sudo apt update && sudo apt install -y locales
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8

# Add the ROS 2 GPG key
sudo apt install -y software-properties-common curl
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg

# Add the repository to sources list
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(. /etc/os-release && echo $UBUNTU_CODENAME) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null
```

## 2. Install ROS 2 Humble & Dependencies

```bash
sudo apt update
sudo apt install -y ros-humble-desktop
sudo apt install -y \
  ros-humble-xacro \
  ros-humble-joint-state-publisher-gui \
  ros-humble-gazebo-ros-pkgs \
  ros-humble-teleop-twist-keyboard \
  python3-colcon-common-extensions
```

## 3. Source ROS 2

```bash
source /opt/ros/humble/setup.bash
```

> **Tip:** Add this line to your `~/.bashrc` so it runs automatically on every new terminal.

## 4. Build the Workspace

```bash
cd lab4/dev_ws
colcon build --symlink-install
source install/setup.bash
```

## 5. Lab 4a – Create the URDF Robot

Follow the instructions in `lab4a.md` to build the differential-drive robot URDF (base link, chassis, wheels, caster).

**Visualize in RViz:**

```bash
ros2 launch my_bot rsp.launch.py
# In another terminal:
rviz2
```

- Set fixed frame to `base_link`, add **TF** and **RobotModel** displays.

## 6. Lab 4b – Simulate in Gazebo & Drive

Follow `lab4b.md` to add Gazebo tags and the diff-drive plugin.

**Launch the simulation:**

```bash
ros2 launch my_bot launch_sim.launch.py
```

**Drive with keyboard (in a new terminal):**

```bash
source /opt/ros/humble/setup.bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

**Launch with a custom world:**

```bash
ros2 launch my_bot launch_sim.launch.py world:=path/to/house.world
```

## 7. Lab 4c – Camera Sensor Demo

Follow `lab4c.md`. Launch Gazebo with the house world, spawn the camera robot, and view the feed.

```bash
# Terminal 1 – Gazebo
gazebo house.world -s libgazebo_ros_factory.so

# Terminal 2 – Spawn robot
ros2 run gazebo_ros spawn_entity.py -entity camera_bot -file camera_robot.urdf

# Terminal 3 – Visualize
rviz2
# Add Image display → topic: /camera/image_raw
```

## 8. Lab 4d – Integration

Integrate the camera from 4c into the rover from 4b. Record a 10-second screen capture (≥ 720p) showing:

1. The robot moving via `teleop_twist_keyboard`
2. The RViz camera output

## Troubleshooting

| Issue | Fix |
|---|---|
| `colcon: command not found` | `sudo apt install python3-colcon-common-extensions` |
| Gazebo crashes on first run | Models are downloading; wait and retry |
| Robot doesn't drive | Check inertia values, friction settings, and plugin params |
| Camera topic not showing | Ensure `libgazebo_ros_camera.so` plugin is in the URDF |
