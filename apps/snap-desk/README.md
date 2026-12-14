# Snap Desk

Snap Desk is a free, open-source screenshot and screen recording app for Windows, macOS (Apple silicon) and Linux. It brings capture, annotation, pinned images, recording, text recognition, translation and clipboard history together in one native app that stays in the tray. It is written in Rust with GPUI Kit and has no embedded browser engine.

![Snap Desk main window](preview0.png)

## Capture and annotation

Capture a region, a full display, a freehand or polygon shape, or several windows at once. Selections snap to windows and interface elements, and their position and size can be typed, locked to an aspect ratio or adjusted with the arrow keys. Multiple monitors, mixed display scaling, capture delay and a magnifier with a color picker are supported.

Sixteen annotation tools cover shapes, arrows, pen, highlighter, text, numbered labels, spotlight, magnifier, mosaic and blur. Results can be copied, pinned, or exported as PNG, JPEG, WebP or PDF, and recent captures can be replayed and edited again.

![Snap Desk region capture with the annotation toolbar](preview1.png)

## Scrolling capture

The first scroll inside the selection sets a vertical or horizontal direction. Frames are stitched while you scroll, with a live preview, and the result can be cropped before it is copied, saved, pinned or recognized.

## Recording

Record a region, a window or a whole display to MP4 or GIF, with system audio, microphone and pointer. Key hints, click rings, pointer trails and live annotations help viewers follow along. The editor adds automatic zoom on clicks, a background with padding and rounded corners, motion blur and trimming, and keeps the original recording for another export.

![Snap Desk recording editor with zoom and export settings](preview2.png)

## Pins and picture in picture

Captures, image files and clipboard content can float above other windows with zoom, opacity, lock, click-through and grouping. Picture in picture keeps a live view of a window or a screen region on top, which is useful for videos and terminal output.

## Text recognition and translation

Offline recognition uses PaddleOCR and Windows OCR on Windows and Apple Vision on macOS; online services are optional. QR codes and barcodes are read locally.

Selected text, screenshots and pinned images can be translated through online services or a compatible local service such as Ollama. Screenshot translation is drawn over the original text and stays editable as annotations.

## Clipboard history and top shelf

Text, images and file paths are kept in a searchable history with categories, favorites and keyboard picks. Several items can be combined into a PDF, a long image or separate files. The top shelf keeps chosen items at the top edge of the screen, ready to copy or drag into another app.

## Local by default

Capture, recording, pins and clipboard history run on your computer. Images or text are sent to a provider only when you choose an online service, and service keys are stored in the system credential store. The interface is available in English and Simplified Chinese, with light and dark themes.

Snap Desk is open source under GPL-3.0 at https://github.com/bitdan/snap-desk.
