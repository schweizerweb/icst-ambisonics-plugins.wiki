> See also in the online guide: [ICST Animator](https://ambisonics.ch/icst-ambisonics-plugins/11_animator/)

![Animator with Multi-Encoder](Animator_Open.webp)

## General

The Animator is a timeline in the **Multi-Encoder** (since version 4.0). It moves and transforms **source groups** automatically, in sync with the DAW transport. It does not work in the Mono-Encoder, because that has no groups; the Animator buttons are shown there, but have no function.

Each group gets its own timeline with two tracks:

* **Movement**: the group point moves along a path. All sources of the group move with it.
* **Action**: the sources are rotated around the group point, stretched or jittered. The group point itself stays in place.

Both tracks act at the same time. In every update step, the movement is applied first, then the action.

Playback follows the DAW transport: play starts the animation, pause/stop holds it, DAW loops are followed. The animation keeps running when the Animator window is closed.

> [!WARNING]
> The Animator is experimental. It is not guaranteed that animations remain loadable in future versions. The dialog-based animator of earlier versions was removed; its configurations stored in older projects are no longer read. Archive exported scenes together with the plugin version used.

## Opening the Animator

1. Set up groups and sources in the Multi-Encoder.
2. Click the **Animator** button (film reel) in the top right corner of the Encoder. The **Play** button next to it switches the Animator on/off without opening the window. Both buttons are highlighted while the Animator is active.
3. The Animator opens in a separate window. Its position is remembered.

<img src="Encoder_4.0.0_Animator_Buttons.png" height=40>

Timelines of groups that do not exist in the Encoder are hatched and marked *(No Source)*. They can be removed with **File → Remove Timeline**.

## User Interface

### Toolbar

![Animator toolbar](Animator_Toolbar.gif)

| Button | Function |
| ------ | -------- |
| Four arrows | Add Movement Clip |
| Lightning | Add Action Clip |
| Trash bin | Delete Selected Clips |
| Magnifier −/+ | Zoom Out / Zoom In |
| Frame | Reset Zoom |
| Arrow to line | Toggle Auto-follow (the view follows the playhead) |
| Play (right) | Animator on/off |

### Menus

| Menu | Items |
| ---- | ----- |
| File | Add Timeline (⌘N), Remove Timeline, Import, Export (single group or *All Groups*), Load Demo, Preferences |
| Edit | Undo/Redo (⌘Z / ⌘Y), Cut ⌘X, Copy ⌘C, Paste ⌘V, Duplicate ⌘D, Delete, Select All ⌘A, Deselect All (Esc) |
| View | Zoom In ⌘=, Zoom Out ⌘−, Reset Zoom, Auto-follow |
| Playback | Toggle on/off |

On Windows, use Ctrl instead of ⌘.

### Preferences

![Animator preferences](Animator_Preferences.png)

| Setting | Description |
| ------- | ----------- |
| Time Unit | *Seconds* (default) or *Milliseconds*. Applies to the ruler, status bar, tooltips and clip editors and is stored per plugin instance. In seconds mode, up to three decimals (1 ms) are possible. |
| Automation Control | Defines who controls the groups when both the Animator and DAW automation are active (see [Animator and DAW automation](#animator-and-daw-automation)). |

### Status bar

The status bar at the bottom shows whether the timelines are valid. Overlapping clips on the same track are marked red and listed in the status bar.

## Quick Start: Move a Group to a Position

1. Leave the Animator **off** while configuring clips.
2. Select the group track, set the playhead to the start time, click **Add Movement Clip**.
3. Move the group in the Encoder radar to the desired **target position**.
4. **Double-click** the clip to open *Edit Movement Clip*.
5. Click the **Apply** button below the target fields. It shows the current group position and takes it over as target. Alternatively, drag the points in the live preview.
6. Confirm with **Apply** (bottom right).
7. Move the group back to the start position in the radar, switch the Animator **on** and start DAW playback.

> [!WARNING]
> While the Animator is on, groups cannot be positioned by hand in the radar. Switch it off before manual positioning.

## Movement Clips

Each clip has a name, start, duration, end and color, plus **Muted**, **Palindrome**, **Repetitions** and **Speed curve** (see [Timing](#timing)). The minimum duration is 10 ms; such a short clip acts like a jump. The duration defines the speed: short clip = fast movement.

If the editor is closed with unsaved changes, it asks: *Save & Close*, *Discard* or *Keep Editing*.

### Movement types

![Movement types](Animator_Movement_Types.png)

| Type | Path |
| ---- | ---- |
| MoveTo (Cartesian) | Straight line from start to target in X/Y/Z |
| MoveTo (Polar) | Arc in A/E/D, always takes the shortest way across ±180° |
| Circle | Circle around a center; *Rotations* can be negative or fractional |
| Spiral | Circle with radius change per rotation |
| Spline | Smooth curve through waypoints (*Tension*), optionally closed |
| Polygon | Straight segments between waypoints, optionally closed |
| Lissajous | Frequency X/Y and phase, optionally closed |
| Rose | Rose curve with number of petals and phase |
| Helix | Spiral with height rise |
| Random Walk | Noise-based wandering, reproducible by *Seed* |

Notes:

* **Rotations** (Circle, Spiral, Helix) is the number of turns within the clip duration (1.2 = one turn plus 72°). A negative value reverses the direction. For Random Walk, the field is called *Wander cycles*.
* **Radius change / rotation** (Spiral, Helix) changes the path radius per turn; 0.0 gives a circle.
* **Height rise** (Helix) is the total vertical travel over the clip.
* A rotation of the group **around the listener** is not an action, but a **Circle movement with center 0/0/0**.

### Start, target and center position

![Movement clip in AED display](Animator_Movement_Clip_AED.png)

For start, target and center there is one set of fields each, with an **Apply** button below that shows and takes over the current group position. For Circle, Spiral, Lissajous, Rose, Helix and Random Walk, the target fields define the center.

| Option | Description |
| ------ | ----------- |
| Use Defined Start Position | The clip starts from the defined start position instead of the current group position |
| Show Polar Coordinates (AED) | Shows all position fields as azimuth/elevation/distance instead of X/Y/Z. Switched on automatically for MoveTo (Polar). |
| Real-world scale | The preview circle becomes the scene boundary (the Distance Scaler, if finite, otherwise the current zoom of the main radar). Without this option, the preview zooms to the extent of the clip. |

Both clip editors show a looping **live preview** (top and front view), calculated with the same math as the playback. Start, target and center points can be dragged in the preview.

### Spline and Polygon waypoints

* Enter X/Y/Z per row in the table, add or remove rows with **Add / Remove**
* Drag waypoints in the preview
* ⌘/Ctrl-click in the preview appends a waypoint
* Double-click on the path inserts a waypoint, double-click on a waypoint removes it
* **Break** on a waypoint starts a new, separate sub-path; the group jumps there

**Closed path** connects the last waypoint of each sub-path with the first. **Tension** (Spline): 0 = roundest, 1 = straight lines.

### Transition between two movement clips

If two movement clips follow each other and **Use Defined Start Position** is active in clip 2, the group jumps to the start position of clip 2. For a seamless transition, set the start position of clip 2 to the target position of clip 1, or switch *Use Defined Start Position* off in clip 2.

## Timing

All clips (movement and action) have the same timing options:

![Speed curve](Animator_Speed_Curve.png)

| Option | Description |
| ------ | ----------- |
| Speed curve | Bézier editor for the progress over the clip duration. The dashed diagonal is constant speed. Presets: Linear, Ease In, Ease Out, Ease In-Out, Slow Start, Slow End; custom shapes with the two handles. |
| Repetitions | The movement runs n times, compressed into the clip duration. Independent of *Rotations*. |
| Palindrome | Each repetition runs forward, then backward. Open paths (MoveTo, Spline, Polygon, Random Walk) need Palindrome to be repeated at all; the checkbox is then always on. Closed paths don't need it. |
| Per repetition / Per direction | For Repetitions > 1 or Palindrome. *Per repetition*: each cycle follows the curve. *Per direction*: forward and backward way each follow the curve. |

The (i) buttons in the dialogs explain each option.

## Action Clips

An action clip is created on the action track with **Add Action Clip** and edited with a **double-click**. A clip can contain **several actions**, stacked with **Add**.

| Type | Effect |
| ---- | ------ |
| Rotation X / Y / Z | The sources rotate around the respective axis through the group point |
| Stretch | The extent of the group around its center changes |
| Jitter | Random wobble of the sources around the group point (*Intensity* = amplitude, *Speed* = cycles per second) |

The group point always stays in place.

| Timing Type | Meaning |
| ----------- | ------- |
| Absolute Target | Rotation/stretch to the given value |
| Relative During Clip | The value is the total change over the clip duration (e.g. 90° over 4 s) |
| Constant Per Second | The value is a constant rate (e.g. 30°/s); negative values reverse the direction |

**Use Start Value** defines a start angle or start factor. For rotations, the start angle is absolute and applies to the whole clip: the group jumps to it at the clip start. If it is set on one axis, all axes of this clip become absolute. Jitter has neither timing type nor start value.

> [!WARNING]
> Always enable **Use Start Value** for rotation and stretch. Without a start value, the action builds on the current state of the group: the value accumulates with every DAW loop, after stop/play and after pause/resume, and the end position drifts. A clip with start value shows an orange corner marker in the timeline.

Jitter is smoothed noise: the actual maximum offset is about half of the displayed intensity.

### Combining movements and actions

Movement and action clips may act on the same group at the same time, for example:

* **Circle around the origin + Rotation Z**: the group circles around the listener, the sources rotate around the group point.
* **MoveTo + Stretch**: the group moves to the target while expanding or contracting.
* **Spline/Lissajous + Jitter**: controlled path with organic texture.

## Animator and DAW Automation

The group positions are normal host parameters; the Animator writes them like any other control. **Preferences → Automation Control** defines who controls the groups:

| Mode | Description |
| ---- | ----------- |
| Animator wins while switched on | The Animator owns its groups as long as it is enabled |
| Animator wins across its clips (per layer) | From the first to the last clip, movement and action layers handed over separately |
| Animator wins across its clips (combined) | As above, both layers handed over together (default) |
| Animator wins during clips only | DAW automation has every gap between clips |

Only properties that the timeline actually drives with clips are taken over. The Animator itself has no automatable on/off parameter.

## Timeline, Clips and Scenes

### Editing clips

* **Click** selects a clip; repeated clicks at the same position step through overlapping clips.
* **Double-click** opens the clip editor.
* **Drag** moves a clip, dragging the edges shortens or extends it. Clip edges snap to other clips on the same track.
* Overlapping clips on one track are marked **red**.
* Multiple selection with a rectangle (⌘-drag on empty space). Cut/Copy/Paste/Duplicate also work between groups.
* **Undo/Redo** for all clip changes, import, Load Demo and Add/Remove Timeline. The undo history is cleared when the window is closed.

### Muting clips

![Muted clip](Animator_Muted_Clip.webp)

**M** mutes or unmutes the selected clips; alternatively use the **Muted** checkbox in the clip editor. A muted clip keeps its data but is skipped during playback.

### Load Demo

**File → Load Demo** replaces all timelines (after confirmation) with four example scenes.

### Saving

All timelines are saved **automatically in the plugin state**; saving the DAW project is enough. Scene files are an additional backup and the way to exchange animations between projects.

### Export and import of scenes

**File → Export** offers one entry per group and **All Groups**: all timelines in one XML file, including the Distance Scaler of the project.

**File → Import** opens a file chooser, then the import dialog with one row per group in the file:

| Action | Effect |
| ------ | ------ |
| Ignore | The group is not imported |
| Replace → Group N | The timeline of the target group is replaced (original timing) |
| Replace → New Group | Added as new timeline, timing preserved |
| Insert at Cursor → Group N | Clips are inserted and shifted so that the earliest clip starts at the cursor |
| Insert at Cursor → New Group | New timeline, clips shifted to the cursor |

*Insert at Cursor* is only available if a cursor is set. If the scene was exported with a different Distance Scaler, a dialog asks: **Rescale** (positions, waypoints, radius change and height rise are converted) or **Keep Original**. Rotation and stretch are unitless and never rescaled.

Scenes can also be created outside the DAW with the [Animator Choreographer](https://github.com/joambi/animator-choreographer/releases).

## Limitations

* Not tempo-synced (clip times in seconds/milliseconds, not bars), not sample-accurate (updated per audio block)
* Animator values do not appear as DAW automation; on/off is no host parameter
* Group names from the Encoder are not used (generic names "Group N")
* Changes to clips during playback may only take effect at the next play start
* A **Circle** whose start point is above or below the center is flattened into the horizontal plane
* No manual positioning in the radar while the Animator is on

## Troubleshooting

| Problem | Solution |
| ------- | -------- |
| Animator does nothing / does not open | Use the Multi-Encoder; the Animator does not work in the Mono-Encoder |
| Clip shows no movement | Animator on? DAW playing? Start ≠ target? Clip muted? |
| Action has no effect | At least one action in the clip? Timing type and value set? |
| Group jumps at clip 2 | Set start of clip 2 = target of clip 1, or switch *Use Defined Start Position* off |
| Repetition jumps back | Enable **Palindrome** for open paths |
| Loop does not repeat identically | Set **Use Start Value** (orange corner marker) |
| Animator is on, but a group does not move | Check X/Y/Z automation of the group and the *Automation Control* mode |
| Polar movement takes an unexpected way | Use MoveTo (Cartesian) for a straight line; Polar always takes the shortest arc |

## Recommended Workflow

1. Set up groups and sources in the Encoder completely.
2. Open the Animator, leave it **off**, create clips.
3. Position the group in the radar → double-click the clip → **Apply** takes over the position; or drag points in the live preview.
4. Switch the Animator **on**, start DAW playback.
5. Test single clips, start actions with small values, then combine.
6. **File → Export → All Groups** and save the DAW project.
