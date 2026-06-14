# The demo prompt

The same task for all three tools. Only the output filename changes, so the three digests sit side by side in `outputs/` for comparison.

## Chrome extension (run from `extension/`)

```
Use the browser to open https://en.wikipedia.org/wiki/Wikipedia:Top_25_Report/March_15_to_21,_2026
Take the top 5 articles in the report, open each one, then save a digest to
../outputs/digest-extension.md — title, link, and a 2 sentence summary for each.
```

## Playwright MCP (run from `playwright-mcp/`)

```
Use the browser to open https://en.wikipedia.org/wiki/Wikipedia:Top_25_Report/March_15_to_21,_2026
Take the top 5 articles in the report, open each one, then save a digest to
../outputs/digest-playwright.md — title, link, and a 2 sentence summary for each.
```

## agent-browser (run from `agent-browser/`)

```
Use the browser to open https://en.wikipedia.org/wiki/Wikipedia:Top_25_Report/March_15_to_21,_2026
Take the top 5 articles in the report, open each one, then save a digest to
../outputs/digest-agent-browser.md — title, link, and a 2 sentence summary for each.
```

Each digest should contain, for the top 5 articles: the **title**, the **link**, and a **2-sentence summary**.
