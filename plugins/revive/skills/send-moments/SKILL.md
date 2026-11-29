---
name: send-moments
description: "Send the moments picked in this chat to Revive's Claude Library, every field mapped, and check the receipt."
argument-hint: "[moment numbers]"
disable-model-invocation: true
---
Use the Revive MCP tools (the MCP server named `revive`). If they aren't available, tell the user to connect Revive (Account > Connect Claude) and stop.

Arguments the user typed: $ARGUMENTS
(Which moments, e.g. "1, 3 and 5" or "all". Not given: the ones the user picked in this chat; if they haven't picked, the latest list of moments in this chat; if that's unclear, ask.)

Steps:
1. The project: the one this chat started or worked on (`list_projects` with claude_only if unsure). If there are several and it's unclear, ask.
2. The format: if the user hasn't chosen the format(s) for these moments in this chat, stop and ask now. Ask the user which format(s) they want: show every format from `list_formats` as a short numbered list (its name and what it looks like, one line each) and let them choose. The format is always the user's choice, never yours: don't pick it, don't suggest it was settled, and don't move on until they've answered. They can choose one format for every clip, a different one per clip, or several (one clip in each; credits per clip).
3. Map every field of each moment as it was agreed in the chat, never inventing one:
   - title, start, end (seconds into the recording), kind (short, long or carousel)
   - hook: word for word as agreed, line breaks as \n. Never rewrite, shorten or "improve" it at this step.
   - headline, headline_accent, headline_sub (only for formats whose headline is true in `list_formats`)
   - format: the format id the user chose (the first one, if they chose several; keep the rest for `/revive:render`), setup ([start, end] of the setup line, when there is one), extras, context, about, why
4. Call `send_moments` once with all of them. Pass replace: true only if the user asked to replace the earlier moments.
5. Check the receipt against what you sent: every moment saved, every hook identical, formats kept. Fix and resend anything that didn't come through; read the notes.
6. Tell the user in one or two lines: how many moments are in the Claude Library, and the next step (`/revive:edit` for the shorts, or `/revive:render`). Use `open_in_revive` if the user wants to see them in Revive.
