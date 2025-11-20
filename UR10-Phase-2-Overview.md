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

This member owns everything related to the user interface and communication with ROS.

### **Responsibilities**
- Implement point selection using Three.js raycasting on the 3D object model.
- Compute **local object-frame coordinates** for clicked points using inverse transforms.
- Publish clicked points to ROS via rosbridge (`/web_selected_point_local`).
- Provide UI tools for:
  - Connecting to ROS
  - Selecting points
  - Deleting points
  - Executing trajectories
- Implement state feedback and error/status messages in the UI.

**Relevant Files**:
- `index.html` (Three.js, rosbridge integration)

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