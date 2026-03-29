<img alt="TIMELINE Demo" src="https://github.com/user-attachments/assets/b4946dda-2198-4c30-8484-9eaa95a2ef28" align="right" width="75%">

This page explains the basic process behind the **Auto CutSmart Addon**, including how jump cuts are detected and how the animation is restructured.

<br clear="right">

# How Jump Cuts Are Detected

The add-on uses a custom **Smart Dependency Tracer** to locate all meaningful keyframes in your camera's animation. Instead of blindly checking every single frame, it maps out the camera's hierarchy, looking at local keyframes, parent objects, and active constraints. 

It then compares the camera's world matrix at these frames to the frame right before them. If the change in the camera's **location, rotation, lens value**, or other threshold properties is greater than your **threshold limit**, it marks that frame as a jump cut.

<img alt="Adjacent Frames" src="https://github.com/user-attachments/assets/16b34b58-42be-44e1-a2a0-99835f159410" align="right" width="85%">


✅ \= Adjacent Frames (Will be evaluated)  
<br>
❌= ***not*** Adjacent Frames (Skipped)

<br clear="right">

# How the Animation is Split

Once all jump frames are found, the add-on uses them to split the original camera's animation into alternating segments between two cameras.

<ul>1.  <strong>Duplicate Cameras:</strong>
<ul>The add-on creates three copies of your original camera: (<strong>Cam A</strong>, <strong>Cam B</strong>, and a <strong>Temp Cam</strong>).</ul></ul>

<ul>2.  <strong>Bake Keyframes Animation:</strong> 
<ul>If the original camera was parented, had drivers, or used constraints, the temp camera's animation is baked to world space.</ul></ul>

<ul>3.  <strong>Divide Animation:</strong> 
<ul>The original animation is divided into segments at each jump cut.</ul></ul>

<ul>4.  <strong>Assign Animation:</strong>
<ul>The segments are assigned to the new cameras one after another (Segment 1 to Cam A, Segment 2 to Cam B, Segment 3 to Cam A, and so on).</ul></ul>

<ul>5.  <strong>Padding and Constant Keys:</strong> 
<ul>The animation curves (<strong>F-curves</strong>) are modified right at the cut frames on the new cameras. This process causes an <strong>instant stop</strong> and switches to the first frame of the next segment, creating a <strong>clean, motion-blur-free transition</strong>.</ul></ul>

<ul>6.  <strong>Add Timeline Markers: </strong> 
<ul>Special <strong>camera markers</strong> are added to the timeline, telling Blender to switch between Cam A and Cam B at the exact moment of each cut, creating a seamless transition without motion blur artifacts.</ul>
</ul>

<img alt="TIMELINE Keyframes" src="https://github.com/user-attachments/assets/f214bb02-7e58-45dc-9717-c9a7b3937465" align="top">


# Motion Blur Keyframes (Conditional)

<img alt="Motion Blur Position" src="https://github.com/user-attachments/assets/9c83c82e-a1c7-43e6-acdf-2d38b27410e1" align="right" width="50%">

<ul>If enabled in preferences, the add-on inserts <strong>three keyframes</strong> into the scene's Motion Blur settings surrounding each jump frame.</ul>

> [!WARNING]
> If you are using **Blender version 4.1 or less**, this option will not work in the **Eevee** render engine because those versions do not support animating the **Motion Blur Position** value.

> [!IMPORTANT]
> When rendering using the Cycles render engine, there are a few caveats. See [Custom Render Panel](./4\)-Custom-Render-Panel) for details.

# The 10-Stage Process

The add-on runs in 10 small stages. This is what allows it to have a progress bar and lets you cancel the operation with the `Esc` key without freezing Blender. Each stage handles a different part of the process, from duplicating the cameras to adding the final timeline markers.

### Step-by-Step Overview

| Stage | Buffer Item | Description |
| :---- | :---- | :---- |
| Stage 0: Initialization | N/A | Collects scene context, animation paths, and prepares static or **animated thresholds**. |
| Stage 1: Clear Existing Data | Number of Special Camera Timeline Markers | Removes conflicting data from previous runs (old cameras, markers). |
| Stage 2: Duplicating Cameras | Number of Camera Children objects to duplicate | Creates copies of your original camera. *If your camera uses parents, constraints, or drivers, it isolates and fast-bakes the world-space motion.* |
| Stage 3: Analyzing and Detect Jumps | Number of keyframes | Scans the meaningful keyframes gathered by the **Smart Tracer** to find exact jump cuts based on your thresholds. |
| Stage 4: Sample & Convert Keyframes | Number of F-curves | Bakes the original animation to a temporary camera to ensure the split matches exactly. *Applies **F-Curve Decimation** here if enabled.* |
| Stage 5: Split and Assign Chunks | Number of F-curves | Cuts the baked animation at every jump cut and alternates assignment between Camera A and Camera B. |
| Stage 6: Modifying F-curves | Number of split segments | Adds **Constant keys** and padding at the cut frames on the new cameras to force a sharp, motion-blur-free transition. |
| Stage 7: Add Timeline Markers | Number of split segments | Places the special **Camera Switch Markers** on the timeline. |
| Stage 8: Set Scene Motion Blur Keyframes | Number of split segments | *Conditionally* adds keyframes to the scene's **Motion Blur Position** settings (if enabled in preferences). |
| Stage 9: Cleanup and Restore | N/A | Removes temporary data, updates the learning system, and *optimizes the final curves into samples (if 'Keep Bake Frames' is disabled).* |

---

Previous Page: ← [Practical Tips & Troubleshooting](./6\)-Practical-Tips-&-Troubleshooting)

Next Page: → [Appendix: Developer & Debug](./8\)-Appendix-Developer-&-Debug)