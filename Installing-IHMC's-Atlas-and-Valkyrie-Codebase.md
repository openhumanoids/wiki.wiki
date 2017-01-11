# Installation of IHMC Codebase
### Install Eclipse
* Installation assumes 14.04 Ubuntu. Java JDK8 is required - to install JDK8 on Ubuntu 14.04 LTS, please follow [these instructions](http://ubuntuhandbook.org/index.php/2015/01/install-openjdk-8-ubuntu-14-04-12-04-lts/). If in doubt, check which version of Java you are using: ``java -version``
* [Download from Eclipse website Mars IDE for Java Developers](http://www.eclipse.org/downloads)
* Unpack and install (i.e. move) into /opt/eclipse
  * Create simlink: ``sudo ln -s /opt/eclipse/eclipse /usr/local/bin/eclipse``
* To enable this in Eclipse, when running one of the test programs mentioned below in Eclipse:
  * go ```Preferences``` , ```Java``` and ```Compiler``` and set the compiler to 1.8
  * To import the 1.8 compiler import from /usr/lib/jvm/java-8-openjdk-amd64 (This bit is incomplete)
* As of Feb 2016: a fresh Ubuntu 14.04 comes with 1.8, meaning the above steps isn't necessary

### Clone the IHMC Open Robotics Software Repository
 * Clone the IHMC Open Robotics Software repository: 
```Shell
git clone git@github.com:ihmcrobotics/ihmc-open-robotics-software.git --branch new-api-beta6 _IHMCRobotics
```
 * January 2017: We are using the `new-api-beta6` tag which is the latest revision of the "New IHMC Controller", mirroring what's on the robot.

 * Open Eclipse and go to <kbd>File</kbd> => <kbd>Import</kbd> => <kbd>Gradle Project</kbd>. Use the built in ```Buildship``` gradle plugin, not the third party one. If the welcome page shows up, just press next, then use the path where you cloned the repository as the ```Project root directory```. Then click on ```Next```. 
* Choose the ```Gradle wrapper (recommended)``` and click ```Next``` again. Gradle will now load all the projects. Click ```Finish``` when done.

### Setup your NetworkParameters.ini:
After importing the code into Eclipse, open the file listing
* For simulations on your computer run: us.ihmc.communication.configuration.NetworkParametersCreator and click [save]. The default values point to localhost.

# Running SCS

### Running a test program
* <kbd>CTRL</kbd>+<kbd>SHFT</kbd>+<kbd>T</kbd> to search for files, jump to arbitrary files by file name using Ctrl+Shift+R
* Open ValkyrieFlatGroundWalkingTrack or AtlasFlatGroundWalkingTrack
* use "java application" for the "run as"
* The SCS system will startup and the robot will drop to the ground and balance
* pressing "|>o" plays the simulation. And [] pauses
* In the variable search panel (bottom left), search for "walk" and set to 1/true
* The robot will randomly walk around

### To run Valkyrie paired with Drake Designer UI
* To use the IHMC ROS Api you need to tell SCS your ROS UI details. Its sufficient to run NetworkParametersCreator and click [save]. This will point to localhost

Having [installed the OpenHumanoids](https://github.com/openhumanoids/oh-distro-private/blob/master/README.rst) and IHMC codebases. These instructions will
set up the bridge between the two system (through IHMC's ROS API)

* Start a roscore in a terminal
* In a second terminal open and launch the Drake Designer using procman:
  * ``cd ~/oh-distro-private/software/config/val_sim_scs``
  * ``bot-procman-sheriff -l robot.pmd``
  * Launch the 'start_ui' script to launch the UI, planners and other utilities

Launch SCS from Eclipse
* <kbd>CTRL</kbd>+<kbd>SHFT</kbd>+<kbd>T</kbd> "ValkyrieROSAPISimulator" or "OpenHumanoidsSimulator"
* Run as -> Java Application
* The robot will drop to the ground and balance in SCS and in Director. You can walk around and move the arms using the designer

Terminating:
* Press the red button in eclipse
* To shut down Drake processes 'select all', and then right-click 'stop'
* Remember to start bot-procman first and shut it down last as IHMC/SCS needs the ros bridge to stay running

Using your own simulation environment:
* Also see [Compiling interactive simulator program](https://github.com/ipab-slmc/ipab-distro/wiki/IHMC-SCS-integration#compiling-interactive-simulator-program)


### List of useful IHMC test or demo programs
* ValkyrieFlatGroundWalkingTrack and AtlasFlatGroundWalkingTrack: a basic test of the walking control
* AtlasDemo01ROSAPISimulator, ValkyrieROSAPISimulator, AtlasFinalsROSAPISimulator: The basic Simulator with a ROS API
* ValkyrieIPABSimulator: a variant of the above described above, maintained by Vlad
* ValkyrieObstacleCourseDemo and AtlasObstacleCourseDemo: the IHMC UI controlling the robot

# Other
**Debugging**
* Some of our sims just require a great deal of RAM, generally >8GB
* HOWTO-Increasingthedefaultmaximumheapsize-280115-1101-2.pdf.

### Opening up Eclipse
* Launch Eclipse, and in the dialog where it asks for a Workspace location at start point it to the Workspace you just created.
* File -> Import -> Gradle Project.
* At the top is a text field to point it to a "Model", you will want to point it at the folder in your workspace that begins with an underscore (it should be _<Workspace Name>).
* Select that, click Build Model, and if all is well you should get no errors.  Select all the projects and finish.
* The Eclipse package explorer will list about 25 packages: Atlas at the top and ValkyrieHardwareDrivers at the bottom.

**Checkout a specific revision**
* In eclipse, select all projects in the package explorer > right click > Team > Switch to another branch/tag/revision
* On top of the window, just under the url, uncheck "Switch to HEAD revision" and type the revision number in the box provided. Click OK.
* The revision will be checked out.
* The Gradle dependencies don't always update properly after checking out new code. To fix this, select all projects in the package explorer > right click > Gradle > Refresh all.