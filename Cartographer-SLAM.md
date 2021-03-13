[Cartographer](https://google-cartographer.readthedocs.io/en/latest/) is a system that provides real-time simultaneous localization and mapping (SLAM) in 2D and 3D across multiple platforms and sensor configurations.  


## Table Of Contents

- [Installation](#Installation)
- [Running 3D SLAM](#Running)
- [Visualization](#Visualization)

## <a name="Installation"></a> Installation

```sh
sudo apt-get install -y  clang  git google-mock libboost-all-dev libcairo2-dev libcurl4-openssl-dev libeigen3-dev libgflags-dev libgoogle-glog-dev liblua5.2-dev libsuitesparse-dev libceres-dev 
```

Cartographer SLAM depents on following repositories: [cartographer](https://github.com/larics/cartographer.git) and [cartographer_ros](https://github.com/larics/cartographer_ros.git). 
Simply clone both packages into your ROS workspace and build them.

```sh
git clone https://github.com/larics/cartographer.git && cd cartographer/
git checkout erl && cd ..
git clone https://github.com/larics/cartographer_ros.git && cd cartographer_ros/
git checkout erl && cd ..
catkin build cartographer_rviz
```
Building cartographer_rviz ensures building cartographer_ros_msgs, cartographer, as well as carographer_ros.

## <a name="Running"></a> Running 3D SLAM
We provide launch and config files in the uav_frontier_exploration_3d.
Before you launch SLAM, set appropriate frames in the .lua file: map_frame, tracking_frame, published_frame and odom_frame and set an appropriate .urdf.xacro file in robot_state_publisher.launch. Remap imu, points2 and fix topics. Then run:

```sh
roslaunch uav_frontier_exploration_3d 3D_cartographer.launch
```

## <a name="Visualization"></a> Visualization
To start the RViz tool, type:

```sh
cd uav_frontier_exploration_3d/rviz
rosrun rviz rviz -d cartographer_and_frontier.rviz
```
In the RViz, you can visualize /slam/map, which type is [nav\_msgs/OccupancyGrid](http://docs.ros.org/en/melodic/api/nav_msgs/html/msg/OccupancyGrid.html). The topic /slam/submap_cloud is [sensor\_msgs/PointCloud2](http://docs.ros.org/en/melodic/api/sensor_msgs/html/msg/PointCloud2.html).
