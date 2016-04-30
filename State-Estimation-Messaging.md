The messaging for state estimation with Valkyrie has remained largely the same as for the Atlas. 

Sensor Signals - all from JointStatePublisher:
* CORE_ROBOT_STATE: bot_core::joint_states_t
* IMU_*: bot_core::ins_t
* FORCE_TORQUE: bot_core::six_axis_force_torque_array_t
* VAL_COMMAND_FEEDBACK: bot_core::joint_angles_t
* ROBOT_COMMAND: currently bot_core::atlas_command_t, TBD as controller comes online
* POSE_BODY_ALT: not used, from IHMC - if its running.

State Estimation (Pronto) produces:
* POSE_BODY

State Sync combines CRS, POSE_BODY, MULTISENSE_STATE, FORCE_TORQUE into:
* EST_ROBOT_STATE

## Details about Valkyrie State Estimation
- Raw signals are at 500Hz
  - Pronto is setup to run at 250Hz. But EST_ROBOT_STATE is output at 500Hz (triggered off of CORE_ROBOT_STATE)
  - TODO: determine if some signals are truely at 500Hz or simply duplicated


## Messaging In Previous Modes (Jan 2016)


### Mode 1:

This is only for Atlas, used since 2014. Note that state-sync will need to be entirely re-written for Val as it contains hardware specific features e.g. using the duplicate Atlas arm sensors:
![State Estimation Mode 1](images/se_mode_1.png)


### Mode 2:

The mode that allows use of IHMC's controller via a ROS translator - with pronto providing an alternative state estimate:
![State Estimation Mode 2](images/se_mode_2.png)


### Mode 3:

This mode is really only for running off of logs. It uses the same signals exposed by ros_control but provided by NASA's ROS messages:
![State Estimation Mode 3](images/se_mode_3.png)


### Mode 4:

This is the target for Valkyrie. 
![State Estimation Mode 4](images/se_mode_4.png)