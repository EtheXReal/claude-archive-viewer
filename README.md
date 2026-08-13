# Claude Chat Archive 🗂️

**View, search and export your claude.ai data export — a single HTML file, 100% local & private.**

Got your data export from claude.ai (Settings → Privacy → Export Data) and ended up with a ZIP full of JSON you can't read? Drop the ZIP onto this page and your conversations are back — searchable, readable, and exportable to Markdown.

<p>
  <img src="screenshots/viewer-light.png" width="49%" alt="Light theme">
  <img src="screenshots/viewer-dark.png" width="49%" alt="Dark theme">
</p>

## ✨ Try it

**[▶ Live demo](https://ethexreal.github.io/claude-archive-viewer/)** — open the page, drop in your export ZIP. Nothing is uploaded anywhere; you can even disconnect from the internet first.

Or download [`index.html`](https://github.com/EtheXReal/claude-archive-viewer/raw/main/index.html) and double-click it. That's the whole app — one file, no build, no server, no dependencies.

Don't have an export handy? Try the bundled [sample data](sample-data/conversations.json).

## Features

- 📦 **Drop the ZIP directly** — no need to unzip; `conversations.json` is found and parsed automatically (multiple files & nested folders supported)
- 🔀 **Merge multiple exports** — drop several ZIPs/JSONs, duplicates are removed by conversation UUID (newest wins)
- 🔍 **Full-text search** across titles and message content
- 💬 **Faithful chat rendering** — Markdown, code blocks, tables, thinking blocks and tool calls shown in original order (collapsed by default)
- ⬇ **Export any conversation to Markdown** with one click
- 🌗 **Light / dark theme** (follows system, manual toggle, remembers your choice)
- 🌐 **English / 中文** UI (follows browser language, `?lang=en|zh` to override)
- 🔒 **Private by design** — pure client-side; zero network requests (JSZip is inlined, no CDNs)

## Self-host with your data baked in

Want to open your archive instantly without dropping files? Generate a `data.js` next to `index.html`:

```js
window.CLAUDE_DATA = [ /* the contents of your conversations.json */ ];
```

The viewer auto-loads it on start. (Keep that file private — it's your data.)

## URL parameters

| Param | Effect |
|---|---|
| `?lang=zh` / `?lang=en` | Force UI language |
| `?theme=dark` / `?theme=light` | Force theme |
| `#<conversation-uuid>` | Deep-link to a conversation |

## Tech notes

- One self-contained `index.html` (~110 KB, JSZip 3.10 inlined) — works offline, from `file://`, or any static host
- Handles the real export quirks: the `text` field mixes thinking into the body (this tool renders from ordered `content` blocks instead), and Artifacts appear as *"This block is not supported"* placeholders (replaced with a clean note — Artifact contents are not included in Anthropic's export, sadly)

## Contributing

Issues and PRs welcome — especially export-format changes (Anthropic updates the schema from time to time).

If this saved your chat history, a ⭐ helps others find it.

## 中文说明

把 claude.ai 导出的 **ZIP 压缩包直接拖进页面**就能还原所有对话：可搜索、可单条导出 Markdown，支持合并多个导出包并自动去重。**完全本地运行，数据不出本机**——单文件、无依赖、可离线使用。

获取导出数据：claude.ai → 设置 → 隐私 → 导出数据。

## License

[MIT](LICENSE) © EtheXReal
