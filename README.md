# Claude Code Browser Automation — 3 Ways

Three different ways to give [Claude Code](https://claude.com/product/claude-code) a real browser. Same job, same prompt, three setups, so you can compare them directly and pick the one that fits how you work.

📺 Full walkthrough: [@RenatoDinisAI](https://www.youtube.com/@RenatoDinisAI)

## The three approaches

| Tool | Think of it as | Best for |
|---|---|---|
| **Claude in Chrome** (extension) | A helper sitting at your own computer | Reusing your logins, testing your own web apps, watching it work live |
| **Playwright MCP** | A separate office with a binder of buttons | Repeatable automation, CI/CD pipelines, mature testing |
| **agent-browser** (Vercel) | A walkie-talkie — short command, short answer | Everyday lookups inside Claude Code, low token use |

## Which one should you pick?

Two questions:

1. **Do you need your own logins, or are you testing your own web app?**
   → Yes: use the **Chrome extension**.
2. **Will it run on a server, or is it a repeatable automation?**
   → Yes: use **Playwright MCP**.
3. **Neither?**
   → Use **agent-browser** — light, fast, and the cheapest on tokens for everyday jobs.

## The demo

Every tool runs the same job against an *archived* Wikipedia page (archived on purpose, so the page never changes between runs and the three results stay comparable):

> Open the Wikipedia Top 25 Report, take the top 5 articles, open each one, and save a digest — title, link, and a 2-sentence summary for each — to the shared `outputs/` folder.

The full prompt is in [`PROMPT.md`](PROMPT.md).

## Folder layout

```
.
├── extension/        # Claude in Chrome — run claude --chrome from here
├── playwright-mcp/   # Playwright MCP — set up once, then restart the session
├── agent-browser/    # agent-browser — set up once, then restart the session
└── outputs/          # all three digests land here so you can diff them
```

Scaffold it yourself with:

```bash
mkdir -p extension playwright-mcp agent-browser outputs
```

Each tool gets its own subfolder so the three setups never step on each other, and every digest lands in the shared `outputs/` folder in the same format.

## Prerequisites

- **Claude Code** installed and working.
- **A paid Claude plan** — the Chrome extension does not work on the free tier. Check yours at https://claude.ai → Settings → Usage.
- **Google Chrome** (or Edge) for the extension; Chrome for the other two.

## Setup, per tool

- [extension/](extension/) — Claude in Chrome
- [playwright-mcp/](playwright-mcp/) — Playwright MCP
- [agent-browser/](agent-browser/) — agent-browser (Vercel)

## Links

- Claude Code — https://claude.com/product/claude-code
- Claude in Chrome — https://claude.com/claude-for-chrome
- Playwright MCP — https://github.com/microsoft/playwright-mcp
- agent-browser — https://github.com/vercel-labs/agent-browser
