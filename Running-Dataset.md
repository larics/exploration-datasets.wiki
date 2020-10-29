### Visualization of the OctoMap

If you want to display in RViz already generated OctoMap from [octomap folder](https://github.com/larics/exploration-datasets/tree/main/octomap) run **roscore** and in the another terminal type:

```sh
cd octomap/ && rosrun octomap_server octomap_server_node octomap.binvox.bt
```

Run rviz:

```sh
rosrun rviz rviz
```

Set fixed frame to ```map```.

Add the display by selecting Add->By display type->octomap_rviz_plugins->OccupancyGrid and choose ```/octomap_binary``` topic.
For more information refer to [visualization](https://github.com/larics/uav_frontier_exploration_3d/wiki/Visualization).

### SubmapCloud from Gazebo
Download **gazebo-exp.bag** file from [bags](https://drive.google.com/drive/folders/1dIQvumOzgWsJr2CYsamdxNn6f0hw1Tmd?usp=sharing) and type:

```sh
rosbag play gazebo-exp.bag --clock
```
An input to your algorithm is the ```/red/submap_cloud``` topic (type [PointCloud2](http://docs.ros.org/en/melodic/api/sensor_msgs/html/msg/PointCloud2.html)), which is generated using [Cartographer SLAM](https://github.com/larics/uav_frontier_exploration_3d/wiki/Cartographer-SLAM). The current UAV position (```/bebop/base_link```) in the frame ```map``` is contained in the ```/tf``` topic. Furthermore, you can test your algorithm using velodyne points ```/red/leddar_points``` (type [PointCloud2](http://docs.ros.org/en/melodic/api/sensor_msgs/html/msg/PointCloud2.html)) as an input.

### SubmapCloud from the Real World
Download **real-world-exp.bag** file from [bags](https://drive.google.com/drive/folders/1dIQvumOzgWsJr2CYsamdxNn6f0hw1Tmd?usp=sharing) and type:

```sh
rosbag play real-world-exp.bag --clock
```
An input to your algorithm is the ```/submap_cloud``` topic (type [PointCloud2](http://docs.ros.org/en/melodic/api/sensor_msgs/html/msg/PointCloud2.html)), also generated using [Cartographer SLAM](https://github.com/larics/uav_frontier_exploration_3d/wiki/Cartographer-SLAM). The current UAV position (```/base_link```) in the frame ```map``` is contained in the ```/tf``` topic.

You can visualize all these topics in the RViz.
