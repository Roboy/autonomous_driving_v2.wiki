# Lidar: Livox Mid-100

<img align="left" src="images/overview/Livox-Mid-100-LiDAR-Sensor.png" alt="Livox Mid-100" width="250">

The most important sensor for this project is the [Livox Mid-100 3D-Lidar](https://www.livoxtech.com/mid-40-and-mid-100). 

The sensor captures 3D PointCloud information of the environment (returned as PointCloud2 ROS messages) which allows the detection of static and dynamic objects with a horizontal FOV of 98.4° and a vertical FOV of 38.4° with a maximum range of 130 m (@ 20% reflectivity of the objects). The minimal detection distance is around 1 m. It is mounted in the front of the bike at around 1.5 m above ground level and records about 300,000 points/s. 

<img align="left" src="images/Lidar_FOV.png" alt="Lidar FOV">

We use this sensor mainly for SLAM, i.e. the bike creates a 3D map of the environment where it is driving and localizes itself on that map (more info about that in section "Software"). A 2D projection of the maps is used for planning.
Additionally, the ROS base local planner can take the point cloud data as its input for obstacle avoidance, i.e. deviating from the global path to navigate around an obstacle or pedestrian that is in the way. 

First steps in exploring the data that is captured by the Lidar should be visualizing the Point Cloud using for example the [Livox ROS Driver](https://github.com/Livox-SDK/livox_ros_driver). 