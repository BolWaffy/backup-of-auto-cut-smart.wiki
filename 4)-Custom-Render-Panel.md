<img src="https://github.com/user-attachments/assets/99ea514f-bfd7-4843-ac52-dd492a02aacc" alt="Location of the Render Tool panel in the Render Properties tab" align="right" width=433px;>

**Location:** &nbsp; `Properties ‣ Render Properties ‣ Auto CutSmart - Render Tool`.  

This tool is primarily designed for **Cycles** users who have enabled the `Set Scene Motionblur Keyframes` feature. However, for **Eevee** users, the `Render Only Specific Frames` feature can still be useful. See ["When to use it"](./4\)-Custom-Render-Panel#-when-to-use-it) under Render Only Specific Frames for more details.


<br clear="right">


***


<img alt="Compare with Viewport" src="https://github.com/user-attachments/assets/f3a4b958-b64e-4355-a213-3a77cce24f20" align="right" width=50%>

### Why is This Tool Needed?

When you render an animation in Cycles, Blender checks the motion blur settings only once at the start. It ignores any changes that happen mid-animation, which can lead to motion blur artifacts at jump cuts.

The **Auto CutSmart - Render Tool** forces Cycles to re-check the motion blur settings for each jump cut frame, ensuring a clean, artifact-free render.

<img alt="RENDER - Output Tab (File Format List)" src="https://github.com/user-attachments/assets/813d3cd5-08f4-48a9-8409-694133eb5c76" align="right" width=25%>


> [!IMPORTANT]
> This tool is designed to be used with **Image Sequence** formats (such as PNG or EXR), not video files like MP4.

<br clear="right">

---

# Render Modes

<img alt="RENDER - Execution Modes" src="https://github.com/user-attachments/assets/76574e4a-9ed3-4d82-b58c-34ee0eca6146" align="right" width=50%>

The **Auto CutSmart \- Render Tool** provides two modes for rendering your animation.

<br clear="right">

## **• Render Only Specific Frames**

<ul>
Renders only the frames in the <strong>Frames to Render</strong> list. This is ideal for rendering only the jump cut frames.
</ul>

#### &nbsp; **When to use it:**
<ul><strong>- Patch an Existing Render:</strong> 
<ul>If you've already rendered the full animation but noticed an issue with the jump cuts, use this mode to re-render only the specific frames and replace them in your image sequence.</ul>
<br>
<strong>- Background / Batch Render:</strong>
<ul>Use <code>Render Only Specific Frames</code> to render only the critical jump cut frames. Then disable <strong>Overwrite</strong> in Blender's<strong> Output Properties</strong> to skip over the frames already rendered.</ul>
</ul>

## **• Render Full Animation**
<ul>
A one-click solution that renders the entire project in two passes: first the jump cut frames, then the rest of the animation.

#### &nbsp; **When to use it:**
<ul>
<strong>- Standard Workflow:</strong> 
<ul>Use this method when you want to render the entire final animation from start to finish within Blender.</ul>
</ul>

> [!WARNING]
> **Overwrite Behavior Notice:** 
> <br>
> When using `Render Full Animation` with the `Overwrite` option enabled in Blender's **Output Properties**, the tool behaves differently from a standard Blender render. Before the second pass begins, the addon will first delete all rendered files within the scene’s frame range (except for the jump cut frames). This cleanup is done as a single preemptive step, not frame-by-frame.


***


# Frames to Render

<img alt="RENDER - Frame List Panel" src="https://github.com/user-attachments/assets/d5c02902-688f-4927-a5b0-f66621f9be07" align="right" width=50%>

This section manages the list of specific jump cut frames.

<ul>
<strong>Generate List from Camera Markers:</strong>
<ul>Automatically detects all jump cut markers on your timeline and adds the corresponding frames to the list.</ul>
<strong>Frame List:</strong>
<ul>View, edit, add, or remove frames from the list manually.</ul>
<strong>Add Current Frame:</strong>
<ul>Adds the current scene frame to the list.</ul>
</ul>

<br clear="right">

# Batch Import/Export

This feature allows you to quickly import/export frames to/from the frame list using text.

* **CSV Data:** Paste a comma-separated list of frames (e.g., `10, 25, 50-60`) to quickly add them to the list.
* **Import/Export Buttons:** Use these to populate the frame list from the text field or vice-versa.

<img alt="RENDER - Markers   FrameList" src="https://github.com/user-attachments/assets/dca54352-3ff7-42dc-9d80-23192cfe933b" align="top">


<br clear="right">

---

# Recommended Workflow (4 Steps)

| Step | Notes |
| ----- | :---- |
| Run **Auto CutSmart** as usual. | Run the main **Auto CutSmart** from the Camera Properties panel. |
| Go to the **Render Tool Panel**. | Go to the **Render** tab, expand the **Auto CutSmart \- Render Tool** panel. |
| **Generate the Frame List**. | Click the `Generate List from Camera Markers` button. |
| **Render the Full Animation**. | Click `Render Full Animation` button. |

---

Previous Page: ← [Main Settings and UI](./3\)-Main-Settings-and-UI)

Next Page: → [Add-on Preferences](./5\)-Add-on-Preferences)