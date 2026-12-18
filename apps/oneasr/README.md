# OneAsr

OneAsr is a desktop app that turns audio and video recordings into timed subtitles entirely on your own computer. Speech recognition and subtitle timing run locally on the device, so media files and transcripts never need to leave the machine.

## What it does

- Transcribes audio and video files into timed subtitles in formats such as SRT, TXT, VTT, ASS, and JSON.
- Aligns words to precise timestamps so captions follow the speech through cuts, pauses, and speaker changes.
- Lets you review and edit subtitle text paragraph by paragraph before exporting the final files.
- Matches an existing script written in TXT or SRT to a recording, producing correctly timed subtitles from your own text.
- Works as a batch queue for multiple files, with progress per task and the ability to resume interrupted work.
- Offers several on-device transcription models and subtitle timing models that can be chosen per task.
- Detects the source language automatically, and supports many languages across speech, music, and noisy field recordings.
- Runs its interface in English or Chinese, with multiple themes and adjustable motion settings.

## Typical workflows

- Drop a recorded meeting, lecture, or interview into the queue and export ready-to-use subtitles for publishing or archiving.
- Pair a recording with a prepared script to generate accurate, word-level timed subtitles without retyping anything.
- Review a draft transcript in the subtitle editor, fix wording and line breaks, then export in the formats your audience needs.

Source code: https://github.com/eclipse005/OneAsr

![Queue with pending transcription tasks](preview0.png)

![Model selection with readiness and scores](preview1.png)

![Settings for language, theme, output, and inference](preview2.png)
