This is for Valkyrie

# Pronto

### Force Torque 

The sensor is an [ATI mini 58](http://www.ati-ia.com/products/ft/ft_models.aspx?id=Mini58). After experimental analysis, I see that the z-axis force drifts over time. This seems to be about 0.04 N/second and the effect is for there to be less force on the foot. 50N drift would occur in 20mins. (IHMC uses a 50N contact classifier)

Example of z-axis Force for a walking experiment. The clusters of points are when the foot is not in contact and the sensor reading has settled. This shows about 0.04 N/sec drift
![State Estimation Mode 1](images/demo_of_force_torque_drift_while_walking_walking3.png)

### Yaw Bias Estimation or Yaw drift rejection

An example yaw bias was -0.0008 rad/sec. It seemed to be linear in the 

Estimates the yaw rate bias in two ways:
- making a pelvis yaw measurement when standing (which causes the estimator to learn the bias indirectly). This was used with Atlas. (I realised a bug which was breaking this before)
- directly calculating the bias as any non-zero rotation rate when standing and adding that as a Kalman filter measurement.

Both approaches work. I'd like to prefer the latter but the former has more testing on Atlas.

Expected behaviour:
- when standing still for long periods of time the orientation will not drift as it is constantly corrected and the yaw bias estimated. 
- when walking this bias is used to avoid significant drift. BUT no bias updates are made and the yaw to drift slowly
- Val's performance is likely to be worse than for Atlas but we've been able to estimate rotation with 1-2 degrees drift over a 7 min log with lots of walking (about 75 steps).
- Proper bias estimation of Valkyrie at the start of an experiment is very important i.e. the robot needs to be fully stationary at the moment of launch to get a good initial estimate of bias. (Or for about 1 minute after that to dynamically estimate bias).


# IHMC Estimation
#### Yaw Rate Bias
- example bias estimation when standing still: -0.0008-0.001 rad/sec
- is quite stable when the robot is standing still (no drift and variance of +/-0.5 degrees)
- but motion of the robot (e.g. walking) can cause the bias estimate to change alot - which is
  clearly in the actual bias

#### Force Torque Tares
1. raw_force_z_leftAnkleRoll - raw value sensed by ATI sensor
2. leftFootSensorForceCalibrationOffsetZ - the calibration value taken when the tare button is pressed.

3. This seems to be the calculation adjusted contact forces:
leftFootStateEstimatorForceZ = raw_force_z_leftAnkleRoll - leftFootSensorForceCalibrationOffsetZ
4. This is very close to identical, probably because the sensor and foot axes are aligned:
leftFootStateEstimatorForceFootFrameZ  
5. Then a straightforward magnitude is given by:
leftFootStateEstimatorFootForceMag = norm( leftFootStateEstimatorForce{XYZ} )

* Encoded in WrenchBasedFootSwitch.java.
* NOTE: both the controller and the state estimator WrenchBasedFootSwitch's . The controller version seems to have more delay. The SE version is less heavily filtered 