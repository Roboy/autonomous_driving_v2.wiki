# IV. Localization

## IV.1 Map data
It is required that you have a clear map of your environment in the `pbstream` file format created as stated in the [mapping section](https://github.com/Roboy/autonomous_driving_v2/wiki/Cartographer%3A-III_Mapping).

Hint: For quick localization when demoing, start the recording of the trajectory you use for mapping in the same place your demo trajectory will begin. This eases convergence of pure localization. 

## IV.2 Tuning
For tuning global localization, you need to consider two scenarios. 

First, where on the map are you? A new trajectory will always begin in the map's origin, so in the point where you started your trajectory when recording the map. To localize yourself globally, a certain subset of maps from the whole map is compared against the submaps you just recorded. If the resemblance is above a certain threshold (`global_localization_min_score`), the robot will be localized in some place on the map and jump there. 

Second, once localized on the map you do not want to drive "blindly" but check which of the submaps of the map are a good match to what you currently see.

Hyperparameters again are set in [a lua file](https://github.com/Roboy/autonomous_driving_v2/blob/devel_slam/cartographer_ros/configuration_files/localization_rickshaw.lua).