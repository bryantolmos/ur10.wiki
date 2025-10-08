# UR10 Phase 1: Core Framework Development (ROS 2 Jazzy)

## Project Goal
Establish a foundational robotics framework using **ROS 2 Jazzy** and **MoveIt 2** to enable safe, purposeful motion of the UR10 robot.

## Phase 1 Deliverable
A robust system that can take in waypoints, plan a valid and safe trajectory, and command the UR10 to execute the movement.

## Core Concept: Managed Nodes (Lifecycle)
Our ROS 2 nodes will be implemented with a managed life cycle. This approach provides a predictable state machine for our nodes, allowing for greater control and error handling. Key states are:
* **Unconfigured**: Initial state, no resources allocated.
* **Inactive**: Configured, but not actively processing or executing.
* **Active**: The primary operational state where the node performs its tasks.
* **Finalized**: Terminal state, no longer operational.

The core of our development will involve implementing callbacks (`on_configure`, `on_activate`, `on_deactivate`, `on_error`) that manage transitions between these states.

---

### Team Member 1: The Architect (Core Software & Environment)
This team member is responsible for the foundational software stack, ensuring the core ROS 2 and MoveIt 2 environments are correctly set up on the target platform, with a specific focus on the managed lifecycle.

* **ROS 2 Jazzy & Core Libraries Installation:**
    * **Action**: Install ROS 2 Jazzy Jalisco on **Ubuntu 24.04**.
    * **Steps**:
        1.  Perform a clean install of **Ubuntu 24.04 (Noble Numbat)** on all development machines.
        2.  Run `sudo apt update` and install the recommended full desktop version: `sudo apt install ros-jazzy-desktop-full`.
        3.  Install necessary libraries for lifecycle nodes and MoveIt: `sudo apt install ros-jazzy-rclcpp-lifecycle ros-jazzy-moveit`.
        4.  Confirm the installation by sourcing the setup file (`source /opt/ros/jazzy/setup.bash`) and verifying that the `rclcpp_lifecycle` library is available.

* **MoveIt 2 Installation:**
    * **Action**: Ensure MoveIt 2 and its dependencies are correctly installed.
    * **Steps**:
        1.  The `ros-jazzy-moveit` package installed in the previous step provides the core, pre-built MoveIt 2 libraries.
        2.  For cutting-edge features, you can optionally clone the MoveIt 2 repository (Jazzy or main branch) into your workspace and build from source using `rosdep install --from-paths src --ignore-src -y`.

* **Workspace Setup & Initial Build:**
    * **Action**: Create a standard ROS 2 workspace and confirm all packages build successfully.
    * **Steps**:
        1.  Create the workspace directory: `mkdir -p ~/colcon_ws/src`.
        2.  Clone or create all necessary project packages into the `src` directory.
        3.  From the workspace root (`~/colcon_ws`), run the initial build: `colcon build`.
        4.  Confirm the build completes without errors and source the workspace (`source install/setup.bash`).

---

### Team Member 2: The Simulator (Virtual Robot & Scene)
This team member will focus on creating an accurate virtual representation of the UR10 and its environment for safe, iterative development and testing.

* **UR10 Robot Description Package:**
    * **Action**: Obtain a Jazzy-compatible robot description (`urdf`/`xacro`) for the UR10.
    * **Steps**:
        1.  Find a ROS 2 Jazzy compatible UR10 description package, such as `ur_description`.
        2.  Verify the URDF accurately represents the robot's kinematics and physical properties.
        3.  Create a dedicated ROS 2 package to hold this description and its associated launch files.

* **Modern Gazebo & RViz Integration:**
    * **Action**: Launch the UR10 in the modern Gazebo simulator and verify its visualization in RViz.
    * **Steps**:
        1.  Ensure Gazebo packages are installed: `sudo apt install ros-jazzy-ros-gz-sim`.
        2.  Create a launch file that uses the `ros_gz_sim` package to spawn the UR10 model in a Gazebo world.
        3.  Integrate `ros2_control` with Gazebo using `ros_gz_bridge` and `ros_gz_ros2_control` to manage joint states and commands.
        4.  Launch RViz and load the UR10 model, confirming that joint angles update correctly as the robot is manipulated in the simulation.

