---
name: setup
description: Help connect Synaptix to Claude. Use when Synaptix tools are missing, Claude cannot start the Synaptix server, or a Synaptix tool reports that a subscription is needed.
---

# Set up Synaptix

Synaptix records and transcribes meetings on a Mac with Apple silicon and macOS 26 or later. Its server runs inside `/Applications/Synaptix.app` and reads meetings the app stored. The user connects the server to Claude Code once.

When Synaptix tools are missing or Claude cannot start the server:

1. Ask the user to install Synaptix from the Mac App Store and open it once.
2. When Synaptix.app sits outside `/Applications`, ask the user to move it there.
3. Ask the user to run this command in a terminal, then start a new Claude Code session:

   ```
   claude mcp add --transport stdio --scope user synaptix -- /Applications/Synaptix.app/Contents/MacOS/synaptix mcp
   ```

4. Explain that Claude Code on the Mac can start the server, while chat in Claude Desktop, on the web and on phones cannot reach it through this plugin.

When a tool reports that a subscription is needed, pass its message on unchanged. Synaptix.app handles subscriptions and restores. Once the user subscribes, the next tool call works without a new session. Do not quote a price or store link.

When a tool reports any other problem, such as a missing history file or an older Synaptix version, pass its message on unchanged.
