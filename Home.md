### Welcome to the ign-rviz wiki!

## Overview

[RViz](http://wiki.ros.org/rviz) is a 3D visualization tool for robots using ROS.

Ignition RViz offers functionality similar to RViz, and is developed using [Ignition libraries](http://wiki.ros.org/rviz).

![demo](https://i.imgur.com/EFHpICv.gif)


## Contents
1. [Installation and Setup](https://github.com/ignitionrobotics/ign-rviz/wiki/Installation-and-Setup)
2. [User Guide](https://github.com/ignitionrobotics/ign-rviz/wiki/User-Guide)
2. [Architecture](https://github.com/ignitionrobotics/ign-rviz/wiki/Architecture)

## Visualization plugins

As of now the following display plugins are supported in ign-rviz:

| Name           | Description                                                                                                       |
| -------------- | ----------------------------------------------------------------------------------------------------------------- |
| Global Options | Configure global options like changing fixed frame and scene background color.                                    |
| ![](https://github.com/ignitionrobotics/ign-rviz/blob/master/ign_rviz/include/ignition/rviz/icons/Axes.png?raw=true)  Axes           | Renders an axis at the origin of the target frame                                                                 |
| ![](https://github.com/ignitionrobotics/ign-rviz/blob/master/ign_rviz/include/ignition/rviz/icons/Image.png?raw=true)  Image          | Displays Image received as `sensor_msgs::msg::Image` ROS message                                                    |
| ![](https://github.com/ignitionrobotics/ign-rviz/blob/master/ign_rviz/include/ignition/rviz/icons/LaserScan.png?raw=true)  LaserScan      | Renders data from `sensor_msgs::msg::LaserScan` message as points in the world, drawn as points, rays and triangles |
| ![](https://github.com/ignitionrobotics/ign-rviz/blob/master/ign_rviz/include/ignition/rviz/icons/Path.png?raw=true)  Path           | Renders data from `nav_msgs::msg::Path` message as lines, arrows or axes                                            |
| ![](https://github.com/ignitionrobotics/ign-rviz/blob/master/ign_rviz/include/ignition/rviz/icons/PointStamped.png?raw=true)  PointStamped   | Renders data from `geometry_msgs::msg::PointStamped` message as spheres                                             |
| ![](https://github.com/ignitionrobotics/ign-rviz/blob/master/ign_rviz/include/ignition/rviz/icons/Polygon.png?raw=true)  Polygon        | Renders data from `geometry_msgs::msg::PolygonStamped` message as lines                                             |
| ![](https://github.com/ignitionrobotics/ign-rviz/blob/master/ign_rviz/include/ignition/rviz/icons/Pose.png?raw=true)  Pose           | Renders data from `geometry_msgs::msg::PoseStamped` message as arrows or axes                                       |
| ![](https://github.com/ignitionrobotics/ign-rviz/blob/master/ign_rviz/include/ignition/rviz/icons/PoseArray.png?raw=true)  PoseArray      | Renders data from `geometry_msgs::msg::PoseArray` message as arrows or axes                                         |
| ![](https://github.com/ignitionrobotics/ign-rviz/blob/master/ign_rviz/include/ignition/rviz/icons/RobotModel.png?raw=true)  RobotModel     | RobotModelDisplay plugin renders robot model in the correct pose as defined by current TF transforms                  |
| ![](https://github.com/ignitionrobotics/ign-rviz/blob/master/ign_rviz/include/ignition/rviz/icons/TF.png?raw=true)  TF             | Displays the robot TF transform hierarchy                                                                         |
