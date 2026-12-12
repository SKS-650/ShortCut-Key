# 🐍⚡ Python — Command & Shortcut Reference 🐍⚡

> 🏷️ **Covers:** 🖥️ Terminal · 💬 REPL · 📦 pip · 🏖️ venv · 📓 Jupyter &nbsp;|&nbsp; 📅 **Updated:** 2026

---

## 📋🗂️ Table of Contents
- [🚀 Launch Python](#-launch-python)
- [💬 Python REPL](#-python-repl-interactive-shell)
- [▶️ Run Python Files](#️-run-python-files)
- [📦 pip — Package Manager](#-pip--package-manager)
- [🏖️ Virtual Environments](#️-virtual-environments)
- [📓 Jupyter Notebook](#-jupyter-notebook)
- [🔧 Useful One-Liners](#-useful-python-one-liners)
- [🟦 Python in VS Code](#-python-in-vs-code)

---

## 🚀✨ Launch Python

| 💬 Command | ⚡ Action |
|---|---|
| `python --version` | 🔍 Check installed **Python version** |
| `python3 --version` | 🔍 Check **Python 3** version |
| `python` | 💬 Enter **interactive REPL** in terminal |
| `python -c "print('hello')"` | ⚡ Run a **one-line** command directly |
| `where python` | 📍 Find Python path 🟫 *(CMD)* |
| `which python` | 📍 Find Python path 🔵 *(PS / bash)* |
| `py --version` | 🪟 Windows Python Launcher version |

---

## 💬🐍 Python REPL *(Interactive Shell)*

| 🔑 Command / Shortcut | ⚡ Action |
|---|---|
| `python` | 🟢 **Open** Python REPL |
| `exit()` | 🚪 **Exit** REPL → back to terminal |
| `quit()` | 🚪 Exit REPL *(same as exit())* |
| `Ctrl + C` | 🛑 **Force stop** / interrupt running code |
| `Ctrl + Z` then `Enter` | 🚪 Exit REPL *(Windows CMD style)* |
| `help(object)` | 📖 Show **documentation** for any object |
| `dir(object)` | 📋 List all **attributes / methods** |
| `type(variable)` | 🏷️ Check **variable type** |
| `↑ / ↓ arrows` | 🕐 Navigate **command history** in REPL |

---

## ▶️🏃 Run Python Files

| 💬 Command | ⚡ Action |
|---|---|
| `python file.py` | ▶️ **Run** a Python script |
| `python -m module_name` | 📦 Run a **module** as a script |
| `python -u file.py` | 📡 Run with **unbuffered** output |
| `python file.py > output.txt` | 💾 Run & **save output** to file |
| `python -i file.py` | 🔍 Run script then **drop into REPL** |
| `python -m pytest` | 🧪 Run all **tests** with pytest |
| `python -m pdb file.py` | 🐛 Run with **debugger** |

> 💡 **In VS Code →** Press `F5` to run &nbsp;|&nbsp; `Ctrl + F5` to run without debugger &nbsp;|&nbsp; ▶️ click top-right Run button

---

## 📦🛠️ pip — Package Manager

| 💬 Command | ⚡ Action |
|---|---|
| `pip install package` | 📥 Install a package |
| `pip install package==1.2.3` | 📥🔖 Install **specific version** |
| `pip uninstall package` | 🗑️ Remove a package |
| `pip list` | 📋 List **all** installed packages |
| `pip show package` | 🔍 Show package **details & version** |
| `pip freeze` | 🧊 List packages *(requirements format)* |
| `pip freeze > requirements.txt` | 💾 Export **dependencies** to file |
| `pip install -r requirements.txt` | 📥📋 Install from requirements file |
| `pip install --upgrade package` | ⬆️ **Upgrade** a package |
| `pip install --upgrade pip` | ⬆️🛠️ Upgrade **pip** itself |
| `pip check` | ✅ Verify **dependency** compatibility |
| `pip cache purge` | 🧹 Clear pip download cache |

---

## 🏖️🌴 Virtual Environments

| 💬 Command | ⚡ Action |
|---|---|
| `python -m venv env` | 🏗️ **Create** virtual environment named `env` |
| `env\Scripts\activate` | 🟢 **Activate** venv 🪟 *(Windows CMD/PS)* |
| `source env/bin/activate` | 🟢 Activate venv 🐧 *(bash/zsh)* |
| `deactivate` | 🔴 **Exit** virtual environment |
| `pip list` | 📋 View packages **inside** venv |
| `pip freeze > requirements.txt` | 💾 Save venv dependencies |

> 💡 **Always** activate your venv 🟢 before installing packages for a project!

```
╔══════════════════════════════════════════════════╗
║           🌴 VENV WORKFLOW 🌴                    ║
╠══════════════════════════════════════════════════╣
║  python -m venv env         🏗️ create            ║
║  env\Scripts\activate       🟢 activate          ║
║  pip install <whatever>     📥 install           ║
║  pip freeze > req.txt       💾 save deps         ║
║  deactivate                 🔴 done              ║
╚══════════════════════════════════════════════════╝
```

---

## 📓🟡 Jupyter Notebook

### 🚀 Launch Commands

| 💬 Command | ⚡ Action |
|---|---|
| `jupyter notebook` | 🌐 Open **Jupyter** in browser |
| `jupyter lab` | 🌐✨ Open **JupyterLab** *(modern UI)* |
| `jupyter notebook --no-browser` | 🖥️ Start server without opening browser |
| `Ctrl + C` *(in terminal)* | 🛑 **Stop** Jupyter server |

### ⌨️ Jupyter Cell Shortcuts

| 🔑 Shortcut | ⚡ Action |
|---|---|
| `Shift + Enter` | ▶️⬇️ Run cell & **move to next** |
| `Ctrl + Enter` | ▶️ Run cell & **stay** |
| `Alt + Enter` | ▶️➕ Run cell & **insert new below** |
| `A` *(command mode)* | ⬆️➕ Insert cell **above** |
| `B` *(command mode)* | ⬇️➕ Insert cell **below** |
| `D D` *(command mode)* | 🗑️ **Delete** cell |
| `M` *(command mode)* | 📝 Change to **Markdown** cell |
| `Y` *(command mode)* | 💻 Change to **Code** cell |
| `Esc` | 🔵 Enter **command mode** |
| `Enter` | ✏️ Enter **edit mode** |
| `Ctrl + S` | 💾 Save notebook |
| `Ctrl + Z` | ↩️ Undo in cell |
| `Tab` | 🔮 **Autocomplete** |
| `Shift + Tab` | 📖 Show function **signature / docs** |
| `Ctrl + Shift + -` | ✂️ **Split** cell at cursor |

---

## 🔧⚡ Useful Python One-Liners

| 💬 Command | ⚡ Action |
|---|---|
| `python -m http.server 8000` | 🌐 Start simple **HTTP server** in folder |
| `python -m json.tool file.json` | 🎨 Pretty-print a **JSON file** |
| `python -m zipfile -e archive.zip .` | 📦 Extract a **zip file** |
| `python -m timeit "code"` | ⏱️ **Time** a code snippet |
| `python -m pdb file.py` | 🐛 Run with **debugger** |
| `python -m pytest` | 🧪 Run **tests** with pytest |
| `python -m pip` | 📦 Explicit pip through python |
| `python -m venv env` | 🌴 Create **virtual environment** |

---

## 🟦🐍 Python in VS Code

| 🔑 Shortcut | ⚡ Action |
|---|---|
| `F5` | ▶️🐛 **Run / Debug** current file |
| `Ctrl + F5` | ▶️ Run **without** debugger |
| `Shift + Enter` | ▶️ Run **selection** in terminal |
| `F9` | 🔴 Toggle **breakpoint** |
| `F10` | ⏭️ **Step over** *(debug)* |
| `F11` | ⤵️ **Step into** *(debug)* |
| `Shift + F11` | ⤴️ **Step out** *(debug)* |
| `Ctrl + Shift + P` → *Python: Select Interpreter* | 🐍 Switch Python **version / venv** |
| `Ctrl + Shift + P` → *Jupyter: Create New Notebook* | 📓 New **Jupyter** notebook in VS Code |

---

## 🎯⚡ Daily Python Workflow

```
╔══════════════════════════════════════════════════════╗
║           🐍 DAILY PYTHON WORKFLOW 🐍                ║
╠══════════════════════════════════════════════════════╣
║  🏗️ START A PROJECT                                  ║
║  ─────────────────────────────────────────────────  ║
║  mkdir myproject ; cd myproject                      ║
║  python -m venv env                                  ║
║  env\Scripts\activate       🟢                       ║
║  code .                     🟦 open VS Code          ║
║                                                      ║
║  ▶️ RUN & TEST                                        ║
║  ─────────────────────────────────────────────────  ║
║  python file.py             ▶️ run script            ║
║  python                     💬 open REPL             ║
║  Ctrl+C                     🛑 stop anything         ║
║  exit()                     🚪 leave REPL            ║
║                                                      ║
║  📦 PACKAGES                                         ║
║  ─────────────────────────────────────────────────  ║
║  pip install x              📥 install               ║
║  pip freeze > req.txt       💾 save deps             ║
║  pip install -r req.txt     📋 restore deps          ║
╚══════════════════════════════════════════════════════╝
```

---

> 📌 **Pin this file** &nbsp;|&nbsp; 🐍 Python 3.x &nbsp;·&nbsp; 📦 pip &nbsp;·&nbsp; 🌴 venv &nbsp;·&nbsp; 📓 Jupyter
