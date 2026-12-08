<p align="center"><img src="Resources/AppIcon.png" width="128" alt="VideoLoggerFCP orange film icon"></p>

# VideoLoggerFCP

Turn LosslessCut selections into reusable clips for Final Cut Pro, without copying or transcoding your original media.

VideoLoggerFCP 1.0 is a local macOS AppKit application. Drop in your recordings and LosslessCut projects, select the ranges you need, and drag them directly to an existing Final Cut Pro Event or project timeline. Reuse the same selections in landscape and portrait projects.

![VideoLoggerFCP — English interface](docs/images/videologgerfcp-english.png)

*The running English application with synthetic demonstration recordings and six selected ranges. No private media is shown.*

## Why it exists

LosslessCut is useful for reviewing long recordings and naming useful ranges. VideoLoggerFCP brings those selections into Final Cut Pro while keeping the original filenames, source references and frame-aligned ranges. No intermediate video export is required.

**Workflow:** [LosslessCut](https://mifi.no/losslesscut/) → save LLC → import a folder into VideoLoggerFCP → select segments → native Drag & Drop → [Final Cut Pro](https://www.apple.com/final-cut-pro/).

## Features

- Import one or many LLC projects, MP4/MOV recordings, and folders with subfolders.
- Pair projects by `mediaFileName`; show recordings without LLC and missing media.
- Browse recordings and named segments in two panels; select ranges from multiple originals.
- Filter by analyzed, without LLC or missing media; search filenames.
- Remove selected entries or clear the session without touching files. Explicitly add them again to restore them.
- Drag native FCPXML data to an Event or existing timeline. No XML file needs to be saved.
- Preserve source timecode, audio references and frame timing; leave the target project's aspect ratio and resolution to Final Cut Pro.
- Optional CLI export of Keyword Ranges and stringout FCPXML.
- Entirely local processing, with no account, server or paid dependencies.

## Supported media and limits

MP4 and MOV with H.264 or HEVC/H.265, subject to AVFoundation support on the current computer. The engine validates every video presentation timestamp and frame duration. It supports CFR, small frame-duration variations, standard 0/90/180/270° rotation, square pixels and a single supported mono/stereo audio track.

**The app accepts small timing variations, held screen-recording frames and forward QuickTime trims in continuous clips.** It aligns ranges to the dominant frame grid and displays a notice. Larger VFR changes, gaps and explicitly flagged Log remain blocked. VideoLoggerFCP describes recognized Rec.709 and Rec.2020 SDR/HLG/PQ source color spaces, including the HLG base layer of compatible Dolby Vision media. For incomplete or unrecognized color metadata, it omits the color-space declaration so Final Cut Pro can inspect the original file. VideoLoggerFCP references the original recording without transcoding or forcing a color override. See [requirements](REQUIREMENTS.md) and [testing limits](docs/TESTING.md).

There is no claim of full iPhone HDR/VFR compatibility. Real iPhone footage and Final Cut Pro playback need manual verification. JPEG, PNG and other still images are not supported as source media.

## Requirements

- macOS 15 or later; tested locally on macOS Sequoia 15.7.9, Intel x86_64.
- Final Cut Pro for receiving clips; the reported integration environment is Final Cut Pro 12.3.
- Swift 6 / Command Line Tools for building (validated with Swift 6.1.2).
- Original recordings accessible at their existing locations, including external disks.

The build script produces separate packages for Intel (x86_64) and Apple Silicon (arm64). The current builds were checked on Apple Silicon with macOS 26.7.3.

## Download and install

Download **VideoLoggerFCP 1.0.0, build 105** from [GitHub Releases](https://github.com/chrisowicz/VideoLoggerFCP/releases/tag/v1.0.0-build105).

- [Apple Silicon — M-series Macs](https://github.com/chrisowicz/VideoLoggerFCP/releases/download/v1.0.0-build105/VideoLoggerFCP-1.0.0-build105-macOS-Apple-Silicon.zip)
- [Intel Macs](https://github.com/chrisowicz/VideoLoggerFCP/releases/download/v1.0.0-build105/VideoLoggerFCP-1.0.0-build105-macOS-Intel.zip)

Requires macOS 15 or later. Download the ZIP for your processor and its matching `.sha256` file from the release. Extract the ZIP, copy **VideoLoggerFCP.app** to `/Applications` using Finder, and double-click it.

If macOS blocks the first launch, open **System Settings → Privacy & Security → Open Anyway** and confirm. macOS saves the exception for subsequent launches.

The application is ad-hoc signed and **not notarized**. A downloaded copy may trigger Gatekeeper; follow [Apple's supported opening guidance](https://support.apple.com/en-gb/102445) only after verifying the source. Do not disable Gatekeeper globally.

## Build from source

```sh
sh Scripts/build-release.sh arm64
sh Scripts/build-release.sh x86_64
```

The standalone Release bundles are `dist/Apple-Silicon/VideoLoggerFCP.app` and `dist/Intel/VideoLoggerFCP.app`. Copy the one for your Mac to `/Applications` in Finder.

This build uses an ad-hoc signature. It is **not notarized** and is not signed with a paid Apple Developer identity. Downloaded copies may be blocked by Gatekeeper; follow Apple's supported opening procedure only after verifying the source. See [build and installation](docs/BUILDING.md).

## Languages

The interface supports **English and Polish**. English is the development language and fallback.
macOS chooses the first supported language in your ordered preferences: for example, German → Polish → English selects Polish, while German alone falls back to English.

To choose a language for this app only, open **System Settings → General → Language & Region → Applications**, add VideoLoggerFCP and select English or Polish. Use the updated application bundle (replace older installed copies first), then quit and reopen it after changing the language. There is no custom language switch. Filenames, LLC segment names, paths and technical identifiers are never translated.

## Use

1. Drop LLC/MP4/MOV files or folders from Finder into the window, or choose **Add Files or Folders…**.
2. Select recordings on the left, then segments on the right with Command/Shift-click. Click **Source File** or **Segment** to sort by that column. Click the active header again to reverse the order. Your selection and the source order used in the drag stay the same.
3. Wait for **Ready**. Media metadata is inspected only for selected sources.
4. Drag the drag panel beneath the tables to an existing Event or open Final Cut Pro timeline.
5. Reuse the selection in another project. Choose **Leave files in place** in Final Cut Pro and verify the original media references.

**Remove from List** removes selected session entries; **Clear List** clears the entire session. Delete/Backspace acts on recordings only when their table has focus. Changing a filter clears the segment selection and prepared drag payload. Refresh does not restore removed entries; explicitly adding the relevant file or folder does.

A missing recording can be located with **Locate Missing Media…**. Relinking is held in memory and never rewrites LLC. Session state is not persisted. See the [usage and FCP verification guide](docs/USAGE.md).

## Screenshots

The screenshot above is a real application-window capture, not a mockup. [Capture provenance and reproduction instructions](docs/images/README.md) describe the synthetic dataset and verification.

## Optional CLI

```sh
swift run videologger /path/to/session.llc
swift run videologger /path/to/session.llc --event-name "Interview & B-roll"
swift run videologger /path/to/session.llc --stringout
swift run videologger /path/to/session.llc --media /path/to/original.MOV \
  --output /path/to/session.fcpxml
```

Default output is beside LLC: `<name>.fcpxml` or `<name>-stringout.fcpxml`. Existing files are not overwritten. Event names do not guarantee merging or deduplication in Final Cut Pro. Repeated imports or drops can create additional clips and keyword collections.

## Development and validation

```sh
swift test --disable-xctest
```

Tests use synthetic projects and tiny generated movies, with no private multi-gigabyte recordings. Optional real-media and Apple DTD checks are documented in [TESTING.md](docs/TESTING.md). Automated XML validation is separate from a real Final Cut Pro import.

For preparing the ZIP/checksum and later uploading release assets, see [RELEASING.md](docs/RELEASING.md).

Localization details and verification are in [LOCALIZATION.md](docs/LOCALIZATION.md).

See [ARCHITECTURE.md](ARCHITECTURE.md), [REQUIREMENTS.md](REQUIREMENTS.md) and the [1.0 release report](docs/RELEASE_REPORT.md).

## License and independence

[MIT License](LICENSE). Copyright © 2026 Krzysiek Wandachowicz — [wandachowicz.com](https://wandachowicz.com). The original icon is covered by the same license.

VideoLoggerFCP is an independent project, not affiliated with or endorsed by Apple or the creator of LosslessCut. Final Cut Pro and macOS are Apple trademarks; LosslessCut is a separate project.
