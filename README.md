# Cue Motion Lab

Five self-produced motion studies and three browser tools.

[English demo](https://JiejiangWu.github.io/cue-motion-lab/?lang=en) · [中文演示](https://JiejiangWu.github.io/cue-motion-lab/?lang=zh)

Open `index.html` directly in a browser. The demo page links to both language versions of SRT Shift. To use the utility without an internet connection, save either shift-*.html file inside `tools` and open it locally. The tool does not upload subtitles.

## Timing example

Add 2 seconds after inserting a 2-second intro. A cue running from 1.000 to 3.500 seconds now runs from 3.000 to 5.500 seconds. The tool preserves cue durations and blocks a shift that would move any cue before zero.

It supports UTF-8 SRT files up to 10 MB and previews up to 200 cues. It exports all cues as a new SRT and does not fix gradual drift, frame-rate conversion or text burned into the video.

## Motion examples

The screen demonstration uses scripted pointer movement over a working utility. The dispatch study uses simulated data and vector animation. Both examples use original synthesized audio and AI-assisted code. The people and companies who watch these examples are not represented as clients.

## Touch pulse and motion breakdown

Use [Touch Pulse](tools/pulse.html) to set a colour, choose a frame, and export one transparent PNG or a 90-frame PNG sequence. Import the sequence at 30 frames per second. Exports are generated in your browser. First and last frames are transparent by design. The example is available for use in your own tutorials. Please do not redistribute the source tool or sell the standalone files.

The additional videos show twelve overlay techniques, followed by a Mandarin breakdown of the data animation. The breakdown uses AI-assisted scripts and code, synthesized narration and simulated values.


## Six Cells

[Six Cells](tools/six-cells.html?lang=en) turns two rows of three durations into a six-second, silent comparison chart. The input, calculations, and encoding stay inside the browser. Each row is summed in tenths. When the baseline is zero, the chart omits percentage change. Tiny changes are labeled below 0.1% with a separate direction marker. Use three consecutive stages measured in the same unit. Keep the example label on for simulated values.

A modern desktop browser with an H.264 WebCodecs encoder can download an MP4 at 1920×1080, 30 fps. A PNG fallback is provided. Save the HTML file to use it offline. You can use your own exported charts in reports and videos.


[Watch the vertical walkthrough](https://jiejiangwu.github.io/cue-motion-lab/?lang=en#portrait). Both edits use the actual tool, simulated timing data and a clip exported from the browser. Pointer and highlight effects are scripted. The Mandarin version uses synthetic narration. The English version uses captions and music.
