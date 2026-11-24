# holding-right-or-left-skips-faster-on: Holding right or left skips faster on Windows and LG webOS

Dispatch wrote this brief from ticket holding-right-or-left-skips-faster-on of the tickets board on 2026-11-24 19:52 UTC (No triage).

## The user's words
In the Windows and LG webOS player, holding the right or left arrow skips with a step that grows with the hold time, as on Android TV.

## Parent and earlier parts
This ticket is part 1 of 1 of ticket holding-the-right-or-left-button-skips: Holding the right or left button skips faster the longer it is held. Its plan lists no parts.
The plan of the parent: `.dispatch/plans/holding-the-right-or-left-button-skips.md`
- parent holding-the-right-or-left-button-skips: Holding the right or left button skips faster the longer it is held (in-progress); commits: 787c93b Android TV: holding right/left skips faster the longer it is held; slim time bar while holding (holding-the-right-or-left-button-skips)

## Why
Project rule: every feature goes to all platforms (Windows desktop, Android TV, LG webOS).

## Context
Use the same speed rule and the same hold bar as the Android plan of ticket holding-the-right-or-left-button-skips and its user decisions. Both platforms use renderer/js/player.js (onKey, seekBy, seekTo, updateUi); webos/src/tvnav.js handles the arrows only when the controls show. Web HLS seekTo restarts the stream at each call, so a hold must keep a target and seek once after the release (keyup, or a short wait without repeats). updateUi must show the target during a hold. Test Windows with Electron and CDP Input.dispatchKeyEvent (autoRepeat: true); test the webOS build over http://127.0.0.1 as .claude/memory.md says.

## Constraints
Do not change: The skip lengths in the settings. The Android files. The FF/RW media keys.
CLAUDE.md and the project rules hold.

## The command that proves the work
Done when: A short arrow press skips the step from the settings. A 6 s hold skips clearly faster at its end than at its start. On a converted video the stream restarts once after the release, not during the hold. Releasing plays from the slider spot.
The plan run names the commands that show it under Acceptance.

## Step lines for Dispatch

Dispatch shows the progress of this run to the user from these lines. Before you start each numbered item of the section Steps of the plan, write one line of text in your message, on its own line: `Step <number>: <what the step does, in at most 8 plain words>`. Write it once per step, as normal text and not through a tool. Use this form for nothing else.
