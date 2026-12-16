# Cue Motion Lab

Two bilingual, self-produced motion studies and an offline SRT utility.

[English demo](https://JiejiangWu.github.io/cue-motion-lab/?lang=en) · [中文演示](https://JiejiangWu.github.io/cue-motion-lab/?lang=zh)

Open `index.html` directly in a browser. The demo page links to both language versions of SRT Shift. To use the utility without an internet connection, save either HTML file inside `tools` and open it locally. The tool does not upload subtitles.

## Timing example

Add 2 seconds after inserting a 2-second intro. A cue running from 1.000 to 3.500 seconds now runs from 3.000 to 5.500 seconds. The tool preserves cue durations and blocks a shift that would move any cue before zero.

It supports UTF-8 SRT files up to 10 MB and previews up to 200 cues. It exports all cues as a new SRT and does not fix gradual drift, frame-rate conversion or text burned into the video.

## Motion examples

The screen demonstration uses scripted pointer movement over a working utility. The dispatch study uses simulated data and vector animation. Both examples use original synthesized audio and AI-assisted code. The people and companies who watch these examples are not represented as clients.

## Touch pulse and motion breakdown

Use [Touch Pulse](tools/pulse.html) to set a colour, choose a frame, and export one transparent PNG or a 90-frame PNG sequence. Import the sequence at 30 frames per second. Exports are generated in your browser. First and last frames are transparent by design. The example is available for use in your own tutorials. Please do not redistribute the source tool or sell the standalone files.

The additional videos show twelve overlay techniques, followed by a Mandarin breakdown of the data animation. The breakdown uses AI-assisted scripts and code, synthesized narration and simulated values.
