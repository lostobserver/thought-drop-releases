# Thought Drop Studio

A desktop app for capturing ideas in your own words, linking them to the concepts and sources behind them, seeing how they connect, and thinking them through with Claude or a local model. Your notes stay plain Markdown files in a folder you choose, so you can also open them in Obsidian or any text editor.

This page only hosts the installers. The app is free to use.

![Thought Drop Studio: the Home screen, with the review queue and ideas that might connect](screenshots/home.webp)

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
| ![The graph of ideas, concepts and sources](screenshots/graph.webp)<br>**Graph** of your ideas, the concepts behind them and their sources. | ![The same links as a tree](screenshots/tree.webp)<br>**Tree view**: follow the links out from any note. |
| ![A review asking you to remember before showing the note](screenshots/review.webp)<br>**Review**: ideas come back at growing intervals; you try to remember first, then look. | ![The quick capture window](screenshots/quick-capture.webp)<br>**Quick capture** from any app with a shortcut: type, Enter, done. |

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

1. Choose a folder for your notes (for example `Documents/ThoughtDrop`) and click **Create new vault here**. If you already use Obsidian, you can open an existing vault instead.
2. Capture your first idea with **New drop**, or press `Cmd+Shift+Space` (Mac) / `Ctrl+Shift+Space` (Windows, Linux) from any app while Thought Drop Studio is running.

## Using AI (optional)

The app works without any AI. To use the AI features, choose one in **Settings → How to use Claude**:

- **Your Claude subscription** (Pro or Max) — install Claude Code (`npm install -g @anthropic-ai/claude-code`, which needs [Node.js](https://nodejs.org)), run `claude` once in a terminal and sign in, then check that Settings says **Ready**.
- **An Anthropic API key** — paste your own key in Settings. Usage is billed to your API account.
- **Offline, with no account** — install [Ollama](https://ollama.com), then use **Settings → Local model** to download a model with one click.

Everything stays on your computer except what you send to Claude when you use those features.

## Updates

New versions appear on the [releases page](https://github.com/lostobserver/thought-drop-releases/releases). Download the new installer and install it over the old one; your notes and settings are kept.
