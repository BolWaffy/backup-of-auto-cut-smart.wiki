# Common Problems and Solutions
Here are solutions to common problems you might encounter.

## 1. Too Many or Too Few Jumps Detected

**Problem:** The add-on is splitting at the wrong moments or missing cuts.

**Solution:** Adjust the `Jump Cut Detection Sensitivity` in the [Main Settings UI](./3\)-Main-Settings-and-UI#jump-cut-detection-sensitivity).

* **Too many jumps?** **Increase** the `Location` and/or `Rotation` thresholds slightly.
* **Missed jumps?** **Decrease** the thresholds slightly.

> [!TIP]
> **Pro-Tip:** Use the `Jump Detection Debug Output` in the [Add-on Preferences](./5\)-Add-on-Preferences#enable-jump-detection-debug-output) to find the exact values you need. See the [Find Thresholds Fast](./6\)-Practical-Tips-&-Troubleshooting#find-thresholds-fast) section below.

## 2. Blender Freezes or Crashes During Operation

**Problem:** Blender becomes unresponsive during the split process.

**Solution:**

1.  Go to the `Add-ons Preferences > MISC Options > Stage Buffering` and **lower the buffer values**. See [Stage Buffering](./5\)-Add-on-Preferences#3-stage-buffering-performance) in Add-on Preferences.
2.  If you don't need to edit the new cameras' animation, make sure **Keep Bake Frames** is **disabled** in the preferences. See [Keep Bake Frames](./5\)-Add-on-Preferences#keep-bake-frames).

## 3. Motion Blur Keyframes Not Working

**Problem:** Motion blur is still messy even after enabling the `Set Scene Motionblur Keyframes` option.

**Solution:**

1.  Double-check that the option is enabled in the [Add-on Preferences](./5\)-Add-on-Preferences#set-scene-motionblur-keyframes).
2.  Remember that this feature only works in **Blender 4.2 or newer** for the **Eevee** engine. <br>For older versions, you must use Cycles, and when using **Cycles**, you need to use the [Custom Render Panel](./4\)-Custom-Render-Panel).

## 4. Marker or Camera Name Conflicts

**Problem:** The add-on removes existing cameras, or the new camera names conflict with other objects in your scene.

**Solution:** Adjust the naming convention in the [Duplicated Camera Naming panel](./3\)-Main-Settings-and-UI#duplicated-camera-naming):

* Use a clear **Custom Camera Name Prefix** (e.g., `Shot_Acs_`).
* Switch between **Number** or **Letter** suffix type to prevent collisions.

> [!NOTE]
> Ensure markers are visible by checking `Timeline > View > Markers` in the Timeline editor.

## 5. Graph Editor Errors During Decimation

**Problem:** Decimation fails with operator context errors when **Keep Bake Frames** is enabled.

**Solution:**

* Open the **Graph Editor** manually before running a camera split operation.
* If the issue persists, reduce the **Stage Buffer** values.

> [!TIP]
> You can run the decimation process again later manually once your scene is stable.

## 6. Inaccurate Progress Bar

**Problem:** The progress bar jumps erratically or feels unresponsive, and estimates are wrong.

**Solution:**

* Enable `Keep Learning` in the [Add-on Preferences](./5\)-Add-on-Preferences#keep-learning) to improve future estimates. It requires several runs to gather enough data.
* If the estimates suddenly become inaccurate (e.g., after a major Blender update), use `Reset Learning Data` in the [Add-on Preferences](./5\)-Add-on-Preferences#2-stage-weights-learning).

---

# Practical Tips for Best Results

## Find Thresholds Fast

This is the best way to find the perfect threshold values for the camera split operation.

### Step:

1.  Go to the `Add-ons Preferences > DEBUG Options`.
2.  Enable `Enable Jump Detection Debug Output`.
3.  Set the `Log Print Method` to **Info Panel**
4.  Run the split operation.
5.  Open the **Info Editor** (in the _Scripting_ workspace). You will see a detailed log of every evaluated frame, including the exact `Location` and `Rotation` difference.
6.  Use these values to set your thresholds.

You can also click `Reprint Stored Logs` in the preferences to see the log from the last run again.

### Interpreting Debug Output:

The reprinted logs will show all the evaluated keyframes. The leading symbols will tell you if the evaluated keyframe was considered a Jump frame or not:

| Symbol Pattern | Interpretation |
| :---- | :---- |
| `■ == [Frame: #] == ■` | Keyframe is considered a **Jump frame**. |
| `○ xx [Frame: #] xx ○` | Keyframe is considered **NOT** a Jump Frame. |

#### Example Log Output:  
***System Console:** (may look different depending on Operating System)*

| System Console | Info Editor |
| ----- | ----- |
| ![System Output](https://github.com/user-attachments/assets/8828401b-6bc9-46a1-884c-52fd8f7f0ff6) | <img alt="Info Editor Output" src="https://github.com/user-attachments/assets/acf74879-ca51-4992-b119-35802ce0e34c" align="top" style="vertical-align: top;"> |

## Other Tips

**Save before running:**
<ul>It's always a good idea to save your project before running the add-on.</ul>

**Animate your thresholds:**
<ul>You can keyframe the threshold values if you need different sensitivities for different parts of your animation. It's recommended to set the keyframe interpolation to <strong>Constant</strong>.</ul>

---
Previous Page: ← [Add-on Preferences](./5\)-Add-on-Preferences)

Next Page: → [How The Split Works](./7\)-How-The-Split-Works)

