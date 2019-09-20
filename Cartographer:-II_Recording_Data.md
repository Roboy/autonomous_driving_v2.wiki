# II. Recording Data

The easy answer: In the ad-sensors docker, call `roslaunch roboy_ad data_recording.launch`. 

But what does this launch file do? And what should you keep in mind when recording?

## II.1. The recording launch file

Why don't we just call `rosbag record /imu_data /livox/lidar`?
Well, first of all the `/imu_data` topic provided by the SBG IMU ROS driver itself does not publish messages in the correct format which is why you should subscribe to the `/imu` topic published by our remapping script instead. Furthermore, it turned out that the Livox ROS driver publishes messages in the right format but with incorrect time stamps (as no sync source for the time is connected). This corrupts the messages in a way that Google Cartographer cannot work with them anymore. Therefore, the `fixBag3D.py` takes care of aligning both IMU and Lidar time stamps which makes them Cartographer compliant again.
Additionally, the launch file provides options/flags to record Lidar or IMU only, specify the directory and filename for the bag file that is recorded and also allows for turning of the repair step. Call `roslaunch roboy_ad data_recording.launch --ros-args` to see how to specify them.

## II.2. Understand your hardware
Two examples about hardware limitations:

- The Lidar sensor cannot view around corners but only in straight lines. Also, it has a limited FOV and range (see [hardware lidar](https://github.com/Roboy/autonomous_driving_v2/wiki/Hardware%3A-Lidar) section). Keep in mind to look at sites from different perspectives to not have "shadows", i.e. areas that the Lidar didn't reach and that are therefore not mapped.
- An IMU measures accelerations. If you give the bike a quick ride over very bumpy ground your recordings will have so much noise that it renders all IMU data unusable.

Keeping those two examples in mind, try to estimate your expected sensor performance in your environment.

## II.2. Understand your setup
In order to align Lidar and IMU data, their configuration to each other needs to be stated in a [urdf file](https://github.com/Roboy/autonomous_driving_v2/blob/devel_slam/cartographer_ros/urdf/rickshaw.urdf). To keep this as easy as possible, both sensors ideally stay close to each other without much rotation between their coordinate frames. From experimenting with different setups it turned out though, that the Lidar sensor somehow interferes with the IMU (probably by emitting electromagnetic waves) which renders the IMU data useless. It is therefore advised not to mount the IMU directly onto the Lidar but keep some space between them.

## II.3. Understand your environment
Inspect the area that you would like to map beforehand. How does the ground look like? Is it flat and even or strewn with bumps? Will your vehicle be able to drive on that ground? Also consider that bumps might influence the IMU data introducing noise.
Also have in mind what the Lidar will see. Are you "illuminating" all areas of the map where you to later drive on sufficiently? Also in general, Cartographer can deal with moving objects such as pedestrians or other vehicles but if your following a certain type of object and this objects remains in the Lidar's FOV for a longer time, it might influence the quality of your map.
If your using our whole SW stack, also have in mind that obstacles are inflated by the path planner to increase safety. Having this in mind, make sure that paths are wide enough to actually drive on them even with inflated obstacles.