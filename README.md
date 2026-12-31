# Interview Coder, on your $20 Claude plan

Screenshot a coding problem and get a worked solution in an overlay window. It runs on the Claude Pro subscription you already have: no API key, no per-request bill, and no separate Interview Coder subscription.

It works by driving [Claude Code](https://code.claude.com), which is included in Claude Pro ($20/month), using your own login.

**Contents:** [Why](#why) · [What it does](#what-it-does) · [What you need](#what-you-need) · [Run it](#run-it) · [Use it](#use-it) · [Models and limits](#models-and-limits) · [How it works](#how-it-works) · [Privacy](#privacy) · [Settings](#settings) · [Development](#development) · [Troubleshooting](#troubleshooting) · [FAQ](#faq) · [Limitations](#limitations)

## Why

Tools like this usually cost money in one of two ways: a dedicated subscription, or an API key that bills you for every screenshot. If you already pay for Claude, you're paying twice for the same thing.

This version uses the plan you have.

| | This app | API-key version | Dedicated subscription |
|---|---|---|---|
| Extra cost on top of Claude Pro | None | Pay per request | Another monthly fee |
| API key to create and store | No | Yes | No |
| Setup | Log in to Claude Code once | Create, fund and paste a key | Create an account |
| What limits you | Your Claude plan's usage limits | Your API balance | The vendor's terms |
| Source code | Open | Varies | Usually closed |

## What it does

- **Solve:** reads the problem from your screenshots and returns commented code, the reasoning behind it, and time and space complexity.
- **Debug:** screenshot your code or a failing test. Claude still has the problem and its own solution in context, and returns corrected code with an analysis.
- **Work in your language:** Python, JavaScript, Java, Go, C++, C#, Swift, Kotlin, Ruby, SQL and R.
- **Stay out of the way:** an always-on-top window you can move, fade, hide and control entirely from the keyboard.
- **Stay out of screen shares:** the window asks the operating system to leave it out of screen capture. This is not guaranteed. Newer Zoom versions and macOS screen recording can still show it.

## What you need

- A Claude plan that includes Claude Code. Pro is enough; Max and Team also work.
- [Claude Code](https://code.claude.com), installed and logged in
- Node.js 20
- On macOS, Screen Recording permission for the app or the terminal you start it from

## Run it

**1. Install Claude Code and log in.** Follow the [install guide](https://code.claude.com), then run:

```bash
claude auth login
claude auth status
```

The status should show `"loggedIn": true`. The app uses whichever account you log in with here.

**2. Get the app and build it.**

```bash
git clone https://github.com/MMEHDI0606/interview-coder-claude-sub.git
cd interview-coder-claude-sub
npm install
npm run build
```

**3. Start it.**

```bash
npm run run-prod
```

If Claude Code is missing or logged out, the app opens on a welcome screen with instructions. Fix the login and select **Check Again**.

### Build an installer

On Windows, run `npm run package-win`. The installer goes in `release/`.

On macOS, `npm run package-mac` is set up to sign and notarize the app, which needs an Apple Developer ID. Without one, run the app from source as above.

## Use it

1. **Capture.** Press `Ctrl+H` to screenshot the problem. If it doesn't fit on one screen, scroll and take more. The app keeps the latest five.
2. **Solve.** Press `Ctrl+Enter`. You get the reasoning, the code, and the complexity.
3. **Debug.** Write or paste your code, run it, then press `Ctrl+H` on the code, error or failing test and `Ctrl+Enter` again. You get corrected code and a list of what was wrong.
4. **Start over.** Press `Ctrl+R` before the next problem. This also cancels a solve in progress.

### Tips for better answers

- Include the constraints and at least one example in the screenshots.
- Zoom in on small text before capturing.
- Set the language before you solve. Claude writes the solution in that language.
- When debugging, capture the expected and actual output along with the code.

### Shortcuts

On macOS, use `Cmd` instead of `Ctrl`.

| Shortcut | Action |
|---|---|
| `Ctrl+H` | Take a screenshot |
| `Ctrl+L` | Delete the last screenshot |
| `Ctrl+Enter` | Solve or debug |
| `Ctrl+R` | Cancel and start over |
| `Ctrl+B` | Show or hide the window |
| `Ctrl+Arrow keys` | Move the window |
| `Ctrl+[` / `Ctrl+]` | Decrease or increase opacity |
| `Ctrl+-` / `Ctrl+0` / `Ctrl+=` | Zoom out, reset or zoom in |
| `Ctrl+Q` | Quit |

Hover over the gear icon to change the programming language or open the settings.

## Models and limits

Choose the model in the settings.

| Model | Good for | On a Pro plan |
|---|---|---|
| **Sonnet** (default) | Most problems, fast answers | Best fit |
| **Opus** | Harder problems that need deeper reasoning | Uses up your limits faster |
| **Fable** | The hardest problems | May need extra usage credits |

Every solve and debug counts against the same limits as the rest of your Claude usage, including chat. If you hit a limit, wait for it to reset or switch to a lighter model.

In a quick test on Windows with Sonnet and one simple problem, a solve took about 9 seconds and a debug about 11. Harder problems take longer. The app gives up after three minutes.

Plans and prices change, so check [Claude's pricing page](https://claude.com/pricing) for current details.

## How it works

```mermaid
flowchart LR
    A[Screenshots] --> B[Electron app]
    B -->|images and prompt| C[Claude Code process]
    C -->|your login| D[Claude]
    D --> C
    C -->|structured JSON| B
    B --> E[Overlay window]
```

- **A process that's ready before you are.** The app starts Claude Code in the background when it opens, so your first solve doesn't wait for it to load.
- **One conversation per problem.** Debugging continues the conversation that produced the solution. Starting over ends that process and starts a clean one.
- **One request per solve.** Claude returns the problem, code, reasoning and complexity together in a fixed JSON format, so the app doesn't have to guess where the code starts.
- **Locked down.** Claude Code runs with its tools, hooks, MCP servers and your personal settings turned off. It can read the screenshots it's sent, but it can't run commands or open your files.
- **Your plan, not a stray key.** The app ignores any `ANTHROPIC_API_KEY` set on your computer, so you aren't billed for API use by accident.

## Privacy

- Screenshots are stored on your computer and sent only to Claude, through your own account.
- A screenshot captures your whole screen, so close anything you don't want to send.
- Starting over deletes the current screenshots. Any that are left are deleted the next time the app starts.
- Conversations aren't saved to your Claude Code history.
- There is no account, server or analytics belonging to this app.

## Settings

Settings are saved in `config.json`:

- **Windows:** `%APPDATA%\interview-coder-v1\config.json`
- **macOS:** `~/Library/Application Support/interview-coder-v1/config.json`

| Setting | Values | Default |
|---|---|---|
| `model` | `sonnet`, `opus`, `fable` | `sonnet` |
| `language` | Any language in the app's list | `python` |
| `opacity` | `0.1` to `1` | `1` |

You can change all of these in the app. To reset them, close the app and delete the file.

## Development

```bash
npm run dev     # run with live reload
npm run build   # production build
npm run lint    # ESLint
```

The app is built with Electron, React, TypeScript, Vite and Tailwind CSS.

| Path | What's there |
|---|---|
| `electron/claudeCli.ts` | Starts Claude Code, sends screenshots, reads the answer |
| `electron/ProcessingHelper.ts` | Prompts, and the solve and debug flow |
| `electron/ScreenshotHelper.ts` | Screen capture and the screenshot queues |
| `electron/shortcuts.ts` | Keyboard shortcuts |
| `electron/ConfigHelper.ts` | Settings |
| `electron/main.ts` | The overlay window |
| `src/` | The interface |

To change how answers are written, edit the prompts in `ProcessingHelper.ts`. To change which fields come back, edit the schema in `claudeCli.ts`.

There are no automated tests yet, and lint reports some existing errors.

## Troubleshooting

- **"Claude Code was not found or is not logged in":** run `claude auth status` to check, then `claude auth login`, and select **Check Again**.
- **The window is missing:** press `Ctrl+B`, then `Ctrl+]` a few times in case the opacity is very low.
- **"No coding problem found":** the text may be too small or cut off. Zoom in and capture it again.
- **A shortcut does nothing:** another app may be using the same one. These shortcuts work system-wide while the app is running, so they also override the same keys in your browser and editor.
- **You're using the wrong Claude account:** run `claude auth login` with the right one and restart the app. This changes the login for Claude Code everywhere on your computer.
- **Electron fails to install or start:** use Node 20. The install can fail without an error on Node 24.

## FAQ

**Do I need an API key?**
No. If one is set on your computer, the app ignores it.

**Does it work on the free Claude plan?**
No. It needs a plan that includes Claude Code, and Pro is the cheapest one.

**Will I be charged more than my subscription?**
Not by this app. Solves use your plan's included limits. Extra charges are only possible if you have turned on extra usage in your Claude account.

**Do I need to keep a terminal open with Claude Code?**
No. Log in once, and the app starts Claude Code itself.

**Can I use another AI provider?**
Not in this version. It is built only for Claude Code.

## Limitations

- Tested on Windows 11 with a Claude Team login. The project also builds on macOS and Linux, but the app hasn't been tested there, or on a Pro login.
- Hiding from screen capture depends on the operating system and the recording app.
- It needs an internet connection, and it stops working when your plan's limit runs out.

## Use it honestly

This is meant for practice and learning. Many interviews don't allow outside help, so check the rules and be honest if you're asked.

## License and credits

[AGPL-3.0](LICENSE). Built on the open-source [interview-coder-withoupaywall-opensource](https://github.com/j4wg/interview-coder-withoupaywall-opensource), modified in December 2026 to run on Claude Code. Not affiliated with Interview Coder or Anthropic.
