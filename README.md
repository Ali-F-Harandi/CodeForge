# CodeForge — Web Code Editor

A fully-featured, single-file web code editor with syntax highlighting, multi-file tabs, file management, and **built-in code execution** for Python, JavaScript, TypeScript, HTML, and JSON—all running directly in the browser. No server, no build steps, no frameworks. Just one HTML file.

---

## ✨ Features

- 🎨 **Syntax Highlighting** for 20+ programming & markup languages (JavaScript, Python, HTML, CSS, Java, C++, Rust, Swift, and more) – powered by [highlight.js](https://highlightjs.org/) with theme switching.
- 📂 **Multi-File Tabs** – create, rename, delete, and switch between files. All files and unsaved changes are persisted in `localStorage`.
- 💾 **File Operations** – open local files, save/download files as `.txt` or original extension.
- 🔍 **Find & Replace** – with match counts, next/previous navigation, and replace all.
- ⌨️ **Smart Editing** – auto-indentation, bracket auto‑closing, configurable tab size (2/4/8 spaces), word wrap, and adjustable font size.
- 🖥️ **Run Code** (Python, JavaScript, TypeScript, HTML, JSON) directly in the browser:
  - **Python** via [Pyodide](https://pyodide.org/) (WebAssembly)
  - **JavaScript** in a sandboxed console
  - **TypeScript** compiled by the official TypeScript compiler
  - **HTML** preview in a sandboxed iframe
  - **JSON** validation & pretty‑printing
- 🎛️ **Customizable UI** – amber‑themed dark interface, collapsible sidebar, resizable panels, and 8 highlight.js themes to choose from.
- 📊 **Status Bar** – shows language, line/character count, cursor position, and current tab size.
- 📱 **Responsive** – works on desktops, tablets, and phones (sidebar collapses on small screens).

---

## 🚀 Try It Online

You can run the editor directly:

1. **Open the HTML file** – download or clone the repository and open `codeforge.html` in any modern browser.
2. **GitHub Pages** – simply push the file to a repository and enable GitHub Pages; the editor will be live.
   *Example:* `https://yourusername.github.io/codeforge/codeforge.html`

---

## ⌨️ Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl + N` | New file |
| `Ctrl + O` | Open file from disk |
| `Ctrl + S` | Save / download current file |
| `Ctrl + F` | Open find bar |
| `Ctrl + Shift + F` | Open find & replace |
| `Ctrl + Enter` | **Run** the current code |
| `Ctrl + Z` | Undo |
| `Ctrl + Y` or `Ctrl + Shift + Z` | Redo |
| `Ctrl + Tab` / `Ctrl + Shift + Tab` | Cycle through open tabs |
| `Tab` | Insert spaces (configurable) |
| `Shift + Tab` | Remove indentation |
| `Escape` | Close find panel, modals, or settings |

---

## 🌐 Supported Languages

### Syntax Highlighting (20+ languages)

| Category | Languages |
|----------|-----------|
| Web | JavaScript, TypeScript, HTML, CSS, JSON, XML |
| Systems | C, C++, Rust, Go |
| JVM / .NET | Java, Kotlin, C# |
| Scripting | Python, Ruby, PHP, Shell/Bash |
| Mobile | Swift |
| Data / Markup | SQL, YAML, Markdown |
| Other | Plain Text |

> Highlight.js can detect many more, including `bash`, `yaml`, `markdown`, etc.

### Code Execution

| Language | Can run? | Method |
|----------|----------|--------|
| Python | ✅ | CPython via Pyodide (WebAssembly) |
| JavaScript | ✅ | Sandboxed `new Function()` |
| TypeScript | ✅ | Transpiled to JS via the TypeScript CDN |
| HTML | ✅ | Rendered in a sandboxed `<iframe>` |
| JSON | ✅ | Validated & pretty-printed |
| Others | ❌ | Displayed only (not executable in browser) |

---

## 🛠️ Technology Stack

- **HTML5 / CSS3** (custom properties, flexbox, grid)
- **Vanilla JavaScript** (no frameworks)
- [Highlight.js](https://highlightjs.org/) – syntax highlighting
- [Font Awesome](https://fontawesome.com/) – icons
- [Google Fonts](https://fonts.google.com/) – JetBrains Mono & Instrument Sans
- [Pyodide](https://pyodide.org/) – Python runtime (loaded on demand)
- [TypeScript Compiler](https://www.typescriptlang.org/) – on‑the‑fly transpilation

Everything is loaded via CDN. No `npm install` required.
