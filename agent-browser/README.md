# agent-browser (Vercel)

A walkie-talkie. There's no binder at all — Claude sends a short command ("open this page", "read me the links") and hears back exactly what it asked for. The instructions only load when they're needed, so the context stays clean.

**Good for:** everyday lookups inside Claude Code. It barely touches Claude's working memory, it's fast and simple, and it ships with a live dashboard so you can watch it work.
**Watch out for:** it's a young project that moves fast (expect changes between versions), it's Chrome-only, and like Playwright it's a clean browser with no logins, so some sites will treat it like a bot.

## Setup

Open a plain Claude session in this folder and paste one line:

```
Set up agent-browser in this project and add its Claude Code skill: https://github.com/vercel-labs/agent-browser
```

Claude installs the CLI, downloads its browser, and adds the skill to the project.

**Same gotcha as Playwright:** the skill only loads when Claude Code *starts*. When the setup finishes, **exit and start a new session** so the skill loads.

### Watching it run (optional)

agent-browser runs headless — a browser with no window. It's working, you just can't see it. To watch it live, start the dashboard:

```bash
agent-browser dashboard start
# then open http://localhost:4848
```

The dashboard isn't required to run the demo. It's just there so you can see the live page and the feed of commands going back and forth.

## Run

Paste the [agent-browser prompt](../PROMPT.md#agent-browser-run-from-agent-browser). The digest lands at `../outputs/digest-agent-browser.md`.
