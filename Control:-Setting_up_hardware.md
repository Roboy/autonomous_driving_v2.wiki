# Setting up the hardware

#### FPGA
Connect the FPGA to power, the blue LED should be lit.
##### Angle sensor
The new angle-sensor must be connected to the adafruit-feather and the feather to a usb-hub (Power only) on leia.
In order to have the angle sensor publish data run the following.
```
rosparam set /rosserial_embeddedlinux/tcp_port 11511
rosrun rosserial_python serial_node.py tcp "__name:=ad_serial"
```
After running those commands replug the feather to restart it.
Check if it publishes messages

##### Motor Control

###### SPI-connection
The myo-muscles are connected to the FPGA with and SPI-connection.
The big connector on the cable (4 pins) should be plugged into SPI_1 connector on the FPGA.
The other cables should be plugged into the headers next to the big connector in the order you need them to be (the order decides which motor_id the motors will have)
From left to right  the IDs are the following [14 13 12 11 10 9] (reassign the values in the config file).
Each cable connects to one of the breakout-boards along the cable.

###### Motor Boards
The motorboards should be powered (blue LED) and the SPI connection needs to be plugged in (orange LED). Also check if the displacement sensor is activated

##### Driving Motor
On the FPGA check if the potentiometer is connected with the black cable should be connected to ground and the yellow cable should be connected on the 3rd slave-select of the SPI_0
Power the Driving Assistant of the motor on the right handle (press power button) and set the setting to 1