* **MoveIt 2 Setup Assistant:**
    * **Action**: Configure the UR10 for motion planning using the MoveIt 2 Setup Assistant.
    * **Steps**:
        1.  Run the assistant (`ros2 launch moveit_setup_assistant moveit_setup_assistant.launch.py`) to generate the `ur10_moveit_config` package.
        2.  Define planning groups (e.g., `ur_manipulator`), end-effectors, and any passive joints.
        3.  Generate the self-collision matrix and save the complete configuration package.

---

### Team Member 3: The Planner (Motion Planning Logic)
This team member is responsible for the core planning logic, implementing a managed node to define motion goals, interact with MoveIt 2, and produce a valid trajectory.

* **Managed Planner Node Implementation:**
    * **Action**: Write a ROS 2 C++ or Python `LifecycleNode` to handle motion planning requests.
    * **Steps**:
        1.  Implement the `on_configure()` callback to initialize the MoveIt `MoveGroupCommander` instance and load parameters.
        2.  Implement the `on_activate()` callback to enable planning functionality. Planning requests will be handled within this state.
        3.  Implement the `on_deactivate()` callback to gracefully stop planning services.

* **Motion Plan Request & Trajectory Generation:**
    * **Action**: Within the active state of the managed node, send a planning request to MoveIt 2.
    * **Steps**:
        1.  Define a target pose (`geometry_msgs/msg/Pose`) or a list of waypoints.
        2.  Use the `MoveGroupCommander` to call `.plan()` to generate a `RobotTrajectory`.
        3.  **Consider using the Pilz Industrial Motion Planner** for simple and predictable Cartesian movements (PTP, LIN, CIRC), which can be configured as a planning pipeline in your `moveit_config`. This is often more reliable for industrial applications than randomized planners.

* **Plan Visualization & Debugging:**
    * **Action**: Ensure the planned path can be visually confirmed and debugged in RViz.
    * **Steps**:
        1.  In RViz, use the MotionPlanning display to visualize the planning scene, robot states, and the resulting trajectory.
        2.  Monitor logs from the MoveIt launch terminal to diagnose planning failures, which often specify the violated constraints.

---

### Team Member 4: The Executor (Real-World Interface & Safety)
This team member is responsible for connecting the planned trajectory to the physical robot, implementing a managed node to ensure safe execution and error handling.

* **Managed Executor Node Implementation:**
    * **Action**: Write a ROS 2 C++ or Python `LifecycleNode` to handle trajectory execution.
    * **Steps**:
        1.  In `on_configure()`, initialize the `ros2_control` interface clients required to communicate with the robot's hardware interface.
        2.  In `on_activate()`, activate the controllers (e.g., `joint_trajectory_controller`).
        3.  In `on_deactivate()`, send a stop command and deactivate the controllers.

* **Trajectory Validation & Execution Interface:**
    * **Action**: Develop the interface to send the planned trajectory to the UR10's hardware controller.
    * **Steps**:
        1.  The executor node will subscribe to the `RobotTrajectory` topic published by the planner node.
        2.  In the `active` state, upon receiving a trajectory, perform final safety checks (e.g., for excessive joint velocities).
        3.  If valid, forward the trajectory to the appropriate `joint_trajectory_controller` action server to commence robot movement.

* **Lifecycle-Based Safety & Error Handling:**
    * **Action**: Implement robust safety measures using the managed node's lifecycle callbacks.
    * **Steps**:
        1.  If an unrecoverable error occurs (e.g., controller failure), transition the node to the `ErrorProcessing` state, which triggers the `on_error()` callback.
        2.  The `on_error()` callback will attempt to safely halt the robot and clean up resources before transitioning the node to `Unconfigured`.
        3.  Implement the `on_shutdown()` callback to guarantee a graceful stop from any state, putting the robot in a safe configuration before the node is destroyed.