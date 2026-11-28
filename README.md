# Revive for Claude Code

Commands that let Claude work with Revive, the clip studio on your Mac. Claude finds the moments, writes the on-screen hooks and edits every clip; Revive transcribes, cuts on the sound, renders in its formats and keeps the clips in its Claude Library.

## Set up (once)

In Revive, open **Account > Connect Claude** and copy both commands into Terminal:

1. **Connect this Revive.** Adds Revive's connection to Claude Code (your key stays inside the command).
2. **Add the Revive commands:**

```bash
claude plugin marketplace add jlundula07/revive-plugin && claude plugin install revive@revive --scope user
```

Then start a new Claude Code chat (the Code tab of the Claude desktop app, or `claude` in Terminal). Revive has to be open.

## Commands

| Command | What it does |
|---|---|
| `/revive:clip [recording] [creator]` | Starts the recording in Revive, waits for the transcript, reads it with the creator's context, and comes back with the moments and their hooks for you to pick. |
| `/revive:send-moments [numbers]` | Sends the moments you picked to Revive's Claude Library, every field mapped, with a receipt. |
| `/revive:edit [numbers or all]` | Claude edits each picked short: every cut on a word edge, the camera, B-roll from your own folders, music, the hook word for word. |
| `/revive:render [numbers or all]` | Revive makes the clips exactly as edited (credits per clip), then Claude looks at each finished clip and fixes what's off. |
| `/revive:projects` | What's in Revive and where each recording stands. |

## Updates

```bash
claude plugin marketplace update revive
```
