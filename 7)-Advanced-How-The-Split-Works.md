# 🧠 Advanced: How The Split Works

---

<img alt="TIMELINE Demo" src="https://github.com/user-attachments/assets/b4946dda-2198-4c30-8484-9eaa95a2ef28" align="right" width="75%">

This page provides a technical summary for users interested in the internal logic of the **Auto CutSmart Addon**, including how jump cuts are detected and how the animation is restructured.

<br clear="right">

## 1. Detection Process: Frame-by-Frame Comparison

The core of the addon is detecting a difference between two adjacent frames (Frame N and Frame N+1) that exceeds your defined threshold.  

<img alt="Adjacent Frames" src="https://github.com/user-attachments/assets/16b34b58-42be-44e1-a2a0-99835f159410" align="right" width="85%">


✅ \= Adjacent Frames (Will be evaluated)  
<br>
❌= ***not*** Adjacent Frames (Skipped)

<br clear="right">
<br>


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

<img alt="TIMELINE Keyframes" src="https://github.com/user-attachments/assets/f214bb02-7e58-45dc-9717-c9a7b3937465" align="top">

### Timeline Markers

Special **Camera Switch Markers** are added to the timeline at the start of each segment, telling Blender to instantly switch the active view between Cam A and Cam B at the cut point.

<img alt="TIMELINE Markers" src="https://github.com/user-attachments/assets/fed3677d-62c2-456d-ba4c-7f59710d7ee0">

### Motion Blur Keyframes (Conditional)

<img alt="Motion Blur Position" src="https://github.com/user-attachments/assets/9c83c82e-a1c7-43e6-acdf-2d38b27410e1" align="right" width="50%">

If enabled in preferences, the addon inserts **three keyframes** into the scene's Motion Blur settings surrounding each jump frame.

> [!WARNING]
> If you are using **Blender version 4.1 or less**, this option will not work in the **Eevee** render engine because those versions do not support animating the **Motion Blur Position** value.

<br clear="right">
<br>

## 3\. The 10-Stage Internal System (Progress Bar)

The addon runs the entire operation in 10 internal stages. This staging system is crucial for stability and the progress bar.

### Why Stages Matter

Each stage processes data in smaller chunks (buffers) across **modal timer ticks**. This approach:

* Prevents Blender's interface from freezing.  
* Allows the operation to be cleanly **cancelled** via the `Esc` key.  
* Enables the **real-time progress bar**.

| Stage | Buffer Item | Description |
| :---- | :---- | :---- |
| Stage 0: Initialization | N/A | Collects scene context, active camera, and all animation paths (**F-curves**). |
| Stage 1: Clear Existing Data | Number of Special Camera Timeline Markers | Removes conflicting data from previous runs (old cameras, markers). |
| Stage 2: Duplicating Cameras | Number of Camera Children objects to duplicate | Creates the two identical copies of your original camera and copies any child objects. |
| Stage 3: Analyzing and Detect Jumps | Number of keyframes | Scans the animation to find the exact frames where a **jump cut** occurs, based on your thresholds. |
| Stage 4: Sample & Convert Keyframes | Number of F-curves | The original animation is copied to a temporary camera and baked to a keyframe on every frame. This ensures the split animation matches the original exactly. |
| Stage 5: Split and Assign Chunks | Number of F-curves | Cuts the baked animation at every jump cut and alternates assignment between Camera A and Camera B. |
| Stage 6: Modifying F-curves | Number of split segments | Adds **Constant keys** at the cut frames on the new cameras to force a sharp, motion-blur-free transition. |
| Stage 7: Add Timeline Markers | Number of split segments | Places the special **Camera Switch Markers** on the timeline. |
| Stage 8: Set Scene Motion Blur Keyframes (Conditional) | Number of split segments | *Conditionally* adds keyframes to the scene's **Motion Blur Position** settings (if enabled in preferences). |
| Stage 9: Cleanup and Restore | N/A | Removes the temporary camera, restores the scene context, converts keyframes to the final desired format, and updates the internal **learning data**. |

---

### Next page: → [Appendix: Developer & Debug](http://./7\)-Appendix-Developer-&-Debug)