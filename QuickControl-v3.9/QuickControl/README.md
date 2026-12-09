# Quick Control — v3 (recovered source)

**Made by Roy · © 2026 Roy. All rights reserved.**

This source was recovered by decompiling your last build (`QuickControl.dll` + `.pdb`), because the original source folder wasn't available. It builds cleanly with .NET 8 and includes the changes listed below.

## Build & run

```powershell
dotnet build -c Release
dotnet run -c Release
# single folder to share:
dotnet publish -c Release -o publish
```

The project uses the same packages as your build: CommunityToolkit.Mvvm 8.2.2, Ical.Net 4.2.0, LibreHardwareMonitorLib 0.9.3 and System.Security.Cryptography.ProtectedData 8.0.0.

## About the recovered code

- **What survived:** all logic, view-models, services, interop, and every XAML layout (the windows, `Theme/Tokens.xaml`, `Theme/Controls.xaml`, `Views/Pages.xaml`). Event handlers and `x:Name`s were restored too.
- **What was lost:** comments and original local formatting. A few methods read more mechanically than hand-written code (for example a `goto` in `MainWindow.AnimateExpand`).
- **MVVM Toolkit:** `[ObservableProperty]` / `[RelayCommand]` are back to their normal form. The toolkit's source generator recreates the properties and commands.
- **History:** `.git` contains two commits, the plain recovered baseline and then the changes below, so `git diff HEAD~1` shows exactly what was changed.

## Changes in this version

### Scrolling inside expanded panels
- The mouse wheel or a two-finger scroll moves a panel's content whenever it has more to show. No modifier key is needed.
- When the content can't scroll further, a fresh scroll after a short pause (300 ms) switches to the next or previous page. A fast flick that reaches the end of a list does **not** jump pages.
- Cards with nothing to scroll switch pages straight away, as before.
- Code: `MainWindow.OnCardWheel` and `FindScrollable`.

### Jax: readable replies without a cramped input
- **Compact card (376×204):** the composer is a one-row launcher, the same height as the other tiles, with Attach, Clipboard, Snip and Send inline as icon buttons.
- **Conversation card (440×420):** the card grows to this size as soon as you focus the box, type, or a reply is running or finished.
  - Prompts use 10.4 pt type (≈13 px at 1.25× UI scale) and can grow to about 7 lines.
  - Replies use 10.4 pt with 16 pt line height, up from 9.2/14.
- **Follow-up box:** stays one line while you read, so the reply gets the space. It grows to about 7 lines while you write, and the reply area shrinks to make room.
- **Reading mode:** replies longer than about 600 characters or 12 lines get an **Expand / Shrink** chip, which makes the card 440×520.
- Approval, error, rate-limit and usage views stay compact.
- Code:
  - `ViewModels/ClaudeViewModel.Layout.cs`: `IsComposing`, `IsConversation`, `IsFollowUpExpanded`, `IsReadingMode`.
  - `Controls/FocusTracker.cs`: an attached property that tells the view-model when a box has focus.
  - `MainWindow.TargetCardSize`, `ResizeCard` and `ApplyCardSize`: animate the card, the notch shell and the transparent window together.
  - The Jax `DataTemplate` in `Views/Pages.xaml`.


### v3 UI rebuilt to the Figma component library
All eight cards in `Views/Pages.xaml` were rebuilt to the Figma "Quick Control v3 — Component Library". They still bind to the same view-models, so the backend is unchanged.

- **Type and spacing:** Figma's type scale and spacing, measured inside the 376×204 card: 15 px titles, 12 px body, 11/10 px captions, 40 px clock and temperature, 12 px card padding, 12 px tile radius, and 1 px top highlights instead of borders.
- **Home:** clock tile with Jax, a focus tile (the duration picker and reset are kept), and Snip / Jax actions.
- **Media:**
  - Ambient glow taken from the album art, and a white play button.
  - A device chip that opens the **output switcher** (devices, volume, Sound settings).
  - A "Nothing playing" empty state.
- **Jax:**
  - Compact (376×204) views: launcher, usage & limits, approval (mono command, Esc / ↵ hints), a calm error, rate-limited, and "Let's connect Jax" setup.
  - **Conversation** (440×420, or 520 tall in reading mode) for Working and Done: your message as a bubble, the reply at 13/20 px, chips, and a pinned follow-up box.
- **Clipboard:** only filled slots plus a single hint tile, an empty state, and a Ctrl+Alt+1–4 footer.
- **Quick Tools:** Mic, Wi-Fi, Bluetooth and Night light tiles, plus Notes (copy, clear, eyedropper) and Snip / Ask Jax.
- **System:** CPU, GPU, RAM and Disk rings coloured by threshold. Below them, a 60-second CPU sparkline (`SystemViewModel.CpuHistoryPoints`), network speed and battery; this panel turns into a warning when the machine runs hot.
- **Weather:** tinted by the current condition, with a 5-hour strip and a setup state (Use my location plus city chips).
- **Calendar:** Monday-first grid with today highlighted, the selected day's events with Join, and an upcoming list with date blocks.
- **Notch window:**
  - Figma tab bar: 22 px tabs, active colour #26262E.
  - Pills use 12 px text, a violet DND chip, and privacy dots inside the pill instead of the side bubbles.
  - The alert pill follows the Figma style.
