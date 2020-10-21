This package requires the installation of ROS, ideally Melodic (tested). Refer to the ROS tutorials for further information. 
Before the installation of frontier_exploration_3d, make sure that you have an appropriate UAV model, control, SLAM, path planning and navigation modules. 

For SLAM installation instructions please refer to the [Cartographer SLAM](https://github.com/larics/exploration-datasets/wiki/Cartographer-SLAM).

# Installation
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

Make sure that you have sourced bashrc/.zshrc file and then run:
```sh
catkin build frontier_exploration_3d
``` 

# Starting the example:

. sensor_msgs/PointCloud2 data from topic /cloud_in.
You need to remap this topic to your sensor data and provide a tf transform between the sensor data and the static map frame.
You need a SLAM.

For a simple example start following:
1. ``roslaunch frontier_exploration_3d simple_environment.launch``
2. ``roslaunch frontier_exploration_3d 3D_cartographer.launch``
3. ``roslaunch frontier_exploration_3d frontier_server.launch``

Use RViz to visualize uutput topics:

1. /UAV_NAMESPACE/best_frontier_maker, type: Marker
2. /UAV_NAMESPACE/occupied_cells_vis_array, type: MarkerArray
3. /UAV_NAMESPACE/free_cells_vis_array, type: MarkerArray
4. /UAV_NAMESPACE/frontier_cells_vis_array, type: MarkerArray
5. /UAV_NAMESPACE/octomap_binary, type: Octomap
