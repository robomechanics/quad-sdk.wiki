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
  - Add the new `.cpp` files to `add_library(...)` in `/nmpc_controller/CMakeLists.txt`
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


**Successful completion of steps 1-6 can be tested by launching the simulator and standing the robot**
```
# Launch simulator
roslaunch quad_utils quad_gazebo.launch robot_type:="<robot_name>"

# Stand robot
rostopic pub /robot_1/control/mode std_msgs/UInt8 "data: 1"

# Walk with global planner
roslaunch quad_utils quad_plan.launch reference:=gbpl
```

***

## 7. Tune Parameters
If the robot model is not working correctly in simulation, tune the robot's parameters in `/quad_utils/config/<robot_name>.yaml` and the `desired_height` parameter in `/local_planner/local_planner.yaml`. Editing Joint Velocity and Torque Limits in Quad_KD.h are also advisable. 