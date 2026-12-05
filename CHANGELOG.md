# Changelog

## [1.5.2] - 2026-12-05

### Changed

- Most recent jobs now appear at the top of the queue instead of the bottom, including newly dropped files, pasted links, expanded playlist items, retried failures, and re-queued format changes.

## [1.5.1] - 2026-12-04

### Fixed

- iPhone HEIC/HEIF photos now convert at full resolution instead of cropping to a single 640x896 corner tile. Still-image conversions to JPG, PNG, TIFF, BMP, HEIC, and AVIF now go directly through macOS ImageIO, and HEIC/HEIF/AVIF images converted to WebP, QOI, GIF, or video are decoded at full resolution first.
- Copying files in Finder and pressing `Cmd+V` / `Ctrl+V` (or clicking Paste) now queues those files directly instead of pasting their filenames into the video link box.
- Pasting bare filenames like `IMG_5930.HEIC` or `clip.mp4` into the link box no longer turns them into broken `https://` links.
- Dragging photos directly out of Apple Photos now works, saving converted files to Downloads (or your chosen output folder) and cleaning up temporary copies automatically.
- Added support for HEIF, HIF, and common RAW photo extensions (`dng`, `cr2`, `cr3`, `nef`, `arw`).

## [1.5.0] - 2026-11-27

### Added

- Run 1, 2, or 4 jobs concurrently from the gear menu.
- Keeps your Mac from sleeping while conversions or downloads are running.
- Optional macOS notifications when a batch finishes (**Notify when done** in the gear menu).
- Drag completed files straight out of the queue into Finder, Mail, Slack, or other apps, plus an **Open output** menu item.
- Drag queue rows to reorder them, and retry all failures at once with **Retry failed**.
- Before/after file size comparison with percentage savings on finished jobs.
- Quick-pick chips for your recently used formats right under the format picker.
- Live playlist item progress (`item 2/15`) during multi-item downloads.
- Automatic fallbacks: switches to software encoding if VideoToolbox fails, and drops incompatible subtitles rather than failing the video.
- One-click **Copy command** button on the missing-ffmpeg setup screen.
- Project site on GitHub Pages (`docs/`).

### Fixed

- Embedded English subtitles are now kept in MP4, MOV, M4V, and MKV outputs instead of being stripped by ffmpeg.
- Quitting the app now saves unfinished jobs as queued (and keeps downloaded playlist files) so they resume cleanly on the next launch.
- `Cmd+V` / `Ctrl+V` paste handling now stays inside DropConvert's main window and respects text selection, so pasting works normally in file pickers ("Go to Folder"), About, and Details windows.
- ImageIO conversion preserves EXIF rotation, camera metadata, and Display P3 color, falls back to ffmpeg for exotic image formats like QOI, and lets you cancel video frame extraction.
- Sizing now caps the short side (`1080p` keeps 1920x1080 landscape and 1080x1920 portrait) so portrait videos and photos aren't shrunk unexpectedly.
- Folder scanning, stream checks, and process cleanup now run in the background so the UI stays responsive.
- Fixed rare truncated ffmpeg/yt-dlp error messages by draining stderr completely after exit.
- Case-insensitive output naming avoids filename collisions on macOS APFS (for example, `Clip.mov` and `clip.avi`).
- Homebrew detection for `yt-dlp` checks symlink targets instead of assuming every `/usr/local/` binary came from Homebrew.
- Normalized `music.youtube.com` links alongside other YouTube URLs.
- Resizing the main window manually is no longer overridden when jobs are added or removed.
- Unavailable custom output folders (such as an unmounted external drive) now show a clear warning instead of silently saving elsewhere.

## [1.4.0] - 2026-11-23

### Added

- Audio downloaded from YouTube and other yt-dlp sites is tagged, so Apple Music shows a proper title and artist.
  The title and artist come from YouTube's track and artist when it has them, otherwise from an "Artist - Title"
  video title, otherwise from the channel name (without "VEVO" or " - Topic"). Labels such as "(Official Video)"
  or "[Lyrics]" are dropped from the title. The year is set only from a release date, never the upload date, and
  the video description is left out; the video link goes in the comment.
- The video thumbnail is embedded as square, center-cropped cover art in MP3, M4A (AAC and ALAC), AIFF and FLAC
  downloads. If the image can't be used, the audio is converted without it and the job says so.
- MP3 files are written with ID3v2.3 tags, and AIFF files now carry tags at all.

## [1.3.2] - 2026-11-05

### Fixed

- Ctrl+V/Cmd+V now always inserts a line feed between the existing link box text and the clipboard
  contents. A URL copied without a trailing newline could previously fuse onto the previous link
  (for example, `clip.mp4https://…`), leaving the new link unparsed.

## [1.3.1] - 2026-11-05

### Fixed

- Ctrl+V now appends clipboard links even when the link box has lost focus. Previously it relied on the
  responder chain, so a paste could silently go nowhere until the Paste button was used. Ctrl+V and the
  Paste button now share the same link draft, and standard paste still replaces selected text when the
  field is focused.

## [1.3.0] - 2026-11-05

### Added

- Queue persistence: unfinished jobs survive a quit or crash and are restored on launch.
- Pause/resume for the queue, per-job format changes, reordering, and removal.
- Cookies-from-browser support for age-restricted, members-only, and bot-checked videos.
- Optional full-playlist downloads and English subtitle embedding.
- One-click yt-dlp update, with Homebrew detection and a clear result message.
- Friendly error hints for common yt-dlp and ffmpeg failures, plus a details sheet with copyable stderr.
- Automatic re-encode fallback when "Copy streams" fails because codecs don't fit the container.
- Preflight checks for missing audio/video streams, unwritable output folders, and low disk space.
- AVIF and HEIC still images through macOS ImageIO, plus ALAC, CAF, and OGG Opus audio.
- Recursive folder drops, a flexible window width, and accessibility labels on icon-only controls.
- Diagnostics report with tool paths, versions, settings, and recent job errors.
- 31 unit tests covering URL parsing, naming, format arguments, progress parsers, error hints, and persistence.
- CI and tag-driven release workflows, a single-source version file, and SHA-256 checksums.
- Optional Developer ID signing and notarization support in the build scripts.
- Homebrew tap/cask install path.

### Changed

- Split the app into a testable `DropConvertCore` library and a thin executable target.
- Tool discovery now falls back to the user's login shell, so Homebrew/pipx installs are found from Finder launches.
- ffmpeg/yt-dlp discovery runs off the main thread, with a progress indicator.
- Staging folders are cleaned on launch instead of after 24 hours.
- Quitting cancels running jobs and terminates the whole process tree, including yt-dlp's ffmpeg children.
- Enabled Swift strict-concurrency checking and removed the remaining compiler warnings.
- The app now reports the bundle version instead of a hardcoded fallback.

### Fixed

- The README's Gatekeeper instructions now match macOS 15 and later.
- WebP is documented as requiring an ffmpeg build with libwebp; the Homebrew build currently lacks it.
- Long titles are truncated to stay under the filesystem's 255-byte name limit.

## [1.2.1] - 2026-11-04

- Added the About window, version display, feature pills, and a compact content-sized window.
- Added YouTube/link downloads and AIFF output.

## [1.2.0] - 2026-11-04

- Added a universal DMG build and GitHub release assets.
