Welcome to the sas_robot_driver_unitree_b1 wiki!

Launch the drivers
```shell
ros2 launch sas_robot_driver_unitree_b1 real_b1_black_robot_launch.py 

```

Move the robot

```shell
ros2 topic pub /sas_b1/b1_2/set/holonomic_target_velocities std_msgs/msg/Float64MultiArray "{data: [0.2, 0.1, 0.2]}" --once
```

Stop the robot

```shell
ros2 topic pub /sas_b1/b1_2/set/holonomic_target_velocities std_msgs/msg/Float64MultiArray "{data: [0.0, 0.0, 0.0]}" --once
```

