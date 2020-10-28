## Launching the Exploration Planner in a Gazebo Simulation
 
Before you launch the house scenario (shown in [demo](https://github.com/larics/uav_frontier_exploration_3d/wiki/Demo-Scenario)) for frontier-based exploration, set an appropriate .yaml file from config files in the **frontier\_server.launch**:

```sh
<arg name="config_filename" default="$(find uav_frontier_exploration_3d)/config/kopterworx_exploration_sim_house.yaml"/>
```
Finally, set [parameters](https://github.com/larics/uav_frontier_exploration_3d/wiki/Parameters-and-Topics) in **kopterworx_exploration_sim_house.yaml**, remap [topics](https://github.com/larics/uav_frontier_exploration_3d/wiki/Parameters-and-Topics) in the **frontier\_server.launch** and run following:

```sh
roslaunch uav_frontier_exploration_3d frontier_server.launch
```
In order to start exploration, call service:

```sh
rosservice call /red/exploration/toggle "data: true"
```
Now you can [visualize](https://github.com/larics/uav_frontier_exploration_3d/wiki/Visualization) exploration data in RViz.

After the exploration, you can save the generated OctoMap:

```sh
rosservice call /red/exploration/save_octomap "{}"
```
For the large scenario set ```config_filename``` to **kopterworx_exploration_sim_large_env.yaml**.

More information about the demo can be found on the [demo](https://github.com/larics/uav_frontier_exploration_3d/wiki/Demo-Scenario) page.