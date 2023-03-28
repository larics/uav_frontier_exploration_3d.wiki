## Installation using Docker

In ```build_docker.sh``` check DOCKERFILE that you want to build.
Build the ```frontier_exp``` Docker image:
```bash
./build_docker.sh
```

Run the built image as follows:
```bash
./run_docker.sh
```

If the Docker container is already running (the usual case) simply do:
```bash
./start_docker.sh
```

The frontier-based exploration planner is launched as tmuxinator sessions as follows:

```sh
cd uav_frontier_exploration_3d/scripts/startup
./start.sh
```
_Please note that Dockerfile is available on branch **devel** and just for exploration without using Cartographer. The Dockerfile for full setup (including Cartographer SLAM) is in progress._

## Prerequisites
* This package is tested on [Ubuntu 18.04](http://old-releases.ubuntu.com/releases/18.04.3/), it is assumed you have it installed.
* This package requires the installation of [ROS Melodic](http://wiki.ros.org/melodic/Installation/Ubuntu) (tested). Refer to the [ROS tutorials](http://wiki.ros.org/ROS/Tutorials) for further information. 

## Installation
This package contains detailed installation instructions to close the loop with the frontier-based exploration planner, including:
*  **Gazebo simulation of Ardupilot/PX4 UAV platform**
*  **Cartographer SLAM**
*  **Path planning and navigation**
*  **Frontier-based exploration planner**

## Installation of Gazebo simulation of Ardupilot/PX4 UAV platform

To install Gazebo simulation of Ardupilot/PX4 UAV platform, please refer to [uav_ros_simulation](https://github.com/lmark1/uav_ros_simulation). We recommend using Begginer Installation.

Under Optional Dependencies on the [uav_ros_simulation](https://github.com/lmark1/uav_ros_simulation) page, you need to install [velodyne_simulator](https://github.com/lmark1/velodyne_simulator).

After successful Startup, you can proceed with the installation of Cartographer SLAM as described below. 

## Installation of Cartographer SLAM

For SLAM installation instructions please refer to the [Cartographer SLAM](https://github.com/larics/uav_frontier_exploration_3d/wiki/Cartographer-SLAM).

## Installation of path planning and navigation module
Install all Dependencies from [larics_motion_planning/wiki](https://github.com/larics/larics_motion_planning/wiki/Installation). From the listed [Workspace packages](https://github.com/larics/larics_motion_planning/wiki/Installation) **do not clone** ```topp_ros``` - you have it by default if you followed the installation of Gazebo simulation of Ardupilot/PX4 UAV platform. Clone ```aerial_manipulators``` and ```larics_gazebo_worlds``` following the instructions. 
Checkout to the branch **devel** in ```aerial_manipulators``` package.

Finally, clone the repository [larics_motion_planning](https://github.com/larics/larics_motion_planning):
```sh
git clone https://github.com/larics/larics_motion_planning.git
cd larics_motion_planning
git checkout 2d3230372e5a0a89
catkin build larics_motion_planning
```

## Installation of frontier-based exploration planner

Before you clone the repository, make sure you have all the necessary libraries:
```sh
sudo apt-get install python-catkin-tools ros-<distro>-octomap-msgs ros-<distro>-octomap libdlib-dev 
``` 

Clone the following repositories into a workspace.

```sh
git clone https://github.com/larics/uav_frontier_exploration_3d.git
git clone https://github.com/larics/mean_shift_clustering.git
git clone https://github.com/AnaBatinovic/octomap-1.7.2.git
git clone https://github.com/OctoMap/octomap_ros.git
```

Add the following line to your .bashrc/.zshrc file: 

```sh
export octomap_DIR=~/your_workspace/src/octomap-1.7.2/octomap/lib/cmake/octomap
```
Make sure that you have sourced .bashrc/.zshrc file. 

```sh
catkin build uav_frontier_exploration_3d
``` 
To run a full simulation and close the loop, you need Gazebo simulation of Ardupilot/PX4 UAV platform, SLAM, the path planning and navigation module, and the frontier-based exploration planner. The exploration planner is launched as tmuxinator sessions as described in [launching the exploration planner](https://github.com/larics/uav_frontier_exploration_3d/wiki/Launching-the-Exploration-Planner/).