To demonstrate the use of the frontier-based exploration planner, we present house scenario shown in the figure below.
The haouse scenario refers to a 30x40x5m space. The vehicle starts from the marked position in the Gazebo world and navigates through the environment to explore the entire space. 

<a href="url"><img src="https://github.com/larics/uav_frontier_exploration_3d/blob/master/figures/gazebo_house.png" height="250" width="300"></a>

For the experiments we use model of the a model of the Kopterworx quadcopter. The quadcopter is equipped with a LiDAR sensor, whose maximum
range is set to 20m in simulations.

<a href="url"><img src="https://github.com/larics/uav_frontier_exploration_3d/blob/master/figures/uav_performing.png" height="250" width="300"></a>

To run the demo scenario, make sure to follow the [installation instructions](https://github.com/larics/uav_frontier_exploration_3d/wiki/Installation-Instructions) and [launch the exploration planner](https://github.com/larics/uav_frontier_exploration_3d/wiki/Launching-the-Exploration-Planner).

You can display the exploration progress in RViz following the [visualization guid](https://github.com/larics/uav_frontier_exploration_3d/wiki/Visualization). 

For the house scenario, the OctoMap ```resolution``` is 0.5m. For exploration we use level 15 (```depth```), that is, voxel size 1m and mean-shift ```kernel_bandwidth``` is 2. For more information take a look at the [parameters](https://github.com/larics/uav_frontier_exploration_3d/wiki/Parameters-and-Topics).

The exploration progess is shown in the figures below.

<a href="url"><img src="https://github.com/larics/uav_frontier_exploration_3d/blob/master/figures/house_exp_1.png" height="300" width="660"></a>

<a href="url"><img src="https://github.com/larics/uav_frontier_exploration_3d/blob/master/figures/house_exp2.png" height="300" width="660"></a>

<a href="url"><img src="https://github.com/larics/uav_frontier_exploration_3d/blob/master/figures/house_exp3.png" height="300" width="660"></a>

<a href="url"><img src="https://github.com/larics/uav_frontier_exploration_3d/blob/master/figures/house_exp4.png" height="300" width="660"></a>

<a href="url"><img src="https://github.com/larics/uav_frontier_exploration_3d/blob/master/figures/house_exp5.png" height="300" width="660"></a>


The exploration is considered complete when the entire environment is explored and a complete map of the environment is created.

<a href="url"><img src="https://github.com/larics/uav_frontier_exploration_3d/blob/master/figures/house_octomap.png" height="300" width="660"></a>

If you want to visualize an already generated OctoMap, visit the [visualization page](https://github.com/larics/uav_frontier_exploration_3d/wiki/Visualization).