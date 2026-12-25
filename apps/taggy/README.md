# Taggy

Taggy is a fast, local-first desktop file and media tagger built with Rust and GPUI Kit. Any local directory can be initialized as a workspace, storing its tag library, tracked index, and caches inside a self-contained `.taggy/` folder without restructuring your folders.

![Taggy grid view filtered by the Visual tag in the dark theme](preview0.png)

## Hierarchical tagging without restructuring folders

Organize audio samples, images, videos, and general files with tree-structured tags and collapsible sidebar dividers. Tagging follows antichain semantics: assigning a more specific child tag implies its ancestors, while filtering a parent tag includes its subtree. You can also target direct tags only with `=tag`, or exclude tags with `-tag` and `-=tag`.

Batch tagging works across multi-selections from both the quick tag modal and the inspector drawer, with multi-step undo and redo for tag edits.

## Fast media browsing, inspection, and audio audition

Switch between a virtualized list view and a resizable thumbnail grid with contain/cover modes and smooth zoom controls. The inspector drawer and full-screen lightbox support standard image formats alongside native JPEG XL decoding, text snippets, and audio waveform rendering with built-in audition playback. When optional media tools such as FFmpeg or ImageMagick are present on the system, Taggy also generates video posters, probes video duration and resolution, and falls back for formats like AVIF and HEIC.

![Taggy list view with WAV audio waveform preview in the dark theme](preview1.png)

## Structured search and resilient file tracking

Combine free text, tag filters, `OR` / `|` operators, and structured predicates for file extension (`ext:`), size (`size:`), modification date (`date:`), image resolution (`res:`), orientation (`orientation:`), entry kind (`type:`), `untagged`, and `status:missing`.

Background scanning and file-system watching keep workspaces up to date, reconciling renamed or moved files via OS file IDs and BLAKE3 hashes and surfacing missing entries for relinking or cleanup.

## Keyboard-first desktop workflow

Taggy includes runtime System, Dark, and Light themes, a unified launcher for the command palette, quick jump across files, folders, and tags, and recent workspaces, as well as inline rename and create, drag-and-drop tagging, and a settings popover.

![Taggy workspace grid view in the light theme](preview2.png)

Taggy supports macOS, Windows, and Linux and is released under the MIT License.

[Source code](https://github.com/zipfried/taggy)
