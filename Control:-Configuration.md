# Configuration of the control

The config files contain every important parameter of the control, you can change.
There are 6 config files in total. The first 4 config files are determined by the hardware and electronics on the bike.
In this config files all changes with the hardware are reflected.
The last two config files are for tweaking and testing the actual controller. 
In the following the structure of the config files is shown and explained.

#### Geometry
This configfile describes the geometric positions of the rickshaw and its motors

```
# if you change this yaml file run the load_compensation script in the script directory with normal python
Motors:
    left_motor:
        x: 60
        y: -25
        z: 10
    right_motor:
        x: 60
        y: 25
        z: 10
ForcePoints:
    fp_lm:
        x: 65
        y: 12
        z: 0
    fp_rm:
        x: 65
        y: -12
        z: 0
max_steering_angle: 30
```

For determining the coordinate system for the motors look in Rickshaw_control_Model
![Control overview](images/control/rickshaw.png)
Measure the motor coordinates (in cm) and plug them in.
The ForcePoints are the points where the tendons connect to the static part of the bike
The actual max_steering_angle is determined by the motor positions and the force points, but you can set this value how you like, as long as you stay below the actual value
Important!!! If you change these values you should run the load_compensation.py script in order to change the compensation.yaml file to reflect the changes you made.

#### Electronics
This configfile describes the electronics setup of the bike and the fpga
```
IDs:
    left_motor_id: 9
    right_motor_id: 10
    fpga_id: 2
```

Check which cable connect the motor boards to which pin of FPGA and set the values accordingly.
The fpga_id should stay at 2.

#### Calibration
This is automatically set by the calibration.launch file
```
angles:
  left: 30
  middle: 0
  right: -30
raw:
  raw_left: 2000
  raw_middle: 2600
  raw_right: 3200
```
In order to use it launch
```
rosrun roboy_navigation angle_sensor_calibration.py
```
and follow the commands.

#### Compensation
This is automatically set by the load_compensation.py script
Run it using
```
rosrun roboy_navigation load_compensation.py
```

#### Controller
In this configfile you set the parameters for the controller
```
gains:
    k_p: 500
    k_i: 0
    k_d: 1
displacement:
    min_disp: 10
    max_disp: 300
sample_rate: 5
```
The first set of parameters set the gains for the actual controller
The displacement sets the limits for the controller. The min_displacement should be greater than 0 in order for the motors to put strain on the tendons even when doing nothing
The sample_rate sets how often the controller recomputes per second.

#### Startup
This configfile defines the sequence that is done at startup
```
- "linear": 0.0
  "angular": 10
  "holdtime": 5
  "timeout": 30
```
linear sets the forward motion (0.0 for stopping 1.0 for driving)
angular sets the steering angle (in degree)
holdtime sets how long the configuration should be kept, once it is reached
timeout sets how long the rickshaw has time to reach a configuration, else it will stop the startup sequence 
