# SLAM Localization
       - rely entirely on offline map when localizing
       - consider standing for longer times when tuning parameters

# IMU mounting position
       - Lidar interferes with IMU
       - consider mounting at position further away from Lidar
       - shield IMU
# Odometry sources for SLAM
consider
       - GPS
       - second Lidar
       - steering angle
       - wheel speed
       - vision

# Steering angle sensor mount
       - atm mounting position not accurately repeatable since it's hold in position using glue or tape
        --> maybe design new mount, where orientation and distance to magnet is fixed