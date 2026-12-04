# Synaptix for Claude

Synaptix records meetings on your Mac and transcribes them on-device. This plugin lets Claude read, search and correct those meetings through the MCP server inside Synaptix.app.

## Requirements

- A Mac with Apple silicon and macOS 26 or later
- Synaptix.app from the Mac App Store, in your Applications folder, with an active subscription
- Claude Code on your Mac

Chat in Claude Desktop, on the web and on phones cannot reach a server on your Mac through this plugin.

## Setup

Connect the Synaptix server to Claude Code once, then start a new Claude Code session:

```
claude mcp add --transport stdio --scope user synaptix -- /Applications/Synaptix.app/Contents/MacOS/synaptix mcp
```

## Skills

| Skill | Use it to |
|---|---|
| `summarise-meeting` | Summarise a meeting with its decisions and action items |
| `action-items` | List open action items, add one or mark one done |
| `find-in-meetings` | Find what people said about a topic across meetings |
| `correct-transcript` | Fix a speaker name, a misheard word or a meeting title |
| `setup` | Connect Synaptix when its tools are missing or report a problem |

Claude asks you to confirm each change before editing a meeting.

## Example prompts

- Summarise my last meeting and list its decisions.
- Which action items are still open from this week's meetings?
- What did we say about the budget in recent meetings?

## Subscription

Synaptix.app sells its subscription through the Mac App Store. This plugin does not sell anything. Without an active subscription, each tool asks you to open Synaptix.app to subscribe or restore a purchase.

## Privacy

Synaptix does not send meeting data to its developer. Synaptix tools return meetings to Claude, which reads them under the terms of your Claude account. Synaptix publishes its privacy policy at https://ai.saidsef.co.uk/synaptix-privacy.

## Licence

Plugin files are available under the Apache License 2.0. Synaptix.app has its own licence terms.
