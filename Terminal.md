# 🖥️💻 Terminal — Shortcut & Command Reference 🖥️💻

> 🏷️ **Covers:** 🟫 CMD &nbsp;·&nbsp; 🔵 PowerShell &nbsp;·&nbsp; 🟦 VS Code Terminal &nbsp;|&nbsp; 📅 **Updated:** 2026 &nbsp;|&nbsp; 🪟 **Windows**

---

## 📋🗂️ Table of Contents
- [🚪 Open Terminal](#-open-terminal)
- [🗂️ Navigation Commands](#️-navigation-commands)
- [📁 File & Folder Operations](#-file--folder-operations)
- [⚙️ Process Control](#️-process-control)
- [🔷 PowerShell Essentials](#-powershell-essentials)
- [🔶 CMD Essentials](#-cmd-essentials)
- [🟦 VS Code Terminal Tricks](#-vs-code-terminal-tricks)
- [⌨️ Keyboard Shortcuts Inside Terminal](#️-keyboard-shortcuts-inside-terminal)

---

## 🚪🔓 Open Terminal

| 🔑 Shortcut / Command | ⚡ Action |
|---|---|
| `Win + R` → type `cmd` ↵ | 🟫 Open **Command Prompt** |
| `Win + R` → type `powershell` ↵ | 🔵 Open **PowerShell** |
| `Win + X` → `I` | 🔵🛡️ Open PowerShell *(Admin)* |
| `` Ctrl + Shift + ` `` | 🟦 Open terminal **inside VS Code** |
| `Ctrl + Shift + T` *(in browser)* | 🌐 New browser terminal tab |
| `code .` | 🟦✨ Open current folder in **VS Code** |
| 🖱️ Right-click folder → *Open in Terminal* | 📂 Open terminal at that exact path |

---

## 🗂️🧭 Navigation Commands

| 💬 Command | ⚡ Action |
|---|---|
| `cd FolderName` | 📂➡️ Enter a folder |
| `cd ..` | 📂⬆️ Go **up** one level |
| `cd \` | 🏠 Go to **root** of drive |
| `cd /d D:\Projects` | 💽 Switch **drive AND directory** |
| `dir` 🟫 / `ls` 🔵 | 📋 List files in current folder |
| `dir /a` | 👁️ Show **hidden** files too |
| `cls` 🟫 / `Clear` 🔵 | 🧹 Clear screen |
| `pwd` 🔵 / `cd` *(alone)* 🟫 | 📍 Print **current path** |
| `tree` | 🌲 Show folder tree structure |

---

## 📁🗃️ File & Folder Operations

| 💬 Command | ⚡ Action |
|---|---|
| `mkdir FolderName` | 📁➕ Create new folder |
| `echo. > file.txt` 🟫 | 📄➕ Create empty file *(CMD)* |
| `New-Item file.txt` 🔵 | 📄➕ Create empty file *(PS)* |
| `copy src.txt dest.txt` 🟫 | 📋 Copy file *(CMD)* |
| `Copy-Item src dest` 🔵 | 📋 Copy file *(PS)* |
| `move file.txt NewFolder\` 🟫 | 🚚 Move file *(CMD)* |
| `Move-Item file NewFolder\` 🔵 | 🚚 Move file *(PS)* |
| `del file.txt` 🟫 | 🗑️ Delete file *(CMD)* |
| `Remove-Item file.txt` 🔵 | 🗑️ Delete file *(PS)* |
| `rmdir /s /q FolderName` 🟫 | 💣 Delete folder + contents *(CMD)* ⚠️ |
| `Remove-Item -Recurse -Force Folder` 🔵 | 💣 Delete folder *(PS)* ⚠️ |
| `type file.txt` 🟫 / `Get-Content file.txt` 🔵 | 👀 Read file content |
| `rename old.txt new.txt` 🟫 | 🏷️ Rename file *(CMD)* |

---

## ⚙️🔴 Process Control

| 🔑 Shortcut / Command | ⚡ Action |
|---|---|
| `Ctrl + C` | 🛑 **Stop / kill** running process |
| `Ctrl + Z` | ⏸️ Suspend process *(send to background)* |
| `tasklist` | 📋 List **all** running processes |
| `taskkill /IM python.exe /F` | 💀 Force-kill process by name |
| `exit` | 🚪 Exit terminal / close Python REPL |
| `exit 0` / `exit 1` | ✅ / ❌ Exit with success / error code |

---

## 🔷💙 PowerShell Essentials

| 💬 Command | ⚡ Action |
|---|---|
| `Get-Help <cmd>` | 📖 Show help for any command |
| `Get-ChildItem` / `ls` | 📋 List files |
| `Select-String -Path *.py -Pattern "def"` | 🔍 Search text in files *(like grep)* |
| `Get-Process` | ⚙️ List running processes |
| `Stop-Process -Name python` | 🛑 Stop a process by name |
| `$env:PATH` | 🌐 View PATH variable |
| `Set-ExecutionPolicy RemoteSigned` | 🔓 Allow scripts to run |
| `.\script.ps1` | ▶️ Run a PowerShell script |
| `Invoke-WebRequest -Uri <url>` | 🌍 Download from URL *(like wget)* |
| `Start-Process <app>` | 🚀 Launch an application |
| `Get-Date` | 📅 Show current date & time |
| `Measure-Command { <code> }` | ⏱️ Time a command |

---

## 🔶🟠 CMD Essentials

| 💬 Command | ⚡ Action |
|---|---|
| `ipconfig` | 🌐 Show IP address & network info |
| `ipconfig /flushdns` | 🧹 Clear **DNS cache** |
| `ping google.com` | 📡 Test internet connection |
| `tracert google.com` | 🗺️ Trace network route |
| `netstat -an` | 🔌 Show active connections |
| `systeminfo` | 🖥️ Full **system information** |
| `chkdsk` | 💽 Check disk for errors |
| `sfc /scannow` | 🔧 Scan & repair system files |
| `shutdown /s /t 0` | ⏻ **Shutdown** immediately |
| `shutdown /r /t 0` | 🔄 **Restart** immediately |
| `echo %USERNAME%` | 👤 Show current username |
| `hostname` | 🏷️ Show computer name |

---

## 🟦✨ VS Code Terminal Tricks

| 🔑 Shortcut / Command | ⚡ Action |
|---|---|
| `code .` | 🟦 Open **this folder** in VS Code |
| `code filename.py` | 📄 Open **specific file** in VS Code |
| `` Ctrl + ` `` | 🔁 Toggle terminal panel |
| `` Ctrl + Shift + ` `` | ➕ New terminal tab |
| `Ctrl + Shift + 5` | ✂️ Split terminal vertically |
| `Alt + ← / →` | 🔀 Switch between split panes |
| `Ctrl + C` | 🛑 Kill running process in terminal |

---

## ⌨️🎹 Keyboard Shortcuts Inside Terminal

| 🔑 Shortcut | ⚡ Action |
|---|---|
| `↑ / ↓` | 🕐 Scroll through **command history** |
| `Tab` | 🔮 **Autocomplete** path / command |
| `Ctrl + C` | 🛑 Cancel / stop current command |
| `Ctrl + A` | ⏮️ Move cursor to **start** of line |
| `Ctrl + E` | ⏭️ Move cursor to **end** of line |
| `Ctrl + L` | 🧹 Clear screen *(in-place)* |
| `Ctrl + R` | 🔍 Search command history *(PS/bash)* |
| `F7` | 📜 View command history list *(CMD)* |
| `Alt + F4` | ❌ Close terminal window |
| `Ctrl + ← / →` | 🔤 Move word by word on command line |

---

## 🎯⚡ Quick Reference Card

```
╔══════════════════════════════════════════════════════╗
║           🖥️ TERMINAL QUICK REFERENCE 🖥️             ║
╠══════════════════════════════════════════════════════╣
║  🚪 OPEN TERMINALS                                   ║
║  ─────────────────────────────────────────────────  ║
║  Win+R → cmd        🟫 Command Prompt                ║
║  Ctrl+Shift+`       🟦 VS Code Terminal              ║
║  code .             🟦 Open VS Code here             ║
║                                                      ║
║  🧭 NAVIGATE                                         ║
║  ─────────────────────────────────────────────────  ║
║  cd FolderName      📂 Enter folder                  ║
║  cd ..              ⬆️  Go up one level               ║
║  ls / dir           📋 List contents                 ║
║  pwd / cd           📍 Show current path             ║
║                                                      ║
║  🔑 MUST-KNOW CONTROLS                               ║
║  ─────────────────────────────────────────────────  ║
║  Ctrl+C             🛑 Stop anything running         ║
║  exit               🚪 Close REPL / terminal         ║
║  cls / Clear        🧹 Clean the screen              ║
║  ↑↓ arrows          🕐 Command history               ║
╚══════════════════════════════════════════════════════╝
```

---

> 📌 **Pin this file** &nbsp;|&nbsp; 🟫 CMD &nbsp;·&nbsp; 🔵 PowerShell &nbsp;·&nbsp; 🟦 VS Code Terminal &nbsp;|&nbsp; 🪟 Windows
