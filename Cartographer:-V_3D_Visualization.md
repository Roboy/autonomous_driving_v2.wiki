# V. 3D Visualization
As Google Cartographer itself is only able to display maps in 2D, you need to use another tool to actually visualize your maps in 3D. Google provides the [Point Cloud Viewer](https://github.com/googlecartographer/point_cloud_viewer) for this purpose.

## V.1. Data preparation
First, you have to convert your data into the standard PLY format. For this you need both, `pbstream` map file and `bag` file of the recording that map file is based on. Google Cartographer's [assets writer](https://google-cartographer-ros.readthedocs.io/en/latest/assets_writer.html#configuration) helps with the creation of the `ply` file: Just run this [launch file](https://github.com/Roboy/autonomous_driving_v2/blob/devel_slam/cartographer_ros/launch/assets_writer_ply_probgrid.launch) and it will create the file for you.

## V.2 Point Cloud Viewer
Follow the instructions in the [point cloud viewer repository](https://github.com/googlecartographer/point_cloud_viewer#point-viewer) to install it. You can simply follow the instructions in the Readme to first build the necessary octtree and then use the sdl viewer to display this map. Everything is well documented in the Readme.

If you like to change the speed of movement and turning in the sdl viewer, in the `camera.rs`file (/point_cloud_viewer/sdl_viewer/src/) change in line 105 `movement_speed` and line 239 `turning speed`.

As a result, you will see a 3D representation of your map as shown below.

_TODO: Add GIF of 3D map_