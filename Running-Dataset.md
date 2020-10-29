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