- **Island / Notch form:** new setting at Settings › Island › Style, with a live preview.
  - **Notch:** pure black, square top corners with curved shoulders, no shadow.
  - **Island:** floats 8 px below the top edge, fully rounded, with a top highlight and shadow.

### v3.2: consistency, motion and media
- **One size for every panel.** All panels are 376×204, including Jax, Usage and the output switcher. Jax no longer grows the card:
  - In a conversation, the header shows your prompt.
  - The reply uses 12/18 px text and scrolls smoothly; the follow-up box grows to 3 lines while you type.
  - Long replies open in a **reading window** with 14/22 px text, using the ↗ button.
- **Centring and smoothness:**
  - The window no longer resizes during animations, so the notch stays centred while it expands and collapses.
  - Cards and page switches render from a GPU cache while they move. Page switches are a horizontal push plus fade, with no text scaling.
  - The blur glows are gone, since they repainted on every frame.
- **Smooth scrolling** on every scrollable list. Each wheel notch glides to its target over about 180 ms. Reaching the end and then scrolling again after a pause still switches page.
- **Typography and icons:** headings are 13 px Medium instead of 15 px SemiBold, the clock is 34 px Medium, and icon strokes are 1.4 px instead of 1.8.
- **Quick Tools:** nothing extends outside the card any more (no negative margins, one Snip tile). Ask Jax moved into the Notes header.
- **Media:**
  - A live 7-band **equalizer** synced to the beat (the same audio meter as the pill), plus a **volume slider** and the output chip in the transport row.
  - The bars settle when playback is paused.
- **Album accent:** a readable version of the cover colour tints the progress bar, volume, equalizer, output icon, glow and the pill visualizer. Grey or missing artwork falls back to blue.
- **Media pill:** the title trims at 160 px and the pill tops out at 268 px. The visualizer and privacy dots can never be cropped (the old 206 px limit cut them off).
- **Checks run:** every XAML binding was validated against its view-model, and every resource key was confirmed to exist before use. The validator itself was confirmed to catch an injected typo.

### v3.3: backend fixes
- **Restored lost change hooks.** The source recovery had dropped 7 small methods that react when a setting changes:
  - The volume slider now changes the system volume again.
  - The beat-meter (equalizer) audio capture starts when music plays.
  - Page-switch animations, Notes saving and Do Not Disturb are restored.
- **Replies no longer disappear.** Jax's own CLI runs were being picked up by the external-agent watcher and treated as an outside task. They are now ignored while running and for 75 s afterwards, and the hook script skips them (`QC_OWN_RUN=1`).
- **Switching CLI or model in Settings takes effect immediately.** It resets the session and leaves any stale external session.
- **Codex is faster.** One persistent `codex app-server` is started when the Jax panel opens and reused for every turn, instead of starting a new one per message.
- **Antigravity is faster.** The PostToolUse "*" hook is gone; it launched PowerShell after every tool call.
- **Approvals:**
  - Claude and Codex approve/deny arrive in-stream; their hooks no longer duplicate the prompt.
  - Antigravity uses the hook. It needs "Sync local AI CLI approvals" turned on, which is the default.
- **1-Click Setup:**
  - Antigravity: `winget Google.AntigravityCLI`.
  - Claude Code: `winget Anthropic.ClaudeCode`, falling back to npm.
  - Codex: npm, installing Node.js LTS first if needed.
  - Each opens its sign-in afterwards; CLI lookups are cached and refreshed after an install.
- **Hover:**
  - Opens Jax only while a task is running or waiting for approval.
  - Otherwise opens Media while music is playing, or Home.
- **Media:**
  - The pill is now at most 224 px wide (title 118 px).
  - The volume control was removed from the output switcher.
- **Robustness:** background exceptions are logged to `%AppData%\QuickControl\error.log` instead of crashing the app.

### v3.4: more compact
- The default notch scale is now **1.1×** instead of 1.25×, which makes all text, buttons and pills about 12 % smaller. If you were on the old 1.25 default, you're moved to 1.1 once.
- The Settings scale slider now goes from 0.85× to 2× in 0.05 steps, so you can fine-tune the size.
- Expanded panels are now **400×204** (was 376×204), giving titles and content more room. Every panel is still the same size.

### v3.5: ChatGPT (Codex CLI) fixed
Checked against the official Codex app-server documentation:
- **Launch:** Codex was started with `codex app-server --stdio`, but `--stdio` isn't a valid flag, so the server exited immediately. It now runs `codex app-server`; stdio is the default transport.
- **Handshake:** the handshake notification was `notifications/initialized` (the MCP name). Codex expects `initialized`, and rejects requests until it receives it ("Not initialized").
- **Message format:** the `"jsonrpc":"2.0"` field is no longer sent, because Codex omits it on the wire.
- **Server requests that Quick Control doesn't handle** (for example user-input or MCP form requests) now get an error reply. Before, they got no answer, and the turn hung forever.
- **Approval requests:**
  - IDs can be numbers or strings.
  - The command in an approval request can be text or an argument list, so approval cards no longer fail on the list form.

