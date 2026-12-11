# 5.2 Information of Operation Conditions Setting



* `[1: Operation cycle type]`: You can set whether to repeat the program that will be executed during automatic operation. It can also be set while the robot is starting up, and the setting value will not be applied during manual operation.
  * 1 Cycle: The job program will operate once and then stop. When the program END is reached, the robot will stop.
  * Continuous: The job program will operate continuously and repeatedly. If there is an external stop operation, the robot will stop.
</br>
</br>

* `[2: Step FWD/BWD maximum speed]`: You can set the speed limit for a step forward/backward. For details on this option, refer to "[2.1 Manual Operation](../2-operation/1-manual-operation/README.md)".
</br>

* `[3: Function execution during Step FWD]`: You can set the execution option \(mode\) of the function recorded in the job program while in the step forward operation.
  * Off: Only END recorded in the job program will be executed. All other functions except for END will not be executed.
  * On: All functions recorded in the job program will be executed.
  * 1 On: Only the input signal wait function and program END function will be executed.



{% hint style="warning" %}
While in the step backward operation, only the input wait signal function will be executed, and all other functions will not be executed.
{% endhint %}

* `[4: Re-execution of the function after step backward and forward]`: You can perform setting in a way that the previously executed functions among the functions recorded in the job program can be executed again when in the step forward operation again after the step backward operation.
  * **Hi6 V70.04-04 and later**: When this setting is enabled, functions are executed again at their reference step position on resuming forward operation if backward motion has reached or passed that position. If forward operation resumes before backward motion reaches the reference position, the functions are not executed again.
  * The same position criterion applies to restarting automatic operation and to step forward operation with the execution unit set to End. During manual forward operation, the Off / On / I On options and the execution-unit stop rules remain applicable.
  * Behavior with this setting disabled is not affected by this change.

{% hint style="warning" %}
**Caution: Function re-execution differs by controller software version**

In **Hi6 V70.04-03 and earlier**, functions may not be executed again even with this setting enabled if backward motion passes the step containing the functions, stops before reaching the preceding step, and is then followed by forward operation. In **V70.04-04 and later**, these functions are executed again after returning to their reference step position.

Do not assume that a process has resumed correctly merely because this setting is enabled. Check the software version, backward travel position, function execution setting, and actual process state. Also check the effects of repeated actions, such as counter increments or starting external equipment. This setting does not expand the range of functions executed during backward motion.

For the position criterion and version-specific examples, refer to "Precautions for Function Re-execution after Step Backward/Forward" in "[2.1.3 Step Forward/Backward](../2-operation/1-manual-operation/3-step-fwd-bwd.md)".
{% endhint %}

</br>

* `[5: Path recovery during step FWD/BWD]`: You can set the mode of executing path recovery when in the step forward/backward operation.
  * Disable: Will not execute path recovery
  * Enable: Will execute path recovery without confirming with the user whether to execute path recovery
</br>
</br>

* `[6: Playback speed rate]`: You can set the operation speed \(%\) of the robot for playback of a program in automatic mode. It does not refer to changing the speed recorded in the step of the job program, but it refers to changing the ratio, ranging from 1% to 100% of the robot moving speed against the speed recorded in the step in batch.




{% hint style="info" %}
If a low-speed command is inputted through an external input during automatic operation, the automatic operation speed ratio will not be applied, but the manual maximum speed \(250 mm/s\) will be applied.
{% endhint %}

* `[7: Robot Lock]`: You can set the job program in a way that automatic operation is possible, without moving the robot. You can check the status of I/O with the peripheral devices, the soft limit, the cycle time, etc.
</br>

* `[8: Interpolation base]`: You can set a tool that will be the reference during the manual jogging of the robot. In general, a robot tool is used as an interpolation reference.
  * Robot Tool: Interpolation operation will be executed based on the tool attached to the front end of the robot.
  * Stationary Tool: Interpolation will be executed based on the front end of the tool fixed to, for example, to the floor. If a stationary tool is selected as the interpolation reference, the tool number on the left side of the initial screen will be marked with ST0 \(![](../_assets/tp630/sbt-crd-st0-small_eng.png)\).




{% hint style="info" %}
If you select the stationary tool as the interpolation reference, you must set the stationary tool coordinate system. For details, refer to "[7.3.6.2 Stationary Tool Coordinate System](../7-system/3-control-parameter/6-cordsys-reg/2-stationary-tool-crdsys.md)".
{% endhint %}

* `[9: Select user Coordinate System Designation]`: You can set the user coordinate system number \(0~10\) for Cartesian operation during manual jog operation. Then, the robot will operate based on the Cartesian coordinate system in the directions of X, Y, and Z axes of the designated user coordinate system, and the coordinate values of the user coordinate system selected during the monitoring of the pose will be displayed as X, Y, and Z coordinate values of the front end of the tool.



  * If 0 is set, the robot coordinate system icon \(![](../_assets/tp630/sbt-crd-robot-small_eng.png)\) will be displayed on the `[Coordinate System]` button on the status display window. The operation based on the user coordinate system will be deactivated, and the operation and monitoring based on the Cartesian coordinates will be performed. <br>
  ![](../_assets/tp630/pane-pose-robotcoord_eng.png)

  * If a number between 1 and 10 is set, the user coordinate system icon \(![](../_assets/tp630/sbt-crd-user-small_eng.png)\) will be displayed on the `[Coordinate System]` button. The coordinate values that are changed by using the `[Axis Operation]` key will be based on the user coordinate system. <br>
  ![](../_assets/tp630/pane-pose-usrcoord_eng.png)


{% hint style="info" %}
You can register the user coordinate system number in the `[system  - 2: Control Parameter  - 6: Coordinate System Registration  -1: User Coordinate System]`.
{% endhint %}


* `[10:Plc run mode]`: When the robot controller controls input/output signals using the embedded PLC, set the mode to control the embedded PLC. There are a total of 4 embedded PLC modes. For further details, please refer to the "[${cont_model} Controller Function Manual - Embedded PLC](https://hrbook-hrc.web.app/#/view/doc-hi6-embedded-plc/en/README?cont_model=${cont_model})".

  * Off : Disables the function.
  * Stop : Stops embedded PLC operation.
  * R - Stop(Remote Stop) : This is remote mode and stops the embedded PLC operation in HRLadder of the PC connected to the controller.
  * R - Run(Remote Run) : This is remote mode and the embedded PLC operation is executed from HRLadder on the PC connected to the controller.
  * Run : The controller operates the PLC program downloaded to the controller. Only monitoring is possible in HRLadder on PC.


