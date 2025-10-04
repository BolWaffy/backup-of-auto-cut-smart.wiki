# 🛠️ Practical Tips & Troubleshooting

---

If you’re not getting the results you expect, this page covers practical advice and recommended fixes for common issues encountered while using the **Auto CutSmart Addon**.

## 1. Common Problems and Solutions

### 1) Too Many or Too Few Jumps Detected

**Symptom:** The addon is either splitting at minor movements (too sensitive) or missing real cuts (not sensitive enough).

**Solution:** Adjust the **Jump Cut Detection Thresholds** in the [Main Settings UI](./3\)-Main-Settings-and-UI#2-jump-cut-detection-thresholds).

* **If too many jumps:** **Increase** the `Location` and/or `Rotation` thresholds slightly.
* **If missed jumps:** **Decrease** the relevant threshold(s).

> [!TIP]
> **Use the Debug Output:** To skip trial and error, enable **Jump Detection Debug Output** in the [Add-on Preferences](./4\)-Add-on-Preferences#enable-jump-detection-debug-output) to see the exact difference values per frame. Also see [Find Thresholds Fast](./5\)-Practical-Tips-&-Troubleshooting#3-find-thresholds-fast).

### 2) Blender Freezes or Crashes During Operation

**Symptom:** Blender becomes unresponsive or crashes during the split process.

**Solutions:**

1.  **Reduce Stage Processing Size:** Lower the **Stage Buffer** values in the [Add-on Preferences](./4\)-Add-on-Preferences#3-stage-buffering) (under **Stage Buffers**). Use small values like $1$ to $50$ to reduce the workload per timer tick.
2.  **Optimize Data Handling:** Ensure **Keep Bake Frames** is **DISABLED** in the [Add-on Preferences](./4\)-Add-on-Preferences#keep-bake-frames) if you don't plan to use decimation tools.
3.  **Graph Editor Context:** If crashes happen during decimation, try manually opening a **Graph Editor** window *before* running the addon.

### 3) Motion Blur Keyframes Not Appearing or Working

**Symptom:** You enabled the Motion Blur setting, but the transition is still messy, or no keyframes appear.

**Solutions:**

1.  **Check Preference:** Double-check that **Set Scene Motionblur Keyframes** is enabled in the [Add-on Preferences](./4\)-Add-on-Preferences#set-scene-motionblur-keyframes).
2.  **Blender Version Limitation:** If you are using **Blender version 4.1 or less**, this feature is **not supported in the Eevee** render engine. You must upgrade to Blender 4.2+ or switch to Cycles.
3.  **Action Name:** If the scene had no animation action before, the addon creates one named `SceneMotionBlurAction`.

### 4) Marker or Camera Name Conflicts

**Symptom:** The addon removes existing cameras or the new camera names conflict with other objects in your scene.

**Solution:** Adjust the naming convention in the [Duplicated Camera Naming panel](./3\)-Main-Settings-and-UI#3-duplicated-camera-naming):

* Use a clear **Custom Camera Name Prefix** (e.g., `Shot_Acs_`).
* Switch between **Number** or **Letter** suffix type to prevent collisions.

> [!NOTE]
> Ensure markers are visible by checking **Timeline** ▶ **View** ▶ **Markers** in the Timeline editor.

### 5) Graph Editor Errors During Decimation

**Symptom:** Decimation fails with operator context errors, even if **Keep Bake Frames** is enabled.

**Solution:**

* Open a **Graph Editor** manually before using decimation controls.
* If the issue persists, reduce the **Stage Buffer** values.

> [!TIP]
> You can run the decimation process again later manually once your scene is stable.

### 6) Inaccurate Progress Bar

**Symptom:** The progress bar jumps erratically or feels unresponsive, and estimates are wrong.

**Solution:**

* Enable **Keep Learning** in the [Add-on Preferences](./4\)-Add-on-Preferences#keep-learning) to improve future estimates. It requires several runs to gather enough data.
* If the estimates suddenly become inaccurate (e.g., after a major Blender update), use **Reset Learning Data** in the Preferences.

---

## 2. Practical Tips for Best Results

* **Start with conservative thresholds** — the defaults work well in most typical jump cuts.
* **Always select a properly animated camera** — the addon requires the object to have animation data.
* **Save before running** — for complex scenes, saving beforehand is a good safety measure.
* **Keyframe Thresholds:** The detection thresholds are **keyframeable** (animatable). This allows you to set lower thresholds for a subtle cut and higher thresholds for a drastic one within the same camera animation. If keyframing, set the interpolation to **Constant**.

---

## 3. Find Thresholds Fast

The addon provides a fast and convenient way of find the best thresholds to use.

### Enable Verbose Logging:

To see detailed logs for troubleshooting:

1.  Go to **Edit** ▶ **Preferences** ▶ **Add-ons**.
2.  Find **Auto CutSmart** and click the **Debug Tab**.
3.  Enable **Enable Jump Detection Debug Output**.
4.  Set your desired **Log Print Method** (Info Panel or Console).

> [!TIP]
> **Info Panel** is recommended. The logs will appear in Blender’s **Info Editor** (found under the *Scripting* editor category).

### Reprint Stored Logs:

Logs from the **last run only** are stored internally.

* To view them again, go to the **Debug Tab** and click the `Reprint Stored Logs` button.

### Interpreting Debug Output:

The reprinted logs will show all the evaluated keyframes. The leading symbols will tell you if the evaluated keyframe was considered a Jump frame or not:

| Symbol Pattern | Interpretation |
| :---- | :---- |
| `■ == [Frame: #] == ■` | Keyframe is considered a **Jumpframe**. |
| `○ xx [Frame: #] xx ○` | Keyframe is considered **NOT** a Jump Frame. |

### Adjust Thresholds:

Tune the detection thresholds based on the difference values reported in the logs.

Example Log Output:  
***System Console:** (may look different depending on Operating System)*

| System Console | Info Editor |
| ----- | ----- |
| ![System Output](https://github.com/user-attachments/assets/8828401b-6bc9-46a1-884c-52fd8f7f0ff6) | <img alt="Info Editor Output" src="https://github.com/user-attachments/assets/acf74879-ca51-4992-b119-35802ce0e34c" align="top" style="vertical-align: top;"> |



---

### Next page: → [Advanced: How The Split Works](http://./6\)-Advanced-How-The-Split-Works)