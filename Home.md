<img alt="Banner Pannel" src="https://github.com/user-attachments/assets/9f9cede7-7038-46aa-8203-9b4bffa393e1" />

<img alt="Blender Icon Text" src="https://img.shields.io/badge/blender-%23F5792A.svg?style=for-the-badge&logo=blender&logoColor=white" height=27px>

---

# 📷 **Auto CutSmart – Seamless Jump Cuts Addon**

## ✨ What is Auto CutSmart?

**Auto CutSmart** is a **free Blender addon** that fixes the ugly motion blur you get during a "jump cut" (when a camera instantly moves to a new position).

Instead of a blurry mess, the addon splits your animation across two cameras. This simple trick ensures Blender calculates the motion blur correctly, giving you a clean, seamless transition between shots.

| Harsh Artifact (Before) | Seamless Cut (After) |
| :---: | :---: |
| ![Before image](https://github.com/user-attachments/assets/ecbd548a-ccaf-4e57-8587-1618d07c8540) | ![After image](https://github.com/user-attachments/assets/63b14d38-9130-4170-8167-66693c05daed) |

---

## 🚀 **Getting Started**

New to Auto CutSmart? Start with the **Quick Start Guide** to get up and running in minutes.

1. [Installation](./1\)-Installation)

2. [Quick Start Guide](./2\)-Quick-Start-Guide)

You can also watch the [Full Walkthrough Tutorial on YouTube](https://youtu.be/0FEZ09vCKDM?si=F6G-guGot9T_jbJC).

## 🧠 **How It Works**

The addon automates three main steps:

1.  **Detects Jumps:** It deeply scans your animation (evaluating local keyframes, world-space constraints, drivers, and parents) to find exact frames where the camera moves or rotates more than your set threshold.
2.  **Splits Animation:** It duplicates your camera (into "Camera A" and "Camera B") and divides the baked animation segments between them.
3.  **Switches Cameras:** It adds markers to your timeline that automatically switch between Camera A and Camera B at the exact moment of the cut. This creates a clean, motion-blur-free transition.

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





