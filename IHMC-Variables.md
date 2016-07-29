* IMU Drift:
  * estimatedIMUDriftYawRateFiltered => holds the actual bias estimate.
  * isIMUDriftYawRateEstimated => lets you know if the drift is currently being estimated. Should be false when the robot is walking
  * isIMUDriftCompensationActivated => lets you know if the bias is being removed from the IMU measurement.
* Feet sensors:
  * leftFootStateEstimatorForceEstimatorForceZ
  * raw_force_z_leftAnkleRoll
  * leftFootSensorForceCalibrationOffsetZ


* Laser spin rate in simulation: 5 rpm (preferred OH rate)
  * 0.0833333333 rev per sec
  * 30	deg per sec
  * 0.5236666667 rad per sec (corresponds to yovariable desiredLidarVelocity and lidar_spindle_velocity in ValkyrieSensorInformation)

