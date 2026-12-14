---
name: find-in-meetings
description: Find what people said about a topic across meetings Synaptix recorded on this Mac. Use when asked when something was discussed, who mentioned it or what was decided about it.
---

# Find a topic in meetings

1. Call `search_transcripts` with the topic's key words. Set `context` to 1 or 2 to read turns around each match. When a search finds nothing, try `match` set to `any`, synonyms, or other names people use for the topic.
2. Call `search_analysis` to find decisions, action items, risks and questions about the topic.
3. Call `get_transcript` when a match needs more of its meeting.
4. Give each quote with its meeting title, date, speaker and turn time. Where transcript and analysis differ, quote the transcript.

Each search word matches the start of a word, and searches ignore case and accents. Set `meetingId` on either search to look in one meeting only.

This skill only reads meetings.

When a tool returns an error, pass its message on unchanged and stop. When Synaptix tools are missing, follow the `setup` skill.
