The Multisense comes pre-calibrated by Carnegie Robotics with the calibration stored in the device. The following instructions describes how to use the ROS driver to retrieve these calibration and to place them into the LCM config file.

## Setting the correct frames

Install the Multisense ROS driver:
```
sudo apt-get install ros-indigo-multisense
```

Run the Multisense ROS driver:
```
roscore &
roslaunch multisense_bringup multisense.launch
```

And obtain the initial transform for the ``SCAN`` frame (use the translation and rpy in degree components and copy them over to the .cfg file):
```
rosrun tf tf_echo multisense/spindle multisense/head_hokuyo_frame
```

Similarly for the initial transform for the ``PRE_SPINDLE`` frame:
```
rosrun tf tf_echo multisense/left_camera_optical_frame multisense/motor
```

## Setting the camera intrinsics

Read the camera intrinsics:
```
rostopic echo /multisense/calibration/raw_cam_config
```

and find the pinhole parameters fx and fy and insert them into both the left and right camera pinhole values in the cameras section of the multisense.cfg.

## Get the serial number

```
rostopic echo /multisense/calibration/device_info
```