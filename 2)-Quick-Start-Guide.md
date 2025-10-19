This guide gets you from a keyframed camera to a seamless jump cut in four simple steps.

# The 4-Step Workflow

| Step | Action | Location | Notes |
| :---: | :--- | :--- | :--- |
| **1.** | **Select Camera** | Select your animated camera object. | The addon only runs on selected, animated cameras. |
| **2.** | **Review Thresholds** | `Properties ▶ Camera Data (Green Icon) ▶ Auto CutSmart`. Check the **Location**, **Rotation**, and **Lens** thresholds. | Defaults usually work, but check the next section if you miss a cut. |
| **3.** | **Run The Split** | Click the main button: `Split Animation of: [Camera Name]` | The process creates two new cameras (e.g., `Camera.A`, `Camera.B`) and adds timeline markers. |
| **4.** | **Verify Markers** | Check the added markers in the Timeline. | Look for alternating camera markers at the exact frames where your jump cut occurs. |

> [!TIP]
> 🛑 **To cancel** a running split operation, press the `Esc` key.

---

# Adjusting Detection Thresholds

The thresholds determine how large a camera change must be to be registered as a `jump cut`. Getting these right is key.

### Location
<ul>
The minimum distance the camera must move. (Default: $2.0$)
</ul>

### Rotation
<ul>
The minimum angle difference the camera must rotate. (Default: $10.0^\circ$)
</ul>

### Lens
<ul>
The minimum focal length change for perspective cameras. (Default: $10.0$)
</ul>

## Troubleshooting Thresholds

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
> **Avoid Trial and Error:** Enable `Jump Detection Debug Output` to quickly find the best thresholds. See [Find Thresholds Fast](./6\)-Practical-Tips-&-Troubleshooting#3-find-thresholds-fast) for details.



---

# Set Scene Motionblur Keyframes

**Menu:** &nbsp; `Edit ‣ Prefrences ‣ Add-ons ‣ Auto CutSmart ‣ Misc Options`

You can enable `Set Scene Motionblur Keyframes` to prevent artifacts caused by *other objects* in the scene snapping at the jump cut frame. This option automates the setup of the scene's motion blur position value. But there are a few caveats.

> [!IMPORTANT]
> When rendering using the Eevee render engine, this feature only works properly in **Blender 4.2 or newer**. If you are on an older version of Blender, you must use the Cycles render engine.

> [!IMPORTANT]
> When rendering using the Cycles render engine, there are a few caveats. See [Custom Render Panel](./4\)-Custom-Render-Panel) for details.

---

Previous Page: ← [Installation](./1\)-Installation)

Next Page: → [Main Settings and UI](./3\)-Main-Settings-and-UI)