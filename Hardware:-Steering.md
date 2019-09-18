# Steering angle sensor

<img align="left" src="images/overview/angle_sensor.jpg" alt="angle sensor" width="250">

To measure the current steering angle a Hall-effect sensor is needed.

For this, our cooperating Team Bike To Rickshaw installed a Hall-effect sensor on the bike. By measuring the magnetic field this sensor picks up the change in angle towards the neutral position. The angle is then published to the ROS network.

In order to achieve accurate steering by implementing a steering controller (see Software Overview section) a steering angle sensor is needed to get the current angle. 
