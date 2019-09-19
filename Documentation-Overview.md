# Introduction
The Roboy ice-cream rickshaw is the next step for teaching Roboy to drive autonomously. The Autonomous Driving Team has upgraded the AD HW-stack from 2D-Lidar to 3D-Lidar in order to SLAM their way around the campus of TU Munich in much more detail. Areas have been mapped countless times allowing the finest global and local planning algorithms to guide the cutest robot in town on his smooth and well-PID-controlled path to its destination. 

If you want to be able to follow Roboy on his bike trip this article should give you an overview of the nuts and bolts. Feel free to dive deeper and gain a better understanding by following the links provided in this article. You should find everything from here. Everything related to the software can be found in the [Github repository](https://github.com/Roboy/autonomous_driving_v2). The README gives you instructions on how to install, and run the software required for the autonomous ride.


# Who is this article for?
It is written for:

* future and present Roboyans
* anyone interested in robotics or autonomous driving
* adventurous ROS programmers
* in general tech savvy people
* you, thinking about building a humanoid soft robot that autonomously drives a rickshaw to [serve ice cream](https://roboy.org/#roadmap)

to get a quick understanding about the project without the need for a deep-dive.

The goal of this article is that the reader understands within 5-10 minutes what this project is about and comprehends what the components of the system are and what they do. It does not require previous knowledge about autonomous driving technology. Since the Roboy project is based on ROS it is helpful to have some experience if you want to deep dive into the features but not required to understand this article. If you want to learn about ROS the official documentation is a great place to start.


**Quick note to all non-Roboyans:**

All of this work was done from May 2019 until September 2019 by students at Technical University of Munich as part of the [Roboy project](https://roboy.org/). Check out the "Team" paragraph at the bottom of the page and feel free to contact us. While we try to make everything accessible that is required for the project you might come across a link to a very specific article that is not accessible for people outside of the Roboy Project. If you feel the need that this information is important for your understanding please contact us.

# Our Vision
As part of the Roboy project the team created a vision video at the beginning of the semester to outline the goal of the semester:

[![Vision Video](https://img.youtube.com/vi/XDNRpFA7X3A/0.jpg)](https://www.youtube.com/watch?v=XDNRpFA7X3A)


The vision of this project was simple: We want to enable Roboy to drive its ice-cream rickshaw autonomously around the campus Garching of TU Munich.

Therefore, we partnered with the "Pimp My Cone" team that is mainly responsible for building the Roboy bike, attaching the required sensors and electronics and supported us in all the hardware problems. They also equipped the Roboy Bike with a "ghost mode" allowing the bike to operate without Roboy by steering with the same MyoMuscle units that are also used inside Roboy and accelerating with the motor that is built into the bike.

# Semester Results
What we achieved:
* mounting and integration of 3D Lidar sensor
* recording of three maps of sites at TU Munich campus Garching and localizing on these maps (applying and tuning a SLAM framework called [Google Cartographer](https://google-cartographer-ros.readthedocs.io/en/latest/)) 
* development and implementation of a custom global planner customized for rickshaw dynamics
* adoption of the base local planner (from ROS navigation stack) to navigate around obstacles
* tuning of a PID controller to steer the bike
* dockerization the whole SW stack
* driving tests in an indoor and outdoor environment where the Roboy Bike autonomously moved to the navigation goal set in Rviz
* implementation of an interface to the Luigi team (possibility to set a goal location via a ROS service)

What could be done for Autonomous Driving 3.0 next semester:
* use 3D camera to incorporate road information (curbs, lines etc.), obstacles and pedestrians
* implement a multi dimensional occupancy grid map to signify preferred paths (prefer sidewalk over street) and adapt planner to these preferences

## Roboy Finals Video
At the end of the semester a final video was shot showing the features of the autonomously driving Roboy Bike:

[![Final Video](https://img.youtube.com/vi/2fRTRsJg-EY/0.jpg)](https://www.youtube.com/watch?v=2fRTRsJg-EY)


# Hardware and Sensor Overview

In order to understand the core of our work, i.e. the software, one needs to first get an understanding of the hardware, sensors and what data they provide. This section should give all the necessary information for that.

## Lidar: Livox Mid-100
<img align="left" src="images/overview/Livox-Mid-100-LiDAR-Sensor.png" alt="Livox Mid-100" width="250">

The most important sensor for this project is the [Livox Mid-100 3D-Lidar](https://www.livoxtech.com/mid-40-and-mid-100). 

The sensor captures 3D PointCloud information of the environment (returned as PointCloud2 ROS messages) which allows the detection of static and dynamic objects with a horizontal FOV of 98.4° and a vertical FOV of 38.4° with a maximum range of 130 m (@ 20% reflectivity of the objects). It is mounted in the front of the bike at around 1.5 m above ground level and records about 300,000 points/s. 

We use this sensor mainly for SLAM, i.e. the bike creates a 3D map of the environment where it is driving and localizes itself on that map (more info about that in section "Software"). A 2D projection of the maps is used for planning.
Additionally, the ROS base local planner can take the point cloud data as its input for obstacle avoidance, i.e. deviating from the global path to navigate around an obstacle or pedestrian that is in the way. 




## IMU: SBG Ellipse2-A
<img align="left" src="images/overview/imu.png" alt="IMU" width="250">

To augment our Lidar recordings, we are additionally using a SBG Ellipse2-A Inertia Measurement Unit. 

Ellipse2-A is a cost-effective high performance Attitude Heading Reference System (AHRS). Factory calibrated from -40 to 85°C, this robust inertial motion sensor provides Roll, Pitch, Heading, and Heave data. The accuracies are 0.1° Roll and Pitch over 360° and 1° Heading (Internal Magnetometers).

The IMU mainly enables the SLAM algorithm to align Lidar recordings with the direction of gravity defining the z-direction and provides an additional source of information for matching the Lidar scans.

For more information about the IMU itself, see [SBG System's website](https://www.sbg-systems.com/products/ellipse-2-series/). Details about SLAM and other software applications can be found in the following section "Software".




## Steering angle sensor

<img align="left" src="images/overview/angle_sensor.jpg" alt="angle sensor" width="250">

An angle sensor is needed to retrieve the current steering angle of the bike that is then used to perform accurate steering deploying a closed-loop PID controller (see Software Overview section). 

For this task of measuring the angle, the "Pimp My Cone" (former "Bike To Rickshaw") team supported us by mounting a Hall-effect sensor on top of the axis of rotation. By measuring the magnetic field, this sensor picks up the change in angle towards the neutral position. The angle value is then published via an FPGA to the ROS network.


## Myo-muscles for steering

<img align="left" src="images/overview/myo-muscle.png" alt="myo muscle unit" width="250">


To keep it very simple, a myo-muscle consists of a winch motor that can pull a string. This mimics the way human muscles contract and by using two muscles working in opposite directions (antagonist muscles, compare biceps and triceps) back-and-forth movement is possible.

By placing one myo-muscle unit on each side, the bike can steer itself without the help of Roboy. Together with the angle sensor and the PID steering controller, ghost mode steering (steering without the help of Roboy) can be achieved.





# Software Overview
Now to the core of the project: the Software. This section should give you a good overview of the different software modules. For details, please follow the provided links to other articles.

For instructions on how to install and run the code, start with the README of our [repository](https://github.com/Roboy/autonomous_driving_v2).


## Localization and Mapping: Lidar SLAM with Google Cartographer

<img align="left" src="images/overview/cartographer.png" alt="Logo Google Cartographer" width="250">

The first step in our software is to create a map and localize the bike on that map by using the [SLAM](https://en.wikipedia.org/wiki/Simultaneous_localization_and_mapping) system [Google Cartographer](https://github.com/googlecartographer/cartographer).

To enable autonomous driving, Roboy needs to get an understanding of its surroundings, i.e. the static and dynamic objects around it. By constructing a 3D map out of the Lidar data, Roboy gets a representation of its static environment. This map can then be used to localize Roboy and other moving objects (pedestrians, cars) in this environment and plan the path to the desired destination accordingly. 

We use the PointCloud2 data from the Lidar sensor and Imu data (linear acceleration and angular velocity) from the IMU to record data while we are driving around to build a map. Once the whole map of an area is built, Roboy can, at a later stage compare, the current PointCloud2 information to the previously built map to figure out at which position it currently is. The contemporaneous combination of building a map and localizing yourself on the map is called SLAM (Simultaneous Localization And Mapping).

We use the [ROS implementation](https://github.com/googlecartographer/cartographer_ros) of Google Cartographer for that as it provides the necessary tools for combining Lidar and IMU data for 3D applications. For general information about the tool check out the [Cartographer ROS Read the Docs site](https://google-cartographer-ros.readthedocs.io/en/latest/).




## Path planning

With the map constructed by SLAM as a basis, Roboy can plan its path on it. In general, path planning is divided into global and local planning. In a nutshell, this means that the global plan finds the ideal path on a static map. When Roboy later actually tries to drive this path it continously monitors moving objects (pedestrians, cars, etc.) and adapts the global plan if needed. This is called the local plan.

The ROS navigation stack provides an all-in-one solution to solve both of these problems. However, the ROS global planner does not consider some restrictions (e.g. that the bike can not turn in place and therefore we can't plan a u-turn. This is why our code has a custom global planner but still uses the local planner from the ROS navigation stack.



### Global planning

<img align="left" src="images/Planner.gif" alt="Global Planner" width="350">

Global planning finds the ideal path on a static map that was generated by SLAM in the previous steps, i.e. this planning step does not consider dynamic obstacles such as pedestrians.

However, the global planner of the [ROS navigation stack](http://wiki.ros.org/navigation) was not applicable for our case because it assumes that the robot can turn in place (holonomic robot) which is not possible with our bike. Instead, the custom [implementation](https://github.com/Roboy/autonomous_driving_v2/tree/devel_planning/quadtree_planner) was made that considers the fact that the bike has a minimal turning radius.



### Local planning

<img align="left" src="https://github.com/Roboy/autonomous_driving/blob/wiki-material/wiki-material/overview/local_planner_4_3.gif" alt="Local Planner" width="350">

Local planning allows obstacle avoidance (e.g. driving around pedestrians) by considering dynamic obstacles by replacing the global path piece-wise with a collision-free local path.

Here, we use the local planner provided by the ROS navigation stack. It subscribes to the raw point cloud data provided by the Lidar and plans a path around an obstacle in case it is picked up by the Lidar.

For more information, read the article about the [ROS navigation stack](http://wiki.ros.org/navigation), in general, or the [base_local_planner](http://wiki.ros.org/base_local_planner?distro=melodic). 




## Dockerization

<img align="left" src="images/overview/docker.png" alt="Logo Docker" width="250">

As we experienced a lot of problems building certain ROS nodes on different systems, we created four Docker containers that virtualize and reliably build the whole SW stack.

In doing this, we do not add any new features to the project but we want to make the building process more convenient by removing time consuming dependency fixing. Also we configured the Docker containers in a way that ROS messages can be shared between the host and the Docker containers.

If you are not familiar with Docker these [Docker docs](https://docs.docker.com/) are a great way to start. For instructions on how to get the Docker containers in our project running, we created a separate README in the  [master branch](https://github.com/Roboy/autonomous_driving_v2/tree/master) of our repository.

# The team 
ToDo: Insert Picture!

[Lennart Haller](https://github.com/lennarthaller) (Tech Lead), [Julian Kunze](https://github.com/JulianKu), [Dominik Muhle](https://github.com/DominikMuhle), [Maximilian Kempa](https://github.com/MaxKempa)
