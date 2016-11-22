This is guide for catkinizing podbuild based packages. The focus is on the following steps:
- Setting up a workspace
- Resolving system dependencies
- LCM in catkin
- Catkinizing a package
- Testing compatibility

The aim is to setup, compile and run packages from a catkin workspace using [catkin_tools](https://catkin-tools.readthedocs.io/en/latest/).

This is a pilot into migrating from pods to catkin and more modifications may be required to each pod than are described in this guide.

Dependencies:
- Ubuntu 14.04
- [catkin_tools](https://catkin-tools.readthedocs.io/en/latest/) - available from ROS apt respositories:
  - Follow steps 1.1 to 1.3 of the ROS [installation guide](http://wiki.ros.org/indigo/Installation/Ubuntu) (no need to install ROS itself)
  - ```sudo apt-get install python-catkin-tools```
- [rosdep]() - also available from ROS repositories: ```sudo apt-get install python-rosdep``` (no need to install ROS itself).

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

### rosdep setup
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

