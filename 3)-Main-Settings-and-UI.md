
<img alt="MAIN UI-BLANK" src="https://github.com/user-attachments/assets/28847002-1a9d-485b-937b-8345efcfe838" align="right" height=500px>

**Location:** &nbsp; `Properties ▶ Camera Data (Green Icon) ▶ Auto CutSmart`.  

This panel contains all the main camera splitting controls for the addon.

<br clear="right">

# Core Operation Panel

This panel contains the primary controls to run and monitor the jump cut process.

<img alt="MAIN UI- Camera Split Button" src="https://github.com/user-attachments/assets/fc0e24f7-371f-4c09-ad02-da8a5404cb54" align="right" width="50%">

### **Split Animation of: [Camera Name]**
This is the main button to start the process. When clicked, the addon will analyze the animation, create two new cameras, and add markers to your timeline.

> [!NOTE]
> This button is disabled if the selected object isn't an animated camera.

<br clear="right">

<img alt="MAIN UI-PROGRESS" src="https://github.com/user-attachments/assets/1803f2e0-f80e-49f6-9fd1-daba360e0d04" align="right" width="50%">

### **Progress Bar**
Shows the progress of the operation. 
> [!TIP]
> 🛑 **You can press `Esc` key to cancel.**

<br clear="right">
<br>

<img alt="MAIN UI-COMPLETE" src="https://github.com/user-attachments/assets/28c79201-9693-4c23-a91c-04625a4d2807" align="right" width="50%">

### **Results**
After the process is complete, this area shows the number of jump cuts detected.

<br clear="right">

---

# Jump Cut Detection Dashboard

<img alt="MAIN UI-THRESHOLDS main" src="https://github.com/user-attachments/assets/2b686018-27c3-400e-8d17-a354f459656d" align="right" width="50%">

This section contains the most important settings for jump cut detection, alongside the interactive Inspector. These values determine how much the camera must move or change before the addon registers a "jump cut."

### Location
<ul>
The minimum distance the camera must move.
</ul>

### Rotation
<ul>
The minimum angle the camera must rotate.
</ul>

### Lens
<ul>
The minimum change in focal length.
</ul>

## 🔍 Threshold Inspector

The Threshold Inspector is a built-in tool that evaluates your animation and shows you exactly what the camera is doing frame-by-frame, making it incredibly easy to dial in the perfect threshold settings without guesswork.

### Sync to Timeline
<ul>When enabled, playing or scrubbing through your timeline will automatically select the matching frame inside the Inspector list.</ul>

### Show Jump Markers (Visual Only)
<ul>Displays vertical red "ghost" lines directly inside your Dope Sheet and Timeline at the detected jump frames so you can visually preview and verify where cuts are detected before actually running the split operation.</ul>

### Filter
<ul>Filters the evaluated list below to show <strong>All Frames</strong>, <strong>Jumps Only</strong>, or <strong>Safe Frames</strong>.</ul>

### Run Analysis & Clear Results
<ul><strong>Run Analysis:</strong> Scans the camera's entire animation range and calculates the movement difference between every evaluated frame, populating the list. <br>
<strong>Clear Results:</strong> Clears the list.</ul>

### Visual Data Card (ASCII Bar)
<ul>When you click a frame in the list, a detailed visual card appears. It displays a dynamic ASCII bar that graphs the camera's movement <i>(Difference)</i> against the current threshold limit, showing you exactly what property was evaluated to the threshold value.</ul>

### Quick Action Keyframe Buttons
<ul>These buttons appear on the Visual Data Card and allow you to fix false positives or missed cuts instantly. <br><br>
<strong>- Split Here (Keyframe Jump):</strong> Automatically lowers the threshold and inserts a keyframe so that this specific frame becomes a registered jump cut. <br>
<strong>- Ignore (Keyframe Safe):</strong> Automatically raises the threshold and inserts a keyframe so that this specific frame is safely ignored.</ul>

<br clear="right">


> [!TIP]
> To learn how to use this tool effectively, see [Find Thresholds Fast](./6\)-Practical-Tips-&-Troubleshooting#find-thresholds-fast).

<br clear="right">

## Advanced Camera Thresholds

<img alt="MAIN UI-THRESHOLDS more camera thresholds" src="https://github.com/user-attachments/assets/07aa5163-6a58-41eb-8ce4-03b114a0fc56" align="right" width="50%">

This sub-panel contains threshold values for less common, highly specialized camera properties. You can generally ignore these unless you're working with complex sensor shifts or lens distortions.

### Shift X / Shift Y:
<ul>
Thresholds for film back shifting (sensor offset).
</ul>

### Sensor Width / Height:
<ul>
Thresholds for changes in camera sensor dimensions.
</ul>

### Fisheye / Panorama Fields:
<ul>
Thresholds for <strong>Panoramic</strong> or <strong>Fisheye</strong> perspective camera types, including FOV, Lens, and Polynomial Coefficients.
</ul>

<br clear="right">

---

# Duplicated Camera Naming

<img alt="MAIN UI-NAMING" src="https://github.com/user-attachments/assets/6696ba7d-fb37-41ad-860d-11fe6626053a" align="right" width="50%">

This section controls how the two new cameras are named.

### Custom Camera Name Prefix
<ul>
Sets a base name for the new cameras (e.g., <code>Shot.</code>). 
<br>
If left blank, the original camera's name will be used as the prefix.
</ul>

### Suffix Type
<ul>
Choose the style used to differentiate the two duplicate cameras:
<br>
&nbsp; &nbsp; &nbsp; &nbsp; <strong>- Number: </strong> <code>.1</code> <code>.2</code>
<br>
&nbsp; &nbsp; &nbsp; &nbsp; <strong>- Letter: </strong> <code>.A</code> <code>.B</code>
</ul>

<br clear="right">

# Interactive F-Curve Decimation

<img alt="MAIN UI-DECIMATION (blank)" src="https://github.com/user-attachments/assets/e1ce09fe-68be-4d5c-bfc4-3fbeb27260cc" align="right" width="50%">

This tool simplifies the animation curves for the new cameras, making your project file smaller and easier to edit.

> [!IMPORTANT]
> ⚠️ This panel is only available if `Keep Bake Frames` is enabled in the addon preferences. See [Keep Bake Frames](./5\)-Add-on-Preferences#keep-bake-frames) for details.

<br clear="right">

<img alt="MAIN UI-DECIMATION (filled)" src="https://github.com/user-attachments/assets/7e85fb48-a8f5-423b-84e6-028478516a97" align="right" width="50%">

### Add Decimate Step
Adds a new simplification step. You can simplify by:

<ul>
<strong>- By Ratio: </strong> 
<ul>Removes a percentage of keyframes. For example, a factor of 0.5 removes 50% of keyframes. </ul>

<br>

<strong>- By Error Margin: </strong> 
<ul>Removes keyframes if the resulting simplified curve deviates from the original motion by more than the specified error margin.</ul>
</ul>

<br clear="right">

---

Previous Page: ← [Quick Start Guide](./2\)-Quick-Start-Guide)

Next Page: → [Custom Render Panel](./4\)-Custom-Render-Panel)