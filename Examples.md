# Demo Day September 7th, 2019

## Preparation

### Leia
Build the dockers as stated [here](https://github.com/Roboy/autonomous_driving_v2/blob/master/README.md)


### Hardware Setup
As a Roboyan you can find the HW setup described here:
https://devanthro.atlassian.net/wiki/spaces/SS19/pages/526549007/HOW+TO+Test+steering+with+the+ad-control+docker


### Map
Have a map of your environment in the `.pbstream` file format.

### Bike
Position bike physically somewhere on the map. Fastest localization convergence will be achieved by positioning the bike close to the starting position of the map recording run.


## Demo

### Software Setup

#### Control
As a Roboyan you can find the description here:
https://devanthro.atlassian.net/wiki/spaces/SS19/pages/526549007/HOW+TO+Test+steering+with+the+ad-control+docker


#### Localization 
As a Roboyan you can find the description here:
https://devanthro.atlassian.net/wiki/spaces/SS19/pages/528777217/HOW+TO+Localization

#### Navigation (Path Planning)
As a Roboyan you can find the description here:
https://devanthro.atlassian.net/wiki/spaces/SS19/pages/531267585/HOW+TO+Path+Planning

## What it should look like
<iframe width="560" height="315" src="https://www.youtube.com/embed/FnxZikNAppA" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>


## Troubleshooting
I ran all the scripts, but the bike is not moving. What should I do? 

* Check if the rickshaw is localized properly on the map. If not, try manually moving the rickshaw forward a few meters meters until it does.
* Try setting navigation goal in RVIZ and check wheter a global plan to the goal is created (red curve).
* Check if navigation software is working by listening to `rostopic echo /cmd_vel`. 
* Check that control commands for the hardware are being issued: `rostopic echo /roboy/control/GPIO` for rickshaw motor and `rostopic echo /roboy/middleware/MotorCommand` for the steering. 
* If control commands are being published, I have bad news for you: the problem is most probably in the hardware. 
* Check yellow LED on the motorboards is running. If not, restart the motorboards

If you've done all the steps and the bike is still not moving, grab someone from the hardware team and ask them to check the hardware. 