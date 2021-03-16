This package requires the installation of ROS, ideally Melodic (tested). Refer to the ROS tutorials for further information. 

If you want to close the loop with the frontier-based exploration planner, make sure you have a suitable UAV model, controller, SLAM, path planning and navigation modules. 

For SLAM installation instructions please refer to the [Cartographer SLAM](https://github.com/larics/uav_frontier_exploration_3d/wiki/Cartographer-SLAM).

# Installation

Before you clone the repository, make sure you have all the necessary libraries:
```sh
sudo apt-get install python-catkin-tools ros-<distro>-octomap-ros ros-<distro>-octomap-msgs ros-<distro>-octomap-server ros-<distro>-octomap-rviz-plugins ros-<distro>-octomap-mapping libdlib-dev 
``` 

Clone the following repositories into a workspace.

```sh
git clone https://github.com/larics/uav_frontier_exploration_3d.git
git clone https://github.com/larics/mean_shift_clustering.git
git clone https://github.com/AnaBatinovic/octomap-1.7.2.git
```

Add the following lines to your .bashrc/.zshrc file: 

```sh
export octomap_DIR=~/your_workspace/src/octomap-1.7.2/octomap/lib/cmake/octomap
```
Make sure that you have sourced .bashrc/.zshrc file and that you build in Release. Compile your workspace:

```sh
catkin config --cmake-args -DCMAKE_BUILD_TYPE=Release
catkin build
``` 
In order to launch a full simulation and close the loop, you need SLAM, path planning and navigation modules. Run Gazebo (with the worlds in this repository, your UAV model, controller, path planning and navigation.
If you want to launch [Cartographer SLAM](https://github.com/larics/uav_frontier_exploration_3d/wiki/Cartographer-SLAM), type:

```sh
roslaunch uav_frontier_exploration_3d 3D_cartographer.launch
```
Now you can launch the [exploration planner](https://github.com/larics/uav_frontier_exploration_3d/wiki/Launching-the-Exploration-Planner/).