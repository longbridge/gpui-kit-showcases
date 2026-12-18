# Condr

**The workspace for coding agents**

One window for every agent, local and remote. Disconnect anytime, pick up where you left off.

Condr is a lightweight app built for running many agents together and managing their terminals. Run Claude Code, Codex and any command-line program side by side in one window, on your own machine or on a remote server.

![The Condr main window: the left sidebar lists Devices and Workspaces, terminal splits fill the middle, and the right sidebar shows the file tree](preview0.png)

## Stays running

Close your laptop or lose the connection, and your agents and long-running tasks carry on. Reconnect any time and pick up right where you left off.

## Agent status

The sidebar shows what each agent is doing. Condr notifies you when an agent finishes a task.

![Tasks: To do, Needs you, Done, Working and Idle columns across three Devices, with Codex's card open and its terminal under the board](tasks.png)

## Remote access

No more switching windows: see every local and remote agent in one place. SSH, Direct and zero-config P2P with NAT traversal are built in.

- **SSH**: for remote servers or cloud hosts you already reach with OpenSSH. Reuses your existing configuration as is.
- **P2P**: for networks where both sides sit behind NAT or a firewall with no public IP. Connects directly through hole punching when it can, or through an encrypted relay when it can't.
- **Direct**: for servers with a fixed IP or reachable directly on the LAN. All traffic is end-to-end encrypted with `Noise_IKpsk2`.

## Mobile app

Manage your agents from your phone wherever you are: open any pane to read or reply, even away from your computer.

## Agent driven

Agents can drive Condr in turn: create panes on their own, hand out tasks across panes, and talk to other agents. Set up a Team, and its lead agent brings in agents from other vendors and passes work between them.

## Worktrees

Give each agent a git worktree of its own. Condr copies your ignored files, runs your setup before the agent starts, and cleans up when you remove it.

![One Tab with Claude Code on the left and the Diff of ports.rs it changed on the right](beside.png)

![Git Graph on admin-dashboard: main, feat/statistics, feat/csv-export and fix/date-range with their merges, a merge selected with its changed files](git-graph.png)

## Real terminals

Real terminals built on Ghostty's terminal core keep the whole native shell ecosystem, and paste a screenshot across devices in one step.

## Smooth

Native from end to end, written in Rust with no Electron. Small and responsive, even while agents are busy.

## Acknowledgements

Condr stands on these projects:

- **GPUI**: the UI framework from the Zed team.
- **GPUI Kit**: the component library Condr builds on.
- **Ghostty**: its `libghostty-vt` library is the terminal emulation core.

macOS, Windows and Linux. iPhone and Android. Free and open source.

[Website](https://condr.dev) · [Source code](https://github.com/condrdev/condr)
