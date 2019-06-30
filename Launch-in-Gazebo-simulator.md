# Launch instructions:

### Launch robot in gazebo simulator

```shell
  bash ~/plato_ws/src/plato/run_gazebo.sh
```

or using roslaunch

```shell
  roslaunch plato_gazebo plato_world.launch
```

### Launch rviz with config for Plato robot:

```shell
  bash ~/plato_ws/src/plato/run_rviz.sh
```

### Launch control configurations for Plato robot in simulator with rviz

```shell
  roslaunch plato_control plato_simulator.launch
```

or without rviz

```shell
  roslaunch plato_control plato_simulator.launch run_rviz:=false
```

### Next

[Robot teleoperation](how-to-teleoperate)
[Home page](home)
