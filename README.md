# DropConvert

<p>
  <img alt="macOS 14+" src="https://img.shields.io/badge/macOS-14%2B-black?logo=apple&logoColor=white">
  <img alt="Universal" src="https://img.shields.io/badge/universal-arm64%20%7C%20x86__64-blue">
  <img alt="CI" src="https://github.com/BobClawblaw/dropconvert/actions/workflows/ci.yml/badge.svg">
  <img alt="Video conversion" src="https://img.shields.io/badge/video-conversion-orange">
  <img alt="Image conversion" src="https://img.shields.io/badge/image-conversion-yellow">
  <img alt="YouTube download" src="https://img.shields.io/badge/YouTube-download-red?logo=youtube">
  <img alt="MP4" src="https://img.shields.io/badge/MP4-video-9cf">
  <img alt="AVIF" src="https://img.shields.io/badge/AVIF-image-green">
  <img alt="HEIC" src="https://img.shields.io/badge/HEIC-image-green">
  <img alt="AIFF" src="https://img.shields.io/badge/AIFF-audio-purple">
  <img alt="WAV" src="https://img.shields.io/badge/WAV-audio-teal">
  <img alt="ffmpeg" src="https://img.shields.io/badge/powered%20by-ffmpeg-green">
  <img alt="yt-dlp" src="https://img.shields.io/badge/powered%20by-yt--dlp-lightgrey">
</p>

A small macOS app: drop a video, photo, audio file, or folder onto its menu-bar icon (or into its window) and it converts
the media to the format you picked. You can also paste YouTube and other yt-dlp links to download and convert them in one
step. Converted files save beside the original, in a folder you choose, or in Downloads for links.

