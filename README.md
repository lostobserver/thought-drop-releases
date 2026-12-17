# Thought Drop Studio

A desktop app for capturing ideas in your own words, linking them to the concepts and sources behind them, seeing how they connect, and thinking them through with Claude or a local model. Your notes stay plain Markdown files in a folder you choose, so you can also open them in Obsidian or any text editor.

This page only hosts the installers. The app is free to use.

![Thought Drop Studio: the Home screen, with a quick drop box, the review queue and two things worth a look](screenshots/home.webp)

## Download

**[Download the latest version →](https://github.com/lostobserver/thought-drop-releases/releases/latest)**

Under **Assets**, pick the file for your computer:

| Your computer | File to download |
|---|---|
| Mac with Apple Silicon (M1, M2, M3, M4 or later) | `…-mac-arm64.dmg` |
| Mac with an Intel processor | `…-mac-x64.dmg` |
| Windows (64-bit) | `…-win-x64.exe` |
| Linux (64-bit) | `…-linux-x86_64.AppImage` |

Not sure which Mac you have? Apple menu → **About This Mac**: if it says *Chip: Apple M…*, use `mac-arm64`; if it says *Processor: Intel*, use `mac-x64`.

## A look around

| | |
|---|---|
| ![A note with its links and suggested connections](screenshots/note.webp)<br>**Notes** show what links to them, what they link to, and ideas that might connect but aren't linked yet. | ![An argument map on a canvas](screenshots/canvas.webp)<br>**Canvas**: lay out an argument with your notes as cards, then ask, branch or research from any card. |
| ![The graph of ideas, concepts and sources](screenshots/graph.webp)<br>**Graph** of your drops, the concepts behind them and their sources. | ![The same links as a tree](screenshots/tree.webp)<br>**Tree view**: follow the links out from any note. |
| ![A review asking you to remember before showing the drop](screenshots/review.webp)<br>**Review**: drops come back at growing intervals; you try to remember first, then look. | ![The quick capture window](screenshots/quick-capture.webp)<br>**Quick capture** from any app with a shortcut: type, Enter, done. |

## Install

The app isn't signed with an Apple or Microsoft developer certificate, so your computer will warn you the first time you open it. That's expected.

**Mac**
1. Open the `.dmg` and drag **Thought Drop Studio** into **Applications**.
2. Open it from Applications. macOS blocks it the first time — click **Done** (or **OK**).
3. Go to **System Settings → Privacy & Security**, scroll down, and click **Open Anyway** next to Thought Drop Studio. Confirm with your password.
4. If macOS instead says the app "is damaged and can't be opened", open **Terminal** and run this once, then open the app again:
   ```
   xattr -cr "/Applications/Thought Drop Studio.app"
   ```

**Windows**
1. Run the `.exe`.
2. If a blue *Windows protected your PC* box appears, click **More info → Run anyway**.

**Linux**
1. Make the file executable: `chmod +x Thought-Drop-Studio-*.AppImage`
2. Run it.

## First launch

1. Not sure yet? Click **Explore a sample** to look around a vault that's already filled in. It's a copy, so change anything.
2. When you're ready, choose a folder for your notes (for example `Documents/ThoughtDrop`) and click **Create new vault here**. If you already use Obsidian, you can open an existing vault instead.
3. Home shows a short **Get started** list. Capture your first idea in the box on Home, or press `Cmd+Shift+Space` (Mac) / `Ctrl+Shift+Space` (Windows, Linux) from any app while Thought Drop Studio is running.
4. Have notes elsewhere? **File → Import Notes…** brings in a folder of Markdown or text files, such as a Bear or Apple Notes export. You choose what each note becomes before anything is saved, and **Undo import** takes it all back.

## Catch ideas anywhere

- **From your phone** — anything saved as a text file into your vault's `inbox` folder becomes a drop, word for word. In **Settings → Capture → Capture from your phone** you can also pick a synced folder (such as iCloud Drive), and there's a two-minute recipe for an iPhone Shortcut. The app needs to be running on your computer to pick files up; files that arrive while it's closed are taken when it opens.
- **From a web page** — in **Settings → Capture → Clip web pages**, drag the **Clip to Thought Drop** button to your browser's bookmarks bar. Highlight a passage on a page and click the bookmark: the first time, your browser asks whether to open Thought Drop Studio (allow it). You check the title, author and year, and the page is saved as a source with your highlight quoted word for word.

**Overview** (the button under Home) shows **themes**, the ideas you keep coming back to, and once a week a short **look back** at your week.

## Write from your ideas

**Draft from ideas** turns a set of your drops into an outline, then a first draft. Start from a theme on Overview (**Draft from these**), from a search, from a canvas, or from the command palette (`Cmd/Ctrl+P`, then *Draft from ideas*). The AI suggests headings and an order, which you can change; in the first draft it only writes short linking paragraphs, and your ideas appear as quotes in your exact words, each checked against the original. Save the draft as a note, or export it as Markdown or PDF. It needs AI set up (below); without AI you still get an outline in date order.

Want to try something experimental? **Settings → Labs → Tensions** looks for pairs of your notes that may disagree. Before it starts it tells you how many pairs it will check and what that costs.

## Using AI (optional)

The app works without any AI. To use the AI features, open **Settings → AI setup**. It shows what's ready and what's missing, with the exact steps for your computer:

- **Your Claude subscription** (Pro, Max, Team or Enterprise; the free plan doesn't include Claude Code) — install Claude Code. On a Mac or Linux, run this in Terminal:
  ```
  curl -fsSL https://claude.ai/install.sh | bash
  ```
  On Windows, run this in PowerShell:
  ```
  irm https://claude.ai/install.ps1 | iex
  ```
  Then run `claude` once, sign in in the browser, and click **Re-check** in Settings.
- **An Anthropic API key** — paste your own key in Settings and click **Test the key**. Usage is billed to your API account.
- **Offline, with no account** — install [Ollama](https://ollama.com), then use **Settings → AI setup → Local model** to download a model with one click.

Everything stays on your computer except what you send to Claude when you use those features.

## Updates

The app tells you when a new version is out (you can turn this off in Settings → Updates). New versions appear on the [releases page](https://github.com/lostobserver/thought-drop-releases/releases). Download the new installer and install it over the old one; your notes and settings are kept.
