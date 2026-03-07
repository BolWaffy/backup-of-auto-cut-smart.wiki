# Common Problems and Solutions
Here are solutions to common problems you might encounter.

## 1. Too Many or Too Few Jumps Detected

**Problem:** The add-on is splitting at the wrong moments or missing cuts.

**Solution:** Use the 'Threshold Inspector' to visualize exactly what the addon sees.

* **Too many jumps?** Open the Inspector, find a frame that falsely split, and click the **Ignore (Keyframe Safe)** button to automatically raise the threshold.
* **Missed jumps?** Open the Inspector, find the frame that was missed, and click the **Split Here (Keyframe Jump)** button to automatically lower the threshold.

> [!TIP]
> **Pro-Tip:** See the [Find Thresholds Fast](./6\)-Practical-Tips-&-Troubleshooting#find-thresholds-fast) section below for a detailed walkthrough of the Dashboard.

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

The **Threshold Inspector Dashboard** is the absolute best way to find perfect threshold values without guessing. It analyzes your camera's movement and allows you to adjust cut sensitivity visually.

### Step-by-Step Guide:

1. Go to the `Jump Cut Detection Dashboard` in the main Add-on panel.
2. Expand the `Threshold Inspector` section.
3. Click `Run Analysis`. The add-on will scan your entire timeline and populate the list.
4. Select any frame from the list to open its **Visual Inspector Card**.
5. The **Bar** visually represents your camera's movement difference compared to your current threshold line.
6. **Fix it instantly:**
   * If a frame is marked as *Safe* but you want it to be a cut, click the `Split Here` **(Keyframe Jump)** button.
   * If a frame is marked as *Jump Detected* but it's just a fast, smooth camera pan, click the `Ignore` **(Keyframe Safe)** button.

### How Quick Actions Work:
The `Split Here` and `Ignore` buttons automatically calculate the perfect threshold for that exact frame and insert a **Constant Keyframe** onto your threshold settings. This means your thresholds can dynamically adapt to different camera speeds throughout your shot, allowing a high threshold during an action sequence and a low threshold during a quiet moment!

> [!TIP]
> Enable **Ghost Markers** (the small ghost icon above the list) to overlay vertical red lines on your Timeline and Dope Sheet. These update in real-time as you click "Split Here" or "Ignore", letting you preview exactly where your cuts will happen *before* running the full operation!


### Interpreting Output:

TODO

REDO BELLOW
| Symbol Pattern | Interpretation |
| :---- | :---- |
| `■ == [Frame: #] == ■` | Keyframe is considered a **Jump frame**. |
| `○ xx [Frame: #] xx ○` | Keyframe is considered **NOT** a Jump Frame. |

#### Example: 
TODO

## Other Tips

**Save before running:**
<ul>It's always a good idea to save your project before running the add-on.</ul>

**Animate your thresholds:**
<ul>You can keyframe the threshold values if you need different sensitivities for different parts of your animation. It's recommended to set the keyframe interpolation to <strong>Constant</strong>.</ul>

---
Previous Page: ← [Add-on Preferences](./5\)-Add-on-Preferences)

Next Page: → [How The Split Works](./7\)-How-The-Split-Works)

