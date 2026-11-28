---
name: projects
description: "What's in Revive: the recordings, where each stands, their moments and clips."
argument-hint: "[project]"
disable-model-invocation: true
---
Use the Revive MCP tools (the MCP server named `revive`). If they aren't available, tell the user to connect Revive (Account > Connect Claude) and stop.

Arguments the user typed: $ARGUMENTS
(A project name. Not given: all of them.)

Steps:
1. A project named: `project_status` and `clip_status` for it. Show its status, each moment (title, times, hook, format, edited or not) and each clip (status, length, file).
2. None named: `list_projects` and show a short table, newest first: name, status, moments, clips made, and whether it came from Claude.
3. End with the one next step that makes sense (transcribing: wait; moments not edited: `/revive:edit`; edited: `/revive:render`; clips done: `open_in_revive`).
