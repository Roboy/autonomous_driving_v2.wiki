# III. Creating a map
Once you have recorded data of the area you want to map you can start using the SLAM algorithm, Google Cartographer in our case. This page will guide you through the general process of setting the system up; Google Cartographer provides a large number of hyperparameters though, of which some can be left to default and some need to be tuned for your robot's and environment's characteristics in particular. You start by having a look in the [official documentation](https://google-cartographer-ros.readthedocs.io/en/latest/algo_walkthrough.html) it will not explain everything and you need to experiment some time to get a rough understanding of what parameters you need to tune to improve the outcome of your mapping.  

## III.1. Basic Cartographer Configuration
As stated in [the previous section](https://github.com/Roboy/autonomous_driving_v2/wiki/Cartographer%3A-II_Recording_Data#ii2-understand-your-setup), you need to define the relations between your robot and your sensors in the according [urdf file](https://github.com/Roboy/autonomous_driving_v2/blob/devel_slam/cartographer_ros/urdf/rickshaw.urdf). All other hyperparameters will be defined in the [lua configuration file](https://github.com/Roboy/autonomous_driving_v2/blob/devel_slam/cartographer_ros/configuration_files/rickshaw_outdoor.lua). If you want to know what default values each hyperparameter has, have a look into [the Google Cartographer repository](https://github.com/googlecartographer/cartographer/tree/master/configuration_files), in particular into the `pose_graph.lua` and `trajectory_builder_3d.lua`.

## III.2. Tune PointCloud Matching
It is highly recommended to start by tuning local SLAM (matching individual PointCloud scans) only first, turning off the global SLAM. This can be done by setting `POSE_GRAPH.optimize_every_n_nodes` to 0.
The scan matching vastly depends on your robots local dynamics. Is it subject to non-holonomic constraints? Will it go very fast? Based on such considerations, you can set search windows to find scan correlations in as well as scan matching weights. Search windows are rather intuitive, considering the weights however, how easy do you want the scan matching to shift scans around? Remember: if you set a too high weight, your robot will be stuck in one place with the environment "passing by". But setting it too low the scan matcher is able to place scans just somewhere within the search window.

The main parameters too tune here are `TRAJECTORY_BUILDER_3D.num_accumulated_range_data`, `TRAJECTORY_BUILDER_3D.ceres_scan_matcher.translation_weight`, `TRAJECTORY_BUILDER_3D.ceres_scan_matcher.rotation_weight`, `TRAJECTORY_BUILDER_3D.real_time_correlative_scan_matcher.linear_search_window`, `TRAJECTORY_BUILDER_2D.real_time_correlative_scan_matcher.angular_search_window`. First, try around with parameters on a logarithmic scale to find suitable ranges for each one, then tune more fine-grained.

In the end, you will get the relative motion between scans. This information is accumulated in so called _submaps_ consisting of a certain number of scan messages. 

When tuning, it is vital that you avoid any broken submaps as cartographer will most likely not recover from it.  Each submap has to have clear indications on free and occupied space with sharp obstacle boundaries. Furthermore, submaps should be aligned roughly with correct distances and angles. If the matching error between submaps increases over time, i.e. after a while angles or distances between structures in your map do not fit perfectly anymore, in this phase of parameter tuning, do not worry as global optimization most likely will take care of it.

## III.3. Tuning global optimization
This depends on your environment. Do submaps contain distinct landmarks? Are you able to see certain landmarks from several submaps? Does your environment contain unique global landmarks? What you like to achieve in this phase is called _loop closure_. This means, Cartographer will, through global optimization, recognize a previously-visited location and update the map accordingly improving submap alignment. This can be a problem as model or algorithm errors might assign wrong constraints or simply miss the previously seen location.

In our case it was sufficient to tune `POSE_GRAPH.optimize_every_n_nodes`, `POSE_GRAPH.constraint_builder.fast_correlative_scan_matcher_3d.linear_z_search_window` and `POSE_GRAPH.constraint_builder.fast_correlative_scan_matcher_3d.linear_xy_search_window`. But you might also want to have a look at `POSE_GRAPH.constraint_builder.loop_closure_translation_weight` and `POSE_GRAPH.constraint_builder.loop_closure_rotation_weight`.

The general tuning procedure is the same as for the local case. Adapt search windows and weights to your and the environments needs.

## III.5. Save a map

When being run with the `offline`-node set as defined in the [launch file](https://github.com/Roboy/autonomous_driving_v2/blob/devel_slam/cartographer_ros/launch/rickshaw_outdoor3d.launch), Cartographer will save a `pbstream`-file next to the loaded `bag`-file upon finishing the optimization. 
If cartographer is run in online mode, follow the instructions [in the official documentation](https://google-cartographer-ros.readthedocs.io/en/latest/assets_writer.html#sample-usage) to save a `pbstream`-file.

When running pure localization as described in the next chapter, Cartographer will load a specified `.pbstream`-file where the map localization is being performed on. It will also publish that map on the `/map` topic. 

If you prefer or need to convert a `.pbstream`-file into a `.yaml` and `.pgm` pair, i.e. to use for the path planner, see just run 
```rosrun cartographer_ros cartographer_pbstream_to_ros_map -pbstream_filename /PATH/TO/PBSTREAM/FILE```