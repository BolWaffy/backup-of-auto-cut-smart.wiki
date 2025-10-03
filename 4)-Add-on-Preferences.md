# ⚙️ Add-on Preferences: Global Settings and Performance

---

The Add-on Preferences control global behavior, performance tuning, and debug features.

**Menu Path**: `Edit` ▶ `Preferences` ▶ `Add-ons` ▶ `Auto CutSmart – Seamless JumpCuts`

The settings are divided into two main sections: **Misc. Options ** and **Performance & Learning**.

---
# Misc Options Tab:
The MISC tab covers the add-on's core functionality, scene interaction, and progress bar learning options.


## 1. Miscellaneous Options

These options control how the addon interacts with your scene and resulting animation data.

### Set Scene Motionblur Keyframes:

Inserts keyframes around detected jump frames to prevent harsh motion blur artifacts that occur when **other objects in the scene** snap to a new position.

> [!WARNING]
> This feature requires animating the Motion Blur Position value. It is only supported in **Blender 4.2+** for the Eevee engine, but works in Cycles on most versions.

### Keep Bake Frames:

Controls how the animation is stored on the new duplicate cameras.

* **Enabled:** Preserves keyframes on every frame, which allows for manual editing and enables the **F-Curve Decimation** tools (see section 3).
* **Disabled (Recommended):** Converts keyframes to **samples**. This significantly reduces file size and optimizes performance, but the keyframes can no longer be edited manually in the Graph Editor.

> [!TIP]
> It is highly recommended to **disable** this option for file size and performance optimization unless you specifically need to use the Decimation tools.

### Copy Child Hierarchy:

When enabled, the addon duplicates and re-parents any **child objects** (e.g., camera rigs, attachments, effects) attached to the original camera onto the two new duplicate cameras.

> [!NOTE]
> The duplicate process uses linked object data where possible, which helps keep the overall file size optimized.

---

## 2. Performance and Learning (Stage Weights)

The addon uses a profiler that learns from past operations to improve the accuracy of the progress bar. This data is stored locally.

### Keep Learning:

When enabled, the addon saves run data to a local file and recalculates internal coefficients. This improves the progress bar's estimation of how long each stage will take.

> [!NOTE]
> This feature requires several runs on different scene types to generate accurate estimates.

### Max Run History:

Sets a limit on how many past runs the profiler can store. A value of $0$ stores an unlimited number of runs.

### Use Default Progress Calculation Weights:

Forces the addon to ignore the learned coefficients and use the original, built-in weights for progress bar calculations.

### Reset Learning Data:

Deletes all locally stored learning data. This may be necessary if the profiler's estimates become inaccurate after a major Blender update or machine transfer.

> [!CAUTION]
> This action is **permanent**.

---

## 3. Stage Buffering

The addon processes animation data in small chunks (buffers) across several **modal timer ticks** to prevent Blender from freezing and to allow the operation to be cancelled. These settings control the size of those chunks. (See [How The Split Works](./6\)-Advanced-How-The-Split-Works) for further information about _buffering_.)

### Stage # Buffer:

Allows you to manually set the maximum number of items (frames, timeline markers, f-curves, segments, keyframes, etc.) processed per tick for each stage.

* **Minimum (0):** Disables buffering for that specific stage, running it all at once. Only use this for very small scenes or if you are deliberately debugging performance.
* **Smaller Values:** Reduces the chance of freezing but increases total run time.
* **Larger Values:** Increases run speed but carries a higher risk of Blender freezing or crashing on complex scenes.

> [!IMPORTANT]
> If you experience Blender freezing or crashing during the split, **reduce** these buffer values. Start with small, non-zero numbers like `1` or `10`.


---

# Debug Options Tab
The DEBUG tab contains settings for verbose logging, error management, and features useful for development and troubleshooting.


## 1. Debug Options

### Enable Jump Detection Debug Output:
Enables logging for the jump detection process. Allows you to see the per-frame difference values. This makes it easier to find the best thresholds quickly and avoid trial and error.

### FATAL Error Reporting:
If enabled, when the addon encounters an unexpected and FATAL error, a window will pop-up asking you if you want to submit an report to the addons GitHub issue tracker. (See [Appendix: Developer & Debug](./7\)-Appendix-Developer-&-Debug) for more information on _Error Reporting_.)

## 2. Log Print Options

### Log Print Method:  

Chooses where the _reprinted debug logs_ should be display.

* **Info Panel _(recommended)_:** Logs appear in Blender’s Info Editor.
* **Console:** Logs appear in the system’s console window.
> [!TIP]
> Info Panel is recommended for most users. The logs will appear in Blender’s Info Editor (found under Scripting interface).

### Reprint Stored Logs:
Reprints the logs stored from the start of the last ran _camera split_ operation.

---

### Next page: → [5) Practical Tips & Troubleshooting](./5\)-Practical-Tips-&-Troubleshooting)