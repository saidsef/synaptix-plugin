# Synaptix for Claude

Synaptix records meetings on your Mac and transcribes them on-device. This plugin lets Claude read, search and correct those meetings through the MCP server inside the Synaptix app.

## Requirements

- A Mac with Apple silicon and macOS 26 or later
- The Synaptix app from the Mac App Store, in your Applications folder, with an active subscription
- Claude Code on your Mac

Chat in Claude Desktop, on the web and on phones cannot reach a server on your Mac through this plugin.

## Recording other people

Synaptix records what everyone in a meeting says. Recording other people requires their consent in many jurisdictions. Synaptix does not trigger the recording notices of meeting services. Tell everyone in the meeting before you start. The Synaptix app asks you to acknowledge this during setup, and a red dot on its menu bar icon shows while it records.

## Skills

| Skill | Use it to |
|---|---|
| `summarise-meeting` | Summarise a meeting with its decisions and action items |
| `action-items` | List open action items, add one or mark one done |
| `find-in-meetings` | Find what people said about a topic across meetings |
| `correct-transcript` | Fix a speaker name, a misheard word or a meeting title |
| `prepare-for-meeting` | Prepare for a meeting with named people or about a topic |
| `review-meetings` | Review the meetings of a period with their decisions and open action items |
| `draft-follow-up` | Draft a follow-up message after a meeting for you to send |
| `setup` | Explain what Synaptix needs when its tools are missing or report a problem |

Claude asks you to confirm each change before editing a meeting.

## Example prompts

- Summarise my last meeting and list its decisions.
- Which action items are still open from this week's meetings?
- What did we say about the budget in recent meetings?

## Subscription

The Synaptix app sells its subscription through the Mac App Store. This plugin does not sell anything. Without an active subscription, each tool asks you to open the Synaptix app to subscribe or restore a purchase.

## Privacy

Synaptix does not send meeting data to its developer. Synaptix tools return meetings to Claude, which reads them under the terms of your Claude account. The privacy policy on the developer's website describes how Synaptix handles data.

## Licence

Plugin files are available under the Apache 2.0 licence. The Synaptix app has its own licence terms.
