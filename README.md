# VibeIDE

> A single-file, AI-first IDE that runs in your browser. No install, no build step — just open `vibeide.html`.

VibeIDE is an experimental, single-page IDE that combines a code editor, a chat interface, and a memory engine in one HTML file. Bring your own keys (OpenAI / Anthropic) or run fully local with [Ollama](https://ollama.com).

---

## ✨ Features

- **One file, zero install** — open `vibeide.html` in Chrome and you're done.
- **Bring your own model** — OpenAI, Anthropic, or local Ollama.
- **Streaming chat** with SSE / NDJSON parsing.
- **Diff-based edits** — review every AI change before applying.
- **Multi-file workspaces** via the File System Access API.
- **AI memory** — preferences, patterns, vocabulary, and recent edits persist across sessions.
- **Python in the browser** via Pyodide.

---

## 🚀 Quick Start

1. Download or clone this repo.
2. Open `vibeide.html` in a Chromium-based browser (Chrome, Edge, Brave).
3. Click the settings icon, pick a provider, paste your API key (or point to your local Ollama).
4. Start chatting. Multiple files? Multiple blocks. The IDE handles the rest.

### AI Memory

Open the 🧠 panel (left activity bar) to see what the AI has learned:

- **Preferences** — your explicit rules
- **Patterns** — code styles detected
- **Identifiers** — your vocabulary
- **Recent edits** — what you've asked for

Tell the AI *"I prefer arrow functions and 2-space indentation"* and it remembers forever.

---

## 🏗 Architecture

VibeIDE is intentionally simple:

```
┌─────────────────────────────────────────────────┐
│                  vibeide.html                   │
│  ┌────────────────────────────────────────────┐ │
│  │  Ace Editor  │  Chat UI  │  Diff Modal     │ │
│  └────────────────────────────────────────────┘ │
│  ┌────────────────────────────────────────────┐ │
│  │  Provider Router (OpenAI/Anthropic/Ollama) │ │
│  │  Streaming SSE / NDJSON parsers            │ │
│  └────────────────────────────────────────────┘ │
│  ┌────────────────────────────────────────────┐ │
│  │  Memory Engine (regex-based indexing)      │ │
│  │  → preferences, patterns, vocab, decisions │ │
│  └────────────────────────────────────────────┘ │
│  ┌────────────────────────────────────────────┐ │
│  │  Storage: localStorage + File System API   │ │
│  └────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────┘
         ↓ HTTP
   ┌───────────┐  ┌───────────┐  ┌───────────┐
   │  OpenAI   │  │ Anthropic │  │  Ollama   │
   └───────────┘  └───────────┘  └───────────┘
```

### Dependencies (CDN-loaded, no install)

- [Ace Editor](https://ace.c9.io/) — syntax highlighting & editor
- [jsdiff](https://github.com/kpdecker/jsdiff) — diff visualization
- [Pyodide](https://pyodide.org/) — Python in the browser

---

## 🧪 Recommended Models

### For Ollama (local)

| Model | Size | Best for |
|-------|------|----------|
| `codestral:latest` | 12 GB | **Best code quality** (needs ≥16GB RAM) |
| `codellama:latest` | 3.8 GB | Solid coding model, balanced |
| `deepseek-coder:latest` | 776 MB | Fast on weak hardware |
| `llama3.2:latest` | 2 GB | Decent general + code |

> ⚠️ Avoid `deepseek-coder:1.3b` and tiny models — they fail to follow the file-edit format.

### For OpenAI

- `gpt-4o-mini` — cheap & fast (default)
- `gpt-4o` — best quality

### For Anthropic

- `claude-3-5-sonnet-20241022` — top-tier (default)
- `claude-3-5-haiku-20241022` — faster, cheaper

---

## ⚠️ Limitations & Caveats

- **API keys live in localStorage** — fine for personal/local use, **not safe for shared machines**. For production, proxy through a backend.
- **File System Access API** is Chromium-only.
- **No real package execution** — `npm install`, etc. don't work. Use the file as a scratchpad or pair it with a real terminal.
- **Context window limits** — workspaces over ~50 files may exceed model context. Memory helps, but isn't a full RAG yet.
- **No git integration** (yet — see roadmap).

---

## 🗺 Roadmap

- [ ] **Embedding-based semantic memory** (local embeddings via Transformers.js)
- [ ] **Git integration** (status, diff, commit via isomorphic-git)
- [ ] **Project-wide AI search** ("where is auth handled?")
- [ ] **`.vibeiderules` file** — project-level AI rules auto-loaded
- [ ] **Multi-cursor / agent mode** — AI plans multi-step edits
- [ ] **Export to GitHub Gist / share session links**
- [ ] **Themes** (light mode, custom palettes)
- [ ] **Plugin system** for custom AI tools

---

## 🤝 Contributing

PRs welcome! Since this is a single file, contribution is simple:

1. Fork the repo
2. Edit `vibeide.html`
3. Test in Chrome
4. Submit PR

Keep it simple — the **single-file constraint is intentional**. If a feature requires a build step, propose it as a fork or branch.

---

## 📜 License

MIT

---

## 💬 Inspiration & Thanks

- [Cursor](https://cursor.sh) for proving AI-first IDEs are the future
- [Continue.dev](https://continue.dev) for open-source inspiration
- [Ollama](https://ollama.com) for making local AI dead simple
- The single-file HTML community for showing what's possible

---

<div align="center">

**If you like this, drop a ⭐ — it really helps!**

Made with ☕ and an unreasonable love for vibe coding.

</div>
