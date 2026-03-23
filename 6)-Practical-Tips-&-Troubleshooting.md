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

This is the fastest, most precise way to find perfect threshold values without the headache of trial and error. The add-on features a built-in **Threshold Inspector** that graphs your camera's movement and allows you to auto-adjust thresholds with a single click.

1. **Open the Inspector:** Go to the `Jump Cut Detection Dashboard` in the main Add-on panel and expand the `Threshold Inspector` section.
2. **Run Analysis:** Click the `Run Analysis` button. The add-on will scan your entire animation and populate the list with every evaluated frame movement.
3. **Review the Cuts:** Scroll through the list. Frames with a red icon are currently exceeding the threshold limit and will be treated as jump cuts. Frames with a green icon are safe frames and are ignored.
4. **Use Quick Actions:** Click on a frame in the list to reveal its **Visual Data Card** (an ASCII bar graphing the camera's movement difference compared to the threshold limit). 
   * If a frame is marked as *Safe* (missed a cut) but you want it to be a cut, click the `Split Here` button. The threshold value will automatically be lowered to below the difference value and a keyframe will be inserted.
   * If a frame is marked as *Jump Detected* but it shouldn't be (a false positive), click the `Ignore` button. The threshold value will automatically rise above the difference value and insert a keyframe.

| Symbol | Interpretation |
| :---- | :---- |
| ![jumps icon](https://github.com/user-attachments/assets/3f2c3906-0cca-4340-8da8-dd13ddb3c02c) | Keyframe is considered a **Jump frame**. |
| ![safe icon](https://github.com/user-attachments/assets/91ca6cec-25af-4d83-8813-452370caf3f3) | Keyframe is considered **NOT** a Jump Frame. |

### How Quick Actions Work:
The `Split Here` and `Ignore` buttons automatically calculate the perfect threshold for that exact frame and insert a **Constant Keyframe** onto your threshold settings. This means your thresholds can dynamically adapt to different camera speeds throughout your shot, allowing a high threshold during an action sequence and a low threshold during a quiet moment!

> [!TIP]
> Enable `Ghost Markers` (the small ghost icon above the list) to overlay vertical red lines on your Timeline and Dope Sheet. These updates in real-time as you click "Split Here" or "Ignore", letting you preview exactly where your cuts will happen *before* running the full operation.

![timeline ghosts](https://github.com/user-attachments/assets/e8ce6158-e56f-4936-9bca-82b8bbe3f2e0)


> [!TIP]
> Enable `Sync to Timeline` in the Inspector. Now, whenever you scrub through your scene's timeline, the selected frame in the Inspector will automatically jump to that.

## Other Tips

**Save before running:**
<ul>It's always a good idea to save your project before running the add-on.</ul>

**Animate your thresholds:**
<ul>You can keyframe the threshold values if you need different sensitivities for different parts of your animation. It's recommended to set the keyframe interpolation to <strong>Constant</strong>.</ul>

---
Previous Page: ← [Add-on Preferences](./5\)-Add-on-Preferences)

Next Page: → [How The Split Works](./7\)-How-The-Split-Works)

