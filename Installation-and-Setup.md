## Installation and Setup

Ignition RViz will be available as binaries in the near future. Till then, you can try it out by building it from source.
### Requirements

- [ROS 2 Foxy](https://index.ros.org/doc/ros2/Releases/Release-Foxy-Fitzroy/)
- [Ignition Dome](https://ignitionrobotics.org/docs/dome) (under development)
	- [Ignition Common](https://ignitionrobotics.org/libs/common) 3
	- [Ignition GUI](https://ignitionrobotics.org/libs/gui) 4
	- [Ignition Math](https://ignitionrobotics.org/libs/math) 6
	- [Ignition Rendering](https://ignitionrobotics.org/libs/rendering) 4
- [Qt5](https://www.qt.io/)

### Setup the repository

- **Create a colcon workspace**
```bash
mkdir -p ~/colcon_ws/src
cd ~/colcon_ws/src
```
- **Clone the repository**
```bash
git clone https://github.com/ignitionrobotics/ign-rviz.git
```

- **Build ign-rviz**
```bash
# Go to the root of your colcon workspace
cd ../

# Source ROS2
source /opt/ros/foxy/setup.bash  # If using bash
source /opt/ros/foxy/setup.zsh   # If using zsh

# Build ign-rviz
colcon build
```

### Launch ign-rviz

Ignition Rviz can be launched using the following command

```bash
# Source the workspace
source install/setup.zsh

# Launch ign-rviz
ros2 launch ign_rviz rviz.launch.py
```

### Instruction to generate documentation

Project documentation can be generated with the help of doxygen using the following commands.

```bash
cd ~/colcon_ws/src/ign-rviz/docs/

# Generate documentation
doxygen rviz.doxyfile

# View documentation
firefox ./html/index.html
```

