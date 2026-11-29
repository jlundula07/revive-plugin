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
3. Call `start_project` with the file (and `creator`). Tell the user in one line that Revive is transcribing.
4. While it transcribes, gather the context, all of it:
   - Every file in this chat's folder about the creator: their brand, voice, offer, audience, story bible, compliance rules, past winners. If an ODYSSEY Workflow creator context folder exists (Documents/ODYSSEY Workflow/<Creator> - Creator Context), read it in full. Follow any skills the creator has (story bible, voice, shorts mining).
   - `list_creators` for Revive's business profile of the creator.
   - `get_rulebook` topics `start`, `moments` and `hooks` (every part), and `lessons`.
5. Check `project_status` about every 30 seconds (run `sleep 30` in the terminal between checks) until `ready` is true. If it failed, say why in one line and stop.
6. Read the whole transcript: `get_transcript`, every part. Use `get_words` and `get_frames` wherever you need to be sure of a line or of who is on screen.
7. Find the moments: every one the recording really holds, best first (shorts unless the user asked for long-form or carousels). For each one:
   - one idea, opening on a line a stranger can follow (the setup line when the moment leans on something said before);
   - a clear start and a finished-thought end, in seconds;
   - the on-screen hook, written for this moment, checked against the opening line, and the ending picked to close the hook;
   - why it works for this creator's buyers, from their context.
   Then go over the list again as a critic: cut the weak ones, sharpen every hook, check none overlaps another.
8. Show the moments as a numbered list: title, times, hook (exactly as it will appear on screen), one line on why. Ask which to make. Don't send anything yet.
9. When the user picks (by number, or "all"): Ask the user which format(s) they want: show every format from `list_formats` as a short numbered list (its name and what it looks like, one line each) and let them choose. The format is always the user's choice, never yours: don't pick it, don't suggest it was settled, and don't move on until they've answered. They can choose one format for every clip, a different one per clip, or several (one clip in each; credits per clip).
10. Then carry on with the send-moments steps: send them with the formats they chose, then offer to edit them (`/revive:edit`).
