# SupraHumanizer Visual Page Editor

Open a page in your browser, rephrase selected text and save the changes you accept. You can use the editor on its own or with a local MCP client.

## Rephrase pages or a long article in chat

With SupraHumanizer connected, ask **“Supra, rephrase all the HTML pages in this folder.”** Your assistant needs access to the files. You can also paste a long article and ask for a rewrite. The review instructions are built in.

Supra supplies the rewrite. Your assistant compares it with the original and gives one report covering what changed, stayed the same, failed or could not be checked. It distinguishes drafts from saved files. For anything that needs checking, look for the location, short quotes and the reason. For example, **pricing.html, paragraph 2** changed “$10 a month” to “$10 a year,” changing the billing period.

The assistant flags possible mistakes without silently fixing or rerunning the rewrite. It can miss issues, so check important details before publishing.

## Start in your project folder

Use [Node.js](https://nodejs.org/) 24 LTS or newer. The minimum version is 20.3.

```sh
npx suprahumanizer-mcp edit
```

If npm asks to install the package, confirm the prompt. Keep the terminal open. If a browser tab doesn't open, follow the private link printed in the terminal.

1. Click **Sign in to rephrase** and authorize the editor in your browser. If you close the tab, click **Reopen sign-in tab**. If pop-ups are blocked, choose **Copy sign-in link** and paste it into a new browser tab. You can preview pages and select text while signed out.
2. Click **Choose File from Computer** or drop an HTML, Markdown, MDX or text file onto the editor.
3. Click a sentence or drag across up to 20 passages. Choose **Exact words** for just the highlighted phrase. Short selections can use nearby text. Set **Paragraph context** to **Off** to omit it.
4. Press **Rephrase** to preview a suggestion. Check names and numbers. **Accept** saves it immediately to a writable file. **Accept all** saves the whole batch. The toolbar’s **Undo** or Ctrl+Z restores the previous version, including on disk.
5. Wait for the saved confirmation. If your browser needs permission, approve the write. If it cannot write to the original, use **Save** to choose a destination or download a copy. Use **Open page** to choose another file. Press Ctrl+C in the terminal when finished.

### Save directly to a project file

```sh
npx suprahumanizer-mcp edit index.html
```

Replace `index.html` with a file path. **Accept** writes only the approved text. Undo history lasts for the editing session. Use version control for a permanent history. If another editor changes the file, reopen it to review the latest text. **Retry save** retries a failed write without another rewrite. Scripts in local HTML files are disabled.

### Preview a running app or website

```sh
npx suprahumanizer-mcp edit localhost:3000/pricing
npx suprahumanizer-mcp edit https://example.com --interactive
```

Start the editor from the project root. For a running localhost app, **Accept** updates matching source text in the project. The editor reports the file it saved. **Undo** reverses that edit. Refresh the app if it does not reload automatically.

An automatic write requires a unique match in supported HTML, JSX/TSX, display strings or translation JSON. For public URLs, ambiguous matches or complex markup, look for **Source not updated**. The editor sends the proposed changes to your local assistant or terminal for review. The editor never deploys a site.

## Connect a local MCP client

With the hosted SupraHumanizer connection, ask Codex or another assistant with project and terminal access to **open dashboard.html in the visual editor**. In ChatGPT, open **Revamp Studio**, click **Open Visual Editor** and choose your HTML file. To register the local server yourself, use the instructions below.

**Claude Code**

```bash
claude mcp add supra --scope user -- npx -y suprahumanizer-mcp
```

**Codex**

```bash
codex mcp add supra -- npx -y suprahumanizer-mcp
```

For **Claude Desktop, Cursor and other clients**, add this to the MCP settings. Set `--workspace` to your project folder.

```json
{
  "mcpServers": {
    "supra": {
      "command": "npx",
      "args": ["-y", "suprahumanizer-mcp", "--workspace", "/path/to/project"]
    }
  }
}
```

Sign in to your [SupraHumanizer](https://www.suprahumanizer.com) account in the browser.

```bash
npx -y suprahumanizer-mcp login
```

Ask your assistant to open `docs/getting-started.md` or a page of the running project in the Supra editor. In Claude Code you can also type `/mcp__supra__edit-page`. For a website, assistants should monitor `get_page_edits` or the terminal, skip saved batches and apply unresolved wording only to a verified project source.

## Rewrite settings

Rephrasing in the visual editor requires a connected account and uses your plan’s word allowance. After signing in, press **Rephrase** to submit your selection. Signing in alone uses no words.

In a connected session, a target of up to 10 words defaults to 1× length and 30% rewrite strength. Both rise linearly to 2× and 100% at 150 words, then stay there. Length rounds to hundredths and strength to five percentage points. Each paragraph or block is counted separately. Set `lengthMultiplier` (0.5–2) or `rewritePct` (5–100) to override either setting. Supra returns the selected rewrite even when it changes a number, misses a length target or matches the original. Review names and numbers before applying edits.

Send one article, guide or blog post to `rephrase_document` in a single `text` field with paragraph breaks intact. Use `rephrase_items` for up to 50 independent comments, messages or reviews in `texts`. Use `rephrase_text` for a single passage. Older clients can still send `texts` to `rephrase_text`. The server looks for signs of one continuous document, such as ordered steps or headings with related paragraphs. Ambiguous entries stay separate.

All three drafts receive the length target and any enabled drafting context. Targets under 50 words use available original paragraphs from the same document while drafting. At 50 words or more, context defaults to off. Set `contextMode` to `off`, `generation` for drafting, `selection` for checking drafts, or `both` to override this behavior. You can also send `contextBefore` and `contextAfter` with up to 2,000 characters each. Only the passage being rewritten counts toward the word allowance. Separate files and `rephrase_items` entries do not provide automatic context to one another.

## Pages that need a login

Ask for the page to be opened interactively. A separate browser window opens. Sign in there, go to the page you want, and press **Edit this page** in the corner. The window remembers its logins for next time in `~/.config/suprahumanizer/browser`. Delete that folder to forget them.

## What it cannot open

- Word, PDF and other office files. Export them as HTML or Markdown first.
- Source code such as `.tsx` or `.vue`. Start the app and open its address instead.
- Text inside images, videos, canvas drawings, embedded frames and web components with a shadow root.

Pages that are drawn by scripts need Chrome, Edge, Brave or Chromium on your computer. Set `SUPRA_BROWSER` to its path if it isn't found.

## Your data

- The editor runs on your computer at `127.0.0.1`, behind a private link that stops working when the session ends.
- Connected editor rewrites send selected text, protected terms and settings to SupraHumanizer. For selections under 50 words, automatic context can include nearby text from the file, even hidden paragraphs. Choose **Paragraph context** → **Off** before rephrasing to omit that text.
- MCP file paths are restricted to the workspace. You can explicitly choose another file through the local picker or pass its full path to `edit`.

## Options

| Setting | Use |
|---|---|
| `--workspace <folder>` | The folder whose files can be opened. The default is the current folder. |
| `SUPRA_API_KEY` | An API key, in place of signing in. |
| `SUPRA_BROWSER` | Path of the browser that opens web pages, or `none`. |
| `SUPRA_BROWSER_PROFILE` | Folder for the logins of the interactive window. |

Run `npx suprahumanizer-mcp --help` for more options. Report problems on [GitHub](https://github.com/Suprahumanizer/suprahumanizer-mcp/issues). Omit private links, credentials and sensitive page content.

## License

© SupraHumanizer. Use is subject to the [Terms of Service](https://www.suprahumanizer.com/terms). Licenses of the open-source software inside are in `THIRD_PARTY_LICENSES.txt`.
