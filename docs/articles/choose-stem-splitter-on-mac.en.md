# Choosing a Stem Splitter for Mac: two-stem vs multi-stem output

[中文](choose-stem-splitter-on-mac.zh.md)

Start with an audio file you have permission to process and decide what output you need.

| Task | Required output |
| --- | --- |
| Karaoke or isolated vocals | Vocals and instrumental |
| Drum or bass practice | The target instrument in a separate stem |
| Editing instruments in a project | Multiple independently editable stems |

## Reproduce a two-stem split

1. In UVR Vocal Remover, import a local audio file. The recorded example uses a licensed WAV excerpt of Make-Shift Salvation by HoliznaCC0.
2. Select a writable output folder and choose Start Processing.
3. Wait for completion and check the output names.

![Source and output selection](images/stem-choice-input.jpg)

![Actual completion screen](images/stem-choice-result.jpg)

The example produced Make-Shift-Salvation-vocals.wav and Make-Shift-Salvation-instrumental.wav. The latter still includes drums, bass and other accompaniment. The screenshots are from an existing macOS guest recording of UVR 0.1.2; they are not a performance test of a newer release.

Compare the same passage at similar playback levels in the original and each output. Check for vocal bleed, weakened instruments and artifacts. A completed export does not guarantee identical quality across different songs.

## When multiple stems are required

According to [Apple's Logic Pro Stem Splitter guide](https://support.apple.com/en-us/guide/logicpro/lgcp61bae908/mac), Macs with M1 or later Apple silicon can extract parts such as drums and bass using Processing > Stem Splitter on an audio region. Choose a workflow that supports the instrument you need. This is not a head-to-head speed or quality comparison.

For a two-stem walkthrough, see [the vocal removal guide](remove-vocals-from-song-on-mac.en.md). Product information is available on the [UVR Vocal Remover website](https://uvrvocalremover.app/).
