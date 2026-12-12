# 🟡📓 Google Colab — Shortcut Key Reference 🟡📓

> 🏷️ **Platform:** 🌐 Browser *(Chrome / Edge)* &nbsp;|&nbsp; ☁️ Cloud GPU/TPU Notebooks &nbsp;|&nbsp; 📅 **Updated:** 2026

---

## 📋🗂️ Table of Contents
- [▶️ Cell Execution](#️-cell-execution)
- [📝 Cell Management](#-cell-management)
- [🧭 Navigation](#-navigation)
- [✏️ Editing & Code](#️-editing--code)
- [⚡ Runtime Control](#-runtime-control)
- [🔧 Commands Inside Cells](#-useful-commands-inside-cells)
- [📌 Colab-Specific Tips](#-colab-specific-tips)

---

## ▶️🚀 Cell Execution

| 🔑 Shortcut | ⚡ Action |
|---|---|
| `Ctrl + Enter` | ▶️ Run current cell & **stay** |
| `Shift + Enter` | ▶️⬇️ Run current cell & **move next** |
| `Alt + Enter` | ▶️➕ Run current cell & **insert new below** |
| `Ctrl + F9` | ▶️▶️ Run **all** cells |
| `Ctrl + F8` | ▶️⬆️ Run all cells **before** current |
| `Ctrl + Shift + Enter` | ▶️➕ Run cell & **insert below** |

---

## 📝🗒️ Cell Management

| 🔑 Shortcut | ⚡ Action |
|---|---|
| `Ctrl + M  B` | ⬇️➕ Insert code cell **below** |
| `Ctrl + M  A` | ⬆️➕ Insert code cell **above** |
| `Ctrl + M  D` | 🗑️ **Delete** current cell |
| `Ctrl + M  Z` | ↩️ **Undo** delete cell |
| `Ctrl + M  Y` | 💻 Change cell to **Code** |
| `Ctrl + M  M` | 📝 Change cell to **Markdown** |
| `Ctrl + M  S` | 💾 **Save** notebook |
| `Ctrl + M  L` | 🔢 Toggle **line numbers** in cell |
| `Ctrl + M  H` | ❓ Show **all shortcuts** |
| `Ctrl + M  P` | 🔍 Find and **replace** |

---

## 🧭🗺️ Navigation

| 🔑 Shortcut | ⚡ Action |
|---|---|
| `↑ / ↓` *(command mode)* | 🧭 Move between **cells** |
| `Enter` | ✏️ Enter **edit mode** *(into cell)* |
| `Escape` | 🔵 Enter **command mode** *(exit cell)* |
| `Ctrl + Home` | ⏫ Go to **first** cell |
| `Ctrl + End` | ⏬ Go to **last** cell |
| `Ctrl + Shift + P` | 🎛️ Open **command palette** |

---

## ✏️🧠 Editing & Code

| 🔑 Shortcut | ⚡ Action |
|---|---|
| `Tab` | 🔮 **Autocomplete** variable / method |
| `Shift + Tab` | 📖 Show **function signature** / docstring |
| `Ctrl + /` | 💬 **Comment** / uncomment line |
| `Ctrl + D` | 🔎 Select **next occurrence** of word |
| `Alt + Click` | 🖱️➕ Add **multiple cursors** |
| `Ctrl + Z` | ↩️ Undo |
| `Ctrl + Y` | ↪️ Redo |
| `Ctrl + A` | ✅ Select **all** in cell |
| `Ctrl + F` | 🔍 Find in cell |
| `Ctrl + H` | 🔄 Find & **replace** in cell |

---

## ⚡🔋 Runtime Control

| 🔑 Shortcut / Action | ⚡ Result |
|---|---|
| `Runtime → Run all` | ▶️▶️ Execute **entire** notebook |
| `Runtime → Restart runtime` | 🔄 Fresh kernel, **variables cleared** 🧹 |
| `Runtime → Restart and run all` | 🔄▶️ Clean slate + run **everything** |
| `Runtime → Interrupt execution` | 🛑 **Stop** current running cell |
| `Ctrl + M  I` | 🛑 **Interrupt** *(keyboard shortcut)* |
| `Runtime → Change runtime type` | 🖥️ Switch **CPU / GPU / TPU** |

---

## 🔧💡 Useful Commands Inside Cells

| 💬 Command | ⚡ Action |
|---|---|
| `!pip install package` | 📥 Install a **package** |
| `!pip install package --quiet` | 📥🤫 Install **silently** |
| `!git clone <url>` | 📥 **Clone** a git repo |
| `!ls` / `!dir` | 📋 List **files** in current directory |
| `%cd /content/folder` | 📂 Change **working directory** |
| `%pwd` | 📍 Print **working directory** |
| `%matplotlib inline` | 📈 Show **plots inside** notebook |
| `%timeit code` | ⏱️ **Time** a one-liner |
| `%%time` | ⏱️ **Time** entire cell |
| `%load_ext autoreload` | 🔄 Auto-reload **modules** on change |
| `from google.colab import drive` | ☁️ Import **Drive** module |
| `drive.mount('/content/drive')` | 🔗 **Mount** Google Drive |
| `from google.colab import files` | 📁 Import **files** module |
| `files.upload()` | ⬆️ **Upload** local file to Colab |
| `files.download('file.csv')` | ⬇️ **Download** file from Colab |

---

## 📌💎 Colab-Specific Tips

```
╔══════════════════════════════════════════════════════╗
║          🟡 COLAB PRO TIPS 🟡                        ║
╠══════════════════════════════════════════════════════╣
║  ⏳ RUNTIME TIPS                                     ║
║  ─────────────────────────────────────────────────  ║
║  ⚠️  Free tier disconnects after ~90 min idle       ║
║  🖱️  Keep tab active to avoid session timeout       ║
║  💾  Save to Drive frequently (Ctrl+S)              ║
║  🎮  T4 GPU: Runtime → Change runtime type          ║
║                                                      ║
║  ☁️ MOUNT GOOGLE DRIVE                               ║
║  ─────────────────────────────────────────────────  ║
║  from google.colab import drive                      ║
║  drive.mount('/content/drive')                       ║
║  📁 Files at: /content/drive/MyDrive/               ║
║                                                      ║
║  📦 INSTALL & USE PACKAGES                          ║
║  ─────────────────────────────────────────────────  ║
║  !pip install package-name   📥 install             ║
║  import package_name         📦 use                 ║
║  ⚠️  Reinstall after each session restart           ║
╚══════════════════════════════════════════════════════╝
```

---

## 🎯⚡ Quick Shortcut Card

```
╔══════════════════════════════════════════════════════╗
║          📓 COLAB QUICK SHORTCUTS 📓                 ║
╠══════════════════════════════════════════════════════╣
║  ▶️ RUN CELLS                                        ║
║  ─────────────────────────────────────────────────  ║
║  Shift+Enter     ▶️⬇️ Run & go next                  ║
║  Ctrl+Enter      ▶️ Run & stay                       ║
║  Ctrl+F9         ▶️▶️ Run all                         ║
║  Ctrl+M I        🛑 Interrupt                        ║
║                                                      ║
║  📝 MANAGE CELLS                                     ║
║  ─────────────────────────────────────────────────  ║
║  Ctrl+M B        ⬇️➕ New cell below                 ║
║  Ctrl+M A        ⬆️➕ New cell above                 ║
║  Ctrl+M D        🗑️ Delete cell                     ║
║  Ctrl+M M        📝 Markdown cell                   ║
║  Ctrl+M Y        💻 Code cell                       ║
║                                                      ║
║  ✏️ EDIT IN CELL                                      ║
║  ─────────────────────────────────────────────────  ║
║  Tab             🔮 Autocomplete                     ║
║  Shift+Tab       📖 Docs / signature                 ║
║  Ctrl+/          💬 Comment line                     ║
╚══════════════════════════════════════════════════════╝
```

---

> 📌 **Pin this file** &nbsp;|&nbsp; 🟡 Google Colab &nbsp;·&nbsp; 📓 Jupyter-compatible &nbsp;|&nbsp; ☁️ GPU · TPU · CPU &nbsp;|&nbsp; 📅 Updated 2026
