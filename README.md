# FreeCapPro 🎬

> **AI-Powered Video-to-3D Motion Capture & Game Animation Studio**  
> Turn any standard smartphone video into clean, game-ready 3D skeletal animations—100% locally on your PC with zero cloud uploads or expensive mocap suits.

![Platform](https://shields.io)
![Engine](https://shields.io)
![Processing](https://shields.io)
![License](https://shields.io)

---

## 📖 Overview

**FreeCapPro** is a lightweight, standalone desktop motion-capture tool built specifically for indie game developers, 3D animators, and solo creators. Instead of spending thousands of dollars on inertial mocap hardware or spending hours manually keyframing walk cycles, jumps, and combat moves, simply record yourself with your phone and let **FreeCapPro** extract full-body 3D skeletal tracking directly into your game pipeline.

Everything runs **locally on your machine**—no accounts, no subscriptions, no internet upload queues, and zero data collection.

---

## ✨ Key Features

* **🎥 Video-to-3D Pose Tracking:** Extracts 33 full-body 3D landmarks frame-by-frame from standard `.MP4` video clips using computer-vision pose estimation.
* **🦴 Real-Time 3D Rig Preview & Baking:** Watch your character rig mirror your movements in real time as frames are analyzed, baked, and smoothed.
* **🦶 Grounding & Floor-Lock Controls (`Pin to Floor`):** Toggle floor pinning on for grounded locomotion (walks, runs, idles) to eliminate foot sliding, or turn it off for aerial actions (jumps, flips, vaults).
* **🎮 Built for Indie Game Pipelines:** Designed to capture rapid prototypes, custom character animations, and dynamic action moves for engines like **Unity**, **Unreal Engine**, **Godot**, and **Blender**.
* **🔒 100% Local & Private:** All video decoding, pose inference, and rig baking happen directly on your own hardware. Your videos never leave your computer.
* **⚡ Zero Setup Standalone App:** Packaged as a self-contained Windows desktop application—just extract and double-click `FreeCapPro.exe`.

---

## 🚀 Getting Started (Windows)

### 1. Download
Grab the latest standalone build (`FreeCapPro-Win64.zip`) from the **[Releases](../../releases)** tab (or from the official **[itch.io Page](#)**).

### 2. Extract & Run
1. Right-click `FreeCapPro-Win64.zip` and select **Extract All...**
2. Open the extracted folder and double-click **`FreeCapPro.exe`**.
3. Load your `.MP4` video clip, adjust your rigging options, and click **Make Animation From Video**.

> **Note:** On first launch, Windows SmartScreen may display an *"Unknown Publisher"* prompt because indie builds are not code-signed. Click **More info** → **Run anyway** to start the app.

---

## 🎯 Tips for Best Motion Capture Results

To get the cleanest, most accurate skeletal tracking from your phone recordings:

1. **Keep Your Full Body in Frame:** Leave extra headroom above you for jumps and keep your feet clearly visible on the floor throughout the entire clip.
2. **Use Good Lighting & 60 FPS:** Bright, even lighting and higher frame rates prevent motion blur on fast hand and foot movements.
3. **High Background Contrast:** Wear fitted clothing that contrasts clearly against your wall or floor so joint detection stays locked on.
4. **Use Standard `.MP4` (H.264):** For maximum compatibility on Windows, export or record your clips as standard `.MP4` files.

---

## 🛠️ Tech Stack

* **Desktop Shell:** Electron (Chromium + Node.js)
* **Pose Estimation:** MediaPipe Pose (33-Landmark 3D Skeletal Inference)
* **3D Viewport & Rigging:** HTML5 Canvas / WebGL 3D Pipeline

---

## 🔐 Privacy Policy

**FreeCapPro does not collect, store, transmit, or share any user data.**  
All video files and motion data are processed 100% locally in memory on your own computer.

---

## 📄 License

Distributed under the **MIT License**. See `LICENSE` for more information.
