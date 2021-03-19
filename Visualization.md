During an unknown area exploration, the frontier-based planner publishes data on a number of topics. The ROS package RViz is used in order to visualize map, voxels (free and occupied) and paths. The visualizer is launched in tmuxinator sessions in window **rviz** as: 

```sh
rosrun rviz rviz -d ~/uav_ws/src/uav_frontier_exploration_3d/rviz/cartographer_and_frontier.rviz
```
In the sidebar you can add different displays. 
By default the UAV_NAMESPACE is set to "red" (as explained in the [instruction guide](https://github.com/larics/uav_frontier_exploration_3d/wiki/Installation-Instructions)), in the RViz you can visualize output topics:
* ```/red/best_frontier_maker```, type: [Marker](http://docs.ros.org/en/melodic/api/visualization_msgs/html/msg/Marker.html), colour: pink
* ```/red/occupied_cells_vis_array```, type: [MarkerArray](http://docs.ros.org/en/melodic/api/visualization_msgs/html/msg/MarkerArray.html), colour: blue
* ```/red/free_cells_vis_array```, type: [MarkerArray](http://docs.ros.org/en/melodic/api/visualization_msgs/html/msg/MarkerArray.html), colour: green
* ```/red/frontier_cells_vis_array```, type: [MarkerArray](http://docs.ros.org/en/melodic/api/visualization_msgs/html/msg/MarkerArray.html), colour: red
* ```/red/octomap_binary```, type: [Octomap](http://docs.ros.org/en/melodic/api/octomap_msgs/html/msg/Octomap.html)
 
If you have installed the octomap plugin as described in the [installation instructions](https://github.com/larics/uav_frontier_exploration_3d/wiki/Installation-Instructions), you should be able to visuaulize mentioned topics.
Furthermore, add another display of type TF to display the coordinate frame of the robot relative to the map frame. This indicates the position of the robot.
You can subscribe a display of type [Marker](http://docs.ros.org/en/melodic/api/visualization_msgs/html/msg/Marker.html) or [MarkerArray](http://docs.ros.org/en/melodic/api/visualization_msgs/html/msg/MarkerArray.html) to your path topic to get information about the planning process. 

In the figure below you can see house environment in both Gazebo simulator and RViz. Frontier points are marked red, candidates (clustered points) are yellow while the best frontier voxel is marked pink. The UAV planned a path (green) to the best frontier voxel (target point). OctoMap of the environment (```/red/octomap_binary```) is updated in each iteration.

<a href="url"><img src="https://github.com/larics/uav_frontier_exploration_3d/blob/master/figures/rviz_data.png" height="400" width="800"></a>

Alternatively you can add the displays by selecting Add->By Topic and then choose the correct topic.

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
