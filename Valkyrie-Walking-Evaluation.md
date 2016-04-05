### Purpose:

To validate performance of the IHMC walking controller with the NASA Valkyrie in terms of the walking speed parameters: swing speed, transfer time, step length and turning angle. To determine the maximum stable parameters.

**Example experiments:**

[![IMAGE ALT TEXT](http://img.youtube.com/vi/TRUdBwTk2cc/0.jpg)](http://www.youtube.com/watch?v=TRUdBwTk2cc "Example Walking Validation Experiment")

[![IMAGE ALT TEXT](http://img.youtube.com/vi/ImODot55nsY/0.jpg)](http://www.youtube.com/watch?v=ImODot55nsY "Example Walking Validation Experiment (Turning)")

[![IMAGE ALT TEXT](http://img.youtube.com/vi/6cCr1B6rKwM/0.jpg)](http://www.youtube.com/watch?v=6cCr1B6rKwM "Example Walking Validation Experiment (UI Vis)")

### Tool description:

We developed a tool to generate repeatable footstep plans. The user can specify:
* Number of steps
* Step Width: lateral gap between right and left footstep
* IHMC Transfer Time: transfer time that is the lateral balance time from one leg to the other
* IHMC Swing Time: swing time that is the time of a step forward
* Forward Stride **(Experiment A)**
  * forward distance between consecutive steps of the same foot
  * **This is twice the distance called "Forward step" in the Drake footstep planner**
  * 0.60m corresponds to the heel of the leading foot being about 0.02m beyond the other foot's toe
* Turning Angle **For Experiment B)**
  * Number of degrees each foot turns per step
  * 6 steps of 15 degree turn angle results in the robot turning 90 degrees

The default, maximum and minimum values of the two IHMC parameters have been set depending on those in ValkyrieWalkingControllerParameters.java.

### Using the tool:
1. Open the procman-sheriff and start the ui from the menu bar. Note that Director should be started using the command 
```
director -c $DRC_BASE/software/config/val_sim_scs/robot.cfg -val2 --startup $DRC_BASE/software/modules/ohdirector/runstartup.py
```
2. In the Task Panel select the `Manual Walking` tab
3. Click on `Footsteps Plan`
4. Customize the walking plan using the options on the left side of the panel
5. Click on `EXECUTE Plan`

## Tests

**Set Up:**
 * COM height: slider 8 half way up to value 60
    * TODO: determine corresponding fixed point
 * Number of Steps: 6 (7 for turning)
 * 3 dimensions:
    * Transfer Time (columns)
    * Swing Time (rows)
    * Forward Stride (boxes). Ranges: 0.35 m (default) to 0.60 m (maximum).
    * Per-step turning angle (boxes). Ranges: 15 degrees to 30 degrees (or higher).

**Notation:** 
 * F = Forward motion
 * B = Backward motion
 * V = Validated by assumption (cell not tested)
 * X = Failure by assumption (cell not tested)

### Experiment A: Forward and Backward Walking

**Notes:**
 * For each cell, I tried to find the maximum length forward step Valkyrie can perform. I increased the length from 0.35 m up to a failure.
 * _Success up to_ means that Valkyrie completed a walking plan of 6 steps. However, smooth walking performances can be achieved for values below the upper threshold (< 0.60 m).   

| Swing\Transfer |1.5 s          |1.0 s          |0.75 s         |0.5 s          |0.25 s         |
|----------------|:--------------|:--------------|:--------------|:--------------|:--------------|
|**1.5 s**       | V | V | V | _**Comments:**_<br>Cell not tested but transfer value validated up to `0.45 m` | _**Failure:**_<br>F `0.35 m`<br>B `0.35 m`<br>**Comments:** Transfer time not supported |
|**1.2 s**       | _**Success:**_<br>F up to `0.60 m`<br>B up to `0.60 m` | V | _**Success:**_<br>F up to `0.60 m`<br>B up to `0.60 m`<br> | _**Success:**_<br>F up to `0.60 m`<br>B up to `0.45 m`<br>_**Failure:**_<br>B `0.60 m`<br>**Comments:**<br>B right foot steps on the left one during swing causing failure | X |
|**1.0 s**       | V | V | _**Success:**_<br>F up to `0.50 m`<br>B up to `0.35 m`<br>_**Failure:**_<br>B `0.45 m`<br>**Comments:**<br>F & B hesitates on the second swing right leg, B this hesitation causes a failure | _**Success:**_<br>F up to `0.35 m`<br>_**Failure:**_<br>B `0.35 m` | X |
|**0.9 s**       | V | _**Success:**_<br>F up to `0.60 m`<br>B up to `0.60 m`<br>**Comments:**<br>F & B the hip shakes, the walking is not smooth and stable | _**Success:**_<br>F up to `0.45 m`<br>B up to `0.45 m`<br>_**Failure:**_<br>F `0.50 m`<br>**Comments:**<br>balance lost during hesitation on right foot swing | _**Success:**_<br>F up to `0.35 m`<br>_**Failure:**_<br>B `0.35 m`<br>**Comments:**<br>F hesitates on the second swing right leg, B loses equilibrium laterally during transfer and falls | X |
|**0.6 s**       | _**Failure:**_<br>F `0.35 m`<br>B `0.35 m`<br>**Comments:** Swing time not supported | _**Failure:**_<br>F `0.35 m`<br>B `0.35 m`<br>**Comments:** Swing time not supported | X | _**Failure:**_<br>F `0.35 m`<br>B `0.35 m`<br>**Comments:** Swing time not supported, it did not even move, immediate failure | X |

##Conclusion:

**Fastest Stable Performance:** Transfer Time `0.75 s`, Swing Time `1.2 s`, length of each step `0.60 m` for 6 steps.

However, we were pushing the robot performance in terms of walking speed so the walking gaits were not very smooth. The robot can perform smoother walking gaits with these times if step length `<0.60 m`. Note that a Swing Time 0.2 seconds longer (1.0 s --> 1.2 s) is not perceived by the audience but makes the difference for the robot (failure --> success). 

### Experiment B: Turning in Place

**Notes:**
  * Increased per-step turning angle by 2 or 3 degrees from 15 degrees until failure (at about 33 or 40 degrees)
  * Switched between clockwise and anti-clockwise.
  * Repeated for different cells in the table
  * For high turning angles, needed to increase separation from our default (25cm) to 29cm as robot's shins touch and robot stands on own toes. 


| Swing\Transfer |1.5 s          |1.0 s          |0.75 s         |0.5 s          |0.25 s         |
|----------------|:--------------|:--------------|:--------------|:--------------|:--------------|
|**1.5 s**       | - | - | - | - | - |
|**1.2 s**       | - | - | - | - | - |
|**1.0 s**       | - | _**30 degrees**_ | - | - | - |
|**0.9 s**       | - | - | _**30 degrees**_ | _**37 degrees**_<br>40 degrees almost <br>succeeded, hit shins | - |
|**0.6 s**       | - | - | _**15 degrees**_<br> very jerky,<br> stopped experiment | - | - |

##Conclusion:

**Fastest Stable Performance:** Transfer Time `0.5 s`, Swing Time `0.9 s`, turning angle `37 degrees` for 6 steps. Robot can turn 180 degrees in about 11 seconds.

As you can see, the robot can turn in place with lower transfer and swing times than forward walking. Faster turning as two main variables: 1) the speed of the hip yaw joint swinging in the air which very quick! 2) the pelvis yawing in double support. Some larger turn angles (~40 degrees) could have could have achieved with a wider foot separation. We did less experiments of turning

###Final Conclusion

The performance is excellent! The purpose of this page is to allow validation against future IHMC controller changes  and other controllers.

Simona Nobili and Maurice Fallon. April 2016