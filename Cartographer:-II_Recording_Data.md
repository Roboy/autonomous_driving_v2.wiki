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
In order to align Lidar and IMU data, their configuration to each other needs to be stated in a urdf file (_add link_). To keep this as easy as possible, both sensors ideally stay close to each other without much rotation between their coordinate frames. It turned out though, 

## II.3. Understand your environment
This mostly applies for outdoor scenarios. Walk along the paths you want to map and drive on later and try to set yourself into the Lidar's perspective. What will it see? Is the pavement tilted? Is the ground higher right next to the path? Will the Lidar after all see e.g. a building several meters away or will the laser scan just detect the grass in front of it? This is a good way to estimate your setups capabilities. Take all of those into consideration and adapt the Lidar's position if necessary. 

Going back to hardware limitations, consider your realistic lidar range. Due to tilting and visibility conditions this might significantly differ from capabilities stated. Consequently, you might need to get rather close to obstacles to actually detect them in a way Cartographer will recognize them again later. Also, what paving is used? What will the IMU record? Having a rough ground might render the IMU useless due to noise.

Furthermore, consider your environment dynamics. Are there plenty of humans walking about? Cars or Trucks driving by? Cartographer can deal with that. However, humans that walk, stop to watch you and then suddenly walk again can be understood as features. So in case you have a feature-poor environment (like outdoors in grassland with just a few trees) make sure this doesn't happen as it will mess up your recording.
