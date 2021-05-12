## Launching the Exploration Planner in a Gazebo Simulation
 
Before you launch the house scenario (shown in [demo](https://github.com/larics/uav_frontier_exploration_3d/wiki/Demo-Scenario)) for frontier-based exploration, set an appropriate .yaml file from config files in the **frontier\_server.launch**:

```sh
<arg name="config_filename" default="$(find uav_frontier_exploration_3d)/config/kopterworx_exploration_sim_house.yaml"/>
```
Finally, if you **are not using** our simulation setup described in [installation instructions](https://github.com/larics/uav_frontier_exploration_3d/wiki/Installation-Instructions), please set [parameters](https://github.com/larics/uav_frontier_exploration_3d/wiki/Parameters-and-Topics) in **kopterworx_exploration_sim_house.yaml**, remap [topics](https://github.com/larics/uav_frontier_exploration_3d/wiki/Parameters-and-Topics) in the **frontier\_server.launch** before you launch the frontier-based exploration planner. **Otherwise**, you do not need to set your parameters and remap topics because everything is already set.

The frontier-based exploration planner is launched as tmuxinator sessions as follows:

```sh
cd uav_frontier_exploration_3d/scripts/startup
./start.sh
```
To find out more about TMUX Keybinds please read [HOWTO.md](https://github.com/lmark1/uav_ros_simulation/blob/main/HOWTO.md).

You should see 6 windows in your tmuxinator session: **roscore**, **gazebo**, **arm&takeoff**, **slam**, **exploration** and **rviz**. 
In order to start exploration, navigate to **exploration** window and call service prepared in the pane:

```sh
rosservice call /$UAV_NAMESPACE/exploration/toggle "data: true"
```
When exploration starts, the planner calculates the next best goal, and you should see the planned trajectory in RViz. If you want to confirm trajectory and send a UAV to the current next best goal, call service prepared in the pane:
```sh
rosservice call /$UAV_NAMESPACE/confirm_trajectory "data: true"
```

Now you can [visualize](https://github.com/larics/uav_frontier_exploration_3d/wiki/Visualization) exploration data in RViz.

After the exploration, you can save the generated OctoMap:

```sh
rosservice call /$UAV_NAMESPACE/exploration/save_octomap "{}"
```
For the large scenario set ```config_filename``` to **kopterworx_exploration_sim_large_env.yaml**.

More information about the demo can be found on the [demo](https://github.com/larics/uav_frontier_exploration_3d/wiki/Demo-Scenario) page.