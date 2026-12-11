# 2.1.3 Step Forward/Backward

The step forward/backward is one of the methods of operating the robot in manual mode and refers to the act of playing back a recorded program. By manipulating the robot in the step forward/backward operation, you can check the recorded program path and mutual interlock relationship at a range of safe speed.

The execution unit for the step forward/backward operation can be checked and set from the `[run to]` button on the left side of the ${cont_model} teach pendant screen.

![](../../_assets/tp630/lbt-runto_eng.png)  

To set the execution unit for the step forward/backward operation, touch the `[run to]` button repeatedly until the desired option appears.

![](../../_assets/tp630/lbt-runto-sw_eng.png)

* `[cmd]`: Will execute the command line by line
* `[Step]`: Will execute step by step
* `[End]`: Will execute up to the end statement

<Br>

When the execution unit is set as 'Cmd' or 'Step', the robot will ignore the set accuracy area and reach the recorded step. If it is set as end, the robot will operate on the same path as the one for playing b/n automatic mode.

When you set the execution unit as 'Cmd' or 'Step' and perform the step forward/backward operation, the robot will operate on a path without cornering. For details on cornering, refer to "[2.3.1.4 Accuracy](../3-step/1-step-cmd-param/4-accuracy.md)".

![Playback Forward/Backward Path When cmd/step Setting is Performed](../../_assets/path-cmd-step-pback-fwd-bwd-en.png)

If you set the execution unit as end and then perform the step forward/backward operation, the path of the robot will change according to the stop position. In other words, if the robot stops at a place other than at cornering and then executes the forward operation, the robot will recover the original cornering path, but if the robot executes the backward operation, the robot will move to the recorded step, and at this time, the robot will stop at the recorded step and then move immediately to the previous step. When the robot stops at cornering, the robot will maintain its previous cornering path both when moving forward and when moving backward.

![Playback Forward/Backward Path When End Setting is Performed](../../_assets/path-end-pback-fwd-bwd-en.png)

When the robot stops at cornering and then executes the forward operation, the robot will operate on the original cornering path. Here, if the robot executes the backward operation and then, without reaching the previous step completely, executes the forward operation again, the robot may not be able to create the original cornering path in some cases. In other words, if the distance of the step becomes shorter than the original distance, making it impossible to meet the existing accuracy condition, a smaller cornering path than the original one will be created.

![Example of the Robot Path Change During Step Forward/Backward Operation](../../_assets/path-step-bwd-then-fwd-en.png)


You can set the maximum speed for the step forward/backward operation and set whether to execute functions as well. After touching the `[run to]` button on the left side of the ${cont_model} teach pendant screen, set the speed value and function execution option in the setting window.



![](../../_assets/tp630/cond-set-step-fwd-bwd-spd_eng.png)

* `2: Step FWD/BWD maximum speed`: Same as the value set for the speed in manual operation
* `[3: Function execution during step FWD]`: You can select the function execution option.
  * Off: The function will not be executed for the step forward/backward operation. Regardless of the conditions of the external I/O, you can check only the robot path. Be careful as the interlock with the external system will not work.
  * On: You can execute all functions. Should be used after the external interlock is completed.
  * I On: You can execute only the input wait function. It should be used when it is necessary to check the safety through the external interlock.

## Precautions for Function Re-execution after Step Backward/Forward

When `[4: Re-execution of the function after step backward and forward]` in the condition settings is **enabled**, previously executed functions can be executed again when the robot returns in the forward direction after moving backward. Re-execution depends on **whether backward motion has reached the position of the step where the functions are recorded**.

{% hint style="warning" %}
**Caution: Omitted operations and repeated function execution**

Do not assume that welding or another process has resumed correctly merely because step forward operation or automatic operation has been restarted. Before resuming work, check the controller software version, function re-execution setting, backward travel position, and actual process state.

Re-executing functions can repeat actions such as incrementing a counter or starting external equipment. Check the effects of repeated execution. This setting **does not enable additional functions during backward motion**.
{% endhint %}

### Applicable Conditions

* The version numbers below refer to **Hi6 controller software**. The improved behavior applies to **V70.04-04 and later**, including V70.04-04.
* The descriptions below assume that **Re-execution of the function after step backward and forward** is **enabled**. **Behavior with this setting disabled is not affected by this change.**
* During manual forward operation, the **Off / On / I On** options for **Function execution during step FWD** also apply. Enabling re-execution does not override Off / I On to force execution of ordinary functions.
* **The same position criterion applies to restarting automatic operation and to step forward operation with the execution unit set to End.** The command-by-command and step-by-step stop rules for Cmd / Step apply separately.

### Differences between Software Versions

The following table compares this sequence: **stop while moving to S6 → move backward past S5 → stop before reaching S4 → resume forward operation**.

| Hi6 Software Version | Behavior on Returning to S5 |
| --- | --- |
| **V70.04-03 and earlier (before the change)** | Even after backward motion passes S5, retained execution history **may cause the S5 functions to be skipped**. Enabling re-execution alone does not guarantee that these functions will be executed again. |
| **V70.04-04 and later (after the change)** | **The S5 functions are executed again after the robot returns to S5**, before moving to S6. During manual forward operation, the function execution setting and execution-unit stop rules still apply. |

### Position Criterion in V70.04-04 and Later

Here, **S5 is the reference step position where the functions are recorded**. If the robot stops at an intermediate position, re-execution takes place after returning to the reference position, not immediately at the intermediate stop position.

| Backward Travel before Resuming Forward Operation | Re-execution of S5 Functions |
| --- | --- |
| Stop backward motion before reaching S5, then resume forward operation | The S5 functions are not executed again. |
| Reach S5, then resume forward operation | The functions are executed again at S5. |
| Move backward past S5 toward S4, then resume forward operation | The functions are executed again after returning to S5. |

### Example: Stop after Passing S5 but before Reaching S4

![Function re-execution example: stop while moving to S6, move backward past S5 but stop before S4, then resume forward operation](../../_assets/step-bwd-fwd-function-replay-example-en.png)

In the figure, **Before means V70.04-03 and earlier**, and **After means V70.04-04 and later**.

1. Execute forward from S3 to initialize the counter and execute the S4 and S5 functions once each. Then **stop while moving to S6**.
2. **Move backward past S5, but stop before reaching S4**.
3. **Restart automatic operation, or perform step forward operation with the execution unit set to End**, to return to S5. For a manual test of the counter values below, set function execution to **On**.

The program below illustrates the behavior only. Speed, position, and other move arguments are omitted.

```text
S3  move L, ...
    var cnt=0
S4  move L, ...
    cnt=cnt+1
    delay 3
S5  move L, ...
    cnt=cnt+1
    delay 3
S6  move L, ...
    delay 3
S7  move L, ...
    print cnt
    end
```

After the initial execution of S4 and S5, the counter is **2**. The following table shows the expected result after performing the backward/forward sequence above once.

| Case | Function Handling on Returning to S5 | Expected Output at S7 |
| --- | --- | --- |
| V70.04-03 and earlier, when the function-skipping behavior described above occurs | The S5 increment statement and delay 3 are not executed again. | **2** |
| V70.04-04 and later | The S5 increment statement and delay 3 are executed again. | **3** |

**The S4 functions are not executed again because backward motion did not reach S4.** Since S6 also contains delay 3, a delay alone does not prove that the S5 functions were executed again. Check both the execution position and the counter value.

For the setting description, refer to "[5.2 Information of Operation Conditions Setting](../../5-conditional-setting/2-op-cond-set-info.md)".
