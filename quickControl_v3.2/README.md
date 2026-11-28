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

## Not verified yet
This was built on Linux; I couldn't run the WPF UI there. Things to check first on Windows:

- Focusing the Jax box grows the card smoothly and keeps it centred.
- Shift+Enter adds a new line and Enter sends.
- Scrolling a long reply or the calendar list doesn't jump pages.
- External-agent approvals still appear on the pill.
