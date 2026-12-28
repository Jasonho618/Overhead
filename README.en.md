<p align="center"><a href="README.md">简体中文</a>　·　<strong>English</strong></p>

<p align="center"><img src="images/icon.png" width="88" alt="Overhead"></p>
<h1 align="center">Overhead</h1>
<p align="center"><strong>Keep your Mac awake on a timer.</strong><br>Step away while a build, script, or coding agent runs. No need to keep nudging the mouse.</p>
<p align="center"><a href="https://github.com/Jasonho618/Overhead/releases/download/v0.8.3/Overhead-0.8.3-arm64.dmg"><strong>Download Overhead 0.8.3 Beta (DMG)</strong></a> · <a href="docs/guide.md#english">Installation guide</a> · <a href="https://github.com/Jasonho618/Overhead/issues/new/choose">Feedback</a></p>

Press <kbd>Option</kbd> + <kbd>Space</kbd> or click the checkmark in the menu bar. Pick a duration in the middle pane. When you see **Awake** in green, press <kbd>Esc</kbd> to close the panel. The timer keeps running.

![Overhead tutorial showing the timer between Clipboard and Quick Notes](images/en/panel.png)

[Keep Awake](#keep-awake) · [Installation](#installation) · [Clipboard](#clipboard) · [Quick Notes](#quick-notes) · [Settings](#settings) · [Updates and feedback](#updates-and-feedback)

## Keep Awake

Heading out for lunch with 40 minutes left on a build? Choose **1 hr**. Overhead prevents idle sleep for the next hour, then lets your usual sleep settings take over.

### Keep working with the lid closed

Choose a duration and turn on **Closed-lid mode**. Approve the helper with an administrator account. If prompted, allow Overhead under **System Settings → General → Login Items & Extensions**. Check that the switch is on before closing the lid.

When you unplug a monitor, wait for **Rechecking…** to clear. The timer continues from where it was. If you see an interruption warning, leave the lid open and click ⓘ for diagnostics.

> This setting affects sleep for the entire Mac. Use a hard, ventilated surface. Turn off **Stay awake** and confirm sleep is restored before putting your MacBook in a bag.

<p align="center"><img src="images/en/timer.png" width="360" alt="Keep Awake in single-pane mode with a two-hour timer ending at 15:55"></p>

| What’s running | What to choose |
| --- | --- |
| A build, download, or video export | Pick 30 minutes, 1 hour, 2 hours, or 4 hours. The display can still turn off. |
| A script or agent with no clear end time | Choose **No Limit**. Turn off **Stay awake** when the job finishes. |
| A presentation or live dashboard | Turn on **Keep display on**. Your screen lock settings still apply. |
| A task on battery power | Enable **Stop on low battery** and pick the charge level at which the session should end. |

Prefer just the timer? Turn on **Settings → General → Keep Awake only**. This hides both side panes and pauses clipboard tracking. Turn it off to bring back your history and notes.

## Installation

1. Check **Apple menu → About This Mac**. You’ll need Apple silicon and macOS 15.4 or later.
2. Open the DMG, drag Overhead to Applications, then eject the disk image.
3. Launch Overhead from Applications. Clipboard tracking and Keep Awake are both off by default.

> Apple hasn’t notarized this beta, so macOS may block it on first launch. See the [installation guide](docs/guide.md#english). See the guide before replacing an older helper.

## Clipboard

Choose **Enable Clipboard History** in the empty list or **… → Track Clipboard**. After you confirm, Overhead saves current and future copies of text and images on this Mac. Copy a few links, then click an earlier one to put it back on the clipboard. Switch to your other app and press <kbd>⌘</kbd> + <kbd>V</kbd>.

![The Clipboard tutorial highlights the menu for enabling tracking](images/en/clipboard.png)

- Star a clip to keep it. Click the star above the list to see your favorites.
- Click a thumbnail to preview an image and copy it for pasting.
- Pause tracking before copying passwords. Overhead reads the current clipboard when tracking starts, so copy something non-sensitive before resuming.

## Quick Notes

Click the compose button in the right pane. The first non-empty line becomes the title. Use the **+** at the bottom left to format a heading or list.

![Quick Notes with the compose button highlighted](images/en/formatting.png)

### Write alongside another app

Open the note in its own window and place it next to your browser. Search on the left and keep writing on the right. Overhead saves your notes locally as Markdown files.

<p align="center"><img src="images/en/writer.png" width="640" alt="A separate notes window with search, a list of notes, and the editor"></p>

## Settings

Click the sliders at the top right of the timer. Under **General**, choose an appearance and language. Under **Activation**, you can also enable the Dynamic Island on external displays.

![Settings tutorial showing appearance, language, and activation options](images/en/settings.png)

## Updates and feedback

Open **Settings → About** to find these three buttons.

<p align="center"><img src="images/en/about.png" width="360" alt="About Overhead with Software Update, View Tutorial, and Feedback buttons"></p>

| Button | What it does |
| --- | --- |
| Software Update | Check now or leave daily checks on. Choose Update and Restart to install after your wake session ends. Install manually if upgrading from 0.8.1 or earlier. |
| View Tutorial | Reopen the illustrated walkthrough. |
| Feedback | [Report a bug or suggest a feature](https://github.com/Jasonho618/Overhead/issues/new/choose). Issues are public. Hide private notes and clipboard contents in screenshots. |

[Releases](https://github.com/Jasonho618/Overhead/releases) · [Privacy](PRIVACY.md) · [License](LICENSE.md) · [Security](SECURITY.md)

© Jasonho618
