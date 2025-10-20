# The 4-Step Workflow

Follow these four steps to create a seamless jump cut.

| Step | Action | Location | Notes |
| :---: | :--- | :--- | :--- |
| **1.** | **Select Camera** | Select your animated camera object. | The addon only runs on selected, animated cameras. |
| **2.** | **Review Thresholds** | `Properties ▶ Camera Data (Green Icon) ▶ Auto CutSmart`. Check the **Location**, **Rotation**, and **Lens** thresholds. | Defaults usually work, but check the next section if you miss a cut. |
| **3.** | **Run The Split** | Click the main button: `Split Animation of: [Camera Name]` | The process creates two new cameras (e.g., `Camera.A`, `Camera.B`) and adds timeline markers. |
| **4.** | **Verify Markers** | Check the added markers in the Timeline. | Look for the new camera markers in your timeline and ensure they line up with your jump cuts. |

> [!TIP]
> 🛑 **To cancel** a running split operation, press the `Esc` key.

---

# Adjusting Detection Thresholds

Thresholds control how sensitive the addon is to camera movement.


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
> **Pro-Tip:** To find the perfect values without guessing, see the [Find Thresholds Fast](./6\)-Practical-Tips-&-Troubleshooting#3-find-thresholds-fast) section in the Troubleshooting guide.

---

# Fixing Motion Blur on Other Objects

Sometimes, other objects in your scene can cause motion blur artifacts during a jump cut.  
To fix this:
1. Go to &nbsp; `Edit ‣ Prefrences ‣ Add-ons ‣ Auto CutSmart ‣ Misc Options`
2. Enable `Set Scene Motionblur Keyframes`

This option automates the setup of the scene's motion blur position value. But there are a few caveats.

> [!IMPORTANT]
> This feature only works in Blender 4.2 or newer for the Eevee engine. For older versions, you need to use the Cycles render engine
> <br><br>
> When using the Cycles render engine, there are a few caveats. See [Custom Render Panel](./4\)-Custom-Render-Panel) for details.

---

Previous Page: ← [Installation](./1\)-Installation)

Next Page: → [Main Settings and UI](./3\)-Main-Settings-and-UI)