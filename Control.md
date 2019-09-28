# Control
The local planner sends out commands to the rickshaw control, which are then carried out. The Control is split up into two parts, the driving and the steering. The driving controller turns the electrical motor in the back wheel of the rickshaw on and off. The closed loop steering controller controls the two myo-muscles that are on the the front part of the rickshaw.

This control stack is the interface between the local planner of the path planning and the FPGA on the rickshaw. It receives instructions via the /cmd_vel ROS-Topic and converts them into commands send to the FPGA via several ROS-Topics. The FPGA then executes these commands and interacts with the driving hardware directly.

# Overview
![Control overview](images/control/control_overview.png)
The control of the autonomous driving consist of several ROS-nodes implemented in python. 

The input for the control either comes from the local planner or from the startup ROS-node (startup_seq.py) (if you want to test steering). This input contains the desired commands for turning and driving forward. The turning command is converted into a desired angle, the rickshaw should steer towards. This angle is given to the two PID-controllers (steering_controller.py) for the two myo-muscles. The controllers compare this set point to the angle measured by the angle sensor and calculate a desired actuating value for the myo-muscles. Since the muscles are used in displacement mode this command is send to the FPGA via ROS-topic. The forward driving command is converted to a boolean true or false value (rickshaw_controller.py), that turns the motor on or off if needed. This is send to the FPGA via ROS-topic.

The status of the steering direction is read by an angle sensor. During the semester this angle sensor was publishing his readings through the FPGA, but this was replaced by a adafruit feather, that directly publishes this data. In both cases, the raw sensor data is converted (true_angle.py) into the actual angle and send to the PID-controllers.

The whole control can be configured using yams-config files stored in the roboy_navigation/config directory. You can change the PID-controllers, the startup-sequence to your liking. If you change the hardware (rewiring, repositioning, etc.) you should reflect those changes as well in the config files.

## Driving
The driving ROS-node checks for some non-holonomic constrains in the velocity command of the local planner and if there is no violation turns the command into a boolean (true if greater then threshold, false if not) and send it to the FPGA. The FPGA in turn will turn on/off the motor.
In order for driving to work, the back motor needs to have power (plug in the battery) and the assistant controller must be turned on (on the right handle). The driving assistant controller as well as a potentiometer on the FPGA control the power of the motor. Keep the assistant controller on level 1 and turn the potentiometer, until the rickshaw reaches the desired velocity.

## Steering
![Control dependencies](images/control/controller_dependencies.png)
The steering ROS-nodes creates a PID-controller for each myo-muscle and calculates the desired displacement for it. As a first step the node configures the myo-muscle to use displacement mode, by calling a ROS-service on the FPGA. As an input, the controller takes in the velocity command and first of all turns it into a steering angle. This is dependent on the wheelbase of the rickshaw and done by the target_angle_listener. As a comparison the angle_sensor_listener gets the current steering angle of the rickshaw. This is provided by the angle_converter ROS-node, which processes the raw angle data. The then calculated command is send to the FPGA via ROS-topic.
In order for the driving to work you must make sure the electronics are connected in the right way. The myo-muscles must have power (blue led) and have a working SPI-connection to the FPGA (orange led).

# Testing
You can test the control by launching the startup.launch file, which will launch several ROS-nodes that give a series of commands to the control, that needs to be executed. You can rewrite this in the startup.yaml file.