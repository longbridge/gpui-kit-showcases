# YAMS Analyzer

A train passes the camera. Pause on the windshield. Which picture did the decoder use to reconstruct that spot? Why did it decode a later picture first? YAMS Analyzer lets you follow one moment from a recording or live stream through the picture, timestamps, compressed data and sound.

<video src="film.mp4" poster="preview0.png" controls muted playsinline preload="none"></video>

## See which pictures contribute to a frame

Select the B picture at record 453. In **Video**, compare it with reference 451. Pick a pixel on the windshield and follow its motion vector to the prediction source. The decoder used reference 451 at 73.8% of the visible luma positions in this picture. Some positions also use the other reference.

![The reference graph links the selected B picture to two P pictures. The windshield is marked in the side-by-side pictures below.](preview0.png)

## Explain the order

In **Timing**, each line connects the same picture in decode and presentation order. Record 451 decodes first, so it is available when the decoder needs it. The viewer sees 453 first. This is expected B-frame reordering.

![The PTS view shows record 451 decoding before record 453 and appearing after it.](preview1.png)

## Check the bits

In **Bitstream**, expand the MP4 sample down to the H.264 slice header. Select `slice_type`. The five highlighted bits `00111` encode the value 6, which identifies a B slice.

![The syntax tree and byte inspector highlight the slice type and its five bits at file offset 0x2E7BEB.](preview2.png)

Switch to **Audio** to hear a selected passage in context. To hand the investigation to someone else, select the interval and export a clip that starts at the preceding keyframe, keeping the original audio and video encoding.

Captured on macOS with YAMS Analyzer 0.1.0-alpha.2. Train footage adapted from *Passage d'un train à Saint-Maurice-de-Beynost* by Benoît Prieur (2016, Wikimedia Commons, CC0).

[Product overview](https://yams.zhuwenq.cc/en/analyzer/) · [Source repository](https://github.com/Leonezz/media-server)
