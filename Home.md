## chapter3

The namespace `ch3_seven_dof_arm_gazebo` must be consistent within `launch/seven_dof_arm_gazebo.launch`, `config/seven_dof_arm_gazebo_control.yaml`, `urdf/ch3_seven_dof_arm_gazebo.xacro::<gazebo><plugin name="gazebo_ros_control">`.

Otherwise controller will not be found and unloaded.

