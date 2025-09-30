# 🚀 2) Quick Start Guide

---

This guide gets you from a keyframed camera to a seamless jump cut in four simple steps. This is the fastest way to use the addon.

## 1. Prerequisites and Setup

Before running the split, ensure the following conditions are met:

* **Installation:** The addon must be installed and enabled. If not, follow the [1) Installation](./1\)-Installation) page.
* **Camera Selected:** You must **select a single camera** in your scene that already has animation keyframes on it.

## 2. The 4-Step Workflow

Follow this sequence after setting up your scene:

| Step | Action | Location | Notes |
| :---: | :--- | :--- | :--- |
| **1.** | **Select Camera** | Select your animated camera object. | The addon only runs on selected, animated cameras. |
| **2.** | **Review Thresholds** | **Properties** ▶ **Camera Data** (Green Icon) ▶ **Auto CutSmart**. Check the **Location**, **Rotation**, and **Lens** thresholds. | Defaults usually work, but check the next section if you miss a cut. |
| **3.** | **Run The Split** | Click the main button: **Split Animation of: [Camera Name]** | The process creates two new cameras (e.g., `Camera.A`, `Camera.B`) and adds timeline markers. |
| **4.** | **Verify Markers** | Check your Timeline (Marker Bar). | Look for alternating camera markers at the exact frames where your jump cut occurs. |

> [!TIP]
> 🛑 **To cancel a running operation cleanly, press the `Esc` key.** The addon is designed to restore the scene's prior state when cancelled.

---

## 3. Adjusting Detection Thresholds

The thresholds determine how large a camera change must be to be registered as a 'jump cut.' Getting these right is key to success.

### Location
The minimum distance (in Blender units) the camera must move. (Default: $2.0$)

### Rotation
The minimum angle difference (in degrees) in Euler rotation. (Default: $10.0^\circ$)

### Lens
The minimum focal length change (in millimeters) for perspective cameras. (Default: $10.0$)

### Troubleshooting Thresholds

**If the addon misses a jump cut:**
Your thresholds are likely **too high**.

> [!TIP]
> **Decrease** the relevant threshold slightly. If the camera rotated but didn't move, only decrease **Rotation**.

**If the addon splits at a minor movement (false positive):**
Your thresholds are likely **too low**, making the addon too sensitive.

> [!WARNING]
> **Increase** the values for **Location** or **Rotation** slightly to filter out subtle camera motion.

> [!TIP]
> **Avoid Trial and Error:** Enable the **Jump Detection Debug Output** for convenience. This displays the exact per-frame difference values, which helps you quickly find and set the best thresholds to get the job done faster. See [Advanced: How The Split Works](./6\)-Advanced-How-The-Split-Works) for details on the output.

---

## 4. One Critical Optional Setting

If you are using **Motion Blur** in your scene, you must enable this setting to prevent artifacts caused by *other objects* in the scene snapping at the cut frame.

### Set Scene Motionblur Keyframes

This option, found in **Preferences**, automates the setup of scene-level motion blur.

1.  Go to **Edit** ▶ **Preferences** ▶ **Add-ons**.
2.  Find **Auto CutSmart** and expand its settings.
3.  Under the **Misc. Options** section, enable **Set Scene Motionblur Keyframes**.

> [!IMPORTANT]
> This feature only works properly in **Blender 4.2 or newer** for the Eevee render engine. If you are on an older version of Blender, you must use the Cycles render engine.

---

### Navigation

Previous Page: ← [1) Installation](./1\)-Installation)

Next Page: → [3) Main Settings and UI](./3\)-Main-Settings-and-UI)