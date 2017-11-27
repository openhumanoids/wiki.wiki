This is guide for catkinizing podbuild based packages. The focus is on the following steps:
- High level overview
- Setting up a workspace
- Resolving system dependencies
- LCM in catkin
- Catkinizing a package

The aim is to setup, compile and run packages from a catkin workspace using [catkin_tools](https://catkin-tools.readthedocs.io/en/latest/).

This is a pilot into migrating from pods to catkin and more modifications may be required to each pod than are described in this guide.

Dependencies:
- Ubuntu 14.04
- [catkin_tools](https://catkin-tools.readthedocs.io/en/latest/) - available from ROS apt respositories:
  - Follow steps 1.1 to 1.3 of the ROS [installation guide](http://wiki.ros.org/indigo/Installation/Ubuntu) (no need to install ROS itself)
  - ```sudo apt-get install python-catkin-tools```
- [rosdep]() - also available from ROS repositories: ```sudo apt-get install python-rosdep``` (no need to install ROS itself).

Working example:
```bash
# Install dependencies
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net --recv-key 0xB01FA116
echo deb http://terminator.robots.inf.ed.ac.uk/apt/ ./ | sudo tee -a /etc/apt/sources.list
sudo apt-get update
sudo apt-get install liblcm python-rosdep python-catkin-tools

# Create workspace
mkdir ~/externals_ws
cd ~/externals_ws
catkin config --init --mkdirs --install --cmake-args -DCMAKE_BUILD_TYPE=RelWithDebInfo -DCMAKE_CXX_FLAGS=-std=c++11
catkin config --extend /opt/ros/indigo

# Clone packages
cd ~/externals_ws/src
git clone git@github.com:ipab-slmc/lcm_catkin.git
git clone -b vi-catkin-tools git@github.com:openhumanoids/bot_core_lcmtypes.git
git clone -b vi-catkin git@github.com:openhumanoids/libbot.git
cd ~/externals_ws
catkin build -s

# Source the environment
source ~/externals_ws/install/setup.bash
```

This should allow you to run ```bot-spy```, ```lcm-logplayer```, and other utilities from libbot to test the core packages.

# Overview
All the pods in the oh-distro can be migrated to catkin one by one, starting at the bottom of the dependency hierarchy. To do this efficiently, you may want to pick a pod, migrate it and test it in the catkin environment while the podbuild environments still works. This avoids breaking issues allows for backward compatibility (for as long as we require it).

Bot podbuild and catkin can coexist next to each other. Because of this, it is possible to keep a clone of a pod in the pods buildtree and separate clone in a catkin workspace. The migration should then follow these steps:

1. Ensure that the pod build within the pod buildtree.
1. Create a catkin workspace (if it doesn't exist already)
1. Clone the pod into the catkin workspace.
1. Catkinize the pod, ideally with no to minimal changes to the source code (only changing the CMake files).
1. If changes were made to the source code:
  1. Commit the changes to the repo.
  1. Check pull the changes into the pods buildtree (fix any/all issues).
  1. Push changes back to catkin workspace and validate that the package still builds.
1. Continue to next package.

In theory, the source code should no need changing when catkinizing the pod. Unfortunately, in practice, lot of the code contains hard coded relative or absolute paths specific to the pods build system. Catkin tools assume that each package build separately, which means that these buildsystem-specific paths have to removed. This will make the code more modular, compatible with catkin, keep it compatible with pods, but it often requires minor refactoring. When this is necessary, the above steps should make the process easier.

# Setting up a workspace
If you name your workspace ```testing_ws``` you may use the following commands:
```bash
mkdir ~/testing_ws
cd ~/testing_ws
catkin config --init --mkdirs --install --cmake-args -DCMAKE_BUILD_TYPE=RelWithDebInfo -DCMAKE_CXX_FLAGS=-std=c++11
catkin config --extend /opt/ros/indigo
```
The second command will initialize a workspace, create build directories, setup an install space, set the build type and set default c++ standard to c++11 (optional but useful). You may choose to use devel space or a different set of CMAKE arguments here. These will affect every package within the workspace!

The second line then specifies that we are extending the ```/opt/ros/indigo``` workspace. This is not required when ROS is not installed. You may want to extend a different workspace here, e.g. NASA requires that any user workspaces extend their workspace.

The workspace is now ready.
You will have to create at least one package before compiling the workspace.
You can compile a workspace using ```catkin build -s``` (```-s``` prints a summary at the end).
You can clean a workspace using ``` catkin clean -y``` (```-y``` automatically OKs the clearing).
See the [catkin_tools webpage](https://catkin-tools.readthedocs.io/en/latest/quick_start.html) for more details. 

OH-distro is composed of externals and the main software directory. This can be mimicked by creating two separate workspaces, e.g. ```externals_ws``` and ```software_ws```. The ```software_ws``` would then extend the externals one. If the ```externals_ws``` was configured with the install option (strongly encouraged), you can extend the ```software_ws``` as follows:
```bash
cd ~/software_ws
catkin config --extend ~/externals_ws/install
```

# Resolving system dependencies
Catkin packages define their dependencies in their ```package.xml``` file. This is similar to calling ```set(<pkg_name>_depends <deps>)``` in [externals.cmake](https://github.com/openhumanoids/oh-distro-private/blob/master/software/externals/cmake/externals.cmake).

The ```package.xml``` file allows you to define dependencies on both catkin packages and system libraries. Catkin dependencies get resolved at compile time. Any resulting errors usually mean that some of the source code has not been checked out or that the workspace does not extend the correct parent.

### Setup rosdep
System dependencies get resolved using ```rosdep```. This tool will scan through the package files and check if the specified system system libraries are installed.

To setup the rosdep tool run ```sudo rodep init``` (once per PC). This will update a list of config files used for searching for system dependencies. You can find out which system dependencies are supported by searching through the config files ([base](https://raw.githubusercontent.com/ros/rosdistro/master/rosdep/base.yaml), [python](https://raw.githubusercontent.com/ros/rosdistro/master/rosdep/python.yaml)). It is also possible to add config files for system dependencies that are not on the list. See the [lcm_catkin package](https://github.com/ipab-slmc/lcm_catkin/tree/master/rosdep) for more details.

Once the config files are generated, you have to update the rosdep cache by running ```rosdep update``` (no sudo!). Do this every time you update the rosdep config files.

### Installing dependencies
To install dependencies run the following command from your workspace root:
```
rosdep install --from-paths src/ -i -y
```
You can also check for dependencies by running:
```
rosdep check --from-paths src/ -i -y
```

The rosdep tool should eventually replace the monolithic ```sudo apt-get install``` command from the main oh-distro readme file.

# LCM in catkin
The [lcm_catkin](https://github.com/ipab-slmc/lcm_catkin) package is a wrapper around the system installed version of LCM. It exposes the message generation in a similar way the ROS message generation works.

The only dependency of this package is LCM. You can either compile it from [source](https://github.com/lcm-proj/lcm/tree/v1.3.1) (v1.3.1 has been tested) or you can use apt-get/rosdep and a precompiled debian package. We host it locally. The instructions for setting it up are [here](https://github.com/ipab-slmc/lcm_catkin/tree/master/deb).

### Creating a package defining LCM types
Example of a package defining LCM types is [bot_core_lcmtypes](https://github.com/openhumanoids/bot_core_lcmtypes/tree/vi-catkin-tools/catkin/bot_core_lcmtypes).

To create a new package or migrate an existing one:

1. Create a catkin package in the ```src/``` directory of your workspace (or any sub-directory of ```src```) by running:
  
  ```
catkin create pkg my_types_lcmtypes --catkin-deps lcm_catkin
  ```
 
  (for a package called ```my_types```). All packages containing LCM type definitions must use the suffix '_lcmtypes'. The name of the package without the suffix must be the same as the name of the package 
1. Add a dependency on ```lcm_catkin``` (if you haven't done so already as shown above) in the ```package.xml``` (See [example](https://github.com/openhumanoids/bot_core_lcmtypes/blob/vi-catkin-tools/catkin/bot_core_lcmtypes/package.xml).).
1. Create type files in the ```lcmtypes``` sub-directory of your package, e.g. defined in the type definition (e.g. ```package my_types;``` must be defined within a catkin package named ```my_types_lcmtypes```).

  ```
<path_to_package>/my_types_lcmtypes/lcmtypes/my_types_robot_state_t.lcm
  ```

1. Then edit the ```CMakeLists.txt```:
  1. Find the lcm_catkin package:
 
    ```find_package(catkin REQUIRED COMPONENTS lcm_catkin)```
  
  1. Call the captin_package macro. Export a library with the same name as the project and export dependency on lcm_catkin:

    ```catkin_package(LIBRARIES ${PROJECT_NAME} CATKIN_DEPENDS lcm_catkin)```

  1. (OPTIONAL) Use the ```FindLCM(../../)``` to specify the relative path to the lcmtypes directory (useful for migrating a pod).
  1. Use the ```AddLCM(my_types_robot_state_t)``` macro. You can list multiple types (space separated).
  1. (OPTIONAL) Use the ```AddSpyLCM(my_package my_spy_plugin.java)``` macro to add LCM spy plugins. First argument is the plugin name, the rest is a list of source files.
  1. Use the ```GenerateLCM()``` macro to generate the LCM types.

There are several rules to creating packages with lcmtypes:
- The package name has to end with ```_lcmtypes```, e.g. ```bot_core_lcmtypes```.
- The package should only contain LCM types, no other code.
- All the LCM related CMake macros have to be called after ```find_package```.
- ```FindLCM()``` has to be called before ```AddLCM()``` and ```AddSpyLCM()```.
- ```AddLCM()``` and ```AddSpyLCM()``` have to be called before ```GenerateLCM()```.

Such package will generate c/c++, python and Java code, spy plugins (Java) and sort out dependencies between types. The resulting files will be installed in:
- ```include/lcmtypes/``` - c/c++ headers
- ```lib/``` - c libraries
- ```lib/python2.7/dist-packages/<module_name>``` - python modules
- ```share/java``` - java types and spy plugings

This setup will work for both install and devel space configured workspaces.

Note:
- c/c++ headers will be installed in the ```include/lcmtypes/```. This is a non-standard directory for catkin but its required for simplicity of integration existing code and tools.
- Python modules will be installed in ```lib/python2.7/dist-packages/<module_name>```, where module name is the package name without the ```_lcmtypes``` string (e.g. ```bot_core``` for ```bot_core_lcmtypes```). If another package called ```bot_core``` were to install it's python modules into the standard path, it could potentially cause naming issues. Avoid naming related packages ```my_package``` and ```my_package_lcmtypes```.
- If a lcmtypes package depends on another lcmtypes package, add a dependency as with any other catkin package.

# Catkinizing a pod
A catkin package is directory containing a ```package.xml``` file and a ```CMakeLists.txt``` file.
Because of this, you can copy the source of any pod into a catkin workspace without affecting it any way.
To turn the into a catkin package only requires to create a sub-directory with these two files.

Catkin can compile CMake projects natively. The reason why pods have to be catkinized is that the podbuild system creates temporary files in the source directory which is against the catkin workspace rules.

If you are migrating an existing package, copy the whole non-catkinized package into ```src/```, then create a ```catkin``` sub-directory (e.g. ```src/my_non_catkin_package/catkin```), ``cd`` into this directory and create a catkin package using ```catkin create pkg my_package```.

After this, you can edit the ```package.xml``` to add dependencies and ```CMakeLists.txt``` to add any required compilation steps (add include paths, libraries, executables, find system dependencies, ...).

A native catkin package expects the source files to be created relative to the ```CMakeLists.txt``` file (e.g. in the ```src``` directory of the package). For pods, you can specify the relative path to pint to the exiting code in the parent directory, e.g. ```../../src/library.cpp```. This way the compatibility with the podbuild will be preserved.

For examples of catkinized packages showing how to handle compiler flags, library linking, handling system dependencies, installing python, java code, scripts and config files, see the [bot_core_lcmtypes](https://github.com/openhumanoids/bot_core_lcmtypes/tree/vi-catkin-tools) and [libbot](https://github.com/openhumanoids/libbot/tree/vi-catkin) packages.

You can create multiple packages out of one pod, if that is required. For example, libbot defines the following catkin packages all at once: bot_core, bot_frames, bot_frames_lcmtypes, bot_lcmgl, bot_lcmgl_lcmtypes, bot_lcm_utils, bot_param, bot_param_lcmtypes, bot_procman, bot_procman_lcmtypes and bot_vis.