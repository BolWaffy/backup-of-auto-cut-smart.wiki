# 🧠 Advanced: How The Split Works

---

This page provides a technical summary for users interested in the internal logic of the **Auto CutSmart Addon**, including how jump cuts are detected and how the animation is restructured.

## 1. Detection Process: Frame-by-Frame Comparison

The core of the addon is detecting a difference between two adjacent frames (Frame N and Frame N+1) that exceeds your defined threshold.

### Step-by-Step Overview

1.  **Gather F-Curves:** The addon collects all animation data (**F-Curves**) from the selected camera object and its data block (location, rotation, lens, sensor properties, etc.).
2.  **Evaluate Frames:** It scans through the animation from scene start to end. For each frame, it compares the camera's evaluated transformation values (position, rotation, etc.) with those of the **previous frame**.
3.  **Compute Difference:** It computes the difference for each property (Location, Rotation, Lens, etc.).

| Property | Comparison Method |
| :---- | :---- |
| `Location` | $3D$ vector distance between frames. |
| `Rotation` | Max difference across Euler axes (in degrees). |
| `Lens / Scale` | Absolute focal length or scale difference. |

4.  **Mark Jump Frames:** If **any** single property's difference exceeds its user-defined threshold, that frame is marked as a **jump cut**.

## 2. Splitting and Restructuring the Animation

Once all jump frames are found, the addon executes the seamless cut technique.

1.  **Duplicate Cameras:** The original camera is duplicated twice (**Cam A** and **Cam B**).
2.  **Split Segments:** The original animation is divided into segments based on the detected jump frames.
3.  **Assign Animation:** Segments are alternately assigned to the new cameras (e.g., Cam A gets segment 1, Cam B gets segment 2, Cam A gets segment 3, and so on).
4.  **Padding and Constant Keys:** The animation curves (**F-curves**) are modified right at the cut frames on the new cameras. This process causes an **instant stop** and switches to the first frame of the next segment, which is necessary for a **clean, motion-blur-free transition**.

### Timeline Markers

Special **Camera Switch Markers** are added to the timeline at the start of each segment, telling Blender to instantly switch the active view between Cam A and Cam B at the cut point.

### Motion Blur Keyframes (Conditional)

If enabled in preferences, the addon inserts **three keyframes** into the scene's Motion Blur settings surrounding each jump frame.

> [!WARNING]
> If you are using **Blender version 4.1 or less**, this option will not work in the **Eevee** render engine because those versions do not support animating the **Motion Blur Position** value.

## 3. The 10-Stage Internal System (Progress Bar)

The addon runs the entire operation in 10 internal stages. This staging system is crucial for stability and the progress bar.

### Why Stages Matter

Each stage processes data in smaller chunks (buffers) across **modal timer ticks**. This approach:
* Prevents Blender's interface from freezing.
* Allows the operation to be cleanly **cancelled** via the `Esc` key.
* Enables the **real-time progress bar**.

| Stage | Description |
| :---- | :---- |
| Stage 0: Initialization | Collects scene context, active camera, and all animation paths (**F-curves**). |
| Stage 1: Clear Existing Data | Removes conflicting data from previous runs (old cameras, markers). |
| Stage 2: Duplicating Cameras | Creates the two identical copies of your original camera and copies any child objects. |
| Stage 3: Analyzing and Detect Jumps | Scans the animation to find the exact frames where a **jump cut** occurs, based on your thresholds. |
| Stage 4: Sample & Convert Keyframes | The original animation is copied to a temporary camera and baked to a keyframe on every frame. This ensures the split animation matches the original exactly. |
| Stage 5: Split and Assign Chunks | Cuts the baked animation at every jump cut and alternates assignment between Camera A and Camera B. |
| Stage 6: Modifying F-curves | Adds **Constant keys** at the cut frames on the new cameras to force a sharp, motion-blur-free transition. |
| Stage 7: Add Timeline Markers | Places the special **Camera Switch Markers** on the timeline. |
| Stage 8: Set Scene Motion Blur Keyframes (Conditional) | *Conditionally* adds keyframes to the scene's **Motion Blur Position** settings (if enabled in preferences). |
| Stage 9: Cleanup and Restore | Removes the temporary camera, restores the scene context, converts keyframes to the final desired format, and updates the internal **learning data**. |

---

### Next page: → [Appendix: Developer & Debug](./7\)-Appendix-Developer-&-Debug)