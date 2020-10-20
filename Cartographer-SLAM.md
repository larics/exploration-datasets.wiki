[Cartographer](https://google-cartographer.readthedocs.io/en/latest/) is a system that provides real-time simultaneous localization and mapping (SLAM) in 2D and 3D across multiple platforms and sensor configurations.  


## Table Of Contents

- [Installation](#Installation)
- [Running 3D SLAM](#Running)
- [Visualization](#Visualization)

## <a name="Installation"></a> Installation

```sh
sudo apt-get install -y  clang  git google-mock libboost-all-dev libcairo2-dev libcurl4-openssl-dev libeigen3-dev libgflags-dev libgoogle-glog-dev liblua5.2-dev libsuitesparse-dev libceres-dev 
```

Cartographer SLAM depents on following repositories: [cartographer](https://github.com/larics/cartographer.git ) and [cartographer_ros](https://github.com/larics/cartographer_ros.git). 
Simply clone both packages into your ROS workspace and build them.

```sh
git clone https://github.com/larics/cartographer.git && cd cartographer/
git checkout erl
git clone https://github.com/larics/cartographer_ros.git && cd cartographer_ros/
git checkout erl
catkin build cartographer_rviz
```
Building cartographer_rviz ensures building cartographer_ros_msgs, cartographer, as well as carographer_ros.

## <a name="Running"></a> Running 3D SLAM
We provide launch and config files in the frontier_exploration_3d.

## <a name="Visualization"></a> Visualization
Each waypoint is n-DOF and the type is [trajectory\_msgs/JointTrajectoryPoint](http://docs.ros.org/melodic/api/trajectory_msgs/html/msg/JointTrajectoryPoint.html). Position of each waypoint is passed through ```positions``` field. The first waypoint must also contain constraints for velocity and acceleration for that joint. These constraints can be passed through ```velocities``` and ```accelerations``` fields. The detailed call of this service with comments in code can be found in [examples/toppra\_trajectory\_call\_example](https://github.com/larics/topp_ros/blob/master/examples/topp_trajectory_call_example.py)