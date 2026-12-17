# ROS 2 navigation for Testbed-T1.0.0

[Implementation](https://github.com/ItsVishal5346/level01_ros_assignment/tree/feature/testbed-navigation) · [Package guide](https://github.com/ItsVishal5346/level01_ros_assignment/blob/feature/testbed-navigation/testbed_navigation/README.md) · [Simulation evidence](https://github.com/ItsVishal5346/level01_ros_assignment/tree/feature/testbed-navigation/evidence) · [Original assignment](https://github.com/ItsVishal5346/level01_ros_assignment/blob/9319e89388e875f43cd13711224b750ddee5a3e3/README.md)

The goal is to move a simulated mobile robot to a selected map position while keeping map loading, localization and navigation independently launchable. The project configures individual Nav2 servers for the ERIC Robotics testbed.

**Choose the implementation branch before building.** The default branch contains the starter simulation. The navigation package lives on `feature/testbed-navigation`.

| Branch | What to look for |
| --- | --- |
| `main` | Robot description, Gazebo worlds, bringup and map |
| [feature/testbed-navigation](https://github.com/ItsVishal5346/level01_ros_assignment/tree/feature/testbed-navigation) | Navigation package, [starter fixes](https://github.com/ItsVishal5346/level01_ros_assignment/blob/feature/testbed-navigation/BUGS_FIXED.txt), integration test and recorded trial |
| [validation/humble-4f34eff](https://github.com/ItsVishal5346/level01_ros_assignment/tree/validation/humble-4f34eff) | Separate Humble validation work |

## One recorded simulation

The [validation workflow](https://github.com/ItsVishal5346/level01_ros_assignment/actions/runs/46238095060) completed successfully. The [goal log](https://github.com/ItsVishal5346/level01_ros_assignment/blob/feature/testbed-navigation/evidence/logs/goal.log) records `SUCCEEDED` for a simulated navigation trial. The documented target was (1.00, 5.00) in the map frame.

![RViz view of the robot and laser scan against the occupancy map at the end of the recorded trial](https://raw.githubusercontent.com/ItsVishal5346/level01_ros_assignment/34cc68447ca8d325d17c71279e1aa97932bfb4bd/evidence/screenshots/06-result.png)

[View all six Gazebo and RViz captures](https://github.com/ItsVishal5346/level01_ros_assignment/tree/feature/testbed-navigation/evidence/screenshots). This clear-space trial does not establish obstacle-course performance or physical robot safety.

## Navigation architecture

```mermaid
flowchart TD
  A[Map server] --> B[AMCL localization]
  C[Gazebo laser and odometry] --> B
  B --> D[Map frame pose]
  E[RViz goal] --> F[Behavior tree navigator]
  F --> G[NavFn planner]
  D --> G
  G --> H[DWB controller]
  H --> I[Velocity commands to simulation]
```

`testbed_description` defines the robot and RViz profiles. `testbed_gazebo` provides the world and spawn logic. `testbed_bringup` starts the simulation and supplies the map. The [navigation package](https://github.com/ItsVishal5346/level01_ros_assignment/tree/feature/testbed-navigation/testbed_navigation) contains launch files, YAML parameters and the map integration test.

## Build and test

Use Ubuntu 22.04, ROS 2 Humble Desktop, Gazebo Classic 11 with ROS plugins, RViz2 and a graphical display. Install colcon and initialize rosdep as described in the package guide. Start with a fresh workspace.

```bash
source /opt/ros/humble/setup.bash
mkdir -p ~/assignment_ws/src
cd ~/assignment_ws
git clone -b feature/testbed-navigation https://github.com/ItsVishal5346/level01_ros_assignment.git src/level01_ros_assignment
rosdep update
rosdep install --from-paths src --ignore-src --rosdistro humble -r -y
colcon build --symlink-install
source install/setup.bash
ros2 pkg prefix testbed_navigation
ROS_DOMAIN_ID=57 colcon test --packages-select testbed_navigation --event-handlers console_direct+
colcon test-result --verbose
```

The automated test exercises map loading. The complete goal trial is a separate check.

## Launch in order

In each new terminal, run `source /opt/ros/humble/setup.bash` followed by `source ~/assignment_ws/install/setup.bash`. Keep each process running while starting the next.

| Terminal | Command | Check |
| --- | --- | --- |
| 1 | `ros2 launch testbed_bringup testbed_full_bringup.launch.py` | Robot spawns in Gazebo and RViz opens |
| 2 | `ros2 launch testbed_navigation map_loader.launch.py` | Map appears in RViz |
| 3 | `ros2 launch testbed_navigation localization.launch.py` | Set the initial pose in RViz and check laser alignment |
| 4 | `ros2 launch testbed_navigation navigation.launch.py` | Wait for active servers, then send a reachable goal |

Inspect the action result alongside the simulated motion. Separating these stages makes map, pose and controller problems easier to isolate. Repeatable trials across starting poses, blocked routes and recovery cases would provide stronger evidence.
