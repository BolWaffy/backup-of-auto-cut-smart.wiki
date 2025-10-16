# ⚙️ Add-on Preferences: Global Settings and Performance

---

<img alt="Preferences-BLANK" src="https://github.com/user-attachments/assets/200aa424-95bb-4700-bc02-4197e54f3924" align="right" width="50%">

The Add-on Preferences control global behavior, performance tuning, and debug features.

**Menu Path**: `Edit` ▶ `Preferences` ▶ `Add-ons` ▶ `Auto CutSmart – Seamless JumpCuts`

The settings are divided into two main sections: **Misc. Options** and **Performance & Learning**.

<br clear="right">

---

# Misc Options Tab:
The MISC tab covers the add-on's core functionality, scene interaction, and progress bar learning options.


## 1. Miscellaneous Options

<img alt="Preferences-Misc BLANK" src="https://github.com/user-attachments/assets/7639a07d-776a-4757-b24c-287e1d2e4585" align="right" width="50%">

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

<br clear="right">

---

## 2. Performance and Learning (Stage Weights)

<img alt="Preferences-Misc STAGE WEIGHTS 2" src="https://github.com/user-attachments/assets/23a8dfd7-cbc6-4e46-a26c-b1cc07ac0757" align="right" width="50%">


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

<br clear="right">

---

## 3. Stage Buffering

<img alt="Preferences-Misc BUFFER" src="https://github.com/user-attachments/assets/0f16e515-a81c-414e-902f-eb0e225e192b" align="right" width="50%">


The addon processes animation data in small chunks (buffers) across several **modal timer ticks** to prevent Blender from freezing and to allow the operation to be cancelled. These settings control the size of those chunks. (See [The 10-Stage Internal System (Progress Bar)](./7\)-Advanced-How-The-Split-Works#3-the-10-stage-internal-system-progress-bar) for further information about _buffering_.)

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

<img alt="Preferences-Debug BLANK" src="https://github.com/user-attachments/assets/79a27d85-ae9b-48f5-a565-02f5b5e24913" align="right" width="50%">

### Enable Jump Detection Debug Output:
Enables logging for the jump detection process. Allows you to see the per-frame difference values. This makes it easier to find the best thresholds quickly and avoid trial and error.

### FATAL Error Reporting:
If enabled, when the addon encounters an unexpected and FATAL error, a window will pop-up asking you if you want to submit an report to the addons GitHub issue tracker. (See [Sending Diagnostic Reports](./8\)-Appendix-Developer-&-Debug#sending-diagnostic-reports) for more information on _Error Reporting_.)

<br clear="right">

## 2. Log Print Options

<img alt="Preferences-Debug REPRINT LOG" src="https://github.com/user-attachments/assets/b2c9220d-e903-4477-95d4-bb577a2adb68" align="right" width="50%">


### Log Print Method:  

Chooses where the _reprinted debug logs_ should be display.

* **Info Panel _(recommended)_:** Logs appear in Blender’s Info Editor.
* **Console:** Logs appear in the system’s console window.
> [!TIP]
> Info Panel is recommended for most users. The logs will appear in Blender’s Info Editor (found under Scripting interface).

### Reprint Stored Logs:
Reprints the logs stored from the start of the last ran _camera split_ operation.

---

### Next page: → [6) Practical Tips & Troubleshooting](./6\)-Practical-Tips-&-Troubleshooting)