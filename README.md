# 🎯 Quest Auto Helper

Automatically completes **Discord Quest tasks** (PLAY, WATCH, STREAM) directly from the **Discord desktop app (Electron)**.  
Developed by **아부 알훈 | Tommy**.

---

## 🚀 Overview

**Quest Auto Helper** is a lightweight JavaScript script that automates the process of completing all available Discord Quests.  
It identifies all active, incomplete quests and executes them automatically in sequence — no user interaction required.

---

## ⚙️ Features

- Detects all available **Discord Quests**.
- Automatically completes:
  - 🎮 **PLAY** quests
  - 📺 **WATCH** quests
  - 📡 **STREAM** quests
- Executes each quest in correct order.
- Works entirely from the **Discord app (Electron)** console.
- Logs progress and status updates in real-time.

---

## 🧠 How It Works

1. Verifies that you are running **Discord via Electron** (not a browser).
2. Accesses internal Discord modules to communicate with the Quest API.
3. Collects all valid and active quests.
4. Sorts and executes them automatically:
   - Sends `heartbeat` and `video-progress` API calls.
   - Simulates play, watch, and stream activity.
   - Waits realistic intervals between actions.

---

## 🪄 Usage

> ⚠️ This script works **only** inside the Discord app or any Electron-based client.

### Steps

1. Open your **Discord app (Desktop version)**.
2. Open the **Developer Console**:  
   Press `Ctrl + Shift + I` → switch to **Console** tab.
3. Paste the full script.
4. Press **Enter** to run.
5. The script will detect and automatically complete all available quests.

---
