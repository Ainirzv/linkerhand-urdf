# ROS2 URDF Hand Visualization and Control — Progress Report

## 1. Introduction

This project focuses on visualizing and controlling a robotic hand model using URDF in ROS2. The initial plan included using NVIDIA Isaac Sim for reinforcement learning (RL)-based control. However, due to **GPU incompatibility**, Isaac Sim could not be installed or used. As a result, the workflow was adapted to use **ROS2 tools (RViz and Gazebo)** for visualization and control.

---

## 2. Objectives

* Load and visualize a robotic hand URDF model
* Fix mesh and file path issues
* Enable visualization in RViz
* Prepare for joint control (sine wave / RL-based control)
* Understand ROS2 visualization pipeline

---

## 3. System Setup

* OS: Ubuntu (GNOME environment)
* ROS2 Distribution: Humble
* Tools used:

  * RViz2 (visualization)
  * robot_state_publisher
  * joint_state_publisher_gui
  * URDF model of robotic hand

---

## 4. Work Completed

### 4.1 Locale Configuration

* Generated UTF-8 locale using:

  ```
  sudo locale-gen en_US en_US.UTF-8
  export LANG=en_US.UTF-8
  ```
* Verified system locale settings using `locale`

---

### 4.2 URDF Visualization Setup

* Attempted to launch:

  ```
  ros2 launch urdf_tutorial display.launch.py ...
  ```
* Encountered:

  * Package not found (`urdf_tutorial`)
* Switched to manual method using:

  ```
  ros2 run robot_state_publisher robot_state_publisher <urdf_file>
  ```

---

### 4.3 Mesh Path Issues

* Initial URDF contained incorrect mesh paths:

  ```
  file://meshes/...
  ```

* Fixed to absolute paths:

  ```
  file:///home/aini/linkerhand-urdf/o7/meshes/...
  ```

* Verified mesh existence using `ls`

* Resolved missing file errors

---

### 4.4 RViz Configuration

Steps performed:

* Opened RViz using `rviz2`
* Added **RobotModel**
* Set:

  * Fixed Frame → `hand_base_link`
* Verified:

  * `/tf` topic exists
  * `/robot_description` exists

---

### 4.5 Joint State Publishing

* Initially robot was not visible due to missing joint states
* Fixed by running:

  ```
  ros2 run joint_state_publisher_gui joint_state_publisher_gui
  ```
* Confirmed `/joint_states` topic is active

---

## 5. Current Issue

Despite all components appearing correct:

* RobotModel status: **OK**
* TF data: **Available**
* Joint states: **Publishing**
* Fixed frame: **Correct (`hand_base_link`)**

### Problem:

> The robot model is **not visible in RViz**

---

## 6. Debugging Performed

The following were tested:

* ✅ Verified `/tf`, `/tf_static`, `/joint_states`
* ✅ Enabled "Collision Enabled" in RViz
* ✅ Adjusted camera distance and focus
* ✅ Reset RViz configuration
* ✅ Verified URDF loads without errors
* ✅ Checked mesh file existence

---

## 7. Likely Causes of Issue

Based on debugging, the issue is narrowed down to:

1. **Incorrect mesh file paths**

   * Paths may not match actual directory structure

2. **Missing or invalid geometry in URDF**

   * `<visual>` or `<collision>` tags may not properly reference meshes

3. **Scale issues**

   * Model may be extremely small or large, making it invisible

4. **Mesh loading failure**

   * RViz silently fails if mesh files cannot be loaded

---

## 8. Next Steps

* Verify all `<mesh filename="...">` paths in URDF
* Use `check_urdf` to validate structure
* Test with a simple primitive (box/cylinder) in URDF to confirm rendering
* Fix scale using `<scale>` tag if needed
* Transition to:

  * Joint control via sine wave
  * Reinforcement learning integration

---

## 9. Conclusion

Significant progress has been made in setting up the ROS2 visualization pipeline. The system is correctly publishing robot descriptions, TF frames, and joint states. The remaining issue is isolated to **visual rendering of the robot model**, likely due to mesh configuration errors.

Once resolved, the project will proceed toward **dynamic control of the robotic hand and RL integration**.

---
