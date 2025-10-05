<img alt="Banner Pannel" src="https://github.com/user-attachments/assets/9f9cede7-7038-46aa-8203-9b4bffa393e1" />

---

# 📷 **Auto CutSmart – Seamless Jump Cuts Addon**

## ✨ What is Auto CutSmart?

**Auto CutSmart** is a **free Blender addon** that solves the problem of harsh motion blur artifacts that happen during a **jump cut** (a camera instantly moving to a new position between frames).

Instead of a messy streak, the addon automatically manages the cut by splitting your animation across two dedicated cameras. This simple technique ensures Blender calculates motion blur correctly, giving you a clean, seamless transition.

| Harsh Artifact (Before) | Seamless Cut (After) |
| :---: | :---: |
| ![Before image](https://github.com/user-attachments/assets/ecbd548a-ccaf-4e57-8587-1618d07c8540) | ![After image](https://github.com/user-attachments/assets/63b14d38-9130-4170-8167-66693c05daed) |

---

## 🚀 **Getting Started**

If you’re brand new to Auto CutSmart, the best place to start is the **Quick Start Guide** which gets you up and running in minutes.

Next Page: → [Installation](./1\)-Installation)

Followed by: → [Quick Start Guide](./2\)-Quick-Start-Guide)

You can also watch the [Full Walkthrough Tutorial on YouTube](https://youtu.be/0FEZ09vCKDM?si=F6G-guGot9T_jbJC).


---

## 🧠 **The Simple Goal: How It Works**

The addon's core job is to automate three complex steps:

1.  **Detection:** It finds frames where the camera's movement (location or rotation) is greater than your set threshold.
2.  **Splitting:** It duplicates your camera into a **Camera A** and **Camera B** and splits the animation segments between them.
3.  **Switching:** It adds special **Timeline Markers** that automatically tell Blender to switch from Camera A to Camera B exactly at the cut frame, ensuring a perfect, motion-blur-free transition.

---

## Donate & Support

This addon is developed by **BolWaffy** and maintained on GitHub. Your feedback and support are highly appreciated!

* **Feedback & Bug Reports:** Use the official [GitHub Issue Tracker](https://github.com/BolWaffy/Automatic-Camera-Jump-Cut-Splitter/issues/new/choose).
* **Support Development:** Support continued development via [Ko-fi](https://www.google.com/search?q=https://ko-fi/) or [Gumroad](https://www.google.com/search?q=https://gumroad/).