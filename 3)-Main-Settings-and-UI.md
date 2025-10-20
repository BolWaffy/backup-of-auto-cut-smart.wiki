
<img alt="MAIN UI-BLANK" src="https://github.com/user-attachments/assets/28847002-1a9d-485b-937b-8345efcfe838" align="right" height=500px>

**Location:** &nbsp; `Properties ▶ Camera Data (Green Icon) ▶ Auto CutSmart`.  

This panel contains all the main camera splitting controls for the addon.

<br clear="right">

# Core Operation Panel

This panel contains the primary controls to run and monitor the jump cut process.

<img alt="MAIN UI- Camera Split Button" src="https://github.com/user-attachments/assets/fc0e24f7-371f-4c09-ad02-da8a5404cb54" align="right" width="50%">

### **Split Animation of: [Camera Name]**
This is the main button to start the process. The addon will analyze the animation, create two new cameras, and add markers to the timeline.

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
After the process is complete, this area shows how many jump cuts were found.

<br clear="right">

---

# Jump Cut Detection Sensitivity

<img alt="MAIN UI-THRESHOLDS main" src="https://github.com/user-attachments/assets/2b686018-27c3-400e-8d17-a354f459656d" align="right" width="50%">

This is the most important section. These values determine how much the camera needs to move or change for the addon to register a "jump cut."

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

### Ortho Scale
<ul>
The minimum change for orthographic cameras.
</ul>

## ⚠️ Common Issues with Thresholds

**If the addon misses a jump cut:**  
<ul>
Your thresholds are likely <strong>too high</strong>.
<br>
<strong>Decrease</strong> the relevant threshold slightly.
</ul>

**If the addon splits at undesirable movement (false positive):**
<ul>
Your thresholds are likely <strong>too low</strong>, making the addon too sensitive.
<br>
<strong>Increase</strong> the relevant threshold slightly.
</ul>

> [!TIP]
> Enable `Jump Detection Debug Output` to see the per-frame difference values. This makes it easier to find the best thresholds quickly and avoid trial and error. See [Find Thresholds Fast](./6\)-Practical-Tips-&-Troubleshooting#3-find-thresholds-fast) for details.
<br clear="right">

## - Advanced Camera Thresholds

<img alt="MAIN UI-THRESHOLDS more camera thresholds" src="https://github.com/user-attachments/assets/07aa5163-6a58-41eb-8ce4-03b114a0fc56" align="right" width="50%">

This sub-panel contains threshold values for less common, highly specialized camera properties. You can ignore these Thresholds unless you are animating complex sensor shifts or lens distortions.

### Shift X / Shift Y:
<ul>
Thresholds for film back shifting (sensor offset).
</ul>

### Sensor Width / Height:
<ul>
Change in camera sensor dimensions that should count as a jump.
</ul>

### Fisheye / Panorama Fields:
<ul>
For <em>Panoramic</em> or <em>Fisheye</em> perspective camera types, this includes thresholds for FOV, Lens, and Polynomial Coefficients.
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

This tool simplifies the animation curves on the new cameras, which can make your project file smaller and easier to edit.

> [!IMPORTANT]
> ⚠️ This panel is only available if `Keep Bake Frames` is enabled in the addon preferences. See [Keep Bake Frames](./5\)-Add-on-Preferences#keep-bake-frames) for details.

<br clear="right">

<img alt="MAIN UI-DECIMATION (filled)" src="https://github.com/user-attachments/assets/7e85fb48-a8f5-423b-84e6-028478516a97" align="right" width="50%">

### Add Decimate Step
Adds a new simplification step. You can simplify by:

<ul>
<strong>- By Ratio: </strong> 
<ul>Removes a percentage of keyframes from the curve. A factor of $0.5$ removes approximately 50% of the keyframes. </ul>

<br>

<strong>- By Error Margin: </strong> 
<ul> Removes keyframes only if the resulting simplified curve does not deviate from the original motion by more than the specified error value.</ul>
</ul>

<br clear="right">

---

Previous Page: ← [Quick Start Guide](./2\)-Quick-Start-Guide)

Next Page: → [Custom Render Panel](./4\)-Custom-Render-Panel)