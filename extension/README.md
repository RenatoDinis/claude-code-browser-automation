# Claude in Chrome (extension)

The helper sits at your own computer. It drives your real Chrome, with your real logins and cookies, and you watch every click happen live. To a website it looks exactly like you.

**Good for:** reusing your logins, testing your own web apps, watching it work in real time.
**Watch out for:** needs a paid Claude plan, Chrome/Edge only, runs only on your machine (no servers/CI), and it acts inside your logged-in browser — so treat its permissions seriously.

## Setup

This is the one tool Claude can't install for itself — the install is a button in the Chrome Web Store, and Claude isn't driving your browser yet.

1. Install the **Claude in Chrome** extension: https://claude.com/claude-for-chrome
2. Sign in to the extension.
3. Open the extension settings and **pre-approve `en.wikipedia.org`** so the demo doesn't stop to ask for permission mid-run.
4. Start Claude inside this folder with the Chrome flag:

```bash
cd extension
claude --chrome
```

5. Check the connection:

```
/chrome
```

You should see the status **enabled** and the extension **installed**. If not, go back and re-check the steps above.

## Run

Paste the [extension prompt](../PROMPT.md#chrome-extension-run-from-extension). The digest lands at `../outputs/digest-extension.md`.
