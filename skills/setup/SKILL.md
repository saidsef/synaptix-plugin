---
name: setup
description: Explain what Synaptix needs when Synaptix tools are missing, Claude cannot start the Synaptix server, or a Synaptix tool reports that a subscription is needed.
---

# Set up Synaptix

Synaptix records and transcribes meetings on a Mac with Apple silicon and macOS 26 or later. Its tools read meetings that the Synaptix app stored, and they work in Claude Code on the same Mac.

When Synaptix tools are missing or Claude cannot start the server:

1. Ask the user to get the Synaptix app from the Mac App Store and open it once.
2. When the Synaptix app sits outside the Applications folder, ask the user to move it there.
3. Explain that Claude Code on the Mac can use Synaptix tools, while chat in Claude Desktop, on the web and on phones cannot reach them through this plugin.

When a tool reports that a subscription is needed, pass its message on unchanged. The Synaptix app handles subscriptions and restores. Once the user subscribes, the next tool call works without a new session. Do not quote a price or name a store page.

When a tool reports any other problem, such as a missing history file or an older Synaptix version, pass its message on unchanged.
