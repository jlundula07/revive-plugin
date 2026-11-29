---
name: clip
description: "Clip a recording with Revive: Revive transcribes it, Claude reads it with the creator's context, finds the moments and writes their on-screen hooks for the user to pick."
argument-hint: "[path to the recording] [creator]"
disable-model-invocation: true
---
Use the Revive MCP tools (the MCP server named `revive`). If they aren't available, tell the user: open Revive, go to Account > Connect Claude, copy step 1 into Terminal, then start a new chat. Stop there.

Arguments the user typed: $ARGUMENTS
(In order: the recording's path, then the creator's name. Either may be missing. Use what the user typed first; the "not given" lines below are only the fallback.)

You are the editor and creative director here. Revive is your eyes, ears and hands. Think hard, question your own picks, and never settle for the first moment that looks fine.

Steps:
1. The recording. Not given: a video or audio file the user dropped into this chat or named earlier (its full path on this Mac). If there's none, ask for it and stop.
2. The creator. Not given: the one this chat or its folder is about (a creator context folder, a CLAUDE.md, an ODYSSEY Workflow creator folder), else Revive's active creator. Call `revive_status` to see Revive's creators.
3. Call `start_project` with the file, `creator`, and `name` if the user named it. It always makes a new project, even if this file was used before: never look for, mention or warn about earlier projects of it, and never offer to reuse or re-render old work. Tell the user in one line that Revive is transcribing.
4. While it transcribes, gather the context, all of it:
   - Every file in this chat's folder about the creator: their brand, voice, offer, audience, story bible, compliance rules, past winners. If an ODYSSEY Workflow creator context folder exists (Documents/ODYSSEY Workflow/<Creator> - Creator Context), read it in full. Follow any skills the creator has (story bible, voice, shorts mining).
   - `list_creators` for Revive's business profile of the creator.
   - `get_rulebook` topics `start`, `moments` and `hooks` (every part), and `lessons`.
5. Check `project_status` about every 30 seconds (run `sleep 30` in the terminal between checks) until `ready` is true. If it failed, say why in one line and stop.
6. Read the whole transcript: `get_transcript`, every part. Use `get_words` and `get_frames` wherever you need to be sure of a line or of who is on screen.
7. Find the moments: every one the recording really holds, best first, of all three kinds unless the user asked for fewer:
   - shorts (reels): one idea, opening on a line a stranger can follow (the setup line when the moment leans on something said before), a finished-thought end;
   - long-form moments: one whole topic as it was said, at least 60 s, usually 3 to 10 minutes;
   - carousels: a moment that reads well as slides (a list, a framework, a story told in beats).
   For each one: the kind, a clear start and end in seconds, the on-screen hook written for it (shorts; checked against the opening line, with the ending picked to close the hook), why it works for this creator's buyers from their context, and its goal, which you work out yourself and never ask: **connection** (builds trust and liking: a story, a belief, personality, behind the scenes) or **conversion** (moves the viewer to buy or act: the offer, proof, a result, an objection handled).
   Then go over the list again as a critic: cut the weak ones, sharpen every hook, check none overlaps another of the same kind.
8. Show the moments as a numbered list, each labelled up front by goal and kind ("Connection reel", "Conversion carousel", "Connection long-form"): title, times, hook (exactly as it will appear on screen), one line on why. Ask which to make. Don't send anything yet, and don't ask about formats or pace: Revive asks those.
9. When the user picks (by number, or "all"), carry on with the send-moments steps: send them with their kind and goal.
10. Then tell the user: open Revive, Studio, Claude Library, this recording, and answer the questions there (formats, pace, anything to know); Revive gives you a prompt, paste it here and I'll edit every clip. Wait for that prompt.
