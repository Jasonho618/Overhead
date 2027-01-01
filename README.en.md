<p align="center"><a href="README.md">简体中文</a>　·　<strong>English</strong></p>

<p align="center"><img src="images/icon.png?v=2" width="88" alt="Overhead"></p>
<h1 align="center">Overhead</h1>
<p align="center"><strong>Close the lid and let your builds and agents finish.</strong><br>A native macOS pull-down shelf for closed-lid Keep Awake, Clipboard History, and local Markdown notes.</p>
<p align="center"><a href="https://github.com/Jasonho618/Overhead/releases/download/v0.8.6/Overhead-0.8.6-arm64.dmg"><strong>Download Overhead 0.8.6 Beta (DMG)</strong></a> · <a href="docs/guide.md#english">Installation Guide</a> · <a href="https://github.com/Jasonho618/Overhead/issues/new/choose">Feedback</a></p>

> Upgrading from 0.8.4 or earlier? Download the DMG above and drag Overhead into **Applications** to replace it.

Press <kbd>Option</kbd> + <kbd>Space</kbd> (or click the notch / menu bar icon) to pull down the panel, and press <kbd>Esc</kbd> to dismiss it. **Timers and clipboard tracking keep running quietly in the background.**

![Overhead three-pane panel with Clipboard History, Keep Awake timer, and Quick Notes](images/en/panel.png)

[Keep Awake](#keep-awake) · [Installation](#installation) · [Clipboard](#clipboard) · [Quick Notes](#quick-notes) · [Settings](#settings) · [Updates & Feedback](#updates-and-feedback)

## Keep Awake

Running a long build, script, or coding agent? Pick a duration (30 min to 4 hrs) or set **No Limit**—no more nudging the trackpad every few minutes. Once the timer ends, your Mac automatically returns to its normal sleep settings.

### Keep running with the lid closed

Pick a duration and turn on **Closed-lid mode**. On first use, macOS will ask for administrator approval to install a lightweight local helper (and, if prompted, to allow Overhead under **System Settings → General → Login Items & Extensions**). Once the switch turns on, you can close your MacBook and let background tasks keep running.

- **Timed or No Limit** — Set a fixed countdown when you know roughly how long a job takes, or use **No Limit** and flip it off when you’re done.
- **Keep display on** — Useful for dashboards, presentations, or UI/browser agents that capture screenshots and break if the screen blanks out (system screen lock still applies).
- **Stop on low battery** — Automatically ends the wake session if battery charge drops to your chosen threshold on battery power.
- **Keep Awake only mode** — Don’t need the side panes? Turn on **Settings → General → Keep Awake only** for a compact standalone timer window. Your existing clips and notes stay untouched until you switch back.

<p align="center"><img src="images/en/timer.png" width="360" alt="Compact single-pane Keep Awake window with a two-hour countdown"></p>

> **Closed-lid safety note**: Closed-lid mode temporarily prevents system sleep across the Mac. Keep your MacBook on a hard, well-ventilated surface and **always turn off Stay awake before putting it into a bag**. If you see **Rechecking…** after unplugging a monitor, leave the lid open for a moment until it clears; if protection is interrupted, click `ⓘ` to run diagnostics or repair.

## Installation

1. **Requirements**: A Mac with **Apple silicon** running **macOS 15.4 or later**.
2. **Install**: Open the DMG, drag `Overhead` into **Applications**, and eject the disk image.
3. **Launch**: Open Overhead from Applications. Both Clipboard tracking and Keep Awake start turned off so nothing runs until you enable it.

> **First launch blocked by macOS?** Because this free beta isn’t notarized by Apple yet, Gatekeeper may show an “unverified developer” prompt on first open. Go to **System Settings → Privacy & Security** and click **Open Anyway**—see the [installation & verification guide](docs/guide.md#english) (and check the upgrade note first if you installed an earlier beta’s lid helper).

## Clipboard

Click **Enable Clipboard History** in the empty list (or open `… → Track Clipboard`). Overhead records copied text, links, code snippets, hex colors, and images locally, complete with the source app’s icon. Click any entry to put it right back onto the system clipboard, then press <kbd>⌘</kbd> + <kbd>V</kbd> in your target app.

![Clipboard history showing recent copied items ready to restore](images/en/clipboard.png)

- **Text & images** — View image thumbnails at a glance, click to preview full size and copy again, or export entries directly to disk.
- **Favorites** — Star commands and links you reuse often; favorites never get trimmed by history size or age limits.
- **Local & private** — Stored locally on your Mac, automatically skipping common password-manager pasteboard markers. Pause tracking anytime from `…` before copying sensitive data.

## Quick Notes

Jot things down without switching apps. Click the new-note button in the right pane and start typing—the first line becomes the title and filename. Type `#`, `-`, or `[]` followed by Space for instant headings, lists, and clickable todos, or use `+` at the bottom left. Every note is saved directly as a plain `.md` file on your Mac.

![Quick Notes editor with live Markdown formatting](images/en/formatting.png)

### Pop out into a full window

Need more room? Click the expand button at the top right to open a two-column window alongside your browser—search and switch notes on the left while continuing the exact same editing session (undo history intact) on the right. Close the window to snap back to the top panel.

<p align="center"><img src="images/en/writer.png" width="640" alt="Detached two-column Quick Notes window with search sidebar and Markdown editor"></p>

## Settings

Click the sliders icon in the middle pane to customize light/dark appearance, interface language (English, Simplified Chinese, Traditional Chinese), trigger gestures, and the optional **Dynamic Island indicator on external displays**.

![Settings window showing appearance, language, and activation triggers](images/en/settings.png)

## Updates and feedback

Open **Settings → About** for updates, the built-in guide, and issue reporting:

<p align="center"><img src="images/en/about.png" width="360" alt="About Overhead window with Software Update, View Tutorial, and Feedback buttons"></p>

| Button | What it does |
| --- | --- |
| **Software Update** | Checks daily or on demand. Choose **Download Update** to save the verified DMG to Downloads, then replace the app once your tasks finish. |
| **View Tutorial** | Reopens the 5-step interactive walkthrough with control highlights. |
| **Feedback** | [Open a bug report or feature request on GitHub](https://github.com/Jasonho618/Overhead/issues/new/choose). Please redact private notes or clipboard items before uploading screenshots. |

[Changelog](CHANGELOG.md) · [Releases](https://github.com/Jasonho618/Overhead/releases) · [Privacy](PRIVACY.md) · [License](LICENSE.md) · [Security](SECURITY.md)

© Jasonho618
