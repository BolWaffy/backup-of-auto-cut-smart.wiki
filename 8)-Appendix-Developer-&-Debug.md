This section is for users who want to examine the addon's internal logic, profiling, or troubleshooting output.## 

# Developer Secret Mode

These advanced settings are hidden by default and are only visible when the global Blender property `bpy.app.debug_value` is set to $20000$.

### How to Enable Debug Mode

1.  Open Blender's **Python Console** (in the *Scripting* workspace).
2.  Run this code: `bpy.app.debug_value = 20000`

> [!WARNING]
> `bpy.app.debug_value` is a **global setting**. Once enabled, it may affect other parts of Blender. Remember to set it back to `0` when you are finished: `bpy.app.debug_value = 0`.

## Hidden Settings Overview

Once enabled, you will find additional settings in the **Preferences** under the **Misc** and **Debug** tabs.

| Setting | Location | Purpose |
| :--- | :--- | :--- |
| **Show Stage Weights** | Misc Tab | Displays the dynamically calculated estimate of how much time each processing stage will take. Useful for performance diagnosis. |
| **Only Record Run Statistics** | Misc Tab | Records run data for the learning system **without** recalculating the heavy internal coefficients, improving performance during testing. |
| **Number of animation step iteration** | Misc Tab | Controls how many animation frame updates are forced to estimate the scene's complexity (redraw time) for the profiler. Higher values increase accuracy but add a small initial delay. |
| **Verbose Logging Levels** | Debug Tab | Toggles detailed logs (Level 1: Light Verbose, Level 2: High Verbose) for deep-level debugging. |

# Extra

### Profiler Data

The add-on’s internal learning system stores its dynamic performance data in a local configuration file named **`camera_split_learning.json`**. This file is used to continuously improve the progress bar accuracy.

### Sending Diagnostic Reports

If you encounter critical errors:

1.  Enable **FATAL Error Reporting** in the **Preferences** (Debug section).
2.  When the addon encounters an unexpected and FATAL error, a window will pop-up asking you if you want to submit an report to the addons GitHub issue tracker. It will also ask if you want to save a log file to your computer so you can upload it to your GitHub issue ticket. 

> [!Note]
> The system automatically redacts sensitive data (like local file paths) for your privacy. You will also be given a choice to opt out of including specific information before saving the log file to your computer.

# Final Resources

---

## 💖 Support the Project

This addon is developed by **BolWaffy**. Your feedback and support are what keep development going!

### 💡 **Feedback & Issues**
* **Report a Bug / Suggest a Feature:** Use the official [GitHub Issue Tracker](https://github.com/BolWaffy/Automatic-Camera-Jump-Cut-Splitter/issues/new/choose).

### ☕ **Direct Support**
If Auto CutSmart saves you time, consider supporting continued development with a small contribution.

**Contribute on Buy Me a Coffee**  
<a href="https://buymeacoffee.com/bolwaffy" target="_blank">
  <img alt="Buy Me A Coffee" src="https://cdn.buymeacoffee.com/buttons/v2/arial-yellow.png" align="top" height="41px">
</a>

**Leave a tip on Gumroad**  
<a href="https://bolwaffy.gumroad.com/l/AutoCutSmart-SeamlessJumpCuts" target="_blank">
  <img alt="Leave a tip on Gumroad" src="https://github.com/user-attachments/assets/8ef75ecb-813a-45d2-9f40-52856988318f" align="top" height="41px">
</a>