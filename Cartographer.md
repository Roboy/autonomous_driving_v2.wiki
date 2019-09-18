# Google Cartographer



<img align="left" src="images/overview/cartographer.png" alt="Logo Google Cartographer" width="250">

The first step in our software is to create a map and localize the bike on that map by using the [SLAM](https://en.wikipedia.org/wiki/Simultaneous_localization_and_mapping) system [Google Cartographer](https://github.com/googlecartographer/cartographer).

To enable autonomous driving, Roboy needs to get an understanding of its surroundings, i.e. the static and dynamic objects around it. By constructing a 3D map out of the Lidar data, Roboy gets a representation of its static environment. This map can then be used to localize Roboy and other moving objects (pedestrians, cars) in this environment and plan the path to the desired destination accordingly. 

We use the PointCloud2 data from the Lidar sensor and Imu data (linear acceleration and angular velocity) from the IMU to record data while we are driving around to build a map. Once the whole map of an area is built, Roboy can, at a later stage compare, the current PointCloud2 information to the previously built map to figure out at which position it currently is. The contemporaneous combination of building a map and localizing yourself on the map is called SLAM (Simultaneous Localization And Mapping).

We use the [ROS implementation](https://github.com/googlecartographer/cartographer_ros) of Google Cartographer for that as it provides the necessary tools for combining Lidar and IMU data for 3D applications. For general information about the tool check out the [Cartographer ROS Read the Docs site](https://google-cartographer-ros.readthedocs.io/en/latest/).

We base our Cartographer version on release `1.0`. If you use another release, syntax will differ (compare [the cartographer documentation](https://google-cartographer.readthedocs.io/en/latest/configuration.html)). You can find our Cartographer stack in the [devel_slam](https://github.com/Roboy/autonomous_driving_v2/tree/devel_slam) branch of our repository.

To start, build the the slam and sensors docker as stated in the [README](https://github.com/Roboy/autonomous_driving_v2). The following documentation is purely supplemental to the tuning methodology suggested in [Cartographer ROS Documentation](https://google-cartographer-ros.readthedocs.io/en/latest/). However, if you have never worked with Cartographer before, this will be your most straight-forward introduction.