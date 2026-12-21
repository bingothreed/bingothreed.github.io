---
layout: post
title: UE5《Easy Procedural Walker》Plugin Instructions for UE 5.7, 5.8 and 5.9
date: 2026-12-21 01:20:00 +0800
description: Set up two-bone IK, group the legs of a creature, tune step length and body motion, and read live cadence in EPWSample.
categories: [Coding]
tags: [UE5, EasyProceduralWalker]
comments: true
math: false
image:
  path: ../assets/img/photos/EasyProceduralWalker_12.png
  alt: DinoDragon walking up a ramp in Unreal Engine
---

## 1. Introduction

[Easy Procedural Walker](https://www.fab.com/listings/4e884e50-c632-4b9f-9586-07612f6ca56f) drives all the legs of a creature with one Animation Blueprint node. Each leg uses a two-bone IK chain. You choose which feet move together, and the node uses the character's motion and the ground under each foot to place the next step.

> This guide covers the updated plugin for **UE 5.7, 5.8 and 5.9**. For UE 5.6 and earlier, or the original UE 5.7 release, follow the [original instructions]({% link _posts/2026-01-07-EasyProceduralWalkerInstructions.md %}). To identify the updated build, look for **Auto Adjust Step Length** under **EPW Step Settings**. The optional **EPWSample** project uses **UE 5.9**.
{: .prompt-info }

| Two legs · StackOBot | Four legs · Doggee | Six legs · Robot Scorpion |
| :---: | :---: | :---: |
| ![StackOBot alternating its feet](../assets/img/gifs/EasyProceduralWalker_StackOBot.gif) | ![Side view of Doggee walking on four legs](../assets/img/gifs/EasyProceduralWalker_Doggee.gif) | ![Robot Scorpion walking on six legs](../assets/img/gifs/EasyProceduralWalker_RobotScorpion.gif) |

**How to read the comparisons.** Each split-screen GIF shows two runs recorded in EPWSample on UE 5.9 with the same camera and movement speed. The labels identify the setting that changes. The editor screenshots show selected groups of properties, so you can find the matching controls by name.

## 2. Usage

Install the plugin for your engine version from **Epic Games Launcher → Unreal Engine → Library → Fab Library**. In your project, open **Edit → Plugins**, enable **Easy Procedural Walker** and restart the editor if prompted.

**Upgrading an existing Animation Blueprint?** Duplicate it before editing. Check the leg order, heel heights and manual timings on the copy. Turn **Use Run Cycle** off and test the fixed targets on level ground. Then turn it on with at least two timing groups, leaving **Auto Adjust Step Length** off. Tune the base step at walking speed before enabling automatic adjustment for sprinting. Section 3 explains how to choose the rate limit.

**Starting with a new character?** Follow the three modes below.

Create an **Animation Blueprint** for your skeleton. In the **AnimGraph**, connect **Mesh Space Ref Pose → Easy Procedural Walker → Component To Local → Output Pose**. Leave **Alpha** at `1.0` while setting up the legs.

![AnimGraph with the walker between Mesh Space Ref Pose and Component To Local](../assets/img/photos/EasyProceduralWalker_2.png)

### 2.1 Set Body

**Step 1. Choose the body and the first leg**

Select the node. In **Details**, set **Debug Mode** to **Set Body** and **Current Leg Index** to `0`. This index selects the leg you edit in the preview.

![Selecting Set Body and the current leg in the Details panel](../assets/img/gifs/1_setbody.gif)

Under **EPW Settings**, choose the pelvis or another common parent of the upper legs as **Body Bone**. Keep it outside the IK chains. If you want to preview an animation that moves the root, set **[Optional] Root Bone** to the bone that carries that motion.

![Choosing the root and body bones in EPW Settings](../assets/img/gifs/2_1_setbody.gif)
_The setup captures use the original editor layout. The updated node adds the ground and cadence settings covered below._

**Step 2. Set up one chain at a time**

Add an entry to **Legs**. For a chain such as `upperleg_l → lowerleg_l → foot_l`, use the following settings.

| Field | What to enter |
| --- | --- |
| **IKBone** | Choose `foot_l`. The node takes its parent as the knee and its grandparent as the upper leg. Selecting a toe shifts the whole chain down one joint. |
| **Effector Location** | Start with the foot's global reference position in the Skeletal Mesh editor. Match the foot to its resting position in the **Set Body** preview. |
| **Joint Target Location** | Start at the knee, then move the target farther in the direction the knee should bend. Keep it away from the straight line between the hip and foot. |

![Copying the global reference location of foot_l from the Skeletal Mesh editor](../assets/img/photos/EasyProceduralWalker_5.png)

Move the effector slightly upward to check the bend. To see the chain and the lines to the knee target, enable **Draw Debug Two Bone IK** under **Two Bone IK Settings**. Restore the effector, add the next leg and change **Current Leg Index** to match. Repeat for every leg, then compile.

![The foot effector at the ankle and the joint target in front of the knee](../assets/img/photos/EasyProceduralWalker_6.png)
_Check the gap between the knee and its target. Use your character's own bone positions for the two vectors._

> **Effector Location** helps you test the chain in **Set Body**. In play, the walker takes the initial foot positions from the incoming pose and traces for ground contacts. Start with a balanced standing pose. If the soles sink into the floor, adjust the heel heights below.
{: .prompt-tip }

**Step 3. Set the sole height and walking order**

In **EPW Step Settings**, enable **Set Default Heel Height** if the foot bone sits above the sole. Fill **Default Heel Height** in the same order as **Legs**. For an ankle 4 cm above the bottom of a shoe, enter `4` for that leg.

![StackOBot with no heel offset on the left and a 7.51 cm offset on the right](../assets/img/gifs/EasyProceduralWalker_HeelHeight.gif)
_StackOBot's foot bones sit 7.51 cm above the soles. With Max Body Drop at zero, the legs on the left cannot reach the floor and the feet slide. On the right, the matching heel offset restores foot contact._

With **Timings Offset** at `1`, each leg gets its own group. Enable **Set Timings Manually** to move several legs together. Enter one value in **Manual Timings** for each leg, keeping the array order shown here.

| Gait | Order in Legs | Manual Timings |
| --- | --- | --- |
| Biped | Left, right | `0, 1` |
| Diagonal trot | Front left, front right, rear left, rear right | `0, 1, 1, 0` |
| Alternating tripods | Front left, front right, middle left, middle right, rear left, rear right | `0, 1, 1, 0, 0, 1` |

![Two timing groups on a biped, a diagonal trot and alternating tripods](../assets/img/photos/EasyProceduralWalker_Timings.svg)
_Top view, facing up. Read each row from left to right, starting at the front. If your Legs array uses a different order, match each number to the corresponding foot._

All three examples have **two groups**. In the trot, the front left and rear right feet move together. The integer part picks the group. In **Use Run Cycle**, a timing of `1.25` shifts that leg a quarter of a group interval later than `1.0`. Start with whole numbers so you can see the pairs clearly.

![Four heel heights of 4 cm and manual timings of 0, 1, 1, 0 for a diagonal trot](../assets/img/photos/EasyProceduralWalker_LegOrder.png)
_UE 5.9 settings for the four-leg example. Expand both arrays and check each index against Legs. The 4 cm heel height is an example. Measure each foot on your own mesh._

![Doggee moving the two paws on each side together in a pace, then diagonal pairs in a trot, shown side by side](../assets/img/gifs/EasyProceduralWalker_LegGroups.gif)
_Follow the front left paw. In a pace (left), it moves with the rear left paw. In a trot (right), it moves with the rear right paw. Both examples have two groups and the same cadence._

### 2.2 AnimBP Preview

Set **Debug Mode** to **AnimBP preview**. To test without a level, play an animation that moves the chosen root bone forward. Connect the **Sequence Player** through **Local To Component** to the walker. Make sure the preview floor blocks the selected **Trace Channel**.

![Moving the root forward in a test sequence in the Animation editor](../assets/img/gifs/3_1_ABPMove.gif)
_The original preview demonstration moves only the root._

<details markdown="1">
<summary>Watch the preview sequence being connected in the AnimGraph (40 MB GIF)</summary>

![Connecting the test sequence to the walker and checking the feet in AnimBP preview](../assets/img/gifs/3_2_ABPMove.gif)

</details>

Start with **Use Run Cycle** enabled and two alternating groups. Try **Step Length** at `20` cm and **Step Height** at `5` cm, then scale them to your mesh. At a constant speed, shortening the step should make the legs cycle faster. Raise **Step Height** if the feet skim the floor during the swing.

**Tune one setting at a time.** Set the rhythm first, then adjust how high each foot lifts.

![Doggee walking at 58 cm/s with 5.8 cm steps on the left and 9.7 cm steps on the right](../assets/img/gifs/EasyProceduralWalker_StepLength.gif)
_Step Length. Follow a front paw. At 58 cm/s, changing the step from 5.8 to 9.7 cm reduces the requested group rate from 10 to about 6 Hz. Automatic adjustment is off on both sides._

![StackOBot swinging its feet at Step Height settings of 2 and 10 cm](../assets/img/gifs/EasyProceduralWalker_StepHeight.gif)
_Step Height. Watch the sole at the top of the swing. The feet lift higher on the right while the rhythm stays the same. Speed and leg reach can limit the actual lift._

> An in-place sequence with a stationary preview mesh provides no forward travel. If you have no root-motion test clip, go straight to **Game Play** and move the character in a level.
{: .prompt-tip }

### 2.3 Game Play

Change **Debug Mode** to **Game Play**. Replace the test sequence with **Mesh Space Ref Pose**, or feed your normal pose through **Local To Component**. Compile and save. On the character's **Mesh**, set **Animation Mode** to **Use Animation Blueprint** and assign the new **Anim Class**.

![Game Play mode with an input pose converted to component space](../assets/img/photos/EasyProceduralWalker_8.png)

Press **Play** and start on flat ground. Move forward, stop and turn. Check that the knees bend correctly and that each planted foot stays in place before testing steps and slopes.

## 3. Step length and cadence

### 3.1 How often does each leg step?

**Use Run Cycle** drives the gait by horizontal distance while the character is on the ground. It needs at least two timing groups. **Step Length** is the distance from one group's contact to the next. One leg must wait for all the groups to come around again.

For example, a character moving at **120 cm/s** with a **20 cm** step requests **6 group steps per second**. With two groups and no active limit, each leg completes **3 cycles per second**. The character travels 40 cm between contacts of the same foot. A six-legged creature using the two tripods above has the same per-leg rate.

![Six 20 cm steps in one second, alternating group 0 and group 1, with 40 cm between contacts of the same foot](../assets/img/photos/EasyProceduralWalker_Cadence.svg)
_Follow the green circles to track a single foot. Each group can contain one foot, a diagonal pair or a tripod._

- **Requested rate** = ground speed ÷ base step length.
- **Applied rate** = the group rate after any active limits.
- **Cycle per leg** = applied rate ÷ number of timing groups.

Turn **Use Run Cycle** off for fixed-target stepping. The walker then schedules steps toward individual ground targets. **Min Step Length** sets a minimum distance before a foot moves to a new target. **Hold Time** adds a pause in seconds after a foot lands. Both apply to fixed targets. **Stand Ratio** affects the support phase in both modes. Start with **Hold Time** and **Stand Ratio** at `0`.

![Fixed-target stepping on the left and distance-driven stepping on the right](../assets/img/gifs/EasyProceduralWalker_RunCycle.gif)
_Use Run Cycle. Watch when each heel leaves the ground. Both runs use a 17 cm step and a speed of 58 cm/s, with automatic adjustment off._

### 3.2 Dynamic step length

On a new node, **Use Run Cycle** is on and **Auto Adjust Step Length** is off. To keep the legs from cycling too quickly as the character accelerates, enable **Auto Adjust Step Length** and tune these settings.

![UE 5.9 step settings with Run Cycle and automatic adjustment enabled, an 11.5 cm step and a 6 Hz group limit](../assets/img/photos/EasyProceduralWalker_Dynamic.png)
_To reproduce the StackOBot test in section 5.2, use the values shown here. The table below lists the defaults for a new node._

| EPW Step Settings | Default | Effect |
| --- | --- | --- |
| **Max Step Frequency** | 12 Hz | Limits the group rate while automatic adjustment is on. For two groups and a target of 3 Hz per leg, enter `6`. |
| **Max Step Length** | 0 cm | Zero uses 88% of the shortest leg's reach. A smaller positive limit restricts extension. The effective step never shrinks below the base step. |
| **Limit Cadence To Frame Rate** | On | Limits the gait to 0.9 group steps per animation update, even with automatic adjustment off. Find it under **Advanced**. |

When the rate is limited, automatic adjustment tries to extend the step to **ground speed ÷ applied rate**. The **Step Length** input keeps its original value.

![StackOBot at 95 cm/s with dynamic step length off on the left and a 6 Hz group limit on the right](../assets/img/gifs/EasyProceduralWalker_DynamicSteps.gif)
_Auto Adjust Step Length. Both sides start at 11.5 cm. On the right, the step extends to 15.83 cm and each foot cycles at 3 Hz. Compare the readings in section 5.2._

If the step reaches its limit, the character keeps its movement speed. For example, **6 Hz × 15 cm** covers **90 cm/s**. At **95 cm/s**, the remaining **5 cm/s** appears as **Uncovered speed** in the sample. If the feet slide, allow a longer step within reach, raise the rate limit or reduce movement speed.

## 4. Body motion and ground contact

### 4.1 Walking bob and idle breathing

Choose a **Body Bone** above the legs. Under **EPW Settings**, enable **Move Breath** and set **body breath offset** to **Min** `-4.5` and **Max** `0` cm. Walk forward and watch the pelvis from the side. In Run Cycle mode the body rises and falls once per group step. Stop, then enable **Stand Breath** to see the idle motion.

![Move Breath and Stand Breath enabled with a shared offset from −4.5 to 0 cm](../assets/img/photos/EasyProceduralWalker_Body.png)
_Expand body breath offset to set both ends of the range. Keep Body Fit Slope off for the first test on flat ground._

> Both switches start off on a new node. They share the same offset range. If Min and Max are both zero, turning on either switch produces no visible motion. A negative minimum and a zero maximum keep the top of the motion at the original standing height.
{: .prompt-tip }

The next two recordings use a wider range of **−8 to 0 cm** so you can see the motion clearly. Watch the top of the head against the edge of the platform.

![Walking bob disabled and enabled on StackOBot at the same walking speed](../assets/img/gifs/EasyProceduralWalker_WalkingBob.gif)
_Move Breath. Both walkers move at 95 cm/s with a 4 Hz group limit. The head on the right rises and falls in time with the steps._

![Stationary StackOBot with Stand Breath off on the left and on on the right](../assets/img/gifs/EasyProceduralWalker_IdleBreath.gif)
_Stand Breath. Both characters have stopped. The one on the right completes a breathing cycle in two seconds._

### 4.2 Body tilt on slopes

Enable **Body Fit Slope** to tilt the body on ramps. **Max Body Drop** separately lets the pelvis move down to help a leg reach lower ground. Its default is `12` cm. Set it to `0` to isolate the effect of tilt or breathing.

![Robot Scorpion climbing the same ramp with Body Fit Slope off on the left and on on the right](../assets/img/gifs/EasyProceduralWalker_SlopeTilt.gif)
_Body Fit Slope. Watch the angle of the scorpion's back as it climbs. Foot placement stays active on both sides. Press T in the playground to repeat the comparison._

<details markdown="1">
<summary>Inspect the original still comparison with the sides reversed</summary>

![Original comparison with Body Fit Slope enabled on the left and disabled on the right](../assets/img/photos/EasyProceduralWalker_9.png)

</details>

### 4.3 Ground detection, jumps and moving platforms

![A 60 cm ray starting 30 cm above the foot bone, with a 4 cm heel offset above the floor](../assets/img/photos/EasyProceduralWalker_Trace.svg)
_On flat ground, increasing Leg Ray Offset alone raises both ends of the ray. To reach farther down a step, increase Leg Ray Length._

- In **EPW Trace**, enable **Show Line Ray** and test in **Play**. Green indicates a valid contact and red indicates a miss or rejected hit. Check that the floor blocks **Trace Channel**. **Leg Ray Offset** raises the starting point and **Leg Ray Length** sets the distance down from that point.
- Turn on **Show Predict Pos** to see the next candidate for each foot. **Show Sphere Hitter** draws fallback sweeps when a foot ray misses. Adjust **Sphere Cast Radius** if narrow edges are hard to detect.

![EPW Trace with all three debug switches enabled and the Visibility channel selected](../assets/img/photos/EasyProceduralWalker_TraceSettings.png)
_In this example, the floor needs to block Visibility. Open Advanced to check the channel used in your project._

![Green contact markers and trace lines following the feet of Robot Scorpion](../assets/img/gifs/EasyProceduralWalker_ContactDebug.gif)
_Open Debug visualization in the playground. Watch the predicted positions move as each foot swings. On a flat surface, every ray may hit, so the fallback spheres can stay hidden._

- In **EPW Ground**, **Max Ground Angle** rejects contacts steeper than the selected angle. Start with the default of `55` degrees. Keep **Use Character Movement** enabled for a Character. Other pawns use ground probes. Check **Ground Tolerance** and heel height if a pawn appears airborne on level ground.
- Jump and land. **Air Blend Time** releases leg IK on takeoff and **Landing Blend Time** brings it back on touchdown. **Ground Grace Time** bridges brief gaps in probe contact.
- Stand still on a moving platform. The walker compensates for the supporting component's motion, so riding the platform alone should leave **Ground speed** close to zero.

![EPW Ground showing the default slope, ground tolerance, takeoff and landing settings](../assets/img/photos/EasyProceduralWalker_Ground.png)
_Air Blend Time and Landing Blend Time are in seconds. Ground Tolerance and Teleport Distance are in centimeters._

![StackOBot taking off, jumping and regaining ground contact](../assets/img/gifs/EasyProceduralWalker_Jump.gif)
_Jump with Space. Follow the feet from takeoff through the first step after landing. This example uses the default blend times._

![StackOBot riding a rotating platform without walking](../assets/img/gifs/EasyProceduralWalker_Platform.gif)
_Press 0 for the turntable and release the movement keys. Watch the feet relative to the painted line as the platform turns._

## 5. Examples in EPWSample (UE 5.9)

### 5.1 Open the playground

1. Install the UE 5.9 plugin and download [EPWSample from GitHub](https://github.com/bingothreed/EPWSample). The sample uses C++ and requires a compatible toolchain.
2. Before opening the project, add Epic's free [Control Rig Samples Pack](https://www.fab.com/listings/2ce3fe44-9ee6-4fa7-99fc-b9424a402386) to **EPWSample**. Keep the original `Content/ControlRig/Characters` folder structure. The pack supplies the meshes and skeletons.
3. On Windows, right-click `EPWSample.uproject`, generate Visual Studio project files and build **EPWSample** in **Development Editor / Win64**. Open the project and press **Play** in `Lvl_EPW_Playground`.
4. Click in the viewport. Press **B**, then **7**. Hold **W** to walk DinoDragon up the ramp. Use **Q** or **E** for a side view and press **T** to compare slope tilt.

![DinoDragon in the updated playground with live cadence on the left and gait and body controls on the right](../assets/img/photos/EasyProceduralWalker_Controls.png)

> The panels above belong to the updated sample. The **Cadence** panel requires both the updated sample HUD and a plugin build with cadence data. If your copy has only the original controls, check both versions. You can configure the same gait directly in the Animation Blueprint on UE 5.7, 5.8 and 5.9.
{: .prompt-info }

### 5.2 Compare a fixed step length with a dynamic one

Press **1** for StackOBot and **5** for the flat starting area. Press **Y** to reset the character, then hold **W** without sprinting. Leave **Run cycle** on throughout this test.

The playground starts with **Dynamic step length** on and **Cadence limits → Max group rate** at **6 Hz**. Toggle **Dynamic step length** and compare the left panel at a steady speed.

![StackOBot at 95 cm/s with Dynamic step length off, an applied rate of 8.26 Hz and an effective step of 11.50 cm](../assets/img/photos/EasyProceduralWalker_DynamicOff.png)
_Off. The requested and applied rates match. Each leg cycles at 4.13 Hz._

![StackOBot at 95 cm/s with Dynamic step length on, showing Max group rate at 6 Hz and an effective step of 15.83 cm](../assets/img/photos/EasyProceduralWalker_DynamicOn.png)
_On. Expand Cadence limits on the right. RATE LIMIT on the left means the 6 Hz cap is active. The step has grown while the character stays at 95 cm/s. These two captures use a smaller Bob range than the current preset._

| StackOBot at 95 cm/s | Off | On |
| --- | ---: | ---: |
| Step length | 11.50 cm | 11.50 cm |
| Requested rate | 8.26 Hz | 8.26 Hz |
| Applied rate | 8.26 Hz | 6.00 Hz |
| Effective step | 11.50 cm | 15.83 cm |
| Cycle per leg | 4.13 Hz | 3.00 Hz |

These values assume two groups, enough leg reach and no frame rate limit. **Landings per leg (1 s)** counts actual swing-to-stance transitions with ground contact, averaged over the legs. Wait for the first full window. It can differ from **Cycle per leg** during acceleration or when a foot misses the ground.

### 5.3 Transfer your settings to an Animation Blueprint

Use **Walking bob** while moving and **Idle breathing** while stopped. Drag both handles of **Bob range** to change the shared range. StackOBot starts at `-4.5` to `0` cm. The playground keeps changes per character until play ends. Copy the values you like into your own node and save the Animation Blueprint.

![StackOBot from the side with Walking bob and Idle breathing on and Bob range set to −4.50 to 0.00 cm](../assets/img/photos/EasyProceduralWalker_BobRange.png)
_Press Y, then orbit with Q or E. Hold W and switch Walking bob off and on while watching the height of the head. Release W and repeat with Idle breathing._

| Playground control | Animation Blueprint setting |
| --- | --- |
| Run cycle / Dynamic step length | Use Run Cycle / Auto Adjust Step Length |
| Max group rate / Max step length | Max Step Frequency / Max Step Length |
| Frame rate guard | Limit Cadence To Frame Rate |
| Walking bob / Idle breathing | Move Breath / Stand Breath |
| Bob range / Tilt on slopes | body breath offset / Body Fit Slope |

To compare rigs, open `Content/EPWSample/Animation` and inspect the **AnimGraph** of any `ABP_EPW_*` asset.

| Keys | Action |
| --- | --- |
| `1` `2` `3` `4` `G` `B` | StackOBot, Doggee, Robot Scorpion, Mech, Dragon, DinoDragon |
| `5` `6` `7` `8` `9` `0` | Hub, stairs, slopes, drops, moving platform, turntable |
| `WASD` · `Shift` · `Space` | Move, sprint, jump |
| `[` / `]` · `T` · `Y` | Change step length, toggle slope tilt, reset the current gait |
| `V` · `R` · `J` | Toggle foot targets and logging, restart the station, show or hide the HUD |

## 6. Troubleshooting

- **The legs do not move.** Check **Game Play**, the character's **Anim Class** and the node's **Alpha**. Look for `Invalid chain` in the Output Log. Every end bone needs two parents at the active LOD. A single incomplete entry in **Legs** can prevent the entire node from evaluating.
- **All feet move together.** Check the order of **Legs** and **Manual Timings**. Values such as `0.0` and `0.5` still belong to one group. Try `0` and `1` first.
- **The body stays level.** Check that **Body Bone** is outside the leg chains, **Move Breath** is enabled and the two offset values differ. Test on flat ground with **Stand Breath** off.
- **A foot slides or falls short.** Check **Uncovered speed** and press **V** to inspect the target. A valid ground hit can still lie beyond the leg's reach. Check the stance, step length and body drop before enabling **Allow Stretching**.

For build instructions and missing character assets, see the [EPWSample setup guide](https://github.com/bingothreed/EPWSample#readme). When [reporting an issue](https://github.com/bingothreed/EPWSample/issues), include your engine version, the order of the legs and a screenshot of the node settings.
