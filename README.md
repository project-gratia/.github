<div align="center">

<!-- Replace with your logo: 128x128 PNG/SVG -->
<img src="docs/assets/logo.png" alt="Gratia" width="112" height="112" />

# Gratia Downloader

**Powerful tools, made gentle.**

Paste a link. Pick what you want. Done.
No command line, no settings maze, no ads, no cost.

[Download](#download) · [How it works](#how-it-works) · [FAQ](#faq) · [Project Gratia](#project-gratia)

</div>

<!-- Replace with a real screenshot or a short looping GIF of the main window -->
<p align="center">
  <img src="docs/assets/screenshot.png" alt="Gratia Downloader main window" width="720" />
</p>

---

## Why Gratia

The best download tools in the world live in a terminal. They are fast, reliable and endlessly capable, and most people will never open one.

Gratia Downloader puts that power behind a calm, simple window. It does the heavy lifting quietly, and when something goes wrong it tells you what happened in plain language instead of dumping a wall of text.

*Gratia* is Latin for grace, and for something given freely. That is the whole idea: well-made software that costs nothing and asks for nothing.

## Features

- **Paste and go.** Drop in a link and see the title, thumbnail and available options before you download anything.
- **Quality that makes sense.** Choose video or audio, and a quality level, without learning what a codec is.
- **A queue you can trust.** Add as many links as you like. Pause, resume and reorder without losing progress.
- **Live progress.** Clear percentage, speed and time remaining, updated smoothly.
- **Tidy files.** Finished downloads are merged into a single MP4 with the thumbnail and metadata embedded, and named properly.
- **Fast.** Downloads use multiple connections at once, with adjustable parallel downloads.
- **Human error messages.** If a link can't be downloaded, you get a reason and a next step.
- **Free.** No account, no ads, no tracking, no paid tier.

## Download

> **Status:** early release. Expect rough edges, and please report them.

| Platform | Architecture | Download |
|---|---|---|
| Windows | x64 | [Gratia-Downloader-x64.exe](#) |
| Windows | ARM64 | [Gratia-Downloader-arm64.exe](#) |
| macOS | Apple Silicon / Intel | [Gratia-Downloader.dmg](#) |

<!-- Replace each (#) with your real release links. -->

On first launch, Gratia downloads the media tools it needs (see [Where things come from](#where-things-come-from)). This happens once and needs an internet connection.

## How it works

1. **Paste** a link into the box.
2. **Choose** video or audio and a quality.
3. **Download.** Watch the progress, and find the finished file in your chosen folder.

## Where things come from

Gratia is a friendly face on top of two excellent open-source projects:

- **[yt-dlp](https://github.com/yt-dlp/yt-dlp)** finds and downloads the media.
- **[FFmpeg](https://ffmpeg.org)** merges, converts and embeds the finished files.

FFmpeg is **not bundled** inside the app. On first launch Gratia downloads a pinned, tested build from our own storage and verifies its signature and SHA-256 checksum before using it. The license text and the **complete corresponding source** for that exact build are published alongside it:

```
/ffmpeg/
├── <platform>.7z        the build the app downloads
├── LICENSE.txt          license for that build
└── source.tar.*         matching source, same version as the build
```

FFmpeg runs as a separate program and is a trademark of its respective owners. Gratia is not affiliated with or endorsed by the FFmpeg or yt-dlp projects. Full credits are in the app under **About → Licenses**.

## Original work

Gratia Downloader is original software, designed and built by its author. It is not a clone, a fork, or a reverse-engineered copy of any other application.

It uses well-known open-source tools as its engine, credited above, and everything else is our own.

## FAQ

**Is it really free?**
Yes. No ads, no accounts, no paid version.

**Does it collect my data?**
No. Gratia has no analytics or telemetry. It talks to the sites you ask it to download from, and to our storage to fetch the media tools.

**Why did a download fail?**
Sites change often, and downloaders have to keep up. Update to the latest version first. If it still fails, [open an issue](../../issues) with the link (if you're comfortable sharing it) and the message you saw.

**Which sites work?**
Anything yt-dlp supports, which covers a very large number of sites. See the [supported sites list](https://github.com/yt-dlp/yt-dlp/blob/master/supportedsites.md).

**Is the source code available?**
Yes, you can read it. Gratia is *source-available*, not open source: you are free to look through the code and verify what it does, but the license limits how it can be used, copied or redistributed. See [License](#license).

## Use it responsibly

Download only content you have the right to save: your own, content that is freely licensed, or material you are allowed to keep for personal use where you live. You are responsible for following the terms of the sites you use and your local laws.

## Project Gratia

Gratia Downloader is the first app in **Project Gratia**, a series of polished, free tools that bring the power of command-line software to everyone. More are on the way.

## Feedback and support

- Found a bug or have an idea? [Open an issue](../../issues).
- Please include your operating system, the app version, and what you expected to happen.

## License

Copyright © Project Gratia.

The source code is published for transparency under the [PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0) (see [LICENSE](LICENSE)). This is a source-available license, **not** an open-source one: you may read, run and modify the code for non-commercial purposes, but you may not sell it or use it commercially.

Third-party components (yt-dlp, FFmpeg and others) are distributed under their own licenses, listed in the app and in the files above.

---

<div align="center">
<sub>Made with care, given freely.</sub>
</div>
