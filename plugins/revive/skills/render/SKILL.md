---
name: render
description: "Make the edited clips in Revive, then look at each finished clip and fix what's off."
argument-hint: "[moment numbers or all]"
disable-model-invocation: true
---
Use the Revive MCP tools (the MCP server named `revive`). If they aren't available, tell the user to connect Revive (Account > Connect Claude) and stop.

Arguments the user typed: $ARGUMENTS
(Which moments. Not given: every Claude moment of this chat's project with an edit and no clip yet.)

Typing this command is the user's go to render. Credits are taken per clip.

Steps:
1. The formats: the ones the user chose in this chat. If they haven't chosen, ask before rendering: Ask the user which format(s) they want: show every format from `list_formats` as a short numbered list (its name and what it looks like, one line each) and let them choose. The format is always the user's choice, never yours: don't pick it, don't suggest it was settled, and don't move on until they've answered. They can choose one format for every clip, a different one per clip, or several (one clip in each; credits per clip).
2. Call `render_clips` with project, formats (the ids the user chose) and the moment ids if the user named some. If different moments get different formats, call it once per format with those moments. Tell the user in one line how many clips are being made, in which formats, and the credits.
3. Check `clip_status` about every minute (run `sleep 60` in the terminal between checks) until every clip is done or failed. Revive makes up to four at a time.
4. For each finished clip, check it like the editor you are:
   - "revive_changed": what Revive moved landing your cuts on the sound. "checker": what Revive's checker measured. Take both seriously.
   - Look at it: `get_frames` with output = the clip, at the opening (0.1 s), the hook, every cut (a frame either side), every cutaway's first and last frame, and the last line. Is the camera on the speaker, the framing right, the hook on screen word for word, nothing jarring?
5. Anything wrong: fix it with `edit_clip` and `render_clips` with replace: true for that moment, then check it again. At most two rounds per clip; then tell the user what's left.
6. Report each clip in one line: title, length, format, and its file path. Offer `open_in_revive` so the user can watch it and tweak it in the Revive editor.
