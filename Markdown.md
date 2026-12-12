# ✍️📝 Markdown — Syntax Reference ✍️📝

> 🏷️ **Covers:** 🐙 GitHub Flavored Markdown &nbsp;·&nbsp; 🟦 VS Code Preview &nbsp;·&nbsp; 🔮 Obsidian &nbsp;|&nbsp; 📅 **Updated:** 2026

---

## 📋🗂️ Table of Contents
- [🔤 Headings](#-headings)
- [🖊️ Text Formatting](#️-text-formatting)
- [📃 Lists](#-lists)
- [🔗 Links & Images](#-links--images)
- [📊 Tables](#-tables)
- [💻 Code](#-code)
- [💬 Blockquotes & Callouts](#-blockquotes--callouts)
- [➖ Horizontal Rules & Misc](#-horizontal-rules--misc)
- [✅ Task Lists & Emojis](#-task-lists--emojis)
- [⌨️ VS Code Markdown Shortcuts](#️-vs-code-markdown-shortcuts)

---

## 🔤📐 Headings

```markdown
# 🏆 H1 — Page Title
## 📂 H2 — Section
### 📁 H3 — Subsection
#### 📄 H4 — Sub-subsection
##### 📌 H5
###### 🔹 H6
```

> 💡 **Tip →** Use `#` through `######` &nbsp;|&nbsp; Always leave a space after `#`

---

## 🖊️✨ Text Formatting

| ⌨️ Syntax | 👁️ Result | 💡 Use For |
|---|---|---|
| `**bold**` | **bold** | 🔴 Important terms |
| `*italic*` | *italic* | 📖 Emphasis |
| `***bold italic***` | ***bold italic*** | ⚡ Strong emphasis |
| `~~strikethrough~~` | ~~strikethrough~~ | ❌ Deleted content |
| `` `inline code` `` | `inline code` | 💻 Commands, vars |
| `> blockquote` | *indented block* | 💬 Quotes, notes |
| `\*escaped\*` | literal `*` | 🔧 Escape special chars |

---

## 📃🗒️ Lists

**🔵 Unordered:**
```markdown
- 🍎 Item one
- 🍊 Item two
  - 🔹 Nested item (2 spaces indent)
    - 🔸 Deeper nest (4 spaces)
```

**🔢 Ordered:**
```markdown
1. 🥇 First
2. 🥈 Second
3. 🥉 Third
```

**✅ Task List:**
```markdown
- [x] ✅ Completed task
- [ ] ⬜ Pending task
- [ ] ⬜ Another item
```

---

## 🔗🖼️ Links & Images

```markdown
🔗 [Link text](https://example.com)
🔗 [Link with title](https://example.com "Hover title")

🖼️ ![Alt text](image.png)
🖼️ ![Alt text](https://url/image.png "Optional title")

📌 Reference-style:
[Link][ref]
[ref]: https://example.com
```

---

## 📊🗃️ Tables

```markdown
| 📋 Column 1 | 📋 Column 2 | 📋 Column 3 |
|---|---|---|
| ✅ Row 1   | 📄 Data    | 📄 Data    |
| ✅ Row 2   | 📄 Data    | 📄 Data    |

🎯 Alignment:
| ⬅️ Left | ↔️ Center | ➡️ Right |
|:---|:---:|---:|
| text | text | text |
```

| ⬅️ Left Aligned | ↔️ Center Aligned | ➡️ Right Aligned |
|:---|:---:|---:|
| 📄 text | 📄 text | 📄 text |

---

## 💻🖥️ Code

**🔹 Inline:**
```markdown
Use `git status` to check state.
Run `python --version` to verify.
```

**🔷 Fenced Block:**
````markdown
```python
🐍 def hello():
    print("Hello, World!")
```
````

**🏷️ Supported language tags:**

| 🏷️ Tag | 💡 Language |
|---|---|
| `python` 🐍 | Python |
| `js` / `javascript` 🟡 | JavaScript |
| `ts` / `typescript` 🔵 | TypeScript |
| `html` 🟠 | HTML |
| `css` 🎨 | CSS |
| `json` 📋 | JSON |
| `bash` / `shell` 🖥️ | Shell / Bash |
| `sql` 🗄️ | SQL |
| `yaml` ⚙️ | YAML |
| `markdown` / `md` ✍️ | Markdown |

---

## 💬🗣️ Blockquotes & Callouts

```markdown
> 💬 Simple blockquote

> 🔵 Nested:
>> 🟡 Inner level
>>> 🟠 Even deeper

> 💡 **Note:** Callout-style tip using bold inside a quote.
> ⚠️ **Warning:** Something to watch out for.
> 🚨 **Error:** Something went wrong.
> ✅ **Success:** Operation completed.
```

---

## ➖🔧 Horizontal Rules & Misc

```markdown
---        ➖ horizontal rule (3+ dashes)
***        ✳️ also works
___        🔲 also works

&nbsp;     🔲 non-breaking space
<br>       ↩️ line break (HTML)
<!-- 💬 comment -->   🫥 HTML comment (hidden in render)
```

---

## ✅🎉 Task Lists & Emojis

```markdown
✅ Completed:   - [x] Done
⬜ Pending:     - [ ] To do

🎉 :tada:    🔥 :fire:    ✅ :white_check_mark:
⚠️ :warning: 💡 :bulb:   ⭐ :star:   🚀 :rocket:
❌ :x:       💎 :gem:    📌 :pushpin: 🎯 :dart:
```

> 💡 **Emoji shortcodes** work natively on 🐙 GitHub and many editors

---

## ⌨️🟦 VS Code Markdown Shortcuts

| 🔑 Shortcut | ⚡ Action |
|---|---|
| `Ctrl + Shift + V` | 👁️ Preview **Markdown** in VS Code |
| `Ctrl + K  V` | 👁️➡️ Open preview **side-by-side** |
| `Ctrl + B` | 🅱️ **Bold** selected text *(with extension)* |
| `Ctrl + I` | *I* **Italic** selected text *(with extension)* |

---

## 🎯⚡ Quick Reference

```
╔══════════════════════════════════════════════════════╗
║          ✍️ MARKDOWN QUICK REFERENCE ✍️               ║
╠══════════════════════════════════════════════════════╣
║  🖊️ INLINE FORMATTING                                ║
║  ─────────────────────────────────────────────────  ║
║  **bold**          🅱️ bold                           ║
║  *italic*          📖 italic                         ║
║  `code`            💻 inline code                    ║
║  ~~strike~~        ❌ strikethrough                  ║
║  [text](url)       🔗 hyperlink                      ║
║  ![alt](img.png)   🖼️ image                          ║
║                                                      ║
║  🏗️ STRUCTURE                                        ║
║  ─────────────────────────────────────────────────  ║
║  # H1  ## H2  ### H3    🔤 headings                  ║
║  - item  or  1. item    📋 lists                     ║
║  | col | col |          📊 tables                    ║
║  ---                    ➖ divider                   ║
║  > quote               💬 blockquote                 ║
║  ```lang ... ```        💻 code block                ║
╚══════════════════════════════════════════════════════╝
```

---

> 📌 **Pin this file** &nbsp;|&nbsp; 🐙 GitHub &nbsp;·&nbsp; 🟦 VS Code &nbsp;·&nbsp; 🔮 Obsidian &nbsp;·&nbsp; 📝 Notion compatible
