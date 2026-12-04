---
name: setup
description: Help connect Synaptix to Claude. Use when Synaptix tools are missing, Claude cannot start the Synaptix server, or a Synaptix tool reports that a subscription is needed.
---

# Set up Synaptix

Synaptix records and transcribes meetings on a Mac with Apple silicon and macOS 26 or later. This plugin starts its server from `/Applications/Synaptix.app`, and that server reads meetings the app stored.

When Synaptix tools are missing or Claude cannot start the server:

1. Ask the user to install Synaptix from the Mac App Store, open it once, then start a new Claude session.
2. When Synaptix.app sits outside `/Applications`, ask the user to move it there.
3. Explain that Claude Code and Cowork sessions on the Mac can start the server, while chat in Claude Desktop, on the web and on phones cannot reach it.

When a tool reports that a subscription is needed, pass its message on unchanged. Synaptix.app handles subscriptions and restores. Once the user subscribes, the next tool call works without a new session. Do not quote a price or store link.

When a tool reports any other problem, such as a missing history file or an older Synaptix version, pass its message on unchanged.
