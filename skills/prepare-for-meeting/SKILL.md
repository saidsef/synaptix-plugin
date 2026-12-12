---
name: prepare-for-meeting
description: Prepare for a meeting with named people or about a topic, from earlier meetings Synaptix recorded on this Mac. Use when asked to get ready for a meeting, catch up before a call or recall what was agreed with someone.
---

# Prepare for a meeting

Synaptix keeps meetings the user recorded on this Mac. Each transcript is the source of truth for its meeting. Stored analysis is model output and can be wrong.

1. Ask for the people or the topic when the request names neither.
2. For a topic, call `search_transcripts` with its key words and `context` set to 1. Call `search_analysis` with the same words for earlier decisions and action items. When a search finds nothing, try `match` set to `any`, or other names people use for the topic.
3. Search does not match speaker names. To find meetings with a person, call `list_meetings`, then call `get_meeting` on the newest meetings and keep those whose `speakers` include the person. Stop after three matches or ten meetings.
4. Call `list_action_items` with `owner` set to each person to find what they still owe.
5. Take at most the three newest related meetings unless the user asks for more. Call `get_meeting` for the analysis of each one not read yet.
6. Check every decision before you report it. Search its key words with `search_transcripts`, or read its meeting with `get_transcript`, and take the turn time from the matching turn. `search_transcripts` searches every meeting and does not take a meeting ID. Leave out a decision that the transcript does not support, and give the number left out.
7. Write a short brief:
   - when the topic or the people last came up, with the meeting title and date
   - decisions, each with its meeting title and turn time
   - open action items grouped by owner, with due dates
   - questions the transcripts leave open

Where analysis and transcript disagree, follow the transcript and say so. Say plainly when no earlier meeting matches.

This skill only reads meetings.

When a tool returns an error, pass its message on unchanged and stop. When Synaptix tools are missing, follow the `setup` skill.