**Project site:** [bobclawblaw.github.io/dropconvert](https://bobclawblaw.github.io/dropconvert/)

![DropConvert window](docs/dropconvert-window.png)

DropConvert also has a Dock icon and a regular resizable window with the same controls. If macOS hides the menu-bar item
because the menu bar is crowded, the window opens instead; reopen it anytime from the Dock icon or the DropConvert menu.

## Download

- **GitHub release:** [latest macOS build](https://github.com/BobClawblaw/dropconvert/releases). Each DMG ships with a
  SHA-256 checksum.
- **Homebrew:** trust the tap once, then install:

  ```sh
  brew trust bobclawblaw/tap
  brew install --cask bobclawblaw/tap/dropconvert
  ```

  Update later with `brew upgrade --cask dropconvert`.

GitHub builds are ad-hoc signed unless a Developer ID identity is configured. On macOS 15 and later, if macOS blocks the
first launch, open **System Settings → Privacy & Security**, scroll to the message about DropConvert, and click **Open
Anyway**. (The older right-click → Open shortcut no longer overrides Gatekeeper.) Homebrew installs usually avoid the
prompt, but if macOS still blocks launch, use the same Open Anyway flow.

Verify a download with:

```sh
shasum -a 256 -c DropConvert-1.5.1.dmg.sha256
```

The `.sha256` file matches the DMG filename, so `-c` works directly when both files are in the same folder.

## Features

- Convert local videos, still images, animated GIFs, and audio between the formats below.
- Drop folders to convert every supported file inside them recursively, scanned in the background.
- Copy files in Finder and press `Cmd+V` to queue them, or drag photos straight out of Apple Photos.
- Paste one or many links to download with yt-dlp and convert to your chosen format.
- Use cookies from Safari, Chrome, Firefox, Edge, Brave, or Chromium for age-restricted, members-only, and
  "confirm you're not a bot" videos.
- Download full playlists with live item counts (`item 2/15`), embed English subtitles in MP4, MOV, M4V, and MKV
  outputs, and update yt-dlp from the gear menu.
- Downloaded audio is tagged for Apple Music and other players: title, artist, release year when available, and square
  cover art from the video thumbnail (MP3, M4A, AIFF, FLAC).
- Converts still images (including full-resolution iPhone HEIC and RAW photos) using macOS ImageIO for JPG, PNG, TIFF,
  BMP, HEIC, and AVIF, keeping rotation, camera metadata, and Display P3 color intact.
- Pause the queue, run 1, 2, or 4 jobs at once, change a job's format before it runs, drag to reorder, retry failed
  jobs, and switch quickly with recent format chips.
- Completed jobs show before/after file size savings and can be dragged straight out of the queue into Finder, Mail,
  Slack, or other apps.
- Unfinished jobs (including downloaded playlist items) are saved and resume automatically after a quit or crash.
- Keeps your Mac awake while jobs run and sends optional notifications when a batch finishes.
- Cancelling stops the entire process tree, including yt-dlp's ffmpeg child processes.
- Automatic fallbacks: re-encodes if "Copy streams" won't fit the container, falls back to software encoding if
  VideoToolbox fails, and skips problematic subtitles or cover art instead of failing the whole job.
- Checks files before starting so missing audio/video tracks, unavailable output folders, and low disk space are caught
  early.
- **gear menu → Copy diagnostics** copies tool paths, versions, settings, and recent errors for bug reports.

## Formats

| Kind | Formats |
|---|---|
| Video | MP4 (H.264, HEVC, AV1), MOV (H.264, HEVC, ProRes 422), M4V, MKV (H.264, HEVC), WebM (VP9, AV1), AVI (MPEG-4 Part 2), MPG (MPEG-2), MPEG-TS, FLV, 3GP, WMV, OGV (Theora) |
| Still image | JPG, PNG, WebP, AVIF, HEIC, TIFF, BMP, QOI |
| Animated image | GIF (two-pass palette) |
| Audio only | MP3, M4A (AAC, ALAC), WAV, AIFF, CAF, OGG Opus, FLAC |

Only formats your ffmpeg build and macOS can encode are listed. Still images (JPG, PNG, TIFF, BMP, HEIC, AVIF) use macOS
ImageIO when converting from another image so iPhone HEIC and RAW photos keep full resolution, rotation, and Display P3
color; converting a video to a still image grabs its first frame. Homebrew's ffmpeg build currently lacks `libwebp`, so
WebP stays hidden unless your ffmpeg build includes it.

## Links

Paste links into the "Paste video links" box (one per line, or separated by spaces, commas, or semicolons) and click
Download. YouTube variants (`youtu.be`, `music.youtube.com`, `/shorts/`, `/embed/`, `/live/`) are normalized and
duplicates are removed automatically.

- **Cookies:** gear menu → Cookies for sign-in. Safari may ask for Full Disk Access the first time.
- **Playlists:** gear menu → Download full playlists. Each video is downloaded and queued as its own conversion.
- **Subtitles:** gear menu → Embed English subtitles (for video outputs).

Downloads are staged in a temporary folder and cleaned up once conversion finishes, fails, or is cancelled. Converted
links go to your chosen output folder, or to Downloads when none is set. Files are named after the video title, numbered
if a file already exists, and safely shortened if a title exceeds the filesystem limit.

## Options

- **Quality:** Low / Medium / High, mapped to each encoder's own scale (CRF for x264/x265/VP9/AV1, `-q:v` for
  VideoToolbox and MPEG encoders, profile for ProRes, bitrate for audio, compression quality for lossy images). Lossless
  formats (PNG, TIFF, BMP, QOI, WAV, AIFF, CAF, FLAC, ALAC) don't need a quality setting.
- **Size:** Original, 2160p, 1080p, 720p, or 480p. Caps the short side (so `1080p` keeps 1920x1080 landscape and
  1080x1920 portrait) and never upscales. Video dimensions are rounded to even numbers for 4:2:0 encoders; lossless
  still images keep exact pixels unless you pick a smaller size.
- **Copy streams (no re-encode):** remuxes into the new container without re-encoding. Fast and lossless, and if the
  codecs don't fit the container (like H.264 in WebM), DropConvert automatically retries with a re-encode.
- **Hardware encoder (gear menu):** uses VideoToolbox for H.264, HEVC, and ProRes. On by default for speed; turn it off
  for `libx264`/`libx265` if you prefer smaller files. If VideoToolbox rejects an unusual file, DropConvert automatically
  falls back to software encoding.
- **Gear menu:** concurrent jobs (1 / 2 / 4), output folder, show in Finder when done, notify when done, launch at
  login, cookies, playlists, subtitles, update yt-dlp, copy diagnostics, About.

Jobs run in the order they were added (1 at a time by default, or up to 2 or 4 at once from the gear menu). Failed or
cancelled jobs leave no partial files, and existing files are never overwritten (`clip.mp4` becomes `clip 2.mp4`).
DropConvert also registers as an "Open With" app for videos, audio, and images in Finder.

## Requirements

- macOS 14 or later
- `ffmpeg` (`brew install ffmpeg`). DropConvert checks Homebrew, MacPorts, common user bin folders, `PATH`, and your
  login shell, so tools installed with `pipx` or `asdf` are found too.
- `yt-dlp` (`brew install yt-dlp`) for downloading links.
- Xcode Command Line Tools (Swift 5.10+) if building from source.

## Troubleshooting

- **YouTube asks you to sign in:** open gear menu → Cookies for sign-in, pick your browser, and retry. Updating yt-dlp
  from the gear menu also helps.
- **Download fails with 403 or "requested format is not available":** update yt-dlp and try a different size.
- **App says ffmpeg isn't found:** install it with Homebrew, then click gear menu → Check for ffmpeg and yt-dlp. If it's
  in a custom location, make sure your login shell can find it (`command -v ffmpeg`).
- **A conversion fails:** click **Details** on the job to view the full ffmpeg/yt-dlp output, or copy diagnostics from
  the gear menu.
- **Gatekeeper blocks the app:** see the Download section above.

## Build

```sh
swift build --disable-sandbox
swift test --disable-sandbox
./scripts/build-app.sh            # builds build/DropConvert.app (ad-hoc signed)
./scripts/build-app.sh --install  # also copies it to /Applications and launches it
./scripts/build-dmg.sh            # builds build/DropConvert-<version>.dmg and its .sha256
./scripts/release.sh              # builds and publishes a GitHub release for version.txt
```

The version lives in `version.txt` and is injected into `Resources/Info.plist` during builds. The app icon
(`Resources/AppIcon.icns`) is generated by `scripts/make-icon.swift`; delete it to regenerate.

CI runs `swift build`, `swift test`, and an app bundle build on every push and pull request. Pushing a `v*` tag runs the
release workflow, which builds the DMG, writes the checksum, and publishes the GitHub release.

### Signing and notarization

`scripts/build-app.sh` and `scripts/build-dmg.sh` sign with a Developer ID Application certificate when one is found
(`DEVELOPER_ID` or your keychain) and fall back to ad-hoc signing otherwise. Set `NOTARIZE=1` along with `APPLE_ID`,
`APPLE_TEAM_ID`, and `APPLE_APP_PASSWORD` to notarize and staple with `notarytool`.

## About

DropConvert is a small macOS menu-bar app with a Dock icon and window fallback. Open **About DropConvert** from the app
menu or gear menu to see the version and supported features.

![About DropConvert](docs/dropconvert-about.png)

## License

MIT
