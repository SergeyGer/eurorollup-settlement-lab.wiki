# Release film

The required one-minute demonstration with English narration is published with the
`v1.0.0` release as `eurollup-release-film-1.0.0.mp4`.

![Owner-approved social preview used for the film opening shot](https://raw.githubusercontent.com/SergeyGer/eurorollup-settlement-lab/main/media/social-preview/approved-1280x640.png)

## Watch the current film

The current film player is the first destination: open the public replay's **Release film**
view (captions off by default, toggle in the player). Matching media files are secondary:

- [Open the film player](https://sergeyger.github.io/eurorollup-settlement-lab/?view=film)
- [MP4 download](https://github.com/SergeyGer/eurorollup-settlement-lab/releases/download/v1.2.0/release-film.mp4)
- [English WebVTT captions](https://github.com/SergeyGer/eurorollup-settlement-lab/releases/download/v1.2.0/release-film.vtt) (separate track, off by default)
- [Verbatim transcript](https://github.com/SergeyGer/eurorollup-settlement-lab/releases/download/v1.2.0/release-film-transcript.md)

## Watch

The film plays in the browser replay's **Release film** view with a captions toggle:

- Replay: <https://sergeyger.github.io/eurorollup-settlement-lab/> → **Release film**
- [MP4 download](https://github.com/SergeyGer/eurorollup-settlement-lab/releases/download/v1.1.0/eurollup-release-film-1.1.0.mp4)
- [English WebVTT captions](https://github.com/SergeyGer/eurorollup-settlement-lab/releases/download/v1.1.0/release-film.vtt) (separate track, off by default)
- [Verbatim transcript](https://github.com/SergeyGer/eurorollup-settlement-lab/releases/download/v1.1.0/release-film-transcript.md)
- Evidence: `media/film/film-metadata.json`, `evidence/s14/playback-checks.json`

## Re-cut

The `v1.1.0` cut uses the owner-approved C2 artwork for frames 0–149, starts the story at
the €1,000 seed, holds the €0.05 charge and €799.95 balance, follows the €300 reservation
to 3.125000 units, shows the question entering and the live-model proposal, holds F-1530's
Friday/Monday quantities for three seconds and closes on a full-frame end card. Captions
are never burned into the frames.

## Specification compliance

| Requirement | Result |
| --- | --- |
| Exactly 1800 frames, 1920×1080, constant 30 fps | yes |
| Exactly 60.0 seconds | yes |
| H.264 MP4 with AAC 48 kHz audio | yes |
| Frames 0–149 show the 1280×640 social preview | yes |
| Frames 1650–1799 show the uninterrupted repository card | yes |
| Canonical URL readable on one line at 720p | yes |
| 131-word English script, closing line before the final frame | yes |
| Both journeys recorded from the release build | G01 portfolio and Policy Lab P01 |
| Middle segment from Local AI mode with a genuine proposal | live `qwen3:4b` proposal |
| About −16 LUFS integrated, at most −1 dBTP | −15.9 LUFS / −2.2 dBTP |
| English WebVTT and verbatim transcript | published with checksums |
| Captions inside a 5% safe margin | burned with 96 px / 60 px margins |
| Public links verified signed out | replay and repository HTTP 200 |

## Reproduce

The film is produced by `pnpm film:build` from the release build. It renders the
social preview and cards, generates the local Piper English narration and WebVTT
captions, records the G01 portfolio journey and the Policy Lab live-model journey with
Playwright at a readable zoom, assembles exactly 1800 frames at 30 fps, normalises the
narration and verifies frames, duration, codecs, static ranges, loudness, captions,
end-card readability and signed-out links.

Requirements: `ffmpeg`, a local Piper voice (`en_GB-alan-medium`), Playwright Chromium,
the built browser app served locally, and the API with a local Ollama model
(`qwen3:4b`). The capture uses a 45-second model attempt deadline because the local 4B
model on the capture host can exceed the product default of 15 s; the proposal is
genuine model output.

## Recorded media

- `release-film.mp4` — attached to the `v1.0.0` release.
- `release-film.vtt` — English WebVTT captions.
- `release-film.ass` — burned-in caption source with the safe-margin style.
- `release-film-transcript.md` — verbatim transcript.
- `film-metadata.json` — all frame, audio, caption and link checks with checksums.
- `social-preview-1280x640.png`, `intro-frame-1920x1080.png`,
  `end-card-1920x1080.png` — card designs.
- `checksums.txt` — SHA-256 for every published media asset.

Full details: `docs/verification/s10-release-film.md`.

## Checks and recorded media

- Preview poster: `media/social-preview/approved-1280x640.png`
- Frame, audio, caption and link checks: `media/film/film-metadata.json`
- Playback checks: `evidence/s14/playback-checks.json`
- Release digests and attestation: the release assets and `evidence/release-attestation-v1.2.0.json`

## Archive of earlier cuts

Earlier cuts are labelled by release tag and kept addressable from the releases page: the
`v1.1.0` cut (`eurollup-release-film-1.1.0.mp4`) and the `v1.0.0` cut
(`eurollup-release-film-1.0.0.mp4`, burned-in captions) remain available on their tags.
