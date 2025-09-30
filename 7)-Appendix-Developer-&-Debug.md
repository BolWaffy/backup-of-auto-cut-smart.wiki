# 🧑‍💻 Appendix: Developer & Debug

---

This section is for advanced users who need to examine the addon's internal logic, profiling, or troubleshooting output.

## 1. Debugging and Logging

The addon provides robust logging features for in-depth diagnostics.

### Enable Verbose Logging

To see detailed logs for troubleshooting:

1.  Go to **Edit** ▶ **Preferences** ▶ **Add-ons**.
2.  Find **Auto CutSmart** and click the **Debug Tab**.
3.  Enable **Enable Jump Detection Debug Output**.
4.  Set your desired **Log Print Method** (Info Panel or Console).

> [!TIP]
> **Info Panel** is recommended. The logs will appear in Blender’s **Info Editor** (often found in the *Scripting* workspace).

### Reprint Stored Logs

Logs from the **last run only** are stored internally.

* To view them again, go to the **Debug Tab** and click the **Reprint Stored Logs** button.

### Interpreting Debug Output

When debugging is active, the logs show a history of all evaluated keyframes.

| Symbol Pattern | Interpretation |
| :---- | :---- |
| `■ == [Frame: #] == ■` | Keyframe is considered a **Jumpframe**. |
| `○ xx [Frame: #] xx ○` | Keyframe is considered **NOT** a Jump Frame. |

## 2. Developer Secret Mode

These advanced settings are hidden by default and are only visible when the global Blender property `bpy.app.debug_value` is set to $20000$.

### How to Enable Debug Mode

1.  Open Blender's **Python Console** (in the *Scripting* workspace).
2.  Run this code: `bpy.app.debug_value = 20000`

> [!WARNING]
> `bpy.app.debug_value` is a **global setting**. Once enabled, it may affect other parts of Blender. Remember to set it back to `0` when you are finished: `bpy.app.debug_value = 0`.

### Hidden Settings Overview

Once enabled, you will find additional settings in the **Preferences** under the **Misc** and **Debug** tabs.

| Setting | Location | Purpose |
| :--- | :--- | :--- |
| **Show Stage Weights** | Misc Tab | Displays the dynamically calculated estimate of how much time each processing stage will take. Useful for performance diagnosis. |
| **Only Record Run Statistics** | Misc Tab | Records run data for the learning system **without** recalculating the heavy internal coefficients, improving performance during testing. |
| **Number of animation step iteration** | Misc Tab | Controls how many animation frame updates are forced to estimate the scene's complexity (redraw time) for the profiler. Higher values increase accuracy but add a small initial delay. |
| **Verbose Logging Levels** | Debug Tab | Toggles detailed logs (Level 1: Light Verbose, Level 2: High Verbose) for deep-level debugging. |

## 3. Diagnostics and Resources

### Profiler Data

The add-on’s internal learning system stores its dynamic performance data in a local configuration file named **`camera_split_learning.json`**. This file is used to continuously improve the progress bar accuracy.

### Sending Diagnostic Reports

If you encounter critical errors:

1.  Enable **FATAL Error Reporting** in the **Preferences** (Debug section).
2.  When an error occurs, click the **Report Issue** button in the log output. This opens the GitHub issue tracker and pre-populates the report with diagnostic information.

> [!IMPORTANT]
> The system automatically redacts sensitive data (like local file paths) for your privacy. You will also be given a choice to opt out of including specific information before submission.

### Final Resources

* **Project Repository**: For the latest updates, please visit the official [GitHub Repository](https://github.com/BolWaffy/Automatic-Camera-Jump-Cut-Splitter).
* **Feedback**: Please use the official [GitHub Issue Tracker](https://github.com/BolWaffy/Automatic-Camera-Jump-Cut-Splitter/issues/new/choose) for bug reports and suggestions.

---

I have now revised and restructured all your wiki pages according to our plan, incorporating your request to keep the valuable attention-grabbing blockquotes.

The manual now flows as follows:

1.  **HOME**
2.  **1) Installation**
3.  **2) Quick Start Guide** (Old Quick Start, moved to start)
4.  **3) Main Settings and UI** (Simplified Thresholds and Operation)
5.  **4) Add-on Preferences** (Consolidated global settings, Naming, and Decimation)
6.  **5) Practical Tips & Troubleshooting** (Main user support page)
7.  **6) Advanced: How The Split Works** (Old Detection Works, moved to the end)
8.  **7) Appendix: Developer & Debug** (Consolidated all hidden settings and resources)

Let me know if you have any further refinements or would like me to review a specific section in more detail!