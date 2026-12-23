# Harbor

Harbor is a native GitHub pull request client for macOS, built in Rust with GPUI Kit. It is made for people who review a lot of pull requests and want every step, from the inbox to the merge button, to feel instant.

![A pull request diff with an inline review thread](preview0.png)

## A review inbox that sorts itself

Open pull requests are grouped into the ones waiting for your review, your own, and everything else. Saved views cover review requests, failing checks, pull requests ready to merge, drafts and closed work, and each row shows its review state, checks, open conversations and author at a glance. Search and filters narrow the list, and the keyboard moves through it without touching the mouse.

![The pull request inbox](preview1.png)

## Diffs with the conversation in place

Changed files sit in a tree with per-file review progress. Diffs are virtualized and syntax highlighted, so large pull requests stay smooth. Review threads appear inline next to the lines they discuss, where you can reply, react, resolve, or start a pending review and submit it when you are done.

## Everything you need to merge

The overview gathers the description, activity timeline, reviewers, assignees and labels, alongside a merge checklist for approvals, checks, conflicts and open conversations. Stacked pull requests show their position in the stack and can be merged together.

## Checks and logs without the browser

Checks and GitHub Actions runs live in the pull request. Workflow logs open inside Harbor, split by job and step, with search and jumps to the failed step and the next error, so a red check leads straight to the failing assertion.

![A failing test in the workflow logs](preview2.png)

## Local work when you need it

Harbor can check out a pull request into a local worktree and hand it to your editor, and it keeps your notifications next to your reviews.

## Status

Harbor is early software and currently supports Apple silicon Macs running macOS 14 or later. It is open source under the MIT license.

[Source code](https://github.com/kaanbiryol/harbor)
