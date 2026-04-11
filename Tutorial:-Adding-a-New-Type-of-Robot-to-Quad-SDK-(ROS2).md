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

- In `/quad_simulator/setup_deps.sh`, add the robot description path to Gazebo’s resource search path. 
```bash
$HOME/ros2_ws/install/<robot_name>_description/share/<robot_name>_description/models:
```

This allows Gazebo to locate the robot model when using URIs such as:

```xml
<uri>model://<robot_name></uri>
```

Without this, the model and meshes may fail to load.

In the `/quad_utils` package, modify the following:

- Add a `/quad_utils/config/<robot_name>.yaml` file based on the robot's actual parameters  
  - Follow the structure and formatting of existing robot configuration files (e.g., `go2.yaml`, `b2.yaml`) to ensure consistency.

***

## 2. Modify Launch Files
In the `/quad_utils/launch` package, modify the following:

- Add case to use robot_name_description files in `load_robot_params.launch` and `load_global_params.launch`
```
    <group if="$(eval arg('robot_type') == '<robot_name>')">
        <rosparam command="load" file="$(find quad_utils)/config/<robot_name>.yaml" />
        <param name="robot_description_sdf" textfile="$(find <robot_name>_description)/sdf_mesh/<robot_name>.sdf" />
        <param name="robot_description" command="cat $(find <robot_name>_description)/urdf/<robot_name>.urdf" />
    </group>
```
Most launch files default to `robot_type:=spirit`. When calling any launch file with robot_type as an argument, change it to: `robot_type:=<robot_name>`


**Successful completion of steps 1 and 2 can be tested by launching the simulator**
```
roslaunch quad_utils quad_gazebo.launch robot_type:="<robot_name>"
```
Robot should drop into environment in sitting position.

***

## 3. Generate NMPC Controller Files
* Install Matlab
    * Ensure Matlab's "Symbolic Math Toolbox" is included in installation
    * Install Casadi 3.5.5 for Matlab (https://web.casadi.org/get/)
* Download files from quad-sdk/nmpc_controller/scripts/
    * Change `parameter.name` on line 36 in main.m to your <robot_name>
* Run matlab scripts to generate custom NMPC files 


## 4. Implement Custom NMPC Controller Files
- Upload generated .cpp files to `/nmpc_controller/src/gen/`
	- eval_g_<robot_name>.cpp
	- eval_hess_g_<robot_name>.cpp
	- eval_jack_g_<robot_name>.cpp
- Upload generated .h files to `/nmpc_controller/include/nnmpc_controller/gen/`
	- eval_g_<robot_name>.h
	- eval_hess_g_<robot_name>.h
	- eval_jack_g_<robot_name>.h
- Add references to newly generated nmpc files
	- Add to add_library(…) list in `/nmpc_controller/CMakeLists.txt`
	- Add include statements in `/nmpc_controller/include/nmpc_controller/quad_nlp.h`
- In `/nmpc_controller/include/nmpc_controller/quad_nlp.h`
	- add **ROBOT_NAME**  to `enum SystemID { }`
	- modify `static const int num_sys_id_` to match number of elements in `enum SystemID { }`
- In `/nmpc_controller/src/nmpc_controller.cpp`
    - Add case to `switch (robot_id_)` with `robot_ns_` string and default_system `SystemID`
    - Ensure case number matches order in `enum SystemID { }` list from *quad_nlp.h*
- In `/nmpc_controller/src/quad_nlp_utils.cpp`
    - load basic leg controller functions for the **Robot_NAME** platform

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