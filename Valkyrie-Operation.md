#### NASA's instructions to: [Getting-Valkyrie-Walking-With-IHMC's-Controller](https://github.com/NASA-JSC-Robotics/valkyrie/wiki/Getting-Valkyrie-Walking-With-IHMC's-Controller)

### Power up
1. Turn on both [power supplies](https://github.com/NASA-JSC-Robotics/valkyrie/wiki/images/JuiceBoxButtons.png).
1. Turn on the robot ([power button on the shoulder](https://github.com/NASA-JSC-Robotics/valkyrie/wiki/images/RobotPowerButton.png)).

### Start up (IHMC 0.10 as of June 2018)
1. Start `ui_builder`.
1. Add tab with robot config: Menu > `File` > `Add tab(s)(config file)` > `mission_control_val_D.uic`.
1. `Start Valkyrie Core`.
1. `Start IHMC Controller`.
1. In terminal: `ssh link`, then `cd ~/valkyrie && ./runROSNetworkProcessor.sh`.
1. In ui_builder: `Logic On`.
1. In ui_builder: Menu > `File` > `Add tab` > `robot_status.ui`.
1. Turn on the e-stop.
1. In ui_builder: `Motor On` (LEDs go purple then blue).
1. Servo groups individually and park shortly after (to initialise), manually initialise joints by moving them slightly in parked mode until all Init columns are green (this does not apply to the thumb rolls and hands)
1. Once all motors are initialised, servo the groups

### Starting custom controller
1. 1. Start `ui_builder`.
1. Add tab with robot config: Menu > `File` > `Add tab(s)(config file)` > `mission_control_val_D.uic`.
1. To start the controller manager with output in the terminal:
    1. **On CON04**: `smtcore`
    1. On link: `start_val_deploy_D` (this is alias for `roslaunch val_deploy val_comm_control.launch model_file:=model/urdf/valkyrie_D.urdf io_file:=robonet_io_config/full_main.io`)
    1. On link: `rosrun power_api pdbmti_boot 20`
1. In ui_builder: `Logic On`.
1. Spawn your controller
1. In ui_builder: Menu > `File` > `Add tab` > `robot_status.ui`.
1. Turn on the e-stop.
1. In ui_builder: `Motor On` (LEDs go purple then blue).
1. Servo groups individually and park shortly after (to initialise), manually initialise joints by moving them slightly in parked mode until all Init columns are green (this does not apply to the thumb rolls and hands)
1. Once all motors are initialised, servo the groups

### Running IHMC controller
1. Finish all [Start up](https://github.com/openhumanoids/wiki/wiki/Valkyrie-Operation/_edit#start-up-ihmc-010-as-of-june-2018) steps as described above.
1. Start eclipse (from the terminal)
1. Start RemoteValkyrieVisualizer and connect to the link04 session (if errors are shown upon starting, click Proceed - it's fine)
1. While hanging, change the high level mode to "Calibration" - the procedure will complete automatically
1. Lower the robot onto the ground
1. Change to High Level Control

### Running tests
1. Finish all [Start up](https://github.com/openhumanoids/wiki/wiki/Valkyrie-Operation/_edit#start-up-ihmc-010-as-of-june-2018) and [Running IHMC controller](https://github.com/openhumanoids/wiki/wiki/Valkyrie-Operation/_edit#running-ihmc-controller) steps as described above.
1. In ui_builder: Menu > `File` > `Add tab` > `robot_tests_edi.ui`.
1. Either use the `start state publisher` button, or in terminal: `roslaunch valkyrie_testing_edi robot_state.launch`.
1. Press each test button and wait for the end of the test routine. All upper body routines start with the robot going to the nominal pose. All footsteps are relative to current robot location.

### Running Multisense
1. Get at least to step 9. (`Motor on`) in the [Start up](https://github.com/openhumanoids/wiki/wiki/Valkyrie-Operation/_edit#start-up-ihmc-010-as-of-june-2018) steps as described above.
1. In terminal: `roslaunch valkyrie_testing_edi robot_state.launch` (if not already running).
1. In terminal: `ssh zelda`, then `roslaunch multisense_bringup ~/multisense.launch` .
1. Either use rqr Dynamic Reconfigure plugin or use the terminal to set the `motor_speed` (eg., 3.0). The laser will start rotating when you subscribe to the point cloud topic.

**DO NOT WALK IF YOU'VE SET planHomeNominal - the pelvis height sliders won't work and it will fall**

**THERE IS A KNOWN ISSUE THAT WILL CAUSE THE ROBOT TO CRASH/FALL AFTER ABOUT 45mins - DO NOT GIVE IT TOO MUCH SLACK!**

### Shutdown

1. Put some slack into the support mechanism.
1. (In remote visualizer) Open the ```Low Level Control Mode``` dropdown and select ```stand prep```.
1. In ui_builder: `Stop Valkyrie Core`.
1. Shutdown on-board pcs:
```
shutdown_zelda
shutdown_link
```
1. Turn off Valkyrie: [the switch is located behind the right shoulder, on the backpack](https://github.com/NASA-JSC-Robotics/valkyrie/wiki/images/RobotPowerButton.png).
1. Turn off [power supplies](https://github.com/NASA-JSC-Robotics/valkyrie/wiki/images/JuiceBoxButtons.png).

___________________________________________________________________

**_These are the new 0.10 controller instructions for development of new controllers. They are quite complicated so if you have any questions please do ask Wolf._**
Outdated!!!!
1. Be A Robot
2. Stop Being A Robot
3. Start smtcore on visualizer in terminal
4. Start val_deploy on link: roslaunch val_deploy val_comm_control.launch model_file:=model/urdf/valkyrie_D.urdf io_file:=robonet_io_config/full_main.io
4.a. If Be A Robot throws errors, a) start smtcore on con04, then ssh link: rosrun power_api pdbmti_boot (LED should be white) [only required first time you come from cold]
5. Start IHMC controller from ui_builder
6. Run ``runval`` on the visualizer computer and start ``JointStatePublisher`` in group ``7.control``
7. Logic Power On in ui_builder
8. Add new tab to ui_builder: ihmc_robot_status.ui
9. Turn on the E-Stop
10. Motor Power On
11. Servo groups individually and park shortly after (to initialise), manually initialise joints by moving them slightly in parked mode until all RInit columns are green (this does not apply to the thumb rolls and hands)
12. Once all motors are initialised, servo the groups
13. Start eclipse
14. Start RemoteValkyrieVisualizer and connect to the link04 session (if errors are shown upon starting, click Proceed - it's fine)
15. While hanging, change the high level mode to "Calibration" - the procedure will complete automatically
16. Lower the robot onto the ground
17. **DO NOT SET THE DESIRED HEIGHT ON THE SLIDERBOARD - LEAVE IT AT 0!!**
18. Change to High Level Control
19. In Procman Sheriff, execute the start_ui script
20. Start logging and video capture!

**DO NOT WALK IF YOU'VE SET planHomeNominal - the pelvis height sliders won't work and it will fall**

**THERE IS A KNOWN ISSUE THAT WILL CAUSE THE ROBOT TO CRASH/FALL AFTER ABOUT 30-45mins - DO NOT GIVE IT TOO MUCH SLACK!**

___________________________________________________________________


***

This article is a step by step run-through on how to turn the Valkyrie on properly and get it ready to receive commands.

Also have a look at NASA's [Booting Up guide](https://github.com/NASA-JSC-Robotics/valkyrie/wiki/Booting%20Up%20Valkyrie).




### Turning on (Hardware-side)
1. Turn on the [power supplies](https://github.com/NASA-JSC-Robotics/valkyrie/wiki/images/JuiceBoxButtons.png). No particular order for turning on logic or motor power, but:
    1. turn on the powers
    2. when the screens plot `OFF`, press the `out` buttons
1. Turn on Valkyrie: [the switch is located behind the right shoulder, on the backpack](https://github.com/NASA-JSC-Robotics/valkyrie/wiki/images/RobotPowerButton.png).

### Booting and Calibrating (Software-side)
1. Start the [UI-Builder](https://github.com/NASA-JSC-Robotics/valkyrie/wiki/images/ui_builder.png): ```ui_builder &``` and load the ``mission_control_val_[UNIT].uic`` (for Edinburgh: ``mission_control_val_D.uic``) configuration file via the <kbd>file</kbd>=><kbd>add tab(s)(config file)</kbd> dialog. **Light will be rainbow or red**
1. If you've rebooted the operator workstation or no log messages show up after starting UI-Builder, close UI-Builder and set the inotify_watch_handles via ``~/set_inotify_handles.sh``
1. <kbd>[Be A Robot](https://github.com/NASA-JSC-Robotics/valkyrie/wiki/images/ClickBeARobot.png)</kbd>. This will start the communication channels to the operator workstation. Only click on <kbd>Stop Being A Robot</kbd> when done with all experiments as it will shut everything down. **Light turns light purple**
1. **ssh into link and run ``controller_manager_D``** (you likely won't see LCM messages from the robot if using the <kbd>[Controller Manager: Start](https://github.com/NASA-JSC-Robotics/valkyrie/wiki/images/ClickControllerManagerStart.png)</kbd> button!!). Controller manager manages ROS control components.
1. Start bot-procman: type `runval` in a terminal
1. <kbd>[Controllers](https://github.com/NASA-JSC-Robotics/valkyrie/wiki/images/MissionControl.png)</kbd>
   * (vis04) Use the ```Start IHMC Controller``` button in the ui_builder (don't use the terminal for this).
   * (link) The final message when starting, reported in the controller manager is "Accepted client..."
   * (vis04) **You _need_ to start JointStatePublisher as the bare minimum**
   * (vis04) **If you want to run any of our controllers - Hand - you can use the 7.control group in runval** Depending on IHMC setup, they may claim some of the position controlled joints. Make sure you are not trying to claim these.
1. <kbd>[Logic Power: On](https://github.com/NASA-JSC-Robotics/valkyrie/wiki/images/MissionControl.png)</kbd>, this also loads the actuator coefficients and can hence take a little time (wait for the log message to appear). **Light turns green**
1. Add the Robot Status tab by going to <kbd>File</kbd>=><kbd>Add Tab</kbd> and load the robot status file. This has to be done after becoming a robot!
1. Turn on the wireless E-Stop by flipping its power switch (lights should be all green).
1. <kbd>[Motor Power: On](https://github.com/NASA-JSC-Robotics/valkyrie/wiki/images/MissionControl.png)</kbd>.  The capacitors charge taking about 10s. Do NOT servo until it finishes, otherwise you will trigger an overvoltage error and have to restart from the very beginning. **Light will turn purple for 10 seconds, and then blue**
1. Clear faults/E-Stop in ui_builder.
1. Turn on the robot servos to initialize rotors: [Mode Controls panel](https://github.com/NASA-JSC-Robotics/valkyrie/wiki/images/MissionControl.png). The procedure should be, for each component: 
    1. Servo [COMPONENT]
    2. Park [COMPONENT]
**NOTE** If we servo a component and its rotor initialization does not succeed, we must park immediately otherwise the current supplied increases abruptly and the temperature of the joint raises quickly (always ensure the temperature of all the joints is green in the robot status file). After the robot is parked, 
    3. Initialize missing rotors manually (or try first Initializing Motor Rotors button)
    4. Servo Robot   

### Starting SCS and the Remote Visualizer

At this time it is a good idea to start up the director:  (to avoid waiting when the robot is standing)

1. run the `start_ui` script which will start up the director and all the system

Now we turn our attention to Eclipse to start SCS:

1. Start the Remote Visualizer
    * Make sure the robot is lifted high enough to perform initialization.
1. At the bottom of the visualization window, open the ```Low Level Control Mode``` dropdown and select ```calibrate``` (the robot will move).
1. When the calibration procedure finishes, open the ```Low Level Control Mode``` dropdown and select ```stand prep```.
1. Lower the robot on the ground. Place robot with its feet in good contact with the ground, but lower it more than needed.
1. Use slider 8 on the slider board to set desired pelvis height (60 is a safe value).
1. Open the ```Low Level Control Mode``` dropdown and select ```high level control```.
1. The robot will stand up.
1. Currently, the robot leans to one side. To have it stand more symmetrically, you can `planHomeNominal()` in the director and execute the motion to shift the robot's stance.

### Shutdown

1. Put some slack into the support mechanism.
1. (In remote visualizer) Open the ```Low Level Control Mode``` dropdown and select ```stand prep```.
1. Click <kbd>[Stop Being A Robot](https://github.com/NASA-JSC-Robotics/valkyrie/wiki/images/MissionControl.png)</kbd> in the ui_builder interface, then catch the robot with the lift - do not lift it up before pressing this button or else it will go wild
2. Shutdown on-board pcs:
```
ssh -YC zelda
sudo shutdown now
```
```
ssh -YC link
sudo shutdown now
```
3. Turn off Valkyrie: [the switch is located behind the right shoulder, on the backpack](https://github.com/NASA-JSC-Robotics/valkyrie/wiki/images/RobotPowerButton.png).

# Other Notes
 * After a fall
    1. **DO NOT** press E-Stop unless there is a electrical or mechanical failure.
    1. Put the robot in a safe position and repeat SCS start up procedure from step 3 (or step 2 if you want to recalibrate).


 * After an E-Stop:
    1. Stop the IHMC Controller.
    1. Stop the Controller Manager.
    1. Stop the Remote Visualizer.
    1. Start the Controller Manager.
    1. Continue from step 5. of [Booting and Calibrating (Software side)](https://github.com/ipab-slmc/wiki/wiki/Valkyrie-Operation/_edit#booting-and-calibrating-software-side).

 * **Troubleshooting**: The first time you turn on Valkyrie and reach step 3. of [Booting and Calibrating (Software side)](https://github.com/ipab-slmc/wiki/wiki/Valkyrie-Operation/_edit#booting-and-calibrating-software-side) (<kbd>[Controller Manager: Start](https://github.com/NASA-JSC-Robotics/valkyrie/wiki/images/ClickControllerManagerStart.png)</kbd>) you could get a failure message and the Control Manager goes to the state `unknown`. If this is the case, <kbd>[Stop Being A Robot](https://github.com/NASA-JSC-Robotics/valkyrie/wiki/images/MissionControl.png)</kbd> and run in a terminal:
```
pkill -f smt
```
This error is due to an instance of smt which is already running.