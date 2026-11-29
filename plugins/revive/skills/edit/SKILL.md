---
name: edit
description: "Edit each picked short like a creative director: every cut, the camera, B-roll, music and the hook, with Revive's word timings and frames. Saves the edits; renders nothing."
argument-hint: "[moment numbers or all]"
disable-model-invocation: true
---
Use the Revive MCP tools (the MCP server named `revive`). If they aren't available, tell the user to connect Revive (Account > Connect Claude) and stop.

Arguments the user typed: $ARGUMENTS
(Which moments: numbers, titles or "all". Not given: the short moments sent to Revive in this chat that have no edit yet; if unclear, ask.)

You are the editor; Revive only makes what you decide. The user's answers to Revive's questions (formats, pace, anything to know, per kind) are in `get_brief`.

1. Call `get_brief` for the project. If it says the user hasn't answered yet, tell them to open Revive, Studio, Claude Library, this recording and answer the questions, then paste Revive's prompt here. Stop.
2. Before the first edit in this chat, read `get_rulebook` topics `start`, `cutting`, `camera`, `captions`, `broll` and `lessons` (every part), and follow them. The owners' lessons win over everything else.
3. Edit every moment the way `get_brief` says for its kind (short, long-form, carousel), to the user's pace and with their notes in mind:
   - shorts: `get_words` around every edge, `get_shots`, `get_frames` to see the shot; keep (play order, edges on word edges), remove, kind, the hook word for word, headline fields when a chosen format shows one, B-roll (the creator's own only) and music. Don't pass format: Revive makes each short in every format the user chose.
   - long-forms: the whole topic as said; keep in the recording's order, remove only what a viewer shouldn't sit through.
   - carousels: write the slides from the moment (for Framed, each line with the seconds it was said and who said it).
4. Call `edit_clip` for each and fix every "look_again" item until it's clean.
5. Show the user a one-line summary per clip (label, length, what it opens and ends on, what you cut), then go on to `/revive:render`'s steps: the prompt the user pasted from Revive is their go to render.
