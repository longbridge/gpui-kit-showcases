# DropTerm

![The DropTerm panel summoned over a desktop](preview0.png)

One keypress to your terminal. DropTerm slides a full terminal over your work, takes input, and returns the screen when you are done. It is written in Rust on GPUI, with no web view anywhere in the render stack — the drop-down pattern that Yakuake and Guake wrote, rebuilt natively for each platform.

## The summon is the product

A global key drops the panel from the top (or bottom) edge of the screen; the same key hides it again. Hiding never tears the shell session down: the PTY stays alive while the panel is away, so long-running jobs keep running behind your other work. On Wayland the panel is a true layer-shell overlay — anchored to the work area, animated by the compositor, hidden from Alt-Tab and the dock. On macOS it is a real summonable window with its own registered hotkey, and on Windows an installer or a portable zip gets you the same drop-down. Where a desktop lacks layer-shell, such as GNOME and other X11 sessions, an experimental window mode summons a normal terminal window instead, and an optional GNOME Shell extension gives it the drop-down shape.

## Tabs and profiles

Tabs rename, duplicate, drag-reorder, and cycle, and with session saving on they come back after a reboot. Profiles are named presets — a command, a working directory, a color scheme, a font, an environment — so a profile called ssh web-prod opens exactly that session, and you can switch any tab to a different profile in place from its context menu.

## The chips band

A slim band along the bottom shows the foreground process, the working directory with its git branch, the last command and how long it took, the scrollback position, and the clock. Most chips copy their value when you click them, and a plugin can replace any chip with its own.

## Suggestions from your history

In Rich input mode the terminal ghosts the rest of your command from the tab's own history, fish-style. Press Right to accept a whole suggestion or take just one word; your shell keeps its own editing, history, and keybindings untouched.

![Suggestions from history and subcommands while typing](preview2.png)

## The command palette

Ctrl+Shift+P opens a fuzzy search over every app verb — tabs, profiles, settings, plugins — so every action in the app is one keystroke away.

## Theming and sessions

Twelve built-in color schemes, plus your own scheme files, with COSMIC desktop theme integration where that desktop provides it. Sessions save and restore across restarts.

## Scriptable from the outside

Everyday actions are CLI verbs over a documented, stable D-Bus interface: open a tab under a profile, rename it, ask whether the panel is visible. Shell integration scripts for the common shells are injected at spawn, so the chips band and the history stay accurate without any aliasing on your side.

## Extend it in Lua

Plugins are Lua 5.4 scripts that hot-reload when saved. They can register commands, title tabs, draw chips, open dialogs, and dock whole panel views into a side rail. The trust model is stated plainly in the docs: plugins have full access to your system, so install the ones you would install a program.

## Honest about the platform

Linux on Wayland is the per-release-tested primary, with COSMIC as the flagship desktop and sway, Hyprland, and KDE Plasma on the same protocol. macOS builds are milestone-tested, Windows installers ship from the repository, and the GNOME/X11 window mode is experimental and labeled as such. Where a desktop cannot do something, DropTerm switches that thing off and says so.

## Getting it and the source

Release tarballs with signed checksums, the self-verifying installer, and the Windows installers are on the [documentation site](https://l1br3-io.github.io/dropterm). The full source and the issue tracker live on [GitHub](https://github.com/l1br3-io/dropterm). Licensed GPL-3.0-only; the terminal engine carries forward work from alacritty and System76's cosmic-term under the same license.
