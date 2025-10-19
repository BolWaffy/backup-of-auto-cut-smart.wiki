<img src="https://github.com/user-attachments/assets/99ea514f-bfd7-4843-ac52-dd492a02aacc" alt="Location of the Render Tool panel in the Render Properties tab" align="right" width=433px;>

**Menu:** &nbsp; `Properties ▶ Render Properties ▶ Auto CutSmart - Render Tool`.  

This page covers the caveats, the reason why a custom render process is needed, and how to use the custom render process panel.

<br clear="right">


***


<img alt="Compare with Viewport" src="https://github.com/user-attachments/assets/f3a4b958-b64e-4355-a213-3a77cce24f20" align="right" width=50%>

When using the `Set Scene Motionblur Keyframes` feature with the **Cycles** render engine. Due to a limitation in how Cycles handles animation rendering, a special tool is needed to ensure the jump cut frames render correctly. The problem is not present when the render engine is Eevee.

###  Why a Standard Render won’t Work in Cycles:

When you render a full animation in Cycles (e.g., by pressing `Ctrl+F12`), Blender evaluates the scene's motion blur settings **only once** at the beginning of the render process. It then applies that single setting to every frame in the animation.

So even though **Auto CutSmart** correctly adds keyframes to adjust the motion blur at each jump cut, Cycles will ignore them, resulting in the same motion blur artifacts you were trying to avoid.

###  Auto CutSmart Render Tool

To solve this, Cycles needs to be forced to re-evaluate the scene for every single **Jump Cut** frame. The **Auto CutSmart \- Render Tool** is a built-in tool that does exactly this. It adds a custom render step process.

<img alt="RENDER - Output Tab (File Format List)" src="https://github.com/user-attachments/assets/813d3cd5-08f4-48a9-8409-694133eb5c76" align="right" width=25%>


> [!IMPORTANT]
> This tool is for the most part **only** necessary for the **Cycles** render engine and requires you to render to an **Image Sequence** format _(e.g. PNG or EXR)_, not a video file _(e.g. MP4 or AVI)_.

<br clear="right">

---

# Render Execution Modes

<img alt="RENDER - Execution Modes" src="https://github.com/user-attachments/assets/76574e4a-9ed3-4d82-b58c-34ee0eca6146" align="right" width=50%>

The **Auto CutSmart \- Render Tool** provides two distinct modes for rendering your animation.

<br clear="right">

## **1. Render Only Specific Frames**

<ul>
This mode renders <em>only</em> the frames that are currently in the <strong>Frames to Render</strong> list. It completely ignores the scene's overall frame range.
</ul>


#### &nbsp; **When to use it:**
<ul><strong>- Patch an Existing Render:</strong> 
<ul>You have already rendered the full animation, but later noticed an issue with the jump cuts. You can use this mode to re-render just those specific frames and replace them in your image sequence.</ul>
<br>
<strong>- Background / Batch Render:</strong>
<ul>Use <code>Render Only Specific Frames</code> first inside Blender to render just the critical jump cut frames. Then disable *<strong>Overwrite</strong> in the <strong> Output Properties</strong>. This will automatically skip the jump cut frames you already rendered.</ul>
</ul>

## **2. Render Full Animation**
<ul>
This mode is a convenient "one-click" solution that renders your entire project in two automated passes.
<ul><code>Pass 1:</code>Renders frames from <strong>Frames to Render</strong> List
<br>
<code>Pass 2:</code>Renders the rest of the animation, automatically skipping the frames from Pass 1.</ul>
</ul>


#### &nbsp; **When to use it:**
<ul>
<strong>- Standard Workflow:</strong> 
<ul>This is the most straightforward method. Use it when you want to render the entire final animation from start to finish directly within the Blender interface.</ul>
</ul>

> [!WARNING]
> **Overwrite Behavior Notice:** 
> <br>
> When using `Render Full Animation` with the `Overwrite` option enabled in Blender's Output Properties, the tool's behavior is different from a standard Blender render. Before the second pass begins, the addon will first delete all existing rendered files within the scene's frame range (excluding the jump cut frames it just rendered). This is done as a single pre-emptive cleanup step, not on a frame-by-frame basis.


***


# Specific Frames to Render

<img alt="RENDER - Frame List Panel" src="https://github.com/user-attachments/assets/d5c02902-688f-4927-a5b0-f66621f9be07" align="right" width=50%>

This section manages the list of important frames.

<ul>
<strong>Generate List from Camera Markers:</strong>
<ul>The most important button here. It automatically populates the list based on the output of the main Auto CutSmart addon by finding timeline markers with a camera bound to them.</ul>
<strong>Frame List:</strong>
<ul>You can view, add, or remove frames manually from this list.</ul>
<strong>Add Current Frame:</strong>
<ul>Manually adds the current frame from your timeline to the list.</ul>
</ul>

<br clear="right">

# Batch Import / Export

This is where you can easily export/import frames from/to the frame list with text.

* **CSV Data:** You can paste a comma-separated list of frames and ranges (e.g., `10, 25, 50-60`).  
* **Import/Export Buttons:** Use these to populate the frame list from the text field or vice-versa.

<img alt="RENDER - Markers   FrameList" src="https://github.com/user-attachments/assets/dca54352-3ff7-42dc-9d80-23192cfe933b" align="top">


<br clear="right">

---

# Recommended Workflow (4 Steps)

This workflow ensures your jump cuts and the rest of your animation render perfectly in Cycles.

| Step | Notes |
| ----- | :---- |
| Run **Auto CutSmart** as usual. | First, run the main addon from the Camera Properties panel to detect jumps and create the camera markers. |
| Go to the **Render Tool Panel**. | Navigate to the Render Properties tab to find the **Auto CutSmart \- Render Tool**. |
| **Generate the Frame List**. | Click the `Generate List from Camera Markers` button. This automatically finds every jump cut marker and adds the correct jump cut frames to the list. |
| **Render the Full Animation**. | Click the `Render Full Animation` button. |

---

Previous Page: ← [Main Settings and UI](./3\)-Main-Settings-and-UI)

Next Page: → [Add-on Preferences](./5\)-Add-on-Preferences)