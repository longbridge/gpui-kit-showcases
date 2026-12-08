# Herdr

Herdr is an app for running coding agents that you shape by asking. It runs real terminals, so Claude Code, Codex or any other agent works the way it already does, and the window around them is plain files your own agent can change. Built with Rust, GPUI and GPUI Kit.

![Herdr's default layout: spaces and agents in the sidebar, two agents side by side](preview0.png)

## See who needs you

Each agent tells Herdr whether it is working, done or waiting on you, using OSC 7501, an open status protocol that a script can speak with one line. The sidebar and the tabs show which agent needs you, so there is no need to keep checking the rest. A space usually holds one repository and a tab holds one task.

## Close it, they keep working

Agents run in herdr-core, a small server on your machine, not in the window. Quitting, updating or crashing the app leaves every terminal where it was, and after a reboot kept panes come back in their last folders.

## Every machine in one sidebar

Any machine reachable over SSH, such as a server, a VM or a cloud sandbox, can be added. Its spaces and agents appear in the same sidebar under its name and keep running while the laptop sleeps. A phone app shows the same agents and opens the real terminal to answer them.

## Agents run agents

An agent can start a helper with `hc run`, steer it with `hc send`, and get its report back in its own input, so a review or test run happens without copying text between windows.

![The built-in Terminals layout with only tabs and terminals](preview1.png)

## Change anything by asking

Layouts, sidebar, tabs, keys and themes live as plain files in `~/.config/herdr-app`, with an `AGENTS.md` that explains them to your agent. Describing a change, such as a timer on each tab, is enough for the agent to write it. Built-in layouts include Herdr, Terminals and Herdr 98, and the community gallery shares hundreds of layouts and mods.

Herdr runs on macOS, Windows and Linux. The app, herdr-core and Herdr TUI are open source under Apache 2.0.

[Official website](https://herdr.dev) · [Source code](https://github.com/herdrdev/herdr-app)
