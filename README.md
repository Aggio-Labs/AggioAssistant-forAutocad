# Aggio Assistant for AutoCAD

[![Latest release](https://img.shields.io/github/v/release/Aggio-Labs/AggioAssistant-forAutocad?label=Download)](https://github.com/Aggio-Labs/AggioAssistant-forAutocad/releases/latest)
[![User Guide](https://img.shields.io/badge/Docs-User%20Guide-f08927)](https://aggio-labs.github.io/AggioAssistant-forAutocad.docs/)
[![Licence](https://img.shields.io/badge/License-GPL%20v3-blue.svg)](LICENSE)

**English** | [Français](README.fr.md)

Aggio Assistant is a free plug-in for AutoCAD that lets you ask **Claude** about AutoCAD, AutoLISP and your drawing, in a palette beside it. It reads the drawing, and changes it for you only once you approve each change, undone with one `U`.

> [!WARNING]
> **Aggio Assistant is under heavy development.** It may change from one version to the next, and some things may not work as described. If you install it, you do so at your own risk.

**[Download Aggio Assistant](https://github.com/Aggio-Labs/AggioAssistant-forAutocad/releases/latest)** &nbsp;·&nbsp; **[Read the User Guide](https://aggio-labs.github.io/AggioAssistant-forAutocad.docs/)**

&nbsp;

## What It Does

- **Ask about your drawing** - select objects and ask what they are, count them, check their layers, find what is wrong.
- **Let it make a change** - it shows each change on a card first, with the objects highlighted: click *Allow* or *Deny*. One `U` undoes it.
- **Ask about AutoCAD and AutoLISP** - commands, settings, routines.
- **Your own Claude** - it uses your own Claude account through Claude Code, never an API key, and changes nothing without your click. It never saves, plots or opens files.
- **Works with DynALisp** - with [DynALisp](https://github.com/samagior/DynALisp), it also knows its materials, assemblies and presets.

## Requirements

- **AutoCAD 2025 or later** on Windows (64-bit), or one of its verticals (AutoCAD Architecture...). AutoCAD LT can't run it.
- **[Claude Code](https://claude.com/claude-code)**, signed in with your own Claude account, and an internet connection. The palette helps you install it.

## Install

1. Close AutoCAD.
2. Download `AggioLabsAssistant-AutoCAD-Setup-<version>.exe` from the [latest release](https://github.com/Aggio-Labs/AggioAssistant-forAutocad/releases/latest) and run it. It installs for your Windows user only, without admin rights.
3. Start AutoCAD. If it asks whether to load Aggio Assistant, choose **Always Load**.

Windows may warn about an unknown publisher (the setup is not signed yet): click **More info**, then **Run anyway**.

## Getting Started

Open the **Aggio Assistant** tab of the ribbon and click **Aggio Assistant**, or type `AGLBASSISTANT`. The first time, the palette offers to install Claude Code, then to sign in.

| Command | What it does |
| --- | --- |
| `AGLBASSISTANT` | Opens the palette |
| `AGLBINFO` | Your version, Claude Code, and whether a new version is out |
| `AGLBHELP` | Opens the help |

## Updates

`AGLBINFO` tells you when a new version is out, with the link to its setup: close AutoCAD and run it. Your conversations and settings are kept. Each [release](https://github.com/Aggio-Labs/AggioAssistant-forAutocad/releases) lists what changed.

## Uninstall

Uninstall Aggio Assistant from Windows **Settings > Apps**. It removes the plug-in, its last conversation and its settings. Claude Code and your Claude account stay.

## Help And Ideas

- Read the [User Guide](https://aggio-labs.github.io/AggioAssistant-forAutocad.docs/).
- Found a problem, or have an idea? Open an [issue](https://github.com/Aggio-Labs/AggioAssistant-forAutocad/issues): say what you did and what happened, and paste what `AGLBINFO` shows.

&nbsp;

## Programmers And Testers

Want to read the code, build it, or try the latest changes with a `git pull`? Head to **[AggioAssistant-forAutocad.bundle](https://github.com/Aggio-Labs/AggioAssistant-forAutocad.bundle)**, the source repository: it can be cloned straight into the plug-ins folder of AutoCAD. Its [Developer docs](https://aggio-labs.github.io/AggioAssistant-forAutocad.docs/dev/) explain the code.

## Licence

Aggio Assistant is free software by Aggio Labs, released under the [GNU GPL v3](LICENSE). Claude and Claude Code are products of Anthropic, used under your own account and terms.
