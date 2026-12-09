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

## Sample footage

This six-second [synthetic clip](sample/review-clip.mp4) ends with a short black, silent section. The contact sheet makes the final black frame visible.

![Contact sheet of the synthetic test clip, with a black frame in the last tile.](docs/media/sample-contact-sheet.png)

Run the sample through FFmpeg to see the end-of-clip checks. Both flags start at about 5.2 seconds.

```sh
ffmpeg -hide_banner -i sample/review-clip.mp4 \
  -vf 'blackdetect=d=0.5:pix_th=0.10' \
  -af 'silencedetect=n=-40dB:d=0.5' -f null -
```

This showcase uses generated footage and screenshots from Studio’s desktop test fixtures. Studio itself is a private local application built with Next.js, TypeScript, and FFmpeg.

The small dotted mark visible in the screenshot uses Matrix Orb from [Rare UI](https://rareui.com), copyright © 2026 Swami Malode.
