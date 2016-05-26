This is for Valkyrie

# Information about Sensing

### Joint Signals:
* the joint positions are from the link encoder (after the harmonic drive with 13 bit resolution) which means 0.000766 rads per tick or 0.04 degrees per tick. @alexrobotics believes this is good enough resolution.
* joint velocity is calculated by NASA by adding the motor velocity (incremental encoder at motor rotor) and the rate of spring deflection. they are computed using finite difference and an alpha filter. the signals are filtered at approximately 20 Hz. Pronto is not touching these joint velocities. Thus joint velocities come from different sources than the joint positions. These joint velocities seem to be a bit curious. I see some odd high frequency signals

### IMU:

The IMU signals seem to be made available to us at 166Hz - with the signals republished 3 times to achieve the nominal 500Hz. I've seen this with MIT and Edinburgh LCM logs. I want to get to the bottom of this but it doesn't seem to be a limiting factor. NASA believed that this signal is at 250Hz

All robots have the Microstrain 3dm-gx3-15. (Edinburgh briefly has the 25 model)

### Force Torque 

The sensor is an [ATI mini 58](http://www.ati-ia.com/products/ft/ft_models.aspx?id=Mini58). After experimental analysis, I see that the z-axis force drifts over time. This seems to be about 0.04 N/second and the effect is for there to be less force on the foot. 50N drift would occur in 20mins. (IHMC uses a 50N contact classifier)

Example of z-axis Force for a walking experiment. The clusters of points are when the foot is not in contact and the sensor reading has settled. This shows about 0.04 N/sec drift

![State Estimation Mode 1](images/demo_of_force_torque_drift_while_walking_walking3.png)

# Performance of Pronto

**I'm going to declare that pronto is working as required and well tuned now.**
* X and Y Drift on one log was 7.5 cm after 25 steps forward. This is 3 times better than IHMC's estimate but I would like a more diverse set of logs. (Z axis drift is negligible) 
* Yaw bias can be estimated and corrected for.
* we've got the yaw drift correction working well on the logs with Vicon we took here in Edinburgh
* the contact detector has been tuned such that forward/backward drift seems to be minimised. (this assumes properly tared FORCE_TORQUE signals).

The high level summary is in these videos:
* [Video showing little drift relative to a fixed point cloud](https://www.dropbox.com/s/mvzsvxqqekypqr7/pronto-ready-to-go.mp4?dl=0)
* [Video showing Vicon versus Pronto showing smooth continuous motion](https://www.dropbox.com/s/kz6uoat9zdxr368/pronto-ready-to-go-frames-short-frame-pronto-long-frame-vicon.mp4?dl=0)

### The spring/torque deflection model
Model from IHMC works properly and has been verified to agree closely with IHMC's implementation

**On # 1:** 
This plot shows the torque/spring adjustment method. 
![demonstration_of_position_correction_for_torque_deflection](https://cloud.githubusercontent.com/assets/6404227/15556225/c85b0f58-22c4-11e6-9ccb-5542468e690e.png)
Yellow shows the _as sensed_ encoder joint position. Green shows the position output by this adjustment method. Plotted under it in brown is the IHMC provided value - almost exactly the same.
 
This figure shows a strange side effect of this method:
![strange_effect_of_spring_model_when_joint_position_changes_while_force_changes](https://cloud.githubusercontent.com/assets/6404227/15556229/cc726c30-22c4-11e6-9827-2e0b9a4cc280.png)
The joint position is almost stationary according to the (quantised) encoder values (yellow) but the varying torque creates a strange ripping effect in the joint position - though this magnitude is very very small (0.05 degrees)



### Yaw Bias Estimation or Yaw drift rejection

An example yaw bias was -0.0008 rad/sec. It seemed to be linear with time but needs more study. 

Pronto Estimates the yaw rate bias in two ways:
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