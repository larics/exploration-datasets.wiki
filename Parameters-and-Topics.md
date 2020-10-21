# Parameters

Parameters used in the frontier-based exploration planner are located in frontier_exploration_3d/config folder and defined in the .yaml files. Each scenario has its own .yaml file. 
The parameters are devided into three groups: exploration, octomap and clustering.

### Exploration parameters

* ```global_frame```: Name of the global frame (string)
* ```base_link_frame```: Name of the robot frame (string)
* ```depth```: Exploration depth of the OctoMap, the max depth is fixed and set to 16 (int) 
* ```radius```: If the candidate point is inside the radius of the previous visited points, the candidate is deleted from the candidate list (double)
* ```bbx_minX```: Minimum x-coordinate value of the scenario in the  ```global_frame``` . This bounds the frontier detection and not the path planning (double)
* ```bbx_manX```: Maximum x-coordinate value of the scenario in the  ```global_frame``` . This bounds the frontier detection and not the path planning (double)
* ```bbx_minY```: Minimum y-coordinate value of the scenario in the  ```global_frame``` . This bounds the frontier detection and not the path planning (double)
* ```bbx_maxY```: Maximum y-coordinate value of the scenario in the  ```global_frame``` . This bounds the frontier detection and not the path planning (double)
* ```bbx_minZ```: Minimum z-coordinate value of the scenario in the  ```global_frame``` . This bounds the frontier detection and not the path planning (double)
* ```bbx_maxZ```: Maximum z-coordinate value of the scenario in the  ```global_frame``` . This bounds the frontier detection and not the path planning (double)
* ```box_lenght```: Length of one side of the cube inside which we calculate information gain (double)
* ```k_gain```: Gain to scale exponential function in the information gain (double)
* ```lambda```: Constant, small lambda means that motion is cheap and gives priority to the information gain (double) 
* ```volume```: The total volume of the environment for exploration, used for publishing ```/red/octomap_volume``` topic (double)

***
### OctoMap parameters

* ```resolution```: The OctoMap resolution (double)
* ```octree_depth```: Max exploration depth of the OctoMap (int)
* ```filename```: File name for the OctoMap saving (string)
* ```file_path```: File path for the OctoMap saving (string)

### Clustering parameters
* ```kernel_bandwidth```: A parameter inside mean-shift clustering algorithm, a higher bandwidth will result in fewer but larger clusters (double)

# Topics

In order to successfully launch frontier-based exploration, you need to remap topics in the frontier\_server.launch. 

* ```cloud_in```: Input point cloud from LiDAR/camera ([sensor\_msgs/PointCloud2](http://docs.ros.org/en/melodic/api/sensor_msgs/html/msg/PointCloud2.html))
* ```odometry```: Current UAV odometry
* ```carrot_pose```: Current UAV reference 
* ```point_reached```: Published when the UAV reaches a target point
* ```octomap_volume```: Free, occupied, total and unmapped volumes for data analysis

# Services

* ```exploration/toggle```: Start exploration
* ```exploration/save_octomap```: Save OctoMap with a desire ```filename``` at the desire location (```file_path```) 