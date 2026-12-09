# Studio

**A local review desk for video edits.** Studio puts footage, cut versions, timeline notes, and export checks in the same workspace.

![Studio review timeline with separate tracks for titles, B-roll, picture, voice, and music.](docs/media/studio-timeline.png)

*Studio’s review screen with a fictional episode from the test suite.*

## How an edit moves through Studio

| Stage | What the editor can do |
| --- | --- |
| **Review footage** | Generate a lightweight preview and a contact sheet to scan clips quickly. |
| **Review a cut** | Seek by timeline position, inspect picture and audio tracks, and leave version-specific notes. |
| **Check an export** | Flag black frames, freezes, and silence, and measure loudness before handoff. |

## Get started

### Try it

Play the six-second [sample clip](sample/review-clip.mp4) and look at the final tile in the contact sheet. The clip ends with black frames and silence, two things Studio can flag before an export goes out. This public repo shows the workflow and fixtures. The full Studio app is private.

![Contact sheet of the synthetic test clip, with a black frame in the last tile.](docs/media/sample-contact-sheet.png)

### Run locally

You’ll need **FFmpeg**. Clone the showcase and run the same two checks on its sample clip.

```sh
git clone https://github.com/rhussar/studio-showcase.git
cd studio-showcase
ffmpeg -hide_banner -i sample/review-clip.mp4 \
  -vf 'blackdetect=d=0.5:pix_th=0.10' \
  -af 'silencedetect=n=-40dB:d=0.5' -f null -
```

Look for `black_start` and `silence_start` at about **5.2 seconds**.

### Use a coding agent

```text
Clone https://github.com/rhussar/studio-showcase and run the README's FFmpeg checks on sample/review-clip.mp4.
Tell me the first black and silent timestamps, what each check measures, and how they match the contact sheet.
Use the public sample files.
```

The screenshots come from Studio’s desktop test fixtures. Studio is built with Next.js, TypeScript, and FFmpeg.

The small dotted mark visible in the screenshot uses Matrix Orb from [Rare UI](https://rareui.com), copyright © 2026 Swami Malode.
