<p align="center"><strong>English</strong> &nbsp;|&nbsp; <a href="./README.ja.md">日本語</a></p>

# Leftline (formerly Flote)

A floating sticky note for Mac that turns your scribbles into a checklist, and shows you the line you were on after an interruption.

**[Download Leftline for Mac (free)](https://github.com/tomarai85/leftline/releases/latest/download/Leftline.dmg)** · Apple silicon · macOS 14 or later · no account · signed and notarized by Apple

![A Leftline note before and after Organize: six loose lines become a title, two points and three checklist items](./docs/organize.png)

- **Write.** Option+Space opens a note over any app, full-screen apps included.
- **Organize.** One click sorts what you typed into a title, points and checkboxes. One more click brings back your original text.
- **Pick up where you left off.** Tuck a note away when you get interrupted. Later it shows the line you were on at the edge of the screen. Click it and keep writing.

![A small Leftline card at the edge of the screen showing the next line to write](./docs/resume.png)

## Try it

1. [Download Leftline.dmg](https://github.com/tomarai85/leftline/releases/latest/download/Leftline.dmg), open it, and drag Leftline to Applications.
2. Launch Leftline and press Start.
3. Type a few lines in the note that opens and press **Organize** (the wand).
4. Press `Option + Space`, write a line, then choose **Put away and remind me where I left off** from the note's "…" menu and go back to work.

To find a note you put away, click the glass ribbon on the screen. It lists your notes with what is left to do in each, and you can tick tasks off there. To see them on your iPhone, copy them to Apple Reminders from the note's "…" menu. To update, choose **Check for Updates…** from the Leftline menu bar icon. [Release notes](https://github.com/tomarai85/leftline/releases/latest)

## AI and your notes

Notes are stored on your Mac, encrypted with AES-256-GCM. There is no telemetry.

Organize works on every supported Mac, even without an AI model. With one, it is better at telling tasks from other lines. You can use Apple Intelligence (macOS 26 or later, on supported Macs) or a local model you download once (880 MB). Both run on your Mac. You can also add a Claude key or an OpenAI-compatible service in Settings; the text of a note you organize may then be sent to that service.

Deleted notes can be restored for 30 days.

## Build from source

```
cd apps/macos
open Flote.xcodeproj
```

Press `Cmd + R` to run. The source here is from version 1.0.5 and is older than the current download.

---

## License -- FSL-1.1-ALv2

Leftline is released as **source-available**:

- **Allowed right now** (= Permitted Purpose):
  - Personal use (= running it yourself as an end user on your own Mac)
  - Internal use (= distributing it to employees / contractors within your company or lab)
  - Non-commercial education / research
  - Reading the source, modifying it, maintaining your own fork
- **Not allowed** (= Competing Use):
  - Hosting Leftline as a SaaS / commercial product for third parties
  - Building a commercial product that duplicates Leftline's functionality
- **After 2 years** (= from 2028-05-27): automatically converts to **Apache License 2.0** (= the [Functional Source License](https://fsl.software/)'s future-grant clause)

Full details in [LICENSE.md](./LICENSE.md). "FSL-1.1-ALv2" is synonymous with "FSL-1.1-Apache-2.0" (= ALv2 = Apache License Version 2.0).

### Why FSL

- **MIT / Apache from day one**: can't stop someone forking it and selling the same thing under a different brand
- **AGPL**: reads as "hard to use" to the community (= forces full source disclosure on every derivative product)
- **Fully closed**: gives up the transparency / trust that matters for solo indie development
- **FSL** sits between those three. A 2-year protection window followed by automatic OSS conversion gets "indie development speed + protection from copycats + long-term community payback" at the same time

---

## Roadmap

### Phase 1 (= 2026-05, this repository's public release -- reached v1.0.5 by 2026-07)
- Open-sourced (source-available) on GitHub under FSL-1.1-ALv2
- Added GitHub link + free-beta narrative + pre-launch email waitlist to the site
- Free beta continues (= ¥0 for now, no end date)
- Apple Developer Program enrollment + proper signing + notarization complete (= from v1.0), notarized dmg distributed via GitHub Releases + Sparkle auto-update
- AI Organize rebuilt around on-device Apple Foundation Models (macOS 26+) + a bundled local model (Qwen 2.5 MLX), dropping the Ollama dependency. Added Gemini as a second BYO-key cloud option alongside Claude

### Phase 2 (= timing TBD, evaluating freemium-light)
- After awareness grows (= GitHub stars / DAU / AI search hits, whichever comes first), consider a ~¥300 paid tier for new users
- Grandfathering existing free users is a separate decision, deferred to Phase 2
- One benchmark for pricing timing: "once Leftline is findable via AI search"
- Waitlist emails actually going out (= evaluating Loops / ConvertKit / Buttondown)
- Flutter-based Windows build

### Phase 3+
- Settings sync (= across multiple Macs / Mac+Windows)
- iOS exploration (= after Helix iOS's delivery path is settled)

---

## Contributing

During Phase 1, this repo is **issues only**:

- Bug reports / feature requests / usability feedback → GitHub Issues are very welcome
- Pull requests → **closed for now**. PR review reopens once the license auto-converts to Apache 2.0 in 2 years

Why:
- Phase 1 is for locking in brand voice / design intent
- One solo developer doesn't have the bandwidth to review PRs
- Once Apache 2.0 lands, forking + community-driven development becomes possible

For urgent security reports, contact directly rather than filing an Issue.

---

## Acknowledgements

- **Leftline is a Direct product.** Direct is a portfolio of native Mac tools built and run solo by Tomonori Arai (荒井 知憲). Sibling product: [Helix](https://direct-homepage.vercel.app) (= privacy-first Chromium-fork browser)
- Scribble-structuring AI runs on-device by default (= Apple's Foundation Models framework, or a bundled local model, Qwen 2.5 / MLX, on Macs without it). Optionally add a [Claude](https://www.anthropic.com/claude) (Anthropic) or Gemini (Google) API key for cloud processing
- Updates are delivered via the [Sparkle](https://sparkle-project.org) framework

---

## Links

- Site: https://leftline.vercel.app
- Direct (= parent): https://direct-homepage.vercel.app
- Author: Tomonori Arai (= 荒井 知憲) -- @TomArai85 on X (= personal brand)
- License: [FSL-1.1-ALv2](./LICENSE.md)
- This README is maintained in both languages: [日本語](./README.ja.md)
