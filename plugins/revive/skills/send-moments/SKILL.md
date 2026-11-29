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
2. Map every field of each moment as it was agreed in the chat, never inventing one:
   - title, start, end (seconds into the recording), kind (short, long or carousel)
   - goal: connection or conversion, as you labelled it
   - hook: word for word as agreed, line breaks as \n. Never rewrite, shorten or "improve" it at this step.
   - setup ([start, end] of the setup line, when there is one), extras, context, about, why
   No format: the user chooses formats in Revive.
3. Call `send_moments` once with all of them. Pass replace: true only if the user asked to replace the earlier moments.
4. Check the receipt against what you sent: every moment saved, every hook identical, every goal kept. Fix and resend anything that didn't come through; read the notes.
5. Tell the user in two lines: how many moments are in the Claude Library, and the next step: open Revive, Studio, Claude Library, this recording, answer the questions (formats, pace, anything to know), then paste the prompt Revive gives them into this chat. Use `open_in_revive` to bring Revive up on it. Don't edit or render until they paste the prompt.
