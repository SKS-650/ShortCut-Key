# 🔀🌿 Git — Command Reference 🔀🌿

> 🏷️ **Covers:** ⚙️ Setup · 📅 Daily Workflow · 🌿 Branching · 🌍 Remote · ↩️ Undo &nbsp;|&nbsp; 📅 **Updated:** 2026

---

## 📋🗂️ Table of Contents
- [⚙️ Setup & Config](#️-setup--config)
- [🏗️ Create & Clone](#️-create--clone)
- [📅 Daily Workflow](#-daily-workflow)
- [🌿 Branching](#-branching)
- [🌍 Remote Repos](#-remote-repos)
- [↩️ Undo & Fix](#️-undo--fix)
- [🔍 Logs & Diff](#-logs--diff)
- [📦 Stash](#-stash)
- [🏷️ Tags](#️-tags)

---

## ⚙️🔧 Setup & Config

| 💬 Command | ⚡ Action |
|---|---|
| `git config --global user.name "Name"` | 👤 Set your **username** |
| `git config --global user.email "email"` | 📧 Set your **email** |
| `git config --list` | 📋 View **all** config settings |
| `git config --global core.editor "code --wait"` | 🟦 Set VS Code as **default editor** |

---

## 🏗️🆕 Create & Clone

| 💬 Command | ⚡ Action |
|---|---|
| `git init` | 🏗️ Initialize **new repo** in current folder |
| `git clone <url>` | 📥 Clone **remote repo** |
| `git clone <url> folder-name` | 📥📁 Clone into **specific folder** name |

---

## 📅🔄 Daily Workflow

| 💬 Command | ⚡ Action |
|---|---|
| `git status` | 👁️ Check what's **changed** |
| `git add file.py` | ➕ Stage a **specific file** |
| `git add .` | ✅ Stage **all** changes |
| `git add -p` | 🎯 Interactively stage **hunks** |
| `git commit -m "message"` | 📸 **Commit** staged changes |
| `git commit -am "message"` | ⚡ Stage tracked + commit in **one step** |
| `git push` | ⬆️🌍 Push to remote *(current branch)* |
| `git pull` | ⬇️🔄 Fetch + **merge** from remote |
| `git fetch` | 📡 Download changes **without merging** |

```
╔══════════════════════════════════════════════════╗
║           📅 TYPICAL DAILY LOOP 📅               ║
╠══════════════════════════════════════════════════╣
║  git pull            ⬇️ sync first               ║
║  ... make changes ...✏️                          ║
║  git status          👁️ see what changed         ║
║  git add .           ✅ stage all                ║
║  git commit -m "msg" 📸 snapshot                 ║
║  git push            ⬆️ upload to remote         ║
╚══════════════════════════════════════════════════╝
```

---

## 🌿🌱 Branching

| 💬 Command | ⚡ Action |
|---|---|
| `git branch` | 📋 List **all local** branches |
| `git branch -a` | 🌍 List all branches *(local + remote)* |
| `git branch branch-name` | 🌱 **Create** a new branch |
| `git checkout branch-name` | 🔀 **Switch** to a branch |
| `git checkout -b branch-name` | 🌱🔀 **Create AND switch** to new branch |
| `git switch branch-name` | 🔀 Switch branch *(modern syntax)* |
| `git switch -c branch-name` | 🌱🔀 Create + switch *(modern)* |
| `git merge branch-name` | 🔗 **Merge** branch into current |
| `git branch -d branch-name` | 🗑️ Delete branch *(safe)* |
| `git branch -D branch-name` | 💀 **Force delete** branch ⚠️ |
| `git rebase main` | 🔀 **Rebase** current branch onto main |

---

## 🌍📡 Remote Repos

| 💬 Command | ⚡ Action |
|---|---|
| `git remote -v` | 👁️ View **remote** connections |
| `git remote add origin <url>` | ➕ Add remote named `origin` |
| `git push -u origin main` | ⬆️🔗 Push & **set upstream** tracking |
| `git push origin branch-name` | ⬆️ Push a **specific branch** |
| `git pull origin main` | ⬇️ Pull from specific **remote/branch** |
| `git remote remove origin` | ❌ Remove remote connection |

---

## ↩️🔧 Undo & Fix

| 💬 Command | ⚡ Action |
|---|---|
| `git restore file.py` | ↩️ Discard changes in **working directory** |
| `git restore --staged file.py` | 📤 **Unstage** a file *(keep changes)* |
| `git reset HEAD~1` | ↩️ Undo **last commit** *(keep changes staged)* |
| `git reset --soft HEAD~1` | 🔙 Undo commit, **keep staged** |
| `git reset --hard HEAD~1` | 💀 Undo commit + **discard** changes ⚠️ |
| `git revert <commit-hash>` | 🔄 New commit that **undoes** a commit ✅ |
| `git clean -fd` | 🗑️ Remove **untracked** files & folders ⚠️ |
| `git commit --amend -m "new msg"` | ✏️ **Edit** last commit message |

> ⚠️ **Warning →** Commands marked with ⚠️ are **destructive**. Use with extreme caution!

---

## 🔍📊 Logs & Diff

| 💬 Command | ⚡ Action |
|---|---|
| `git log` | 📜 View **commit history** |
| `git log --oneline` | 📋 Compact **one-line** history |
| `git log --oneline --graph` | 🌳 Visual **branch graph** |
| `git log --author="Name"` | 👤 Filter **by author** |
| `git diff` | 🔍 Show **unstaged** changes |
| `git diff --staged` | 🔍✅ Show **staged** changes |
| `git diff branch1..branch2` | 🔍🌿 Compare **two branches** |
| `git show <commit-hash>` | 📋 Show **specific commit** details |
| `git blame file.py` | 👆 Show **who changed** each line |

---

## 📦🗃️ Stash

| 💬 Command | ⚡ Action |
|---|---|
| `git stash` | 📦 Save current changes **temporarily** |
| `git stash push -m "name"` | 📦🏷️ Stash with a **label** |
| `git stash list` | 📋 View **all stashes** |
| `git stash pop` | 📤 Apply latest stash + **remove it** |
| `git stash apply stash@{1}` | 📤 Apply specific stash *(keep it)* |
| `git stash drop stash@{1}` | 🗑️ Delete a specific stash |
| `git stash clear` | 🧹 Remove **all** stashes |

---

## 🏷️🔖 Tags

| 💬 Command | ⚡ Action |
|---|---|
| `git tag v1.0.0` | 🏷️ Create a **lightweight** tag |
| `git tag -a v1.0.0 -m "Release"` | 🏷️📝 Create **annotated** tag |
| `git push origin v1.0.0` | ⬆️🏷️ Push tag to remote |
| `git push --tags` | ⬆️🏷️🏷️ Push **all** tags |
| `git tag` | 📋 List all tags |
| `git tag -d v1.0.0` | 🗑️ Delete local tag |

---

## 🎯⚡ Git Cheatsheet

```
╔══════════════════════════════════════════════════════╗
║              🔀 GIT CHEATSHEET 🔀                    ║
╠══════════════════════════════════════════════════════╣
║  📅 ESSENTIAL DAILY                                  ║
║  ─────────────────────────────────────────────────  ║
║  git status           👁️ what changed?              ║
║  git add .            ✅ stage everything            ║
║  git commit -m "msg"  📸 save snapshot               ║
║  git push             ⬆️ upload to remote            ║
║  git pull             ⬇️ sync from remote            ║
║                                                      ║
║  🌿 BRANCHES                                         ║
║  ─────────────────────────────────────────────────  ║
║  git checkout -b feat 🌱 new branch + switch         ║
║  git merge feat       🔗 merge into current          ║
║  git branch -d feat   🗑️ cleanup after merge         ║
║                                                      ║
║  ↩️ UNDO                                             ║
║  ─────────────────────────────────────────────────  ║
║  git restore file.py  ↩️ discard changes             ║
║  git reset HEAD~1     🔙 undo last commit            ║
║  git revert <hash>    ✅ safe public undo            ║
╚══════════════════════════════════════════════════════╝
```

---

> 📌 **Pin this file** &nbsp;|&nbsp; 🔀 Git 2.x &nbsp;|&nbsp; 🐙 GitHub &nbsp;·&nbsp; 🦊 GitLab &nbsp;·&nbsp; 🪣 Bitbucket
