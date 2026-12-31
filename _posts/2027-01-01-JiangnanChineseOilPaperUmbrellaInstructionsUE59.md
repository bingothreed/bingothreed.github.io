---
layout: post
title: UE5《Jiangnan》Chinese Oil-Paper Umbrella Instructions for UE 5.9
date: 2027-01-01 03:40:00 +0800
description: Assemble a Chinese oil-paper umbrella, save custom designs, key the 15 Control Rig channels, compare tassel motion and choose a level of detail for each shot.
categories: [Coding]
tags: [UE5, Jiangnan, ControlRig]
comments: true
math: false
image:
  path: /assets/img/photos/Jiangnan_Wedding.jpg
  alt: A red and gold wedding umbrella lit by lanterns in the Seven Films sequence
---

## 1. Introduction

**Jiangnan** is a set of customizable Chinese oil-paper umbrellas for Unreal Engine 5.9. One Blueprint, `BP_SevenSeries`, builds the umbrella around the grip. Start with a finished design, change the fittings by name and animate the opening at the speed of your shot.

[Watch the full demo on YouTube](https://youtu.be/cUtIBWb8ejA) for a tour of all seven collections, Blueprint assembly, Control Rig animation, tassel physics and LOD switching.

{% include embed/youtube.html id='cUtIBWb8ejA' %}

| Jiangnan · Willow | Dream · Wisteria | Night · Phoenix |
| :---: | :---: | :---: |
| ![Willow branches on a pale canopy](/assets/img/photos/Jiangnan_Jiangnan.jpg) | ![Backlit wisteria and flower petals](/assets/img/photos/Jiangnan_Dream.jpg) | ![A gold phoenix on black paper](/assets/img/photos/Jiangnan_Night.jpg) |

> This guide uses the **seven-exhibit** version. Look for **10 Rendering → LOD Mode** on a placed `BP_SevenSeries`. If your gallery ends at 06, use the mesh editor to inspect the four LODs. The whole-umbrella selector, the instructions beside exhibit 01 and the side-by-side comparison at 03 are additions to the seven-exhibit version.
{: .prompt-info }

**For a still**, follow Sections 2 and 3. **For a character shot**, set the grip first, then follow the three-key example in Section 5. **For a row of background umbrellas**, use the locks in Section 4, randomize the wind phase and choose **Auto** in Section 7.

## 2. Usage

### 2.1 Add Jiangnan to a project

**Open the example project.** If you have the project ZIP, extract it and open `Jiangnan.uproject` in UE 5.9 and let the shaders finish compiling. If you added the content to an existing project through Fab, start in `Content/Jiangnan` in the Content Browser. All paths below are relative to this folder.

**Migrate the umbrella.** In the source project, right-click `ChineseOilPaperUmbrella` and choose **Migrate**. Keep its dependencies and select the destination project's **Content** folder. To include both example maps, migrate the parent `Jiangnan` folder instead. Keep the original folder names.

| Folder | What you will use |
| --- | --- |
| `ChineseOilPaperUmbrella/Blueprints` | `BP_SevenSeries`, the collection and style types, and the dropdown lists in `Types` |
| `ChineseOilPaperUmbrella/Presets` | Seven collections, a rain-worn variation and any new presets you save |
| `ChineseOilPaperUmbrella/ControlRigs` | `CR_Parasol`, the rig on the actor's `Board` component |
| `ChineseOilPaperUmbrella/Editor` | The optional designer and the paused-preview utility |
| `ChineseOilPaperUmbrella/Meshes` | Static fittings, skeletal frames, edging, lacing and tassels. The main skeleton is `Skeletal/Skeletons/SK_Umbrella_Skeleton` |
| `ChineseOilPaperUmbrella/Materials` and `Textures` | Paper, wood, trim and their source textures |
| `Demo` | Maps, exhibit Blueprints, Sequences, render presets, scenery materials and meshes. You can use the umbrella without this folder |

Enable **Control Rig**. Keep `EUB_ParasolPreview` with the core content and reopen the editor after migration. It keeps paused poses in sync while Sequencer generates camera thumbnails. The designer uses **Editor Utility Widgets**. Enable **Movie Render Queue** to use the render presets. No custom engine plugin is required.

The sample project uses Substrate, Lumen and virtual shadow maps. When migrating into a project with different lighting or rendering settings, compare the paper under your shot lighting before adjusting the materials.

### 2.2 Make your first umbrella

**Step 1. Place the actor.** Drag `ChineseOilPaperUmbrella/Blueprints/BP_SevenSeries` into your level. Leave the actor scale at `1, 1, 1`. Select the actor and open **Details**. The screenshots show the relevant sections of that panel.

![Start Here and Parts on a new BP SevenSeries actor](/assets/img/photos/Jiangnan_Basics.png)
_A new umbrella starts with the Willow collection, 28 ribs and a tassel on every other rib._

**Step 2. Apply a design.** In **00 Start Here**, set **Collection** to `DA_03_Dream` and click **Apply Collection**. The paper should change to wisteria and **Rib Set** to **24 Ribs**. The button copies the preset into the actor. You can now change individual parts.

**Step 3. Check the silhouette.** Click **Fold**, **Half Open** and **Open**. These set **Open Amount** to `0`, `0.5` and `1`. Drag the value to check any point in between. These buttons switch off **Use Board** and preview a pose without adding keys.

**Step 4. Compare two looks.** Click **Store Look**. Change **Handgrip** to **Lacquer**, **Edging** to **Pearl Garland** and **Fringe Density** to **No Fringe**. Click **Recall Look** to return to the saved design. Save the level to keep the snapshot.

> **Apply Collection** replaces parts, paper, tints, finish and assembly scale, even for locked parts. It returns the design to manual editing and the tassels to Procedural. Store a look before reapplying a preset.
{: .prompt-warning }

### 2.3 Explore the two maps

Open `Demo/Maps/L_Components` to compare the individual pieces. Small fittings are enlarged for inspection. Look under **07** for the five lacing styles, **08** for the three frames seen from below and **09** for the same artwork in four finishes.

![Nine groups of paper, fittings, lacing, frames and material samples in L Components](/assets/img/photos/Jiangnan_Components.jpg)
_Use this map to choose parts. Check their final size on the assembled actor._

Open `Demo/Maps/L_Collections` for the assembled umbrellas. To examine one, stop playback, expand **01 Gallery** in the World Outliner, select an umbrella and press **F**. To watch the Blueprint examples, press **Play** and click inside the game viewport.

![The seven illuminated Blueprint exhibits in L Collections](/assets/img/photos/Jiangnan_Gallery.jpg)
_The gallery runs in Play without a Level Sequence. Use Simulate to move the editor camera freely._

| Top-row key | What to watch |
| --- | --- |
| **0** | Return to the gallery overview |
| **1** | **Open & Close** folds the paper, edging and lacing together. The panel on the left gives the keying exercise in Section 5 |
| **2** | **Spin & Tilt** rotates the umbrella around the grip |
| **3** | **Tassel Motion** compares Procedural on the left with Physics on the right, using matching umbrellas |
| **4** | **Paper Finish** varies Wetness, Patina, Ink Fade and Edge Wear |
| **5** | **Mix Parts** runs Next Design every 3.25 seconds with the paper and rib count locked |
| **6** | **Seven Styles** applies the seven collections in turn, every 3.25 seconds |
| **7** | **Level of Detail** restarts the LOD comparison. Release **←** or **→** to step through the four forced levels and Auto |
| **Space** | Pause or resume the camera tour. A number key selects a view and suspends the tour |

The camera spends about 6.5 seconds at each of the first six exhibits and 18 seconds at the last. Pausing the tour leaves the demonstrations running.

To see how the examples work, expand **04 Blueprint Gallery** in the Outliner. In `Demo/Blueprints`, `BP_UmbrellaExhibit` inherits from `BP_SevenSeries` and uses **Station** to choose the demonstration. `BP_ExhibitCamera` handles the camera and keys. Use the parent `BP_SevenSeries` in your own level so the exhibit logic cannot change your design.

## 3. Build a design

### 3.1 Choose a collection

The designer buttons use short names. The table matches each button to the preset you can select in Details. The last column counts rim tassels and excludes the pendant below the grip.

| Collection | Designer button | Paper | Ribs | Tassels |
| --- | --- | --- | ---: | ---: |
| `DA_01_Jiangnan` | Willow | Willow Oil | 28 | 14 |
| `DA_02_Court` | Court | Peony Silk | 36 | 18 |
| `DA_03_Dream` | Dream | Wisteria Light | 24 | 12 |
| `DA_04_Scholar` | Mist | Mist Oil | 28 | 0 |
| `DA_05_Market` | Indigo | Indigo Aged | 24 | 0 |
| `DA_06_Wedding` | Wedding | Wedding Silk | 36 | 36 |
| `DA_07_Night` | Phoenix | Phoenix Oil | 28 | 0 |
| `DA_RainPatina` | Use the Collection field | Wisteria Light | 24 | 12 |

| Court · Peony | Scholar · Mist | Market · Indigo |
| :---: | :---: | :---: |
| ![Red peonies and a decorative rim](/assets/img/photos/Jiangnan_Court.jpg) | ![An ink landscape on the Scholar umbrella](/assets/img/photos/Jiangnan_Scholar.jpg) | ![The rib pattern beneath the Market canopy](/assets/img/photos/Jiangnan_Market.jpg) |

### 3.2 Change the parts

Keep **08 Base Styles → Variation** at `-1` for manual editing. In **01 Parts**, pick the frame before choosing accessories.

| Control | Choices and use |
| --- | --- |
| **Rib Set** | 28 Ribs, 24 Ribs, 36 Ribs. This also sets the spacing of the folds and rim attachments |
| **Finial** | Wood, Lotus, Pagoda, Dark Pearl, Gold Gourd, Ruby. This is the cap above the canopy |
| **Handgrip** | Bamboo, Fluted, Jade, Silk Wrap, Reed, Lacquer |
| **Edging** | Bare Edge, Brocade, Petal, Damask, Pearl Garland |
| **Show Weave** and **Weave Style** | Toggle the lacing under the canopy. Choose Plain, Diamond, Striped, Dense or Tri-Color (28 Ribs) |
| **Fringe Density** | No Fringe, Alternate Ribs or Every Rib. On 28 ribs these give 0, 14 or 28 attachment points |
| **Tassel Style** | Blossom, Short, Long, Pearls, Twin. Choose a density other than No Fringe to see them |
| **Show Pendant** and **Pendant Style** | Toggle the ornament under the grip. Choose Jade, Chinese Knot, Coin, Sachet, Gourd or Silk Tassel |
| **Span Scale** and **Height Scale** | Adjust width and height independently from `0.85` to `1.15`. **Reset Scale** returns both to `1` and leaves the actor Transform alone |

**Try the tri-color weave.** Enable **Show Weave** and choose **Tri-Color (28 Ribs)**. The actor selects the 28-rib frame. Switching to 24 or 36 ribs changes this weave to **Dense**. To preserve Tri-Color while randomizing, enable **Lock Weave**. New rolls draw from the other four weaves.

![Underside of a lit oil-paper umbrella showing the ribs and crossing threads](/assets/img/photos/Jiangnan_Lacing.jpg)
_Inspect the threads from below. For a moving example of Tri-Color, open LS_Umbrella._

### 3.3 Choose paper, finish and color

**Select artwork.** In **02 Paper and Finish**, pick a **Paper Override** from `Materials/Paper`. Each of the 20 paper looks comes in **Oil**, **Light**, **Silk** and **Aged**, for 80 instances. Amber and Rice share artwork. Light gives the impression of backlighting on an opaque surface.

To use **Base Pattern**, clear **Paper Override** with the asset field's **Clear** command. Choose **Plum Blossom**, **Bamboo Mist** or **Amber**. Selecting a new override takes priority again.

![Finish sliders and the ten tint fields in the Details panel](/assets/img/photos/Jiangnan_Color.png)
_Use the actor's finish and color controls to vary one umbrella without changing other instances._

**Recreate the rain-worn example.** Apply `DA_03_Dream`, store the look and set the four sliders below. Each runs from `0` to `1` and can be keyed on the actor in Sequencer. You can also select `DA_RainPatina` and click **Apply Collection** to load the finished example.

| Slider | Rain Patina | What changes |
| --- | ---: | --- |
| **Wetness** | 0.68 | The surface sheen. Droplets and falling rain require separate effects |
| **Patina** | 0.18 | The aged coloration of the paper |
| **Ink Fade** | 0.06 | The intensity of the printed artwork |
| **Edge Wear** | 0.22 | Wear around the canopy rim |

**Clear Finish** zeros all four sliders and keeps the current paper and colors. In **03 Colors**, use **Paper**, **Ribs**, **Finial**, **Handle**, **Edging**, **Weave**, **Fringe**, **Pendant**, **Metal** and **Jade** tints. Metal and jade have separate channels, so check those when a fitting contains multiple materials.

The tints multiply linear RGB. White preserves the original color. Pure black disables the multiplier, so use a small positive value for a very dark tint. **Reset Tints** restores all ten to white and leaves the finish intact.

### 3.4 Use your own artwork and materials

1. Duplicate a paper instance such as `MI_Willow_Oil` into your project. Keep `M_ArtisanPaper` as its parent so the actor can still pass in the finish, tint and deformation values.
2. Enable the **Artwork** override in your copy and assign your own texture. Select the new material in **Paper Override**. Check the orientation with the umbrella fully open, then fold it halfway to see which details fall on the creases.
3. Compare **Roughness**, **Backlight** and **Thickness** under the intended lighting. Tune **PulpRelief**, **FibreContrast**, **PleatLift** and **OilSheen** for the paper surface. **Craft → Rib shade** controls the shadow of the frame and starts at `0.49`. **MicroNormal** and **FibreMask** provide the fine surface detail.
4. For custom fittings, start from a matching instance in `Materials/Fittings` or `Materials/Frame`. On timber, inspect **Grain**, **MicroNormal** and **Roughness** along the shaft. On detail materials, use **Silk filament** and **Craft → Silk sheen** for thread highlights, **Stone cloud** for jade and **Metallic** for hardware. **Silk sheen** starts at `0.42`. Assign your copy to the corresponding slot on a duplicate mesh if the change should be local to a new part.

| Paper and edging | Pendant and silk |
| :---: | :---: |
| ![Plum artwork, folded paper edge and hanging pink tassels](/assets/img/photos/Jiangnan_Plum.jpg) | ![Jade bead and red pendant below the handgrip](/assets/img/photos/Jiangnan_Jade.jpg) |

The supplied artwork is intended for character shots. Several patterns use 616 × 616 source crops. Check the final camera framing before committing to an extreme close-up. For a shot that fills the screen with a small area of paper, use higher-resolution artwork of your own.

## 4. Randomize and save designs

### 4.1 Keep the parts you like

**04 Randomize** starts with **Design Seed** `42` and only **Lock Paper** enabled. **Next Design** increments the seed and rebuilds the unlocked groups. **Replay Seed** reuses the number in the field. For a repeatable result, keep the same locks, locked values, colors and finish.

![Design Seed, Replay Seed, Next Design and eight locks](/assets/img/photos/Jiangnan_Locks.png)
_The default lock keeps the paper while you try new frames and fittings._

**Change only the grip.** Enable **Lock Paper**, **Lock Ribs**, **Lock Finial**, **Lock Edging**, **Lock Weave**, **Lock Fringe** and **Lock Pendant**. Leave **Lock Handle** off. Press **Next Design** a few times. A roll can pick the same grip twice.

**Make a matching crowd.** Apply one collection, lock its paper and frame, then duplicate the actor. Give each copy a different seed and press **Replay Seed**. Use **06 Wind → Randomize Phase** on each copy to keep the tassels from moving in unison.

**Return to a known design.** **Store Look** replaces the one snapshot on that actor. It keeps parts, visibility, paper, tints, finish, scale, variation, seed and Silk Mode. **Recall Look** restores those values. Locks, animation keys, the current simulation and the LOD choice are separate. **08 Base Styles → Reset Design** returns to Willow, Procedural mode, the initial locks and seed 42.

### 4.2 Save a reusable preset in Umbrella Designer

All essential assembly controls are available in Details. Use `Editor/EUW_UmbrellaDesigner` when you want to browse by artwork or save a design for other actors.

1. Right-click `EUW_UmbrellaDesigner` in the Content Browser and choose **Run Editor Utility Widget**. Dock it beside the level viewport.
2. Select one `BP_SevenSeries` and click **Edit selected umbrella**. Check the target label. Repeat this step each time you switch actors. **New at origin** creates an umbrella at world zero.
3. Click a patterned series button, or choose a **Collection** under **Parts** and press **Apply collection**. Changes are visible immediately in the level viewport.
4. Use **Parts** for fittings, paper and scale, **Locks** for the eight groups, **Finish** for colors and wear, and **Motion** for pose, wind and tassel settings. **Replay seed** and **Next seed** use the actor's randomization controls. **Store look** and **Recall look** use its snapshot.
5. Enter a unique name such as `WisteriaJade_01` using letters, numbers and underscores. Click **Save new preset**. Look for `Presets/Custom/DA_WisteriaJade_01`. If the name already exists, choose a new one.
6. Select a second umbrella, choose the saved asset in **Collection** and click **Apply Collection**. Verify the result before saving the level.

![Umbrella Designer showing the collection buttons, named part selectors, tabs and Save new preset](/assets/img/photos/Jiangnan_Designer.png)
_This example keeps the Dream paper and changes the frame to 28 ribs for Tri-Color._

A new preset stores the design, finish, scale and three motion settings. Open the preset and clear **Apply Tassel Motion** if you want the receiving actor to keep its **Wind Influence**, **Physics Weight** and **Swing Limit** (`SwingDegrees`). The eight supplied presets leave this option off. Choose the Silk Mode on the target after applying the collection. Randomization settings and keyframes stay with the actor or shot.

**Fold**, **Half open**, **Open** and **Reset pose** switch off **Use Board**. Turn it back on before returning to rig animation. The top **Reset** button resets the design.

### 4.3 Drive the actor from another Blueprint

Keep a reference to the placed or spawned `BP_SevenSeries`. For a runtime opening, turn **Use Board** off, create a Timeline with a float curve from `0` to `1` and connect **Update** to **Set Open Amount → Refresh Pose** on that reference. Play the Timeline forward to open and reverse it to close. Change the key times or play rate to set the speed.

For a design change, set **Collection** and call **Apply Collection**. For a seeded variation, set the locks and **Design Seed**, then call **Replay Seed** (`RollDesign`) or **Next Design**. When changing several properties directly, call **Refresh Pose** once after the last edit. See `BP_UmbrellaExhibit` for examples of changing the opening, collections and fittings.

**Earlier base styles.** Under **08 Base Styles**, expand **Advanced**, select a `PDA_UmbrellaStyle` asset in **Style Preset** and use **Apply Style** for the earlier 28-rib workflow. **Variation** values `0–143` select combinations of the base paper, cap, grip, weave, pendant visibility and fringe density. Return to `-1` for individual choices. **Paper Override** still takes priority.

Older Blueprint calls `ShuffleAll`, `ShuffleCurated` and `ShuffleParts` choose from the base variations, a curated set of 12 variations and individual fittings respectively. They ignore locks. Use **Next Design** for lock-aware changes.

## 5. Animate the umbrella

### 5.1 Attach the grip to a hand

The actor pivots at the grip. Its local **+Z** axis runs up the shaft. Choose a hand socket on your character's skeletal mesh and attach the **whole umbrella actor** to that socket. In a Blueprint, use **Attach Actor To Component** with the character mesh as **Parent** and your socket as **Socket Name**. Snap location and rotation to the socket, keep the umbrella at unit scale and adjust the relative rotation to fit the palm.

In Sequencer, use an **Attach** track for a handoff, or key the actor's **Transform** for travel through the scene. Use **Grip Slide**, **Spin** and **Tilt** for movement relative to the hand. Check the fingers, shoulder and head with the umbrella both folded and open. The character, hand socket, IK and character animation come from your project.

### 5.2 Choose one source for the pose

| If you want to… | Use Board | Where to key |
| --- | --- | --- |
| Open a prop with one curve | Off | Add `BP_SevenSeries` to Sequencer. On the actor track, add **Open Amount** and key it from `0` to `1` |
| Direct the full performance | On | Add the actor's **Control Rig** track and key **Open** and the other controls on `CR_Parasol` |
| Place a static umbrella | Off | Use the pose buttons or edit the actor in Details. No Sequence is needed |

When **Use Board** is enabled, the rig owns the 15 corresponding pose inputs. Remove or mute competing actor curves for those inputs. Finish effects and the actor's world transform can still be animated independently.

### 5.3 Key an opening and a close in 49 frames

![The first Blueprint exhibit folding and reopening a wisteria umbrella beside the rig instructions](/assets/img/gifs/Jiangnan_Opening.gif)
_Exhibit 01 shows the motion. Stop Play before creating the keys below. You can choose a different opening speed for each shot._

**Step 1. Bind the actor.** Place a fresh `BP_SevenSeries`, enable **00 Start Here → Use Board** and save the level. Create a Level Sequence at **24 fps**. Set the start to `0` and the exclusive end to `49` so frame 48 is included. Drag the umbrella from the Outliner into Sequencer.

**Step 2. Add the existing rig.** On the umbrella actor's row, click **+ Track → Add Control Rig Track**. UE picks up the **Board** component. Expand `CR_Parasol` and select **Open**. Adding a second rig to the **Frame** mesh would give the frame two animation sources.

**Step 3. Set three keys.** Move the playhead to each frame below. Enter the value or drag the handle along the board's local **Z** axis. Click the diamond beside **Open** each time.

| Frame | Time | Open | Expected pose |
| ---: | ---: | ---: | --- |
| 0 | 0 s | 0 | Folded |
| 24 | 1 s | 1 | Fully open |
| 48 | 2 s | 0 | Folded again |

Scrub through frames 12 and 36. With the default interpolation in a fresh Sequence, both should read `0.5`. Move the middle key to frame 12 for a fast opening and a slower close. To hold the umbrella open, leave the key at 24 and add another key at 36 with **Open** still at `1`. Adjust the tangents to soften the stop.

> A fresh Board track works on its own. No event repeater or **Wind Time** track is required. Keep existing tracks when duplicating a supplied performance so its authored timing is preserved.
{: .prompt-info }

<details markdown="1">
<summary>Optional editor shortcut for adding the Board track</summary>

If you prefer scripting, save the following as `BindUmbrella.py`. Enable **Python Editor Script Plugin** and **Sequencer Scripting**. Open the new Sequence by itself and select exactly one unbound `BP_SevenSeries` with **Use Board** on. Run **Execute Python Script** and choose the file. This replaces dragging in the actor and adding the track in Steps 1 and 2. Add the three keys yourself, review and save.

```python
"""Optional UE editor shortcut for a new umbrella shot. Changes stay unsaved."""
import unreal as ue


def bind_jiangnan_umbrella():
    editor = ue.LevelSequenceEditorBlueprintLibrary
    seq = editor.get_current_level_sequence()
    selection = ue.get_editor_subsystem(ue.EditorActorSubsystem).get_selected_level_actors()
    if not seq or len(selection) != 1:
        raise RuntimeError("Open a Level Sequence and select one umbrella in the World Outliner.")
    actor = selection[0]
    if actor.get_class().get_name() != "BP_SevenSeries_C":
        raise RuntimeError("Choose BP_SevenSeries.")
    if editor.get_focused_level_sequence() != seq:
        raise RuntimeError("Open the shot by itself before binding.")
    if not actor.get_editor_property("UseBoard"):
        raise RuntimeError("Enable Use Board on the selected umbrella first.")
    subsystem = ue.get_editor_subsystem(ue.LevelSequenceEditorSubsystem)
    if any(actor in subsystem.get_bound_objects_for_binding(b) for b in seq.get_bindings()):
        raise RuntimeError("This actor already has a binding. Use a new umbrella or edit the existing tracks.")
    start, end = seq.get_playback_start(), seq.get_playback_end()
    if end <= start:
        raise RuntimeError("Set a non-empty playback range.")
    world = ue.get_editor_subsystem(ue.UnrealEditorSubsystem).get_editor_world()
    with ue.ScopedEditorTransaction("Bind Jiangnan umbrella controls"):
        binding = seq.add_possessable(actor)
        rigs = ue.ControlRigSequencerLibrary.find_or_create_control_rig_component_track(world, seq, binding)
        if not rigs:
            raise RuntimeError("No Board component found. Undo the binding and check the actor.")
        editor.refresh_current_level_sequence()
    ue.log("Bound the umbrella Control Rig component for " + actor.get_actor_label())


bind_jiangnan_umbrella()
```

</details>

### 5.4 Find all 15 controls

Read each row from left to right along the board's local **X** axis. The Details names below are also useful for finding the matching property when **Use Board** is off.

| Row | Rig | Details | Range and effect |
| --- | --- | --- | --- |
| Bottom | **Open** | Open Amount | `0–1` from folded to open. The rig calculates the 16 fold weights for the paper, edging and lacing |
| Bottom | **Slide** | Grip Slide (cm) | `−2.5–15`. At zero the pivot is at the handle center. Positive values move the canopy down toward the hand |
| Bottom | **Breeze** | Wind Strength | `0–1` base wind |
| Bottom | **Trim** | Fringe Length | `0.65–1` length multiplier. Try `0.85` to clear a shoulder |
| Bottom | **Lag** | Rim Lag (deg) | `±12°` of radial tilt. Add a brief offset while the ribs move and return it to zero |
| Middle | **Spin** | Spin (deg) | `±720°` around the shaft. Key `0 → 360 → 720` to retain two full turns |
| Middle | **TiltX** | Tilt X (deg) | `±70°` of roll at the grip |
| Middle | **TiltY** | Tilt Y (deg) | `±70°` of pitch at the grip |
| Middle | **Flex** | Paper Flex | `−1–1` to bend the paper between ribs |
| Middle | **Rebound** | Paper Rebound | `−1–1` for a hand-keyed overshoot. The combined Flex and Rebound value is clamped |
| Top | **Bearing** | Direction (deg) | `±360°` in world space. `0°` points along +X and `90°` along +Y |
| Top | **Gust** | Gust | `−1–1` to add a lull or a burst to the base wind |
| Top | **Swing** | Fringe Swing (deg) | `±20°` of direct rim tassel swing |
| Top | **Charm** | Pendant Swing (deg) | `±35°` of direct pendant swing below the grip |
| Top | **Secondary** | Secondary Motion | `0–1` scales procedural sway and paper flex. Direct swing offsets remain active |

**Try a soft stop.** For the opening at frame 24, key **Rebound** to `0` at frame 22, `0.18` at 25 and `0` at 30. Give **Lag** a small offset at 24 and settle it a few frames later. Watch the rim in profile. These are example keys you can retime.

![Manual pose, wind and procedural tassel settings in Details](/assets/img/photos/Jiangnan_Pose.png)
_With Use Board off, the corresponding controls appear under 00 Start Here, 05 Pose, 06 Wind and 07 Tassels._

**Reset Motion** switches to manual control, resets grip offset, spin, tilt, paper motion, wind strength and trim, and keeps the current opening. In **09 Rig Utilities**, **Read Board** copies the current 15 rig values into the actor and replaces the manual pose values. **Refresh Pose** reapplies the design and pose after external changes. Neither button records keys.

### 5.5 Recover rig controls from a baked animation

**Forward Solve** takes the rig controls to the frame and fold curves. **Backward Solve** lets you reconstruct editable controls from a compatible exported frame animation.

1. Work on a copy. Keep the original Sequence and export the frame animation with **Transforms**, **Morph Targets** and **Attribute Curves** enabled.
2. In a separate test Sequence, place the matching standalone `SK_Frame24`, `SK_Frame28` or `SK_Frame36` from `Meshes/Skeletal/Frames`. Add the exported animation to its skeletal mesh binding.
3. Right-click the skeletal mesh binding, choose **Bake To Control Rig** and select `CR_Parasol`. Leave **Reduce Keys** off on the first pass.
4. Compare the opening, full spins and secondary channels against the original before reducing keys. Keep the `JN_` and `OPU_Bake_` curves, including `OPU_BakeScale`, through the round trip.

Bone transforms alone lose information such as full turns and secondary settings. Keep the actor's attachment, world transform and any physics performance separately. For normal editing, stay on the assembled actor's Board track.

## 6. Wind and tassel motion

### 6.1 Direct the wind

Start with **Wind Strength** `0.35`, **Swing Limit** `9°` and **Secondary Motion** `1`. Use **Direction** to choose the heading, then animate **Gust**. **Swing Limit (deg)** ranges from `0` to `16` for procedural rim motion. The pendant uses a smaller arc.

| Control in 06 Wind | When to use it |
| --- | --- |
| **Wind Time (s)** = `-1` | Live wind, opening inertia and spin drag during playback |
| **Wind Time (s)** ≥ `0` | Direct the wind phase in seconds. At 24 fps, key `0` at frame 0 and `1` at frame 24 with linear interpolation for one second of wind. Hold a value to hold that phase |
| **Phase (deg)** | Offset the wind cycle on this instance. **Randomize Phase** picks a new offset without changing the design |

For a repeatable procedural shot, key the wind clock if you need exact phase control, then add **Lag**, **Swing** and **Charm** accents. A wind clock does not make a physical simulation repeatable when jumping between frames.

### 6.2 Compare Procedural and Physics

![The upper view shows two 28-rib umbrellas turning together. The lower close-ups show Procedural on the left and Physics on the right.](/assets/img/gifs/Jiangnan_Tassels.gif)
_The two umbrellas receive the same wind, tilt and spin. Watch the lower right as the handle reverses. The tassels keep moving briefly, then swing back and settle at slightly different times._

**Try exhibit 3.** Open `L_Collections`, press **Play**, click the viewport and press **3**. Each umbrella has 28 ribs, 14 Blossom tassels and a Jade pendant. The lower row in the GIF enlarges the same frames. [Jump to the comparison at 00:48 on YouTube](https://youtu.be/cUtIBWb8ejA?t=48).

**Procedural** works across all seven collections. The fringe follows the current opening as you play, reverse or scrub. Choose it when you need repeatable timing across takes. You can key the motion without an opening clip.

**Physics** responds to gravity, wind and movement in Play or Simulate. Small differences in mass and damping give each strand its own swing. To try it on a copy of your umbrella, follow these steps.

1. Click **Store Look**. Under **07 Tassels**, click **Set Up 28-Rib Physics**. This selects **28 Ribs**, **Alternate Ribs**, **Blossom**, a visible **Jade** pendant and **Physics**. The paper, tints and pose are preserved.
2. Start at unit actor scale with **Span Scale** and **Height Scale** both at `1`. Use **Alternate Ribs** for 14 tassels or **Every Rib** for 28. Keep **Blossom** and **Jade** for the simulated pieces.
3. **Test inertia without wind.** Open the umbrella fully. Set **Physics Weight** to `1`. Set both **Wind Influence** and **Wind Strength** to `0`. In Play or Simulate, move the actor sideways by 12 cm over about 9 frames at 24 fps, then hold it still. The tips should keep moving after the handle stops, then swing back. If you use **Set Actor Location**, leave **Teleport** off for the move.
4. **Tune the shot.** Restore **Wind Strength** to `0.35` and **Wind Influence** to `1` as a starting point. **Wind Influence** scales wind on the silk and jade. **Physics Weight** controls the simulation blend. Lower it to soften the response or set it to `0` to use the animated pose.

![Physics mode showing Physics Weight, Wind Influence and Reset Silk](/assets/img/photos/Jiangnan_Dynamic.png)
_The two simulation settings appear when Physics is selected. The red exhibit uses 28 ribs. The supplied Wedding preset keeps its original 36-rib design._

**Fast openings, timeline jumps and cuts.** The attachment points follow the live opening. As the rim closes, the Blueprint reduces the swing. A rapid change in opening or rotation can briefly reduce the simulation weight to clear residual motion. Once the fully open pose steadies, allow about a quarter of a second for full influence to return. Use **Reset Silk** after a teleport and play a short lead-in before recording. Reserve resets for discontinuities so the strands keep their momentum during normal movement.

**Clearance.** With decorative edging, the Blueprint adjusts the upper thread to give the flower room as the umbrella folds. The `RimThread` morph target works at all four LODs and needs no keys. Check the rim, hair and sleeves in the actual shot. Costume collision is up to your character setup. If the fringe catches, shorten **Fringe Length**, reduce wind or lower **Physics Weight**.

**Migration.** The actor creates `ABP_Tassels14` or `ABP_Tassels28` and `ABP_JadeDrop` as needed and releases them when no longer required. Keep their skeletons and physics assets with the meshes under `Meshes/Skeletal/Tassels`. Simulation depends on the time step. For frame-exact retiming, switch to **Procedural** and key the offsets.

## 7. Choose detail and render a shot

### 7.1 Select the level of detail

Select `BP_SevenSeries` and open **10 Rendering → LOD Mode**. New actors default to **Force LOD0**. The setting applies to the frame and fitted parts together. In a runtime Blueprint, set **LOD Mode** and then call **Refresh Pose**.

![Base Styles, Rig Utilities and the LOD Mode selector set to Force LOD0](/assets/img/photos/Jiangnan_Levels.png)
_Use the actor's Details panel for the whole umbrella. The mesh editor selector previews one mesh at a time._

| Mode | Suggested use |
| --- | --- |
| **Force LOD0** | A principal character carrying the umbrella or a shot that reveals the lacing |
| **Force LOD1** | A medium shot where you want consistent detail through a camera move |
| **Force LOD2** | A wider shot with several umbrellas |
| **Force LOD3** | Distant silhouettes. Check the simplified fringe, beads and lacing |
| **Auto** | A moving camera or a crowd. Each mesh chooses its own level from its screen size |

All 31 skeletal umbrella meshes and 23 static fittings have four LODs. The nine scenery meshes use LOD0 only. Main frame thresholds are approximately `0.36`, `0.135` and `0.055` in screen size. The lens, angle, scale and bounds of each part affect the switch.

**Check the change in context.** Press **7** in the gallery. The camera holds the same view for 2.75 seconds at each forced level, then pulls back and returns over 7 seconds in Auto. Release the left or right arrow to step manually. Press **7** to restart.

![Exhibit 07 showing 25393 triangles at LOD1 on the Jiangnan umbrella](/assets/img/photos/Jiangnan_LOD.jpg)
_The four fixed counts belong to the displayed Jiangnan build with 14 tassels. In Auto, the readout reports the frame's predicted LOD. Other parts can be at different levels._

### 7.2 Compare assembled triangle counts

These counts include the visible fittings and repeated fringe instances on each open preset, with every part at the same level. For example, `SK_Frame28` alone has 26,328 triangles at LOD0. The complete Jiangnan umbrella has 41,072.

| Collection | LOD0 | LOD1 | LOD2 | LOD3 |
| --- | ---: | ---: | ---: | ---: |
| Jiangnan | 41,072 | 25,393 | 14,148 | 4,097 |
| Court | 64,528 | 39,876 | 19,256 | 5,760 |
| Dream | 34,412 | 21,278 | 10,202 | 3,825 |
| Scholar | 29,360 | 18,180 | 8,756 | 3,270 |
| Market | 30,776 | 19,057 | 9,134 | 3,436 |
| Wedding | 65,656 | 40,526 | 19,452 | 5,454 |
| Night | 37,536 | 23,209 | 11,275 | 4,149 |

Changing the fittings changes these totals. For many umbrellas, profile the materials, Blueprint updates and tassel simulation separately. The set floor includes simple collision. Add any gameplay collision and interaction logic needed by your project.

### 7.3 Play the sample Sequences

Open **L_Collections**. Stop Play, open one asset from `Demo/Sequences`, lock the viewport to **Camera Cuts** and play from frame 0. All three Sequences run at **24 fps**. Duplicate the Sequence before changing its keys.

| Level Sequence | What to inspect | Frames | Render preset |
| --- | --- | ---: | --- |
| `LS_Umbrella` | Opening and closing with Tri-Color lacing | 240 · 10 s | `MRQ_Umbrella` |
| `LS_ArtDirection` | A performance using all 15 Board controls | 192 · 8 s | `MRQ_ArtDirection` |
| `LS_SevenFilms` | Seven portraits, each 72 frames long | 504 · 21 s | `MRQ_SevenFilms` |

To compare the designs, jump to the middle of each portrait in `LS_SevenFilms`. Frames **36**, **108**, **180**, **252**, **324**, **396** and **468** show Jiangnan, Court, Dream, Scholar, Market, Wedding and Night in that order.

### 7.4 Render with Movie Render Queue

1. Open **Movie Render Queue**, add the chosen Level Sequence and verify that the job uses `L_Collections` for the example shots.
2. Load its matching preset from `Demo/RenderPresets`. Set your output folder and check the camera cuts and frame range.
3. The supplied presets enable **Game Overrides → Use LODZero** for hero shots. To render **Auto** or a forced lower level, duplicate the preset, turn **Use LODZero** off in the copy and assign that copy to the job.
4. Render a short test that includes the first frame and a moving section. With simulated trim, include warm-up and inspect the first visible frame after each cut.

## 8. Troubleshooting

- **The Collection field changed but the umbrella looks the same.** Press **Apply Collection**. If a pose or design changes back during Play, stop the gallery and edit a `BP_SevenSeries` actor in your own level.
- **A dropdown resets or the base paper stays hidden.** Set **Variation** to `-1`. Clear **Paper Override** to see **Base Pattern**. Tri-Color always uses 28 ribs.
- **The designer is editing the previous umbrella.** Select the new actor, press **Edit selected umbrella** again and read the label above the collection buttons.
- **The rig moves but the umbrella stays still.** Re-enable **Use Board** after any pose shortcut. Check that the actor's Board owns the rig track. Remove competing **Open Amount** keys and check the playback range.
- **The preview differs when paused.** Check that `EUB_ParasolPreview` migrated with the core folder. Reopen the editor, open only the intended Sequence and scrub from frame 0. Use **Read Board** to inspect the pose or **Refresh Pose** after a scripted change.
- **The fringe barely moves.** Check **28 Ribs**, **Blossom**, **Jade** and **Silk Mode → Physics**. Choose **Alternate Ribs** or **Every Rib**. Run the wind-free test in Section 6.2. If the tips stop with the handle, check for a per-frame teleport or **Reset Silk** call. After a timeline jump, let playback continue before judging the swing.
- **A baked spin loses a full turn.** Check that the exported animation preserved its attribute curves and bake scale. Compare against the original continuous Spin keys before reducing keys.
- **The final render always uses the highest detail.** Check both the actor's **LOD Mode** and the job's **Use LODZero** override. Inspect a test frame from the render job.
