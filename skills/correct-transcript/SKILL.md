---
name: correct-transcript
description: Correct a speaker name, misheard word or meeting title in a meeting Synaptix recorded on this Mac. Use when told a transcript misnames a speaker, mishears a name or term, or carries an incorrect title.
---

# Correct a transcript

1. Find the meeting with `list_meetings`, and its turns with `search_transcripts` and `meetingId` set to that meeting, or with `get_transcript`.
2. Work out the exact change.
   - For a wrong speaker, collect `turnIds` and the correct name for `set_speaker`.
   - For a word misheard in many turns, choose `find` and `replace` text for `replace_in_transcript`. Set `turnIds` when only some turns need it.
   - For one turn that needs new wording, write its full new text for `edit_turn`.
   - For a wrong title, choose a new one for `rename_meeting`.
3. Show each turn before and after the change, or old and new titles.
4. Ask for confirmation, and wait for a reply.
5. Only after the user confirms, call the edit tool, and report each change it returns.

Edit tools refuse a meeting that is still recording. Ask the user to try again once it stops. Edits stay on this Mac, and Synaptix shares them with its other copies. No tool can delete a meeting or turn.

When a tool returns an error, pass its message on unchanged and stop. When Synaptix tools are missing, follow the `setup` skill.
