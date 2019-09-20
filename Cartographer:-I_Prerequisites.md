# I. Prerequisites & Hardware

Before trying to work with lidar or IMU, have a look into the README in the repository's [devel_sensors branch](https://github.com/Roboy/autonomous_driving_v2/tree/devel_sensors/). The corresponding `ad-sensors` docker provides all necessities for launching the sensors. For details on the hardware used, see the [hardware](https://github.com/Roboy/autonomous_driving/wiki/Hardware) section.
Both, Lidar and IMU are started with the `sensors.launch` launch file in the `roboy_ad` package. This launch file provides three flags: `rviz`, `launch_lidar` and `launch_imu`

- `rviz`: set only to "true" if you are executing the file from a host PC directly. If run from docker, set to "false"
- `launch_lidar`: if set to true, lidar sensor is launched (+ remapping script)
- `launch_imu`: if set to true, IMU is launched (+ remapping script)

## I.1. Lidar
The currently used Livox Mid-100 lidar provides each of its messages with a proprietary time stamp. These time stamps do not match the ROS time stamps which is why a [remapping script](https://github.com/Roboy/autonomous_driving_v2/tree/devel_sensors/roboy_ad/src/lidar_remapping.py) is provided. Furthermore, the `fixBag3D.py` [script](https://github.com/Roboy/autonomous_driving_v2/tree/devel_sensors/roboy_ad/src/fixBag3D.py) provided in the `roboy_ad` package fulfills a similar purpose to align lidar message time stamps with the IMU messages and make them Google Cartographer compliant. This script is launched automatically to repair recorded bag files, if recording is started via the `data_recording.launch` launch file.

## I.2. IMU
The [SBG_driver](http://wiki.ros.org/sbg_driver) has some special preconfigured settings like a left-handed coordinate system, includes french special characters in the ROS messages and you will need to think twice about the direction of gravity (compare to [ROS specifications for IMU](http://www.ros.org/reps/rep-0145.html#data-sources)). Last semester's team provided a [conversion script](https://github.com/Roboy/autonomous_driving_v2/tree/devel_sensors/roboy_ad/imu/imu_remapping.py) that we adopted putting things in the right setting for us. 

Test your setup through `rostopic echo /imu` and rotate the IMU such that every coordinate axis points down once. If the direction of gravity does not intuitively make sense to you right away think about it another time. 