### v3.6: "This operation was cancelled" (Codex)
- **Cause:** Jax wrote its messages to the CLIs as UTF-8 *with* a byte-order mark, which put an invisible character in front of the first JSON line. Codex couldn't read the `initialize` request, never answered, and Jax timed out with "This operation was cancelled".
- **Fix:** messages are now written as UTF-8 without the mark. This applies to every CLI that reads from Jax, including Claude's stream-json input.
- **Start-up timeout:** now 45 s. If Codex still doesn't respond, the card shows Codex's own last output instead of a generic error.
- **Error card:** says "Sign-in needed", "Install needed" or "Something went wrong" instead of always "Setup needed".

### v3.7: Claude/Antigravity approvals, user files, CLI setup in the panel
- **Claude inline approvals:** Jax launched Claude with `--permission-prompts host`, which isn't a Claude Code option. It now uses `--permission-prompt-tool stdio`: Claude sends each permission request to Jax, Jax shows Allow/Deny in the notch, and sends the answer back. The PermissionRequest hook is kept as a fallback for Jax's own Claude runs.
- **Antigravity inline approvals:**
  - These travel through the qc-hook. The hook is now reinstalled automatically before each Antigravity or Claude run if it's missing, for example when the CLI was installed after Quick Control started.
  - This needs Settings › "Sync local AI CLI approvals" turned on, which is the default.
- **User files and settings:**
  - Claude and Codex now run in your user folder instead of an empty work folder, so they can reach your files and pick up your home-level instructions (CLAUDE.md / AGENTS.md).
  - Codex runs read-only there, and anything that writes or runs a command asks for approval in the notch.
  - Antigravity keeps its small work folder, since it indexes its workspace and a whole profile would slow every reply.
- **AI CLIs view in the Jax panel:** open it with the gear icon (an amber dot means a CLI is missing). It lists Antigravity, Claude Code and Codex with:
  - whether each is installed and which one is in use;
  - **Set up** (1-Click install + sign-in), **Sign in** and **Use** for each one;
  - a link to model settings.

  "Other options" on the setup and error cards now opens this list.
- **Antigravity "Sign in"** now runs `agy` to sign in, or installs it first if it's missing, instead of only opening the website.

### v3.8: faster Claude, Antigravity editor approvals, attention pill for other apps
- **Claude Code is much faster.** Claude Code accepts many messages in one process, so Jax now keeps a warm Claude process:
  - it starts when the Jax panel opens;
  - each message goes straight to it, with no Node/Claude start-up, settings/MCP loading or `--resume` per message;
  - it stays alive between follow-ups;
  - New chat, switching CLI or model, Stop and quitting the app end it cleanly.

  This matches the persistent Codex server added in v3.3.
- **Antigravity editor approvals come through Jax.** The hook now asks the notch for approval for the editor's agent as well as the `agy` command line, for commands and file changes (run, write, edit, delete, create, move). If nobody answers within ~3 minutes, the action is **denied** instead of silently allowed. If Quick Control isn't running at all, Antigravity behaves as before.
- **"Needs you" pill for other apps.** When Claude or ChatGPT desktop, LM Studio, Ollama, Cursor, Windsurf, VS Code or Windows Terminal flash their taskbar button to ask for attention, the notch shows a pill such as "Claude needs you" with the window title.
  - Clicking the pill brings that app's window to the front.
  - This uses the Windows shell hook, so it needs no permission or setup.
  - Approval still happens inside those apps, since they offer no way for another app to answer.

### v3.9: approvals stay with the right CLI
- **Antigravity sessions you run yourself (editor or `agy` in a terminal) no longer send approvals to the notch.** The hook hands them back with no decision, so Antigravity applies its own approval settings. The v3.8 hook asked the notch before every write or command, even ones Antigravity would have run without asking, which caused the repeated approvals. Approvals still come to the notch for Antigravity runs that Jax starts.
- **Jax no longer switches CLI on its own.**
  - If Jax is busy with your chat on one CLI, approval requests from a different CLI are passed straight back to that CLI, which asks in its own window.
  - After you answer an approval from another CLI's session, Jax returns to your selected CLI and what it was showing. Before, Jax stayed on the other CLI until New chat.
- **When "Sync local AI CLI approvals" is off,** requests from other sessions are passed back the same way instead of waiting 3 minutes.

## Not verified yet
This was built on Linux; I couldn't run the WPF UI there. Things to check first on Windows:

- Focusing the Jax box grows the card smoothly and keeps it centred.
- Shift+Enter adds a new line and Enter sends.
- Scrolling a long reply or the calendar list doesn't jump pages.
- External-agent approvals still appear on the pill.
