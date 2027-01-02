# BuMoSm Filer

A file manager for Windows, built with Rust and GPUI. GPU-accelerated drawing keeps CPU usage low, and the app falls back to CPU rendering on PCs without a dedicated GPU.

BuMoSm stands for Buttery Motion Smooth: scrolling in the tree, the file list, search results and the gallery is meant to feel as fluid as butter.

## New in version 1.1.0

- Fast copy, move and delete
- Edit themes with a color palette, and edit the wording of the screens or make a new language
- Lock folders to stop file operations on them, while their contents can still be viewed and searched
- Choose which overlay icons are shown, folder by folder
- Open selected files in external applications of your choice

## Benchmark

| Operation | Filer | Windows Explorer |
|---|---:|---:|
| Copy, within drive C | 4.12 | 16.14 |
| Move, drive C to drive D | 2.62 | 18.44 |
| Permanent delete | 0.51 | 3.45 |

Times in seconds on internal SSDs, about 5 GB in 5,060 files, measured with development versions of v1.1.0. Copy and move were measured on one PC, permanent delete on another. Results depend on the PC and the drive. More results are in the [README on GitHub](https://github.com/BuMoSm-Series/BuMoSmFiler).

## Browse your way

- A folder tree and a file list, with the tree on the left or the right
- Multiple tabs. Drag a tab to the edge of a pane to split the view, and swap the left and right panes with Ctrl+E
- Divided view (Ctrl+D) splits the tree and the file list into two stacked sets, so you can copy between folders while watching both sides
- Top level (Ctrl+R) shows only the folder you choose at the top of the tree
- Seven view modes, remembered for each folder together with the column widths
- Home, Gallery, Network, and the Recycle Bin in the tree

## Search

- Search for folder names, file names, or the text inside files, with wildcards, regular expressions and filters
- Files inside archives are searched too
- Results open in their own tab and can be exported to CSV

## Work with files

- Copy, cut, paste, rename and delete, with Undo and Redo for most operations
- The same right-click menu as Windows Explorer
- Create new folders and files from the toolbar
- Rename several files at once
- Folder memos shown next to the folder name in the tree
- Compress and extract Zip, 7z, tar.gz, tar.bz2, gz and bz2, with AES-256 passwords for Zip and 7z
- Split a file into parts and join files

## Bookmarks and shell panel

- Bookmarks (Ctrl+B) with groups and your own icons
- A shell panel at the bottom of the window (Ctrl+`) for running PowerShell. You choose which installed version to use

## Make it yours

- Built-in color themes and custom themes
- English and Japanese, plus languages you make
- Application font size and font weights
- Resident mode for quick launch, and an option to open folders with this app

## Requirements

- Windows 10 or later
- No additional runtime or GPU required

## Installation

An installer and a zip package are provided with the same contents. The installer needs no administrator rights.

## License

Released under the Apache License 2.0.
