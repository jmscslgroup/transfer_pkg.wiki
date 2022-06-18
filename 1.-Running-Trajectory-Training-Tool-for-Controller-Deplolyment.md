# Deploying A Controller in Simulation
------------------------------------
## Set up
### ROS installation
Install ROS Melodic (if using Ubuntu 18.04), and ROS Noetic (if using Ubuntu 20.04).
See instructions for installation here: http://wiki.ros.org/melodic/Installation/Ubuntu (Ubuntu 18.04)
or https://wiki.ros.org/noetic/Installation/Ubuntu 

### Set up a folder for parameter saving to mimic live deployment on Raspberry
```
sudo mkdir -p /var/panda/CyverseData/JmscslgroupData/bagfiles
sudo chown -R $USERNAME  /var/panda/CyverseData/JmscslgroupData/bagfiles
```
## Package Installation
```
mkdir -p ~/catkin_ws/src
cd ~/catkin_ws/src
git clone https://github.com/jmscslgroup/hoffmansubsystem && \
git clone https://github.com/jmscslgroup/followerstoppermax4rl && \
git clone https://github.com/jmscslgroup/followerstoppermax && \
git clone https://github.com/jmscslgroup/followerstopperth && \
git clone https://github.com/jmscslgroup/followerstopperth4rl && \
git clone https://github.com/jmscslgroup/micromodel && \
git clone https://github.com/jmscslgroup/trajectory_07_05_2021_real && \
git clone https://github.com/jmscslgroup/velocity_controller && \
git clone https://github.com/jmscslgroup/integrator && \
git clone https://github.com/jmscslgroup/margin && \
git clone https://github.com/jmscslgroup/can_to_ros && \
git clone https://github.com/jmscslgroup/transfer_pkg && \
git clone https://github.com/sarahbhaskaran/accel_4th_order.git && \
git clone https://github.com/sarahbhaskaran/accel_to_vel.git && \
git clone https://github.com/sarahbhaskaran/accel.git && \
git clone https://github.com/nathanlct/trajectory_training.git && \
git clone https://github.com/CIRCLES-consortium/algos-stack.git && \
cd algos-stack && git checkout setpoint_rahul && cd .. && \
cd trajectory_training && git checkout ros-controller && cd ~/catkin_ws/ && catkin_make
```

## Running a test installation

```
cd ~/catkin_ws/src/trajectory_training && ./trajectory_script.sh
```

Output logs, associated figures, and results will be stored in `~/catkin_ws/src/trajectory_training/data/simulate`.