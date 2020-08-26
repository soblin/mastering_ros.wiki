# chapter3

The settings of namespace is critical.

The namespace `ch3_seven_dof_arm_gazebo` must be consistent within `launch/seven_dof_arm_gazebo.launch`, `config/seven_dof_arm_gazebo_control.yaml`, `urdf/ch3_seven_dof_arm_gazebo.xacro::<gazebo><plugin name="gazebo_ros_control">`.

Otherwise controller will not be found and unloaded.

# chapter4

## ch4_seven_dof_arm_config

The settings of namespace is critical.

- `/urdf/ch4_seven_dof_arm_gazebo.xacro`

Set the `robotNamespace` to "ch4_seven_dof_arm_config".

```
  <gazebo>
    <plugin name="gazebo_ros_control" filename="libgazebo_ros_control.so">
      <robotNamespace>/ch4_seven_dof_arm_config</robotNamespace>
	  <legacyModeNS>true</legacyModeNS>
    </plugin>
  </gazebo>
```

- `/config/controllers.yaml`

The controllers's name must within the namespace "ch4_seven_dof_arm_config".

```
controller_list:
  - name: ch4_seven_dof_arm_config/seven_dof_arm_joint_controller
    action_ns: FollowJointTrajectory
  =============
  - name: ch4_seven_dof_arm_config/gripper_controller
```

