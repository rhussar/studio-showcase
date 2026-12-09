# Studio

Review footage, compare cuts, and catch export problems in one video editing workspace.

![Studio’s review timeline with separate tracks for titles, B-roll, picture, voice, and music.](docs/media/studio-timeline.png)

## Get started

[![Play the sample clip](docs/media/get-started.svg)](sample/review-clip.mp4)

Watch for the black, silent ending. It’s the kind of export issue Studio flags. This public showcase includes the sample footage and review screens. The full app is private.

## How an edit moves through Studio

- **Review footage.** Scan clips with lightweight previews and contact sheets.
- **Review a cut.** Scrub the timeline, inspect the picture and audio tracks, and leave notes on a specific version.
- **Check the export.** Look for black frames, freezes, silence, and loudness issues.

![Contact sheet of the sample clip, with a black frame in the final tile.](docs/media/sample-contact-sheet.png)

The screenshots come from Studio’s desktop test fixtures. Studio is built with Next.js, TypeScript, and FFmpeg. The dotted mark in the timeline uses Matrix Orb from [Rare UI](https://rareui.com), copyright © 2026 Swami Malode.

## Run locally

You’ll need **FFmpeg**. Clone the showcase and run the same two checks on its sample clip.

```sh
git clone https://github.com/rhussar/studio-showcase.git
cd studio-showcase
ffmpeg -hide_banner -i sample/review-clip.mp4 \
  -vf 'blackdetect=d=0.5:pix_th=0.10' \
  -af 'silencedetect=n=-40dB:d=0.5' -f null -
```

Look for `black_start` and `silence_start` at about **5.2 seconds**.

## Use a coding agent

<details>
<summary><strong>Show the setup prompt</strong></summary>

```text
Clone https://github.com/rhussar/studio-showcase and run the README's FFmpeg checks on sample/review-clip.mp4.
Tell me the first black and silent timestamps, what each check measures, and how they match the contact sheet.
Use the public sample files.
```

</details>
