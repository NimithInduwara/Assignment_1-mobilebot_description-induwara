# mobilebot_description

Differential drive robot for ROS 2 Humble and Gazebo Fortress.

## Build and run
```bash
cd ~/dv_workshop_1
colcon build --symlink-install
source install/setup.bash
ros2 launch mobilebot_description bringup.launch.xml
```

In a second terminal:
```bash
source /opt/ros/humble/setup.bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

## Screenshots
![RViz](images/rviz.png)
![Gazebo](images/gazebo.png)