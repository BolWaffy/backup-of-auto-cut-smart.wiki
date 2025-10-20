<img alt="TIMELINE Demo" src="https://github.com/user-attachments/assets/b4946dda-2198-4c30-8484-9eaa95a2ef28" align="right" width="75%">

This page provides a technical summary for users interested in the internal logic of the **Auto CutSmart Addon**, including how jump cuts are detected and how the animation is restructured.

<br clear="right">

# Detection Process: Frame-by-Frame Comparison

The core of the addon is detecting the difference between two adjacent frames (Frame N and Frame N+1) that exceeds your defined threshold.  

<img alt="Adjacent Frames" src="https://github.com/user-attachments/assets/16b34b58-42be-44e1-a2a0-99835f159410" align="right" width="85%">


✅ \= Adjacent Frames (Will be evaluated)  
<br>
❌= ***not*** Adjacent Frames (Skipped)

<br clear="right">

### Step-by-Step Overview

<ul>1.  <strong>Gather F-Curves:</strong>
<ul>Collects all animation data (<strong>F-Curves</strong>) from the selected camera object and its data block (location, rotation, lens, sensor properties, etc.).</ul></ul>
<ul>2.  <strong>Evaluate Frames:</strong>
<ul>Scans through the animation from scene start to end. Finds adjacent frames. For each frame, it compares the camera's evaluated transformation values (position, rotation, etc.) with those of the <strong>previous frame</strong>.</ul></ul>
<ul>3.  <strong>Compute Difference:</strong>
<ul>It computes the difference for each property (Location, Rotation, Lens, etc.).</ul></ul>

<ul><ul>

| Property | Comparison Method |
| :---- | :---- |
| `Location` | $3D$ vector distance between frames. |
| `Rotation` | Max difference across Euler axes. |
| `Lens / Scale` | Absolute focal length or scale difference. |

</ul></ul>

<ul>4.  <strong>Mark Jump Frames:</strong> 
<ul>If <strong>any</strong> single property's difference exceeds its user-defined threshold, that frame is marked as a <strong>jump cut</strong>.</ul></ul>

# Splitting and Restructuring the Animation

Once all jump frames are found, it will use the jump frames for the seamless cut technique.

### Step-by-Step Overview
<ul>1.  <strong>Duplicate Cameras:</strong>
<ul>The original camera is duplicated twice (<strong>Cam A</strong> and <strong>Cam B</strong>).</ul></ul>

<ul>2.  <strong>Split Segments:</strong> 
<ul>The original animation is divided into segments based on the detected jump frames.</ul></ul>

<ul>3.  <strong>Assign Animation:</strong>
<ul>Segments are alternately assigned to the new cameras (e.g., Cam A gets segment 1, Cam B gets segment 2, Cam A gets segment 3, and so on).</ul></ul>

<ul>4.  <strong>Padding and Constant Keys:</strong> 
<ul>The animation curves (<strong>F-curves</strong>) are modified right at the cut frames on the new cameras. This process causes an <strong>instant stop</strong> and switches to the first frame of the next segment, which is necessary for a <strong>clean, motion-blur-free transition</strong>.</ul></ul>

<img alt="TIMELINE Keyframes" src="https://github.com/user-attachments/assets/f214bb02-7e58-45dc-9717-c9a7b3937465" align="top">

# Timeline Markers

<ul>Special <strong>Camera Switch Markers</strong> are added to the timeline at the start of each segment, telling Blender to instantly switch the active view between Cam A and Cam B at the cut point.</ul>

<img alt="TIMELINE Markers" src="https://github.com/user-attachments/assets/fed3677d-62c2-456d-ba4c-7f59710d7ee0">

# Motion Blur Keyframes (Conditional)

<img alt="Motion Blur Position" src="https://github.com/user-attachments/assets/9c83c82e-a1c7-43e6-acdf-2d38b27410e1" align="right" width="50%">

<ul>If enabled in preferences, the addon inserts <strong>three keyframes</strong> into the scene's Motion Blur settings surrounding each jump frame.</ul>

> [!WARNING]
> If you are using **Blender version 4.1 or less**, this option will not work in the **Eevee** render engine because those versions do not support animating the **Motion Blur Position** value.

> [!IMPORTANT]
> When rendering using the Cycles render engine, there are a few caveats. See [Custom Render Panel](./4\)-Custom-Render-Panel) for details.

# The 10-Stage Internal System (Progress Bar)

The addon runs the entire operation in 10 internal stages. This staging system is crucial for stability and the progress bar.

### Why Stages Matter
<ul>Each stage processes data in smaller chunks (buffers) across <strong>modal timer ticks</strong>. This approach:<ul>

* Prevents Blender's interface from freezing.  
* Allows the operation to be cleanly **cancelled** via the `Esc` key.  
* Enables the **real-time progress bar**.

<br></ul></ul>

### Step-by-Step Overview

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

Previous Page: ← [Practical Tips & Troubleshooting](./6\)-Practical-Tips-&-Troubleshooting)

Next Page: → [Appendix: Developer & Debug](./8\)-Appendix-Developer-&-Debug)