# MarkVerse

MarkVerse is a local-first Markdown editor built natively with Rust and GPUI Kit. Rendered directly through Metal, Direct3D, and Vulkan with no bundled Chromium or WebView runtime, it pairs a calm visual writing canvas with byte-identical plain-text source fidelity.

![MarkVerse writing workbench in the Paper Dark theme](preview0.png)

## Visual writing with block-level source fidelity

Write directly in a formatted canvas and switch to raw Markdown source at any time without losing cursor position or scroll context. When saving, block-level source splicing rewrites only the paragraphs you edited while leaving untouched blocks byte-identical on disk—preserving original list markers, code fence styles, table alignment, and line endings for clean Git diffs.

![MarkVerse Paper Light theme with callouts, task lists, and live outline](preview1.png)

## Structured authoring without friction

MarkVerse supports headings, nested lists, interactive task checkboxes, blockquotes, GitHub Callouts, inline-editable GFM tables with keyboard navigation, syntax-highlighted code cards, LaTeX 2D math rendering, and Mermaid diagrams. A two-column slash menu provides instant block search with live visual previews, complemented by a floating selection bubble bar, full CJK IME composition, paragraph focus mode, and typewriter scrolling.

![MarkVerse two-column slash menu with live visual preview](preview3.png)

## Restrained, reviewable AI writing studio

An optional, bring-your-own-key writing collaborator works across OpenAI, Anthropic, Gemini, DeepSeek, Qwen, and local Ollama without forcing mode switches. It inspects open tabs and workspace files with visible lookup traces, proposes surgical paragraph edits, and presents every change in a dual-line-number Diff review drawer where individual edits can be accepted, skipped, or undone in a single step.

![MarkVerse AI Studio and dual-line-number Diff review drawer](preview2.png)

## Native craft and local-first safety

Eight paired Light and Dark editorial theme families (16 WCAG AA palettes) plus custom TOML themes pair with independent Interface, Prose, and Code font settings, five built-in interface languages, and recordable keyboard shortcuts. External Markdown files open in read-only preview by default to prevent accidental edits, backed by revision-guarded saves, crash-recovery checkpoints, PDF and standalone themed HTML export, and macOS Finder Quick Look support.

![MarkVerse Settings dialog showing paired theme families](preview4.png)

MarkVerse runs natively on macOS, Windows, and Linux and is released under the MIT License.

[Official website](https://markverse.cc) · [Source code](https://github.com/markverse-app/markverse)
