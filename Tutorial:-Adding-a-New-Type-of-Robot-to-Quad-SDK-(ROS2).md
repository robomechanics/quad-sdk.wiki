Users can add a new robot to Quad-SDK by adding a number of files describing their robot. Unitree A1, Unitree Go1, Unitree Go2, Boston Dynamics Spot, Ghost Spirit 40, and Ghost Vision 60 are currently supported and can be used as examples when adding a new robot. 

***

## 1. Create Robot Description Files
In the `/quad_simulator` package, modify the following: 

- Add a `/quad_simulator/<robot_name>_description` folder which contains sdf and urdf to be loaded by Gazebo and Pinocchio. The folder structure should look like this (or refer to existing robot description folders):
```
<robot_name>_description/
├── models/
│   └── <robot_name>/
│       ├── dae/             # Visual/collision meshes (DAE format)
│       ├── meshes/          # Additional mesh assets
│       ├── urdf/            # URDF definitions
│       │   └── <robot_name>.urdf.xacro   # Top-level URDF (xacro)
│       ├── xacro/           # Parameterized robot descriptions
│       ├── <robot_name>.sdf.xacro  # Main Gazebo entry
│       └── model.config     # Gazebo metadata
├── CMakeLists.txt
├── LICENSE
└── package.xml
```

We recommend to change urdf xacro files to generate the sdf
```
ros2 run xacro xacro models/<robot_name>/<robot_name>.sdf.xacro > <robot_name>.sdf
```

- Add robot description path to Gazebo resource paths in `/quad_simulator/setup_deps.sh`
  - Add `<robot_name>_description` models path to `GZ_SIM_RESOURCE_PATH`

In the `/quad_utils` package, modify the following:

- Add a `/quad_utils/config/<robot_name>.yaml` file based on the robot's actual parameters  
  - Follow the structure and formatting of existing robot configuration files (e.g., `spirit.yaml`, `go2.yaml`) to ensure consistency.

***

## 2. Modify Launch Files
In the `/quad_utils/launch` package, modify the following:

- Add a case for `<robot_name>` in `robot_bringup.py` and `planning.py`
  - Follow the structure of existing robot entries (e.g., `spirit`, `go2`) specifying:
    - `desc_pkg = "<robot_name>_description"`
    - `urdf_file = "<robot_name>.urdf.xacro"`
    - `sdf_file = "<robot_name>.sdf.xacro"`
    - `config_file = "<robot_name>.yaml"`

- Add `<robot_name>` to the description package map in `robot_driver.py` and `remote_driver.py`

**Successful completion of steps 1 and 2 can be tested by launching the simulator**
```
ros2 launch quad_utils quad_gazebo.py \
  robot_configs:='[{"name": "robot_1", "type": "<robot_name>", "controller": "inverse_dynamics", "init_pose": "-x 0.0 -y 0.0 -z 0.5"}]'
```
Robot should drop into environment in sitting position.

***

