<p align="center">
  <img src="https://webservices-org.github.io/FetchCove/assets/fetchcove-icon.png" alt="FetchCove app icon" width="112" height="112">
</p>

<h1 align="center">FetchCove</h1>

<p align="center">Save video, audio, chapters, and subtitles in a native Mac app powered by yt-dlp.</p>

<p align="center">
  <strong><a href="https://github.com/WEBServices-ORG/FetchCove/releases/download/v1.0.1/FetchCove-v1.0.1-arm64.dmg">Download for Apple Silicon (DMG)</a></strong>
  &nbsp;·&nbsp;
  <a href="https://github.com/WEBServices-ORG/FetchCove/releases/tag/v1.0.1">Release notes</a>
  &nbsp;·&nbsp;
  <a href="https://webservices-org.github.io/FetchCove/">Website</a>
</p>

**FetchCove 1.0.1 (build 24)** adds signed in-app updates for Apple Silicon Macs. Download the DMG above or the [ZIP](https://github.com/WEBServices-ORG/FetchCove/releases/download/v1.0.1/FetchCove-v1.0.1-arm64.zip). Both contain the same Developer ID signed, Apple-notarized app. The deployment target is macOS 14 or later.

**Upgrading from 1.0.0 or earlier?** Install this release manually once. For future updates, choose **FetchCove → Check for FetchCove Updates…**. Automatic checks are on by default. You can turn them off in **Tools & Updates**. FetchCove asks before installing. The yt-dlp updater remains separate.

## What you can do

- Save video, audio, or both from one download. Choose a resolution cap, original audio, or 320 kbps MP3.
- Keep the full recording, split it into chapters, or save both. FetchCove can create matching SRT files with chapter-relative timestamps when captions are available.
- In **All options**, press Command-F in Browse options to search the catalog. See how many times each option appears in your command and add it again as needed.

## Install and use

1. Open the DMG and drag **FetchCove** into **Applications**.
2. Install [yt-dlp](https://github.com/yt-dlp/yt-dlp#installation) and [FFmpeg](https://ffmpeg.org/download.html) separately. FetchCove also uses `ffprobe`, which comes with FFmpeg. If you already use Homebrew, run `brew install yt-dlp ffmpeg`.
3. Open FetchCove. In **Tools & Updates**, verify the tool paths and adjust them if your tools are installed elsewhere.
4. Paste a media link, choose what to save and where, then click **Download**. Available formats, chapters, and subtitles depend on the source.

## Feedback and support

[Report a problem](https://github.com/WEBServices-ORG/FetchCove/issues/new) with your macOS version, FetchCove build, yt-dlp version, and steps to reproduce it. Remove private URLs and credentials from anything you share.

[Sponsor on GitHub](https://github.com/sponsors/WEBServices-ORG) or [support FetchCove via PayPal](https://www.paypal.com/ncp/payment/VRVYW4BB3CH3L).

FetchCove is free to download. The app source code is private. [Third-party notices](https://webservices-org.github.io/FetchCove/third-party-notices.txt) cover yt-dlp and the other tools it uses.
