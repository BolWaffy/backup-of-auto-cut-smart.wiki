# 🎛️ Main Settings and User Interface

---
<img alt="MAIN UI-BLANK" src="https://github.com/user-attachments/assets/28847002-1a9d-485b-937b-8345efcfe838" align="right" width=50%>

The **Auto CutSmart** settings are found under the **Camera Data** properties tab (the green camera icon) when a camera is selected.

This page covers the controls for running the operation and adjusting the core **Jump Detection Thresholds**.

<br clear="right">

## 1. Core Operation Panel

This panel contains the primary controls to run, monitor, and reset the jump cut process.

<img alt="MAIN UI- Camera Split Button" src="https://github.com/user-attachments/assets/fc0e24f7-371f-4c09-ad02-da8a5404cb54" align="right" width="50%">

### **Split Animation of: [Camera Name]**
This is the main button that starts the process. The addon will first analyze the camera, then create the duplicate cameras, split the animation, and insert the alternating timeline markers.

> [!NOTE]
> This button is disabled if the selected object is not a camera or has no keyframed animation.

<br clear="right">

<img alt="MAIN UI-PROGRESS" src="https://github.com/user-attachments/assets/1803f2e0-f80e-49f6-9fd1-daba360e0d04" align="right" width="50%">

### **Progress Bar**
During the operation, a dynamic progress bar shows the current step and estimated completion.
> [!TIP]
> 🛑 **To cancel the operation, press the `Esc` key.** The addon will attempt to restore the scene's prior state before the run began.


<br clear="right">
<br>

<img alt="MAIN UI-COMPLETE" src="https://github.com/user-attachments/assets/28c79201-9693-4c23-a91c-04625a4d2807" align="right" width="50%">

### **Results**
Once the process is finished, this section shows the **Total Jump Frames Detected**. A **Clear Results & Re-Run** button is provided to quickly reset the scene (deleting temporary cameras and markers) so you can adjust your settings and try again.

<br clear="right">
<br>

---

## 2. Jump Cut Detection Thresholds

<img alt="MAIN UI-THRESHOLDS main" src="https://github.com/user-attachments/assets/2b686018-27c3-400e-8d17-a354f459656d" align="right" width="50%">

This is the most critical section. These values define the **minimum change** required between two adjacent frames (Frame N and Frame N+1) for the movement to be registered as a jump cut.

**Location**
The minimum distance (in Blender units) the camera must move. (Default: $2.0$)

**Rotation**
The minimum angle difference (in degrees) in Euler rotation. The addon compares all three axes (X, Y, and Z) and uses the highest difference value. (Default: $10.0^\circ$)

**Lens**
The minimum focal length change (in millimeters) for perspective cameras. (Default: $10.0$)

**Ortho Scale**
The minimum scale change for orthographic cameras. (Default: $1.0$)

### ⚠️ Common Issues with Thresholds

**False Positives (Too Many Jumps Detected)**
This means the addon is too sensitive and is splitting at minor movements.
* Your thresholds are likely **too low**. Increase the values for **Location** or **Rotation** slightly.

**False Negatives (Missed Jumps)**
This means the addon is ignoring real cuts.
* Your thresholds are likely **too high**. Decrease the relevant value for the property that changed. If the camera rotated but didn't move, only decrease **Rotation**.

> [!TIP]
> Enable **Jump Detection Debug Output** to see the per-frame difference values. This makes it easier to find the best thresholds quickly and avoid trial and error. For more details, check [Find Thresholds Fast](./6\)-Practical-Tips-&-Troubleshooting#3-find-thresholds-fast).
<br clear="right">
<br>

---

## 3. Advanced Camera Thresholds

<img alt="MAIN UI-THRESHOLDS more camera thresholds" src="https://github.com/user-attachments/assets/07aa5163-6a58-41eb-8ce4-03b114a0fc56" align="right" width="50%">

This sub-panel contains threshold values for less common, highly specialized camera properties. These are typically left at their conservative defaults unless you are animating complex sensor shifts or lens distortions.

* **Shift X / Shift Y:** Thresholds for film back shifting (sensor offset).
* **Sensor Width / Height:** Change in camera sensor dimensions that should count as a jump.
* **Fisheye / Panorama Fields:** For *Panoramic* or *Fisheye* perspective camera types, this includes thresholds for FOV, Lens, and Polynomial Coefficients.

<br clear="right">
<br>

---

## 3. Duplicated Camera Naming

<img alt="MAIN UI-NAMING" src="https://github.com/user-attachments/assets/6696ba7d-fb37-41ad-860d-11fe6626053a" align="right" width="50%">

These fields control the naming convention for the two new cameras created by the addon (Camera A and Camera B). This helps prevent name collisions and keeps your Outliner organized.

**Custom Camera Name Prefix**
Sets a base name for the new cameras (e.g., `Shot_`). If left blank, the original camera's name will be used as the prefix.

**Suffix Type**
Choose the style used to differentiate the two duplicate cameras: **Number** (`.1`, `.2`) or **Letter** (`.A`, `.B`).

<br clear="right">
<br>

## 4. Interactive F-Curve Decimation

<img alt="MAIN UI-DECIMATION (blank)" src="https://github.com/user-attachments/assets/e1ce09fe-68be-4d5c-bfc4-3fbeb27260cc" align="right" width="50%">

This tool simplifies the baked keyframes on the newly created cameras **after** the split operation is complete.

> [!IMPORTANT]
> ⚠️ **This panel is only functional if Keep Bake Frames is ENABLED.**

The decimation process removes redundant keyframes, simplifying the F-curves, reducing file size, and making the animation easier to manually edit in the Graph Editor.

<br clear="right">

<img alt="MAIN UI-DECIMATION (filled)" src="https://github.com/user-attachments/assets/7e85fb48-a8f5-423b-84e6-028478516a97" align="right" width="50%">

**Add Decimate Step**
Click this button to add a new simplification block. You can chain multiple steps to run sequentially.

* **By Ratio:** Removes a percentage of keyframes from the curve. A factor of $0.5$ removes approximately $50\%$ of the keyframes.
* **By Error Margin:** A more precise method. It removes keyframes only if the resulting simplified curve does not deviate from the original motion by more than the specified error value.

<br clear="right">

---

### Navigation

Previous Page: ← [2) Quick Start Guide](./2\)-Quick-Start-Guide)

Next Page: → [4) Custom Render Panel](./4\)-Custom-Render-Panel)