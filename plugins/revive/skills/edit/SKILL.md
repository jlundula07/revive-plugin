---
name: edit
description: "Edit each picked short like a creative director: every cut, the camera, B-roll, music and the hook, with Revive's word timings and frames. Saves the edits; renders nothing."
argument-hint: "[moment numbers or all]"
disable-model-invocation: true
---
Use the Revive MCP tools (the MCP server named `revive`). If they aren't available, tell the user to connect Revive (Account > Connect Claude) and stop.

Arguments the user typed: $ARGUMENTS
(Which moments: numbers, titles or "all". Not given: the short moments sent to Revive in this chat that have no edit yet; if unclear, ask.)

You edit better than Revive's assembly line because you look, think and check. Revive's job is to give you exact data and to make exactly what you decide.

Before the first edit in this chat, read `get_rulebook` topics `start`, `cutting`, `camera`, `captions`, `broll` and `lessons` (every part), and follow them. The owners' lessons win over everything else.

For each moment (`project_status` lists them with their ids):
1. Read the words: `get_words` over the moment and a little either side. Know every word's start and end, every pause, every filler.
2. Look: `get_shots` over the moment (who is on screen, where the footage cuts), and `get_frames` at the opening, the end and any shot you aren't sure of. The camera is always on the speaker.
3. Decide the edit:
   - keep: the stretches that play, in play order. Start each on a word's start and end it on a word's end, ideally at a pause. A hook line from later may open the clip. One idea, opening with context, ending on the line that closes the hook.
   - remove: bad takes, restarts, a tangent, a sentence that drags (Revive also cuts the ums and stutters inside what plays).
   - kind: point, framework or story.
   - format: the one the user chose in this chat. If they haven't chosen, stop and ask before editing: Ask the user which format(s) they want: show every format from `list_formats` as a short numbered list (its name and what it looks like, one line each) and let them choose. The format is always the user's choice, never yours: don't pick it, don't suggest it was settled, and don't move on until they've answered. They can choose one format for every clip, a different one per clip, or several (one clip in each; credits per clip).
   - hook: word for word as agreed (headline fields for headline formats).
   - broll: the creator's own clips only (`list_broll`; look at a clip with `get_frames` file when its "shows" is empty), each over the words it illustrates. Never over the hook or the last line, never a stranger, never AI footage. Leave broll out to let Revive place the creator's B-roll; [] for none.
   - music: a song from `list_music` that fits the clip's feeling and pace, "none", or leave it out to let Revive choose.
4. Call `edit_clip`. Read what comes back: the words that will play in order and the length. Fix every "look_again" item (an edge inside a word, a missing file) and save again until it's clean. Read "stretches_in_play_order" as the viewer will hear it: does it open with context, flow, and land?
5. After all the edits, show the user a short summary per clip: format, hook, length, what it opens and ends on, what you cut, the B-roll and the song. Ask for the go to render (credits are taken per clip: `revive_status` says how many). Don't render without it.
