This package requires the installation of ROS, ideally Melodic (tested). Refer to the ROS tutorials for further information. 
Before the installation of frontier_exploration_3d, make sure that you have an appropriate UAV model, control, SLAM, path planning and navigation modules. 

For SLAM installation instructions please refer to the [Cartographer SLAM](https://github.com/larics/exploration-datasets/wiki/Cartographer-SLAM).

# Installation

Before you clone the repository, make sure that you have all necessary libraries:
```sh
sudo apt-get install python-catkin-tools ros-<distro>-octomap-* libdlib-dev 
``` 

Clone the repository into a new ROS/Catkin workspace.
Download or clone an older version of the octomap (for instance 1.7.2) into the workspace.

```sh
git clone https://github.com/larics/exploration-datasets.git
git clone https://github.com/larics/mean_shift_clustering.git
```

Add the following lines to your .bashrc/.zshrc file: 

```sh
export UAV_NAMESPACE=red
export octomap_DIR=export octomap_DIR=~/catkin_ws/src/octomap-1.7.2/octomap/lib/cmake/octomap
```
Notice that you are free to set UAV_NAMESPACE.

Make sure that you have sourced bashrc/.zshrc file and that you build in Release and compile your workspace:

```sh
catkin config --cmake-args -DCMAKE_BUILD_TYPE=Release
catkin build
``` 
In order to launch a full simulation and close the loop, you need SLAM, path planning and navigation modules. Run Gazebo (with worlds proposed in [this](https://github.com/larics/exploration-datasets/tree/main/frontier_exploration_3d) repository), your UAV model, control, path planning and navigation.
If you want to launch [Cartographer SLAM](https://github.com/larics/exploration-datasets/wiki/Cartographer-SLAM), type:

```sh
roslaunch frontier_exploration_3d 3D_cartographer.launch
```
Finally, set [parameters](https://github.com/larics/exploration-datasets/wiki/Parameters) and run following:

```sh
roslaunch frontier_exploration_3d frontier_server.launch
```
In order to start exploration, call service:

```sh
rosservice call /red/exploration/toggle "data: true"
```
Now you can [visualize](https://github.com/larics/exploration-datasets/wiki/Visualization) exploration data in RViz.

After the exploration, you can save the generated OctoMap:

```sh
rosservice call /red/exploration/save_octomap "{}"
```