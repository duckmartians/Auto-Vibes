<h1 align="center">Auto Vibes: AI Video Automation &amp; Downloader</h1>

<p align="center"><b>Turn Vibes AI into a batch image and video studio - paste prompts, press Start, and every result lands on your computer.</b></p>

<p align="center">
  <b>English</b> ·
  <a href="README.vi.md">Tiếng Việt</a>
</p>

<p align="center">
  <a href="https://chromewebstore.google.com/detail/auto-meta-automation-for/bchhcfjoloinebjpbfklckgohpjehdmf"><img alt="Get it on the Chrome Web Store" src="https://img.shields.io/badge/Chrome%20Web%20Store-Add%20to%20Chrome-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white"></a>
  <a href="https://duckspace.net/en/auto-vibes/"><img alt="Website" src="https://img.shields.io/badge/Website-duckspace.net-E8590C?style=for-the-badge"></a>
</p>

<p align="center"><a href="https://duckspace.net/en/auto-vibes/"><img alt="Auto Vibes: AI Video Automation &amp; Downloader for Meta Vibes" src="docs/screenshots/en/cover.webp" width="860"></a></p>

Chrome extension that automates Meta Vibes (vibes.ai): batch-generate AI videos and images from a prompt list, with a queue, role-based references, auto-download.

**Full guide, screenshots and videos: [duckspace.net/en/auto-vibes](https://duckspace.net/en/auto-vibes/)**

> **Formerly "Auto Meta - Automation for Meta AI".** Auto Vibes is the new name and version of the same extension, under the same Chrome Web Store listing. It now works on **vibes.ai** (no longer on meta.ai/media).

---

## Get started

1. **Sign in to Vibes AI** - Sign in to your own Vibes AI account (Facebook / Instagram) on vibes.ai in Chrome. The status box in the top bar shows your account name once connected.
2. **Open the control panel** - Click the Auto Vibes toolbar icon (or the floating button on vibes.ai) and sign in with Google to load your plan.
3. **Paste prompts &amp; press Start** - Pick Vibes Image or Vibes Video, paste prompts, set aspect ratio, count and resolution, then Add to queue and press Start. Results go to Downloads, task by task.

[Get it on the Chrome Web Store](https://chromewebstore.google.com/detail/auto-meta-automation-for/bchhcfjoloinebjpbfklckgohpjehdmf) · [Watch the video tutorial](https://www.youtube.com/watch?v=qTh2PDmVbgg)

---

## Features

Shown with sample data.

### Vibes Image - batch images

Text → image and image → image, up to 4 images per prompt, in 9:16, 16:9 or 1:1. Every row has three reference slots, **Character / Scene / Style**; the table shows the results, generation time and status of each row.

<img alt="Auto Vibes: Vibes Image - batch images" src="docs/screenshots/en/image.webp" width="760">

### Vibes Video - batch videos

Text → video and image → video at 480p or 720p, up to 4 videos per prompt. Reference by **Start / End image** or 3 component images; load many images at once and distribute them automatically: start only, 1 start - N ends, N starts - 1 end, chain 1:2→2:3, pairs 1:2→3:4. Press ▶ to open a finished video.

<img alt="Auto Vibes: Vibes Video - batch videos" src="docs/screenshots/en/video.webp" width="760">

### Library that auto-matches prompts

A shared reference library assigns images to rows when the prompt mentions their name, by keyword or exact name. A naming check shows which names may collide. Names tagged like `anna_char`, `beach_scene`, `shot1_start` go straight into the right slot.

<img alt="Auto Vibes: Library that auto-matches prompts" src="docs/screenshots/en/library.webp" width="760">

### Multi-task queue

Each Add to queue becomes a task that keeps the settings it was added with. Rename a task and its subfolder, reset, skip or delete it; pause and resume the whole batch. Lite and Plus hold 10 tasks, Max is unlimited.

<img alt="Auto Vibes: Multi-task queue" src="docs/screenshots/en/queue.webp" width="760">

### Export &amp; re-import prompts

Filter the table by status, read the error reason right under the row, retry failed rows or run only the selected ones. Export prompts to a file to edit them; on re-import only rows whose prompt changed go back to waiting and get regenerated.

<img alt="Auto Vibes: Export &amp; re-import prompts" src="docs/screenshots/en/prompts.webp" width="760">

### Full-size viewer

Click a result image to see it full size with its prompt, flip through with the ← → keys, and open the folder holding the file right from the viewer.

<img alt="Auto Vibes: Full-size viewer" src="docs/screenshots/en/viewer.webp" width="760">

### Run log

The log records every step of a batch: which row started, how many files it produced, what failed and which retry it is on. It opens by itself on errors; copy it or download it as TXT.

<img alt="Auto Vibes: Run log" src="docs/screenshots/en/log.webp" width="760">

### File naming &amp; downloads

Save directly or one folder per task inside Downloads. File names follow presets (row number, prompt, timestamp, date, prefix) or your own pattern, with a live preview; videos always get a `_480p` / `_720p` suffix. Interface in 11 languages.

<img alt="Auto Vibes: File naming &amp; downloads" src="docs/screenshots/en/settings.webp" width="760">

---

## Plans

The free Basic plan cannot run generation on Vibes AI - you need Lite or higher. Plans pay for the automation tool only; how much you can generate depends on your Vibes AI account. No auto-renewal. Prices are shown inside the extension, and you pay there too.

| Plan | What you get |
|---|---|
| **Lite** | Image &amp; video generation on Vibes AI · 10 threads, unlimited prompts, 10 tasks · 4 images / 4 videos per prompt · Every reference mode, auto retry · Extension only (no desktop app) |
| **Plus** | Everything in Lite · Also [G-Labs Studio](https://duckspace.net/en/g-labs-studio/) Plus: Google Flow, Grok, GPT Image 2, workflow, video editing |
| **Max** | Everything in Plus · Unlimited queue, up to 1000 threads · [G-Labs Studio](https://duckspace.net/en/g-labs-studio/) Max, including the MCP &amp; REST API server |

---

## Requirements and details

| | |
|---|---|
| **Requires** | Google Chrome |
| **Accounts** | A Vibes AI account (Facebook / Instagram) signed in on vibes.ai + Google sign-in to load your plan |
| **Permissions** | Storage, downloads, Google sign-in; only accesses vibes.ai, the license server and googleapis.com (to read your email) |
| **Reference images** | Images over 3.8 MB are shrunk automatically before upload |
| **Languages** | 11 languages, including English and Vietnamese |
| **Version** | [See the latest version on the Chrome Web Store](https://chromewebstore.google.com/detail/auto-meta-automation-for/bchhcfjoloinebjpbfklckgohpjehdmf) · Chrome updates it automatically |

---

## Permissions and privacy

| Permission | Why |
|---|---|
| `storage`, `unlimitedStorage` | Keep your prompts, queue, reference library (stored as images), settings and session in the browser; the extra quota stops the library from being silently lost. |
| `alarms` | A light timer that keeps the batch engine running while the panel is in the background. |
| `downloads`, `downloads.open` | Save results to your Downloads folder and open them from the results table. |
| `identity`, `identity.email` | Google sign-in and reading your account email to identify your licence plan. |
| `https://vibes.ai/*` | Runs the generation on your own vibes.ai session. |
| `https://glab.duckmartians.info/*` | The licence server - only checks your plan and its limits. |
| `https://www.googleapis.com/*` | Reads your Google account email once after sign-in. |

Prompts, images, videos, queue, library and settings **stay in your browser**; generation goes straight from your own vibes.ai session. The licence server only receives your Google email, a sign-in token (used transiently) and a random install ID. No remote code is loaded.

---

## Where your data lives

| What | Where |
|---|---|
| Generated images | `Downloads/AutoVibes/Image` by default (directly, or one subfolder per task) |
| Generated videos | `Downloads/AutoVibes/Video` by default (directly, or one subfolder per task) |
| Prompts, queue, library, settings, session | The extension's local storage in Chrome (`chrome.storage.local`) |

When a plan ends, the extension returns to Basic; your data in the browser stays as it is.

---

## Troubleshooting

**"Not signed in on the vibes.ai tab"** - sign in to Vibes AI on the vibes.ai tab; the extension picks it up automatically. Click the **Vibes account** box to re-check.

**"Could not reach the vibes.ai tab"** - reload (F5) the vibes.ai tab and press Start again. Don't close the vibes.ai tab while a batch is running.

**Start does nothing / "upgrade" prompt** - the Basic plan can't generate on Vibes AI. Check the plan badge in the top bar; after paying, click **Refresh status**.

**Signed out with "CONFLICT DETECTED"** - your licence was signed in on another device. Sign in again to continue here.

**Chrome asks where to save every file** - go to `chrome://settings/downloads` and turn off **Ask where to save each file before downloading**.

**A row fails with a policy error** - Vibes AI blocked the content (often a celebrity, violence, minors or sexual content in the prompt or reference image). Edit it and rerun the row.

---

<sub>Auto Vibes is an independent tool, not affiliated with, sponsored or endorsed by Meta or Vibes AI. Meta, Vibes, Facebook and Instagram are trademarks of Meta Platforms, Inc.</sub>

---

## FAQ

**Can I use it for free?**<br>
No. The Basic plan cannot run generation on Vibes AI; you need Lite or higher.

**Which accounts do I need?**<br>
A Vibes AI account (Facebook / Instagram) signed in on vibes.ai in the same browser, and a Google account to identify your license plan.

**Does a plan mean unlimited generation?**<br>
No. Images and videos are made by your own Vibes AI account, within its limits. Your plan only sets threads, prompts, tasks and which modes are unlocked.

**What video resolution?**<br>
480p or 720p, up to 4 videos per prompt.

**Does closing the control panel stop the batch?**<br>
No. The batch runs inside the vibes.ai tab, so it keeps going. Prompts, queue and reference images are saved and restored when you reopen the panel. Don’t close the vibes.ai tab while it runs.

**Where are results saved?**<br>
In Chrome’s Downloads folder - directly or one subfolder per task. Click an image to view it large, press ▶ to open a video, or use the folder button to open where it was saved.

**Do I have to start over to fix a prompt?**<br>
No. Click Export prompts, edit the file, then Re-import prompts: only rows whose prompt changed go back to waiting to be regenerated; unchanged rows are left alone.

**Where does my data go?**<br>
Prompts, images, videos, queue, library and settings stay in your browser; generation goes straight from your own vibes.ai session. The license server only receives your Google email, a sign-in token (used transiently) and a random install ID. See the [Privacy Policy](https://duckspace.net/privacy.html#en).

**What is Auto Meta?**<br>
The old name and version of this same extension (images only, on meta.ai). The current version is Auto Vibes, under the same Chrome Web Store listing.

**Where do I see prices and pay?**<br>
See prices and pay inside the extension (Upgrade in the top bar). The plan activates on the account you signed in with; press Refresh status after 1-3 minutes.

**Already on G-Labs Studio Plus/Max?**<br>
Sign in with the same Google account and Auto Vibes works - Plus and Max cover both the desktop app and the extension.

**What happens when my plan ends?**<br>
Plans never auto-renew. When one ends the extension returns to Basic (no generation); your data in the browser stays as it is.

**Can I get a refund?**<br>
Yes, within the first 24 hours after payment. Details in the [Refund Policy](https://duckspace.net/refunds.html#en).

---

## Documentation

- [Detailed guide](docs/GUIDE.md): every page, option and tip

---

## More tools

- [Auto Flow](https://duckspace.net/en/auto-flow/)
- [Auto Vids](https://duckspace.net/en/auto-vids/)
- [G-Labs Studio](https://duckspace.net/en/g-labs-studio/)
- [Auto Pics](https://duckspace.net/en/auto-pics/)
- [See every app](https://duckspace.net/en/apps/)

---

<p align="center"><a href="https://duckspace.net/en/">duckspace.net</a> · <a href="https://www.youtube.com/@duckmartians">YouTube</a> · <a href="https://t.me/+eXFkN4vi1Tg3Zjg9">Telegram</a></p>

<sub>Auto Vibes is an independent tool, not affiliated with, sponsored or endorsed by Meta or Vibes AI. Meta, Vibes, Facebook and Instagram are trademarks of Meta Platforms, Inc. You are responsible for complying with Vibes AI’s terms.</sub>
