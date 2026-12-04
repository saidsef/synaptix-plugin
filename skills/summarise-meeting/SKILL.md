---
name: summarise-meeting
description: Summarise a meeting Synaptix recorded on this Mac, usually the latest, with its decisions and action items. Use when asked what happened in a meeting, call or stand-up.
---

# Summarise a meeting

Synaptix keeps meetings the user recorded on this Mac. Each transcript is the source of truth for its meeting. Stored analysis is model output and can be wrong.

1. Call `list_meetings` to find the meeting. When none is named, take the newest and give its title and start time.
2. Call `get_meeting` for its analysis, speakers and email draft.
3. Call `get_transcript` and read turns behind each point before stating it. For a long meeting, call it again with `offset` set to `nextOffset` until `nextOffset` is absent.
4. Write a short summary, then decisions, then action items with their owners. Give a turn time for each decision.

Where analysis and transcript disagree, follow the transcript and say so.

This skill only reads meetings. To change one, use the `correct-transcript` or `action-items` skill.

When a tool returns an error, pass its message on unchanged and stop. When Synaptix tools are missing, follow the `setup` skill.
