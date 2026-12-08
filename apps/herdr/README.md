# Herdr

Herdr is a desktop app for terminals and coding agents, built with Rust, GPUI and GPUI Kit. It keeps work organized in spaces, shows which agents need attention, and leaves terminals running when the window closes.

![Herdr with a space of terminals and the agents sidebar](preview0.png)

## Find your work

A space holds work on one machine, usually in one repository. Each space has tabs, and each tab can be split into panes that place terminals or mod panels side by side. An unnamed space follows the folder of its first terminal, and new tabs start in the focused terminal's folder.

## See which agents need you

The agents sidebar gathers agents from every space into one list, including workers started by another agent. Agents that report their status show as working, blocked, done or idle, so a blocked agent waiting for input stands out. Clicking an agent jumps to it; a worker without a pane opens in a peek view over the current tab and can be kept as a tab.

## Terminals that keep running

The window arranges terminals while a separate core runs them. Closing the window leaves them running, and after a reboot or crash kept panes come back in their last folders. Programs that describe how to resume themselves start again where they left off.

## Work on other machines

Spaces can live on SSH machines, where their terminals run remotely. Each machine keeps its own spaces, tabs and splits, and remote work continues while the laptop sleeps or the local window is closed.

![Herdr settings and command palette](preview1.png)

## Make it yours

A command palette finds every action and its shortcut, and settings cover fonts, colors, sounds, line height, cell width and scroll speed. Layouts arrange the window, and mods are small JavaScript programs that draw its panels, menus and dialogs. Built-in layouts include Herdr, Terminals and Herdr 98, and personal layouts, mods and key bindings reload as soon as they are saved.

Herdr runs on macOS (Apple Silicon), Linux (x86-64 and ARM64) and Windows (x64), and is released under the Apache 2.0 license.

[Official website](https://herdr.dev) · [Source code](https://github.com/herdrdev/herdr-app)
