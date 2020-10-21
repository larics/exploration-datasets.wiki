# Exploration planner installation and execution
The frontier-based exploration planner is capable of autonomously exploring a previously unknown area, creating an occupancy grid map using Cartographer SLAM and generating an OctoMap. The planner does not require any prior knowledge of the environment, except for boundaries of the area to be explored. The planner may be applied to both indoor and outdoor environments.

It ensures frontiers detection, clustering and selection of the best frontier (a new target point). In each iteration, map and OctoMap are updated. Frontiers are clustered and a new target point is selected only when the prevoius target is reached. 
A robust frontier detection speeds up the exploration process, while a clustering algorithm ensures target evaluation in the real time. 

The best frontier point to be visited is determined by estimating the benefit of the information gathered by visiting a candidate frontier point. The exploration loop is closed with an autonomous navigation to the selected frontier point, using the map generated through the exploration for trajectory planning and localization. Furthermore, the planner maintains a occupancy map of the environment. This guarantees that paths are only planned within free space, while giving a notion on exploration progress.

To install the necessary packages refer to the [installation guide](https://github.com/larics/exploration-datasets/wiki/Installation-Instructions). In order to find out more about parameters and visualize topics refer to [parameters and topics](https://github.com/larics/exploration-datasets/wiki/Parameters).

## Contents
* [Installation Instructions](https://github.com/larics/exploration-datasets/wiki/Installation-Instructions)
* [Parameters and Topics](https://github.com/larics/exploration-datasets/wiki/Parameters-and-Topics)
* [Visualization](https://github.com/larics/exploration-datasets/wiki/Visualization)
* [Demo Scenario](https://github.com/larics/exploration-datasets/wiki/Demo-Scenario)

## Launching the Exploration Planner in a Gazebo Simulation
 
To launch the house scenario for frontier-based exploration, set an appropriate .yaml file from config in the frontier\_server.launch. In this case:


```sh
<arg name="config_filename" default="$(find frontier_exploration_3d)/config/kopterworx_exploration_sim_house.yaml"/>
```
Then type:
```sh
roslaunch frontier_exploration_3d frontier_server.launch
```

For the large scenario set config\_filename to kopterworx_exploration_sim_large_env.yaml.
More information about the demo can be found on the [demo](https://github.com/larics/exploration-datasets/wiki/Demo-Scenario) page.

## Credits

This algorithm was developed by [Ana Batinovic](mailto:ana.batinovic@fer.hr) 
with the help and support of the members of the [LARICS](https://larics.fer.hr/).