# Project Hub

All your Claude Code projects on your phone, running on your own computer. See what each one is doing, answer the questions waiting for you, and send the next job. Not made by or connected with Anthropic.

Free to use, not open source: you may install and run unmodified releases for personal or internal use. Copying, changing or redistributing it needs a written agreement; see [the licence](LICENSE).

![Two phone screens: the list of projects with a question waiting, and one project with Claude and two helpers at work](phones.png)

*The projects in the picture are made up.*

## Install

**Windows:** download `project-hub-windows-setup.cmd` from the [newest release](https://github.com/T-Bernard89/project-hub-releases/releases/latest) and double-click it. If Windows says it protected your PC, choose More info,
then Run anyway: it warns because the file isn't signed with a paid certificate. It is a plain text script, so you can open it in Notepad first.
It sets up Ubuntu inside Windows (WSL) and runs the hub there. It asks for permission once. If Windows needs a restart, it tells you, and carries on after
you sign in again. Then it asks for a Ubuntu user name and password and for the Tailscale and Claude sign-ins, and prints your phone address. Keep the PC from sleeping while you use the hub.

**Linux or Mac:** you need a computer that stays on, with [Claude Code](https://claude.com/claude-code) signed in, Python 3.11 or newer, git and tmux
(on a Mac with Homebrew: `brew install python git tmux`). For your phone, install
[Tailscale](https://tailscale.com/download) (free) on the computer and the phone and sign in to the same account on both.

1. Download `project-hub-*.tar.gz` from the [newest release](https://github.com/T-Bernard89/project-hub-releases/releases/latest) and unpack it in a folder you will keep (not Downloads): `tar -xzf project-hub-*.tar.gz`
2. Go into the new `project-hub-…` folder and run `./install.sh`. It checks the computer, sets everything up and prints your phone address and a sign-in link.

**Phone:** install [Tailscale](https://tailscale.com/download) and sign in to the same account, open the address, then follow the "Finish setting up" card.
Android: install `project-hub-android-*.apk` from the hub's Settings page (or from the newest release). iPhone or iPad: Share, then Add to Home Screen (on iPad, Share is at the top right), and open it from
that icon: alerts don't work in a Safari tab.

A Windows PC can also just join a hub on another machine: `install.cmd --join ADDRESS`. Updates install themselves once a day.

**Before you start:** sessions the hub starts use Claude Code's auto permission mode, so Claude can edit files and run commands without asking you each time.
Anyone who can open your hub can direct Claude on your computer. The hub is free and uses your own Claude plan.

**To remove it:** it adds hooks to Claude Code's settings (`~/.claude/settings.json`) and a background service. `hub uninstall` removes both and keeps your projects.

**Something not right, or missing?** Settings, then Send feedback in the hub writes it up for you and uses none of your Claude usage. Without the hub
running, [write it here](https://github.com/T-Bernard89/project-hub-releases/issues/new) (public, needs a free GitHub account).

**[Download the newest release](https://github.com/T-Bernard89/project-hub-releases/releases/latest)**

Updates are signed, and your hub refuses any that aren't. To check your first download by hand, use the `.sha256` file beside the `.tar.gz`.
