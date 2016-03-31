In order to calibrate Valkyrie's joint, please, follow the instructions at the following link:

[NASA-JSC-Robotics (Calibration)](https://github.com/NASA-JSC-Robotics/valkyrie/wiki/How%20To%20Calibrate%20Your%20Valkyrie)

### Comments for platform D: 
- **Note:** Calibrate each part with logic power off (white light on the robot's chest), except for torso and waist. Since for calibrating torso and waist the frontal shells need to be removed, it is recommended to shut down both the on-board computers for safety:
```bash
ssh -YC val@link04
sudo shutdown -h now
ssh -YC val@zelda04
sudo shutdown -h now
```

Photos we took of the calibration process at UoE can be found [here](https://github.com/ipab-slmc/wiki/tree/master/valkyrie-calibration).

- Start from ankles to neck:
    1. [Ankles](https://www.youtube.com/watch?v=XuRsS6dZCk8&feature=youtu.be)
    2. [Knees](https://www.youtube.com/watch?v=ejU2QimhXzI&feature=youtu.be), pay attention while removing the external shell covering the thigh. A wire is connected to the fan. Disconnect it before before pulling the cover away.
    3. [Hips](https://www.youtube.com/watch?v=FPSuRZxlhFw&feature=youtu.be), assemble all the metallic pieces for calibrating this joints first. Then screw them to the robot. Move the red belt to align the holes more easily. 
    4. [Elbows](https://www.youtube.com/watch?v=-FDrI2PnfEU), while removing the shells and moving the arm pay attention not to touch the electronic boards. The shells just above the elbow have no screws except for the back right elbow cover. Since a small part of it is broken, a screw is required.
    5. [Shoulder yaw](https://www.youtube.com/watch?v=vYu5TmopCmc&feature=youtu.be), pull down the cloth covering the shoulder paying attention to wires and boards.
    6. [Shoulder roll](https://www.youtube.com/watch?v=QIns0CLNaQc)
    7. **Now** shut down the on-board computers and remove the upper body shells (front and back). Calibrate the [Shoulder pitch](https://www.youtube.com/watch?v=i_R_QV1J_CA)
    8. [Waist](https://www.youtube.com/watch?v=mTMlzIQrnAw&feature=youtu.be), assemble all the metallic pieces for calibrating this joints first. Then screw them to the robot. 
    9. [Lower neck pitch](https://www.youtube.com/watch?v=ociZaKF0tQw&feature=youtu.be), [Neck yaw](https://www.youtube.com/watch?v=Kh7yX1gp57s&feature=youtu.be), [Upper neck pitch](https://www.youtube.com/watch?v=7lFraUiKlNY&feature=youtu.be)

