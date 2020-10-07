The following is the list of plugins/features that compare ign-rviz with RViz.

## Display Plugins
| Display Plugins      |       Status       |
|----------------------|:------------------:|
| Axes                 | :heavy_check_mark: |
| Camera               |                    |
| Depth Cloud          |                    |
| Effort               |                    |
| Fluid Pressure       |                    |
| Grid                 | :heavy_check_mark: |
| Grid Cells           |                    |
| Illuminance          |                    |
| IMU                  |                    |
| Image                | :heavy_check_mark: |
| Interactive Marker   |                    |
| Laser Scan           | :heavy_check_mark: |
| Map                  |                    |
| Marker               |                    |
| Marker Array         |                    |
| Path                 | :heavy_check_mark: |
| Odometry             |                    |
| PointCloud           |                    |
| PointCloud 2         |                    |
| Point                | :heavy_check_mark: |
| Polygon              | :heavy_check_mark: |
| Pose                 | :heavy_check_mark: |
| Pose Array           | :heavy_check_mark: |
| Pose With Covariance |                    |
| Range                |                    |
| Relative Humidity    |                    |
| Robot Model          | :heavy_check_mark: |
| Temperature          |                    |
| TF                   | :heavy_check_mark: |
| Wrench               |                    |

#### Display plugins that can be developed using the current API:
- Marker
- MarkerArray
- Odometry
- Pose with covariance
- Update/create custom `Grid3D` plugin to configure grid settings and add frame locking.
- Add color transformation to LaserScan visualization plugin

#### Related work:
- PointCloud and Billboard rendering support in ign-rendering. Required by 
    - PointCloud/PointCloud2
    - Grid Cells
    - Fluid Pressure
    - Illuminance
    - Map
    - Relative Humidity
    - Temprature
- [Sonar](https://github.com/ignitionrobotics/ign-sensors/issues/19)/Range sensor plugin in ign-sensors and its visualization in ign-rendering (similar to GPU ray sensor and LidarVisual).
- Wrench sensor data visualization in ign-rendering.


## View Controller
| View controller       |       Status       |
|-----------------------|:------------------:|
| Orbit                 | :heavy_check_mark: |
| XY Orbit              |                    |
| First Person          |                    |
| Third Person Follower |                    |
| Top Down Orthographic |                    |

- ign-gui [`Scene3D`](https://github.com/ignitionrobotics/ign-gui/tree/main/src/plugins/scene3d) only supports [OrbitViewController](https://github.com/ignitionrobotics/ign-rendering/blob/main/src/OrbitViewController.cc). We can either develop a custom Scene3D plugin like in ign-gazebo or create a plugin based view controller system to switch the camera controller dynamically.
- Add support for missing camera controllers to ign-rendering.

## Tools
| Tools         |       Status       |
|---------------|:------------------:|
| Move Camera   | :heavy_check_mark: |
| Focus Camera  |                    |
| Measure       |                    |
| Select        |                    |
| 2D Nav        |                    |
| Publish Point |                    |
| Initial Pose  |                    |
| Interact      |                    |

A lot of these tools require interaction with the scene which is not available in the raw `Scene3D` plugin provided by ign-gui. We can either integrate them into the [`Scene3D`]() plugin or create a custom scene plugin like [`GzScene3D`](https://github.com/ignitionrobotics/ign-gazebo/tree/main/src/gui/plugins/scene3d).

## Panels
There are no well-defined panels in ign-rviz. The main application consists of the `Scene3D` plugin along with all the plugin config in the right split. The drawer menu allows the user to add new visualization plugins by type or by topic.
- Additional panels can be loaded as *floating plugins* resemble top and bottom panels in RViz. This will be similar to how `World Status` and `Transform Control` plugins are used in the ignition gazebo. 
- Add config save and load option.
- About section

## Stretch Goals
- [diagnostic_msgs/msg/DiagnosticStatus](https://github.com/ros2/common_interfaces/blob/master/diagnostic_msgs/msg/DiagnosticStatus.msg) Diagnostic panel to show info above a warning to user
- [sensor_msgs/msg/BatteryState](https://github.com/ros2/common_interfaces/blob/master/sensor_msgs/msg/BatteryState.msg) battery status
- [sensor_msgs/msg/NavSatFix](https://github.com/ros2/common_interfaces/blob/master/sensor_msgs/msg/NavSatFix.msg) GPS
- Radar data visualization on completion of the standardization of [radar_msgs](https://github.com/ros-perception/radar_msgs)
- Particle filter
- RawTopicData: This plugin is basically is a GUI tool for displaying ros2 topic echo /topic. This was an interesting feature in webviz. The only thing to figure out here is how to get the message type during runtime in C++. This can be easily done in python.
- Plotting: This will be similar to [facontidavide/PlotJuggler](https://github.com/facontidavide/PlotJuggler). Developed using ign-gui transport plotting.
- RobotSteering/Teleop plugin: This will be similar to rqt robot steering but the user can switch between slider and joystick to publish command velocities.