## 3. Generate NMPC Controller Files
* Install Matlab
    * Ensure Matlab's "Symbolic Math Toolbox" is included in installation
    * Install Casadi 3.5.5 for Matlab (https://web.casadi.org/get/)
* Download files from quad-sdk/nmpc_controller/scripts/
    - Modify `main.m`
      - Set `parameter.name` to `<robot_name>`
      - Update the robot-specific physics parameters to match the new platform (refer to the robot's urdf):
         - `parameter.physics.sim2real_scale_factor`
         - `parameter.physics.mass_body_body`
         - `parameter.physics.mass_body_leg`
         - `parameter.physics.hip_offset`
         - `parameter.physics.inertia_body`
      - Follow the structure of the existing robot definitions in the commented examples
* Run matlab scripts to generate custom NMPC files 


***

## 4. Implement Custom NMPC Controller Files
- **Add generated source files**
  - Copy `.cpp` files to `/nmpc_controller/src/gen/`
    - `eval_g_<robot_name>.cpp`
    - `eval_hess_g_<robot_name>.cpp`
    - `eval_jack_g_<robot_name>.cpp`
  - Copy `.h` files to `/nmpc_controller/include/nmpc_controller/gen/`
    - `eval_g_<robot_name>.h`
    - `eval_hess_g_<robot_name>.h`
    - `eval_jack_g_<robot_name>.h`
- **Register new NMPC files**
  - Add corresponding `#include` statements in `/nmpc_controller/include/nmpc_controller/quad_nlp.h`
- **Update system definitions**
  - In `/nmpc_controller/include/nmpc_controller/quad_nlp.h`:
    - Add `<ROBOT_NAME>` to `enum SystemID { ... }`
    - Update `static const int num_sys_id_` to match the total number of entries
- **Update controller logic**
  - In `/nmpc_controller/src/nmpc_controller.cpp`:
    - Add a new case to `switch (robot_id_)`
      - Map `robot_ns_` to the correct `SystemID`
    - Ensure the case index matches the order defined in `enum SystemID`
- **Load robot-specific utilities**
  - In `/nmpc_controller/src/quad_nlp_utils.cpp`:
    - Add support for `<ROBOT_NAME>` to load the appropriate leg controller functions

***

## 5. Update Local Planner
`local_planner/src/local_planner.cpp`
- Add case for `robot_name_` == “robot_name” to set `type` = ROBOT_NAME

***

## 6. Robot Driver
- Create custom hardware interface
    - Save as
        - `robot_name_interface.cpp` in `robot_driver/src/hardware_interfaces`
        - `robot_name_interface.h` in `robot_driver/include/hardware_interfaces`
- Add call to custom hardware interface
    - `hardware_interface_ = std::make_shared<RobotNameInterface>`
- Add interface files to `robot_driver/CMakeLists.txt`
- Add include statements for interface files in `robot_driver/include/robot_driver.h`


**Successful completion of steps 1–6 can be tested by launching the simulator and standing the robot**

```bash
# Launch simulator
ros2 launch quad_utils quad_gazebo.py 

# Stand robot
ros2 topic pub /robot_1/control/mode std_msgs/msg/UInt8 "{data: 1}" --once

# Walk with global planner
ros2 launch quad_utils quad_plan.py
```

## 7. Add MuJoCo Support

To support a new robot in MuJoCo simulation, you will need the robot's `.xml` file and mesh assets placed in a `<robot_name>_mjc` directory.

**Register the robot in the launch file**

In `quad_utils/launch/quad_mujoco_bringup.py`, add an entry to `_ROBOT_FILES`:

```python
'<robot_name>': ('<robot_name>_description', '<robot_name>.urdf.xacro', '<robot_name>.xml', '<robot_name>.yaml'),
```

The four fields are: description package, URDF xacro, MuJoCo XML model, and config YAML.

**Create a MuJoCo injection profile**

In `quad_utils/launch/mujoco_profiles.py`, add a new profile dict and register it in `PROFILES`:

```python
_ROBOT_NAME_PROFILE = {
    'odom_free_joint_name': 'floating_base',   # or 'floating_base_joint' — check the URDF
    'initial_keyframe': 'home',
    'joint_map': [
        ('<ros2_control_name>', '<mujoco_joint_name>'),
        ...
    ],
}

PROFILES = {
    ...
    '<robot_name>': _ROBOT_NAME_PROFILE,
}
```

- `odom_free_joint_name`: the floating-base free joint name as defined in the robot's URDF/MJCF
- `initial_keyframe`: MuJoCo keyframe to use at startup (typically `"home"`)
- `joint_map`: tuples mapping each `ros2_control` joint name to its MuJoCo actuator name. Note that some robots use numeric strings (e.g. `'0'`, `'1'`) while others use full joint name strings — check the robot's config YAML from step 1 to confirm which convention applies.

**Prepare the MuJoCo XML model**

In the robot's MuJoCo XML file (`<robot_name>.xml`), make two changes:

1. Comment out the compiler line at the top:
```xml
<!-- <compiler angle="radian" meshdir="assets/"/> -->
```

2. Add a `home` keyframe defining the robot's initial spawn pose:
```xml
<keyframe>
  <key name="home" qpos="..." ctrl="..."/>
</keyframe>
```
The `qpos` values encode base position, orientation (quaternion), and joint angles at spawn. The `ctrl` values set the initial actuator targets. Both will vary by robot — refer to an existing robot's XML (e.g. `go2.xml`, `spirit.xml`) for the correct format.
***

## 8. Tune Parameters

If the robot model is not behaving correctly in simulation, tune the robot parameters in:

`/quad_utils/config/<robot_name>.yaml`

Key parameters to tune:

- **Body height & geometry**
  - `h_nom`, `desired_height`: nominal body height above ground  
    - Too low → robot crouches / unstable contacts  
    - Too high → legs overextend / poor tracking  
  - `h_min`, `h_max`: bounds on body height  
    - Must be consistent with robot kinematics  

- **Gait timing & foot trajectory**
  - `period`: step cycle duration  
    - Smaller → faster but less stable  
    - Larger → slower but more stable  
  - `ground_clearance`: swing foot height  
    - Too low → foot scuffing  
    - Too high → inefficient motion  
  - `duty_cycles`, `phase_offsets`: define gait pattern  

- **NMPC constraints**
  - `nmpc_controller.body.u_lb / u_ub`: ground reaction force limits  
  - `nmpc_controller.feet.u_lb / u_ub`: foot force limits  
  - These should reflect the **physical capabilities of the robot**

- **Joint limits**
  - `nmpc_controller.joints.x_lb / x_ub`: joint position and velocity limits  
  - Must match URDF / hardware constraints  
  - Incorrect limits can cause infeasible optimization or unstable motion  

- **Controller gains**
  - `stand_kp`, `stand_kd`, `stance_kp`, `stance_kd`, `swing_kp`, `swing_kd`  
  - Higher `kp` → stiffer tracking (risk of oscillation)  
  - Higher `kd` → more damping (slower response)  

- **Nominal pose**
  - `stand_joint_angles`, `sit_joint_angles`  
  - Must be consistent with robot geometry and desired height  

- **Motor limits**
  - `motor_limits.torque`, `motor_limits.speed`  
  - Too low → robot cannot stand  
  - Too high → unrealistic or unstable simulation  

- **Joint configuration (critical)**
  - Each leg defines joint mapping:
    ```yaml
    leg_0:
      joints:
        abad:
          name: "8"
          sign: 1.0
          offset: 0.0
    ```
  - `name`: index of the joint in the URDF / simulator (must match exactly)  
  - `sign`: direction of positive rotation  
    - Use `-1` if the joint moves opposite of expected  
  - `offset`: constant angle offset (radians) to align controller and URDF zero positions  
  - These must match the URDF joint axis and default pose  
  - Incorrect values will cause:
    - inverted or mirrored leg motion  
    - unstable standing behavior  

