# Playwright MCP

A separate office with a binder of buttons. Claude gets a set of official actions — navigate, click, snapshot — built on Playwright, the same engine companies use to test their websites.

**Good for:** repeatable automation, CI/CD pipelines, mature and reliable testing. It can even fake network responses to test failure states.
**Watch out for:** the whole binder of tools sits in Claude's context, so every session costs more tokens, and every page it reads gets copied into memory. It's a clean browser with no logins, so some sites will treat it like a bot.

## Setup

You don't install anything by hand. Open a plain Claude session in this folder and paste one line:

```
Set up the Playwright MCP in this project: https://github.com/microsoft/playwright-mcp
```

Claude reads the repo, runs the install, and asks for approval along the way.

**One gotcha that saves ten minutes of confusion:** new MCP servers only load when Claude Code *starts*. When the setup finishes, **exit and start a new session** so the MCP loads.

Confirm it worked — you should see a `.mcp.json` file in this folder, and the new session should report a Playwright MCP server found in the project.

## Run

Paste the [Playwright prompt](../PROMPT.md#playwright-mcp-run-from-playwright-mcp). The digest lands at `../outputs/digest-playwright.md`.
