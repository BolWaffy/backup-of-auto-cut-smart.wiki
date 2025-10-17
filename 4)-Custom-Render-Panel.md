# Render Tool

---

<img alt="Compare with Viewport" src="https://github.com/user-attachments/assets/f3a4b958-b64e-4355-a213-3a77cce24f20" align="right" width=50%>

When using the `Set Scene Motionblur Keyframes` feature with the **Cycles** render engine. Due to a limitation in how Cycles handles animation rendering, a special tool is needed to ensure the jump cut frames render correctly. The problem is not present when the render engine is Eevee.

<h3> Why a Standard Render Won’t Work in Cycles:

When you render a full animation in Cycles (e.g., by pressing `Ctrl+F12`), Blender evaluates the scene's motion blur settings **only once** at the beginning of the render process. It then applies that single setting to every frame in the animation.

So even though **Auto CutSmart** correctly adds keyframes to adjust the motion blur at each jump cut, Cycles will ignore them, resulting in the same motion blur artifacts you were trying to avoid.

<h3> Auto CutSmart Render Tool

To solve this, Cycles needs to be forced to re-evaluate the scene for every single **Jump Cut** frame. The **Auto CutSmart \- Render Tool** is a built-in tool that does exactly this. It adds a custom render step process.

<img alt="RENDER - Output Tab (File Format List)" src="https://github.com/user-attachments/assets/813d3cd5-08f4-48a9-8409-694133eb5c76" align="right" width=25%>


> [!IMPORTANT]
> This tool is for the most part **only** necessary for the **Cycles** render engine and requires you to render to an **Image Sequence** format _(e.g. PNG or EXR)_, not a video file _(e.g. MP4 or AVI)_.

<br clear="right">

---
## 3\. Accessing the Render Tool

<img src="https://github.com/user-attachments/assets/99ea514f-bfd7-4843-ac52-dd492a02aacc" alt="Location of the Render Tool panel in the Render Properties tab" align="right" height=500px;>

You can find the panel in: **Properties** ▶ **Render Properties** ▶ **Auto CutSmart \- Render Tool**.


<br clear="right">

---

## 4\. Render Execution Modes Explained

<img alt="RENDER - Execution Modes" src="https://github.com/user-attachments/assets/76574e4a-9ed3-4d82-b58c-34ee0eca6146" align="right" width=50%>

The **Auto CutSmart \- Render Tool** provides two distinct modes for rendering your animation.

### **Render Only Specific Frames**

This mode renders *only* the frames that are currently in the **Specific Frames to Render** list. It completely ignores the scene's overall frame range.

#### **When to use it:**

* **Patch an Existing Render:** 
  * You have already rendered the full animation but later noticed an issue with the jump cuts. You can use this mode to re-render just those specific frames and replace them in your image sequence.
* **Background Render:**
  * First, use `Render Only Specific Frames` inside Blender to render just the critical jump cut frames.  
  * Next, in Blender's **Output Properties**, disable the **Overwrite** option.  
  * Finally, you can render the full animation range in the background (using a command prompt or render manager). This will automatically skip the jump cut frames you already rendered.

### **Render Full Animation**

This mode is a convenient "one-click" solution that renders your entire project in two automated passes.

1. **Pass 1 (Frames in List):** It first renders all the frames from the **Specific Frames to Render** list.  
2. **Pass 2 (The Rest):** It then proceeds to render the rest of the animation within your scene's start and end frames, automatically skipping the frames it just completed in Pass 1\.

#### **When to use it:**

* **Standard Workflow:** 
  * This is the most straightforward method. Use it when you want to render the entire final animation from start to finish directly within the Blender interface.

> [!WARNING]
> **Overwrite Behavior Notice:** 
> <br>
> When using `Render Full Animation` with the `Overwrite` option enabled in Blender's Output Properties, the tool's behavior is different from a standard Blender render. Before the second pass begins, the addon will first delete all existing rendered files within the scene's frame range (excluding the jump cut frames it just rendered). This is done as a single pre-emptive cleanup step, not on a frame-by-frame basis.

---

## 5\. Understanding the Panel UI


The panel is divided into three main sections.

### Render Execution Modes

<img alt="RENDER - Execution Modes" src="https://github.com/user-attachments/assets/76574e4a-9ed3-4d82-b58c-34ee0eca6146" align="right" width=50%>

This is where you start the render process.

* **Render Only Specific Frames:** Use this if you *only* want to render the frames in the list.
* **Render Full Animation:** This is the recommended operator for final output. It runs the two-pass process described above.  

<br clear="right">

### Specific Frames to Render

<img alt="RENDER - Frame List Panel" src="https://github.com/user-attachments/assets/d5c02902-688f-4927-a5b0-f66621f9be07" align="right" width=50%>

This section manages the list of important frames.

* **Generate List from Camera Markers:** The most important button here. It automatically populates the list based on the output of the main Auto CutSmart addon by finding timeline markers with a camera bound to them.  
* **Frame List:** You can view, add, or remove frames manually from this list.
* **Add Current Frame:** Manually adds the current frame from your timeline to the list.

### Batch Import / Export

This is where you can easly export/import frames from/to the frame list with text.

* **CSV Data:** You can paste a comma-separated list of frames and ranges (e.g., `10, 25, 50-60`).  
* **Import/Export Buttons:** Use these to populate the frame list from the text field or vice-versa.

<img alt="RENDER - Markers   FrameList" src="https://github.com/user-attachments/assets/dca54352-3ff7-42dc-9d80-23192cfe933b" align="top">


<br clear="right">

---

## 6\. Recommended Workflow (4 Steps)

This workflow ensures your jump cuts and the rest of your animation render perfectly in Cycles.

| Step | Notes |
| ----- | :---- |
| Run **Auto CutSmart** as usual. | First, run the main addon from the Camera Properties panel to detect jumps and create the camera markers. |
| Go to the **Render Tool Panel**. | Navigate to the Render Properties tab to find the **Auto CutSmart \- Render Tool**. |
| **Generate the Frame List**. | Click the `Generate List from Camera Markers` button. This automatically finds every jump cut marker and adds the correct jump cut frames to the list. |
| **Render the Full Animation**. | Click the `Render Full Animation` button. |

---

### Navigation

Previous Page: ← [3) Main Settings and UI](./3\)-Main-Settings-and-UI)

Next Page: → [5) Add-on Preferences](./5\)-Add-on-Preferences)