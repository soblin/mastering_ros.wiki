# chapter3

The settings of namespace is critical.

The namespace `ch3_seven_dof_arm_gazebo` must be consistent within `launch/seven_dof_arm_gazebo.launch`, `config/seven_dof_arm_gazebo_control.yaml`, `urdf/ch3_seven_dof_arm_gazebo.xacro::<gazebo><plugin name="gazebo_ros_control">`.

Otherwise controller will not be found and unloaded.

# chapter4

## ch4_seven_dof_arm_config

The settings of namespace is critical.

- `/urdf/ch4_seven_dof_arm_gazebo.xacro`

```
  <gazebo>
    <plugin name="gazebo_ros_control" filename="libgazebo_ros_control.so">
      <robotNamespace>/ch4_seven_dof_arm_config</robotNamespace>
	  <legacyModeNS>true</legacyModeNS>
    </plugin>
  </gazebo>
```
