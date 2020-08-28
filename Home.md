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

The controllers's name must be within the namespace "ch4_seven_dof_arm_config".

```
controller_list:
  - name: ch4_seven_dof_arm_config/seven_dof_arm_joint_controller
    action_ns: FollowJointTrajectory
  =============
  - name: ch4_seven_dof_arm_config/gripper_controller
```

## ch4_seven_dof_arm_gazebo

- `/launch/seven_dof_arm_trajectory_controller.launch`
- `/config/trajectory_control.yaml`

The controller manager must be within the ns "ch4_seven_dof_arm_config".

The controller definition must be within the ns "ch4_seven_dof_arm_config"

```
<node name="seven_dof_arm_controller_spawner" pkg="controller_manager" type="spawner" respawn="false"
    output="screen" ns="/ch4_seven_dof_arm_config" args="seven_dof_arm_joint_controller gripper_controller"/>
```

```
ch4_seven_dof_arm_config:
  seven_dof_arm_joint_controller:
    type: "position_controllers/JointTrajectoryController"
    joints:
      - shoulder_pan_joint
      - shoulder_pitch_joint
==========
  gripper_controller:
    type: "position_controllers/JointTrajectoryController"
    joints:
==========
```

- `/launch/seven_dof_arm_gazebo_states.launch`
- `/config/seven_dof_arm_gazebo_joint_states.yaml`

The controller manager must be within the ns "ch4_seven_dof_arm_config".

The controller definition must be within the ns "ch4_seven_dof_arm_config"

```
  <node name="joint_controller_spawner" pkg="controller_manager" type="spawner" respawn="false"
		output="screen" ns="/ch4_seven_dof_arm_config" args="joint_state_controller" />

  <!-- convert joint states to TF transforms for rviz, etc -->
  <node name="robot_state_publisher" pkg="robot_state_publisher" type="robot_state_publisher"
	respawn="false" output="screen">
    <remap from="/joint_states" to="/ch4_seven_dof_arm_config/joint_states" />
  </node>
```

```
ch4_seven_dof_arm_config:
  # Publish all joint states -----------------------------------
  joint_state_controller:
    type: joint_state_controller/JointStateController
    publish_rate: 50  

## For error "failed to validate trajectory"

https://answers.ros.org/question/252114/failed-to-validate-trajectory-couldnt-receive-full-current-joint-state-within-1s-error/

# chapter5

## my_controller_pkg

In this chapter we create a plugin-library `libmy_controller_lib.so` for `pr2_controller_interface`. This library is loaded from command-line with the name `my_controller_pkg/MyControllerPlugin`.

So we implement a sub-class `my_controller_ns::MyControllerClass` that inherits `pr2_controller_interface::Controller`.

First we build src/my_controller_pkg and generate `libmy_controller_pkg.so` in `CMakeLists.txt`.

```
add_library(my_controller_lib
  src/my_controller_file.cpp
  )

target_link_libraries(my_controller_lib
  ${catkin_LIBRARIES}
  )
```

And we relate this library to `pr2_controller_interface` as its plugin in `package.xml`

```
  <export>
	<pr2_controller_interface plugin="${prefix}/controller_plugins.xml"/>
  </export>
```

In `controller_plugins.xml`, we register the implemented class names as a nodelet,

```
<library path="lib/libmy_controller_lib">
  <class name="my_controller_pkg/MyControllerPlugin" type="my_controller_ns::MyControllerClass" base_class_type="pr2_controller_interface::Controller"/>
</library>
```

, which is implemented in `libmy_controller_lib` (and `src/my_controller_file.cpp`) as follows.

```
PLUGINLIB_EXPORT_CLASS(my_controller_ns::MyControllerClass, pr2_controller_interface::Controller);
```
