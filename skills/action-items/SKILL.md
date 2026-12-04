---
name: action-items
description: List open action items from meetings Synaptix recorded on this Mac, add an item or mark one done. Use when asked what is still open, what someone owes or who agreed to do something.
---

# Action items

1. Call `list_action_items`. Set `since` for a date range and `owner` for one person. Each item carries `done`, its meeting title and that meeting's start time.
2. Show open items first, grouped by meeting and newest first, with owners and due dates. Leave out done items unless asked for them.
3. When asked whether someone agreed to an item, check the transcript with `search_transcripts` or `get_transcript`, and quote that turn.

To add or change an item:

1. Show each change in full. Name its meeting and task, and give each owner, due date or done state before and after.
2. Ask for confirmation, and wait for a reply.
3. Only after the user confirms, call `add_action_item` or `update_action_item`, and report each change it returns.

Change only items the user named.

When a tool returns an error, pass its message on unchanged and stop. When Synaptix tools are missing, follow the `setup` skill.
