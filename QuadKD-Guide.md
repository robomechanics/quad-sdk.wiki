## QuadKD Overview

QuadKD is the kinematics and dynamics library used within Quad-SDK to perform forward kinematics (FK), inverse kinematics (IK), Jacobian computations, and inverse dynamics. Some methods are implemented directly, while others use either RBDL (ROS1) or Pinocchio (ROS2) as a backend.

- ROS1 branches depend on RBDL  
- ROS2 branches use Pinocchio  

## Naming Convention

The general naming convention for coordinate transformations is:

`QuadKD::proximalLinkToDistalLinkFK/IK<CoordFrame>();`

### Examples

- `QuadKD::worldToFootFKWorldFrame()`  
  Returns the position of the foot frame origin relative to the world frame, expressed in the world frame, for a given body and joint configuration.

- `QuadKD::legbaseToFootIKLegbaseFrame()`  
  Returns the joint positions required to achieve a desired foot position expressed in the leg base frame.

## QuadKD2 (ROS2 / Pinocchio)

In ROS2, QuadKD relies on Pinocchio as the underlying kinematics and dynamics engine. A Pinocchio model is constructed directly from the robot URDF, while a corresponding data object stores frame positions, forward kinematics results, and Jacobians. This data object must be updated once per control loop to ensure all quantities are current.

Typical usage includes:
- Controller (Robot Driver): FK and IK computations  
- Local Planner: FK for state rollout and prediction  

Each node maintains its own model and data instance when needed to reduce unnecessary computation.

## Joint Ordering and Mapping

Pinocchio orders joints according to their appearance in the URDF. Since Quad-SDK supports arbitrary robot morphologies, it introduces an internal joint ordering:

leg0 → leg3, each as (abad, hip, knee)

Quad-SDK provides mappings between internal ordering and URDF (Pinocchio) ordering. Robots may also differ in joint sign conventions (rotation direction) and zero offsets.

The codebase follows the Ghost Robotics Spirit 40 convention, where the legs are folded under the body with the belly resting on the ground. Alternative conventions (e.g., Unitree Go2 with legs straight down) are supported via configuration files (see `go2.yaml`). For custom robots, using a [URDF visualizer](https://marketplace.visualstudio.com/items?itemName=morningfrog.urdf-visualizer) is recommended.  

All joint mappings and conventions should be defined in the robot-specific YAML file.

## State Assembly and Updates

Helper functions are provided to construct generalized state vectors:
- `assembleQfromBodyAndJoints`
- `assembleQVFromBodyAndJoints`

The function `updateFromPinocchio` performs full state updates (position and velocity) or position-only updates. This function must be called once per control loop before using FK or Jacobian functions.

## Internal Model Access

The constructor initializes a `LimbsInfo` structure, which contains mappings between internal limb indices, Pinocchio joint indices (`idx_v`), and frame IDs. Use this to query specific joints or frames.

## Important Note

Some FK and Jacobian functions require a fresh state update. If not provided, these functions will throw an assertion error.

## Foot Velocity Jacobians

Quad-SDK provides three functions for computing foot velocities:

- `QuadKD::getJacobianGenCoord`
- `QuadKD::getJacobianWorldAngVel`
- `QuadKD::getJacobianBodyAngVel`

Each function returns a Jacobian $J$ such that

$$
\mathbf{v} = J \, \dot{\mathbf{q}}_{\text{func}}
$$

### Foot Velocity Vector

The stacked foot velocity vector is

$$
\mathbf{v} =
\begin{bmatrix}
\mathbf{v}_{\text{foot}_0}^{\text{world}} \\
\mathbf{v}_{\text{foot}_1}^{\text{world}} \\
\mathbf{v}_{\text{foot}_2}^{\text{world}} \\
\mathbf{v}_{\text{foot}_3}^{\text{world}}
\end{bmatrix}
\in \mathbb{R}^{12}
$$

Each $\mathbf{v}_{\text{foot}_i}^{\text{world}} \in \mathbb{R}^3$ is the linear velocity of foot $i$ expressed in the world frame.

### Generalized Velocity Vector

Quad-SDK uses the following ordering:

$$
\dot{\mathbf{q}}_{\text{func}} =
\begin{bmatrix}
\dot{\boldsymbol{\theta}} \\
\mathbf{v}_{\text{base}}^{\text{world}} \\
\boldsymbol{\omega}_{\text{base}}
\end{bmatrix}
\in \mathbb{R}^{18}
$$

where:
- $\dot{\boldsymbol{\theta}} \in \mathbb{R}^{12}$ are joint velocities in Quad-SDK ordering (leg0 → leg3, each as abad–hip–knee)
- $\mathbf{v}_{\text{base}}^{\text{world}} \in \mathbb{R}^3$ is the base linear velocity expressed in the world frame
- $\boldsymbol{\omega}_{\text{base}} \in \mathbb{R}^3$ is the base angular velocity

### Angular Velocity Convention

- `getJacobianBodyAngVel`:  
  $\boldsymbol{\omega}_{\text{base}}$ is expressed in the **body frame**

- `getJacobianWorldAngVel`:  
  $\boldsymbol{\omega}_{\text{base}}$ is expressed in the **world frame**

## Simulation Note

In simulation (`robot_state_msg`), all quantities are expressed in the world frame except angular velocity, which is reported in the body frame.