# Zoes

Zoes is a native, open-source agentic development environment (ADE) for running coding agents in parallel. It drives the agent CLIs already on your machine, including Claude Code, Codex, Cursor CLI and OpenCode, and gives each one its own Git worktree so their edits never collide with each other or with your own checkout. It is built in Rust with GPUI and GPUI Kit.

![An agent session in a project worktree, with the sessions panel](preview0.png)

## Run agents side by side

Open a project, describe the task and pick an agent. Each session gets a branch and a worktree of its own, shows the agent's answer as a readable chat with file and symbol references, and keeps running in the background when you close the window. A single inbox shows which agents are waiting for an answer across projects, so you can allow a command, deny it, or open the conversation first.

## Review every change

The Changes view lists what a session touched and shows each diff with syntax highlighting next to the chat. Stage, commit and push from the session, open a pull request, and send a failed check or review comment back to the agent to fix. Files, a terminal and a browser are one shortcut away in the same window.

![The Changes view with a file's diff](preview1.png)

## Keep work running

Automations start an agent in a project on a schedule or from a webhook, with starters for PR review digests, failing checks, dependency bumps, release notes and more. The Board queues tickets for agents with a limit on how many run at once, and other Macs, Linux or Windows machines can join over SSH so their projects and agents appear in the same sidebar.

![Automation starters for scheduled agent work](preview2.png)
