(**To be reviewed**)

Phase 2 focuses on translating user input into executable weld paths and integrating the frontend with the ROS 2 backend. The goal is to enable a technician to select points on a surface and automatically generate weld-ready PoseArray trajectories with correct tool orientation for both flat and curved surfaces.

---

## **Phase 2 Deliverable**

A system that supports:

- User-driven point selection in the frontend.
- Backend generation of weld trajectories with quaternion-based orientation control.
- Seamless UI ↔ ROS 2 communication.
- Consistent PoseArray paths for execution through MoveIt and the trajectory executor.

---

# **Team Member 1: The Surface Modeler (Object & TF Integration)**

This member focuses on constructing the environment the robot needs to understand the clicked points.

### **Responsibilities**
- Configure and maintain the **known object** frame and pose.
- Publish the object’s **static TF** (`base_link → known_object_frame`).
- Publish the **collision object** and RViz **Marker**, ensuring accurate shape and dimensions for path planning.
- Ensure frontend and backend share the same spatial reference for point selection.
- Validate that the object’s coordinate system is consistent for point-to-pose transformations.

**Relevant Files**:
- `object_publisher_node.py`
- `publish_known_object.launch.py`

---

# **Team Member 2: The Interaction Engineer (Frontend ↔ ROS Bridge)**

This member owns everything related to the **Qt-based User Interface** and direct communication with the ROS middleware.

### **Responsibilities**
- **Object Visualization**
  - Subscribe to the object topic (e.g., `/object_marker` or `/detected_mesh`) to receive and render the 3D geometry within the Qt viewport.
- **Point Selection**
  - Implement raycasting within the 3D scene (Qt 3D/OpenGL) to detect user clicks on the model surface.
- **Coordinate Transformation**
  - Compute **local object-frame coordinates** for selected points by applying inverse transformations from the camera/world frame.
- **ROS Communication**
  - Publish selected points to ROS via a native publisher (e.g., `/gui_selected_point_local`).
  - Manage service calls for system triggers.
- **UI Controls & Feedback**
  - Provide widgets for interaction: **Select Mode**, **Clear Points**, and **Execute Trajectory**.
  - Display real-time state feedback, logs, and error status in the application status bar.

**Relevant Files**
- `main.cpp` / `mainwindow.cpp` / `mainwindow.h` (Main GUI logic and layout)
- `object_publisher_node` (Object publisher)

---

# **Team Member 3: The Path Generator (Point → Pose + Orientation Logic)**

This member builds the core weld-path generation logic.

### **Responsibilities**
- Convert clicked points into robot-frame poses using TF2.
- Generate PoseArray weld paths based on:
  - Straight-line sequences  
  - Multi-point curved welds  
- Implement quaternion-based orientation:
  - Maintain correct weld tool angle
  - Handle both flat and curved surfaces
  - Compute surface normals when needed
- Publish PoseArray trajectories using TRANSIENT_LOCAL QoS so late subscribers receive them.
- Provide clearing and updating of waypoint lists.

**Relevant Files**:
- `waypoint_manager_node.py`

---

# **Team Member 4: The Execution Integrator (MoveIt Trajectory Bridge)**

This member ensures that backend-generated paths can be consumed and executed safely by MoveIt.

### **Responsibilities**
- Subscribe to PoseArray weld paths.
- Validate waypoint count, safety, and Z-limits.
- Connect weld paths to MoveIt’s Pilz Linear (LIN) planner.
- Publish visual preview trajectories to RViz.
- Ensure that execution can be triggered cleanly from the UI via the `/execute_web_trajectory` service.
- Handle planning errors, collision issues, or incomplete paths.

**Relevant Files**:
- `robot_trajectory_executor.cpp`
- `trajectory_executor.launch.py`

---

## **Phase 2 Summary**

By dividing responsibilities across modeling, UI, transformation logic, and execution, Phase 2 delivers a full weld-path creation system:

**User Input → Surface Clicks → TF Transformation → PoseArray Path → MoveIt Execution**

Each team member owns a critical segment of this pipeline, ensuring the system is cohesive, aligned, and ready for Phase 3’s automatic welding execution and validation.