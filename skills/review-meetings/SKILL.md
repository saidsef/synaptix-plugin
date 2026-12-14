---
name: review-meetings
description: Review the meetings Synaptix recorded on this Mac over a period, such as this week, with their decisions and open action items. Use when asked what happened in recent meetings, for a weekly review or for a digest of a period.
---

# Review meetings

Synaptix keeps meetings the user recorded on this Mac. Each transcript is the source of truth for its meeting. Stored analysis is model output and can be wrong.

1. Work out the period from the request. When the request does not name one, take the last seven days. State the dates you use.
2. Call `list_meetings`. While the oldest meeting returned started inside the period and `more` is true, call it again with `before` set to that meeting's `startedAt`. Keep only meetings that started inside the period.
3. When more than ten meetings fall in the period, give their number and ask whether to read them all or narrow the period. Wait for a reply.
4. For each meeting with `hasAnalysis` true, call `get_meeting` for its executive summary, Decision insights and action items. List meetings without analysis by title and start time.
5. Check every decision before you report it. Search its key words with `search_transcripts` and `meetingId` set to its meeting, and take the turn time from the matching turn. Leave out a decision that the transcript does not support, and give the number left out.
6. Call `list_action_items` with `since` set to the start of the period and `done` set to false. While `nextOffset` is present, call it again with `offset` set to `nextOffset`.
7. Write the review, newest meeting first. For each meeting, give its title, start time, a one-line summary and its decisions with turn times. Then list open action items grouped by owner, with due dates and meeting titles.

This skill only reads meetings.

When a tool returns an error, pass its message on unchanged and stop. When Synaptix tools are missing, follow the `setup` skill.
