# The 4-Step Workflow

Follow these four steps to create a seamless jump cut.

| Step | Notes |
| :--- | :--- |
| **1) Select Camera** | Choose the animated camera you want to render with the motion blur fix applied.<br>(Constraints and parent objects are natively supported!) |
| **2) Review Thresholds** | Go to `Properties ‣ Camera Data (Green Icon) ‣ Auto CutSmart ‣ Jump Cut Detection Dashboard`. The default **Location**, **Rotation**, and **Lens** thresholds typically work well. |
| **3) Run The Split** | Click the `Split Animation of: [Camera Name]` button. The addon will create two new cameras (e.g., `Camera.A`, `Camera.B`) and add markers to your timeline. |
| **4) Verify Markers** | Check the new camera markers in your timeline to verify they line up with your jump cuts. |

> [!TIP]
> 🛑 **To cancel** a running split operation, press the `Esc` key.

---

# Adjusting Detection Thresholds

Thresholds control how sensitive the addon is to camera movement.


**If a jump cut is missed:**  
<ul>
Your thresholds are too high. <strong>Decrease</strong> the <code>Location</code> or <code>Rotation</code> thresholds slightly.
</ul>

**If it splits at the wrong time:**
<ul>
Your thresholds are too low. <strong>Increase</strong> the <code>Location</code> or <code>Rotation</code> thresholds slightly.
</ul>

> [!TIP]
> **Pro-Tip:**  Don't guess your thresholds! Use the built-in **Threshold Inspector Dashboard** and click **Run Analysis** to instantly see visual readouts of every cut, along with one-click buttons to fix missed or false jumps. See the [Find Thresholds Fast](./6\)-Practical-Tips-&-Troubleshooting#find-thresholds-fast) section for details.

---

# Fixing Motion Blur on Other Objects

Sometimes, other objects in your scene can cause motion blur artifacts during a jump cut. To fix this:

1. Go to &nbsp; `Edit ‣ Preferences ‣ Add-ons ‣ Auto CutSmart ‣ Misc Options`
2. Enable `Set Scene Motionblur Keyframes`

This option automates the keyframing of the scene's motion blur position value. However, there are a few things to be aware of:

> [!IMPORTANT]
> This feature only works in **Blender 4.2 or newer** with the **Eevee** engine. 
> For older versions, you'll need to use the **Cycles** render engine.
> <br><br>
> When using **Cycles**, there are a few caveats. See [Custom Render Panel](./4\)-Custom-Render-Panel) for details.

---

Previous Page: ← [Installation](./1\)-Installation)

Next Page: → [Main Settings and UI](./3\)-Main-Settings-and-UI)