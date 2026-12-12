---
name: draft-follow-up
description: Draft or write a follow-up email, message, recap or thank-you note for a meeting Synaptix recorded on this Mac, with decisions, owners and due dates checked against the transcript. Use whenever asked for a follow-up, recap or summary message to send to the people in a meeting.
---

# Draft a follow-up message

Synaptix keeps meetings the user recorded on this Mac. Each transcript is the source of truth for its meeting. Stored analysis is model output and can be wrong.

1. Call `list_meetings` to find the meeting. When none is named, take the newest and give its title and start time.
2. Call `get_meeting` for its speakers, analysis and `emailDraft`. When a draft exists, start from it.
3. Call `get_transcript` and check each decision, owner and due date against the turns. For a long meeting, call it again with `offset` set to `nextOffset` until `nextOffset` is absent.
4. Keep what the transcript supports. Correct what it contradicts, and mark anything it does not mention for the user to confirm.
5. Write the message with a short thank-you, the decisions, action items with owners and due dates, and the next meeting when people agreed one.
6. Under the message, list each decision with its turn time, and each point the user should confirm.

Return the text for the user to send. Do not send it, save it or pass it to another tool.

This skill only reads meetings.

When a tool returns an error, pass its message on unchanged and stop. When Synaptix tools are missing, follow the `setup` skill.
