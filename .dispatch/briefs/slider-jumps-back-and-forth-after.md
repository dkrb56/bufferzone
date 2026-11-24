# slider-jumps-back-and-forth-after: Slider jumps back and forth after skipping far with the right button

Dispatch wrote this brief from ticket slider-jumps-back-and-forth-after of the tickets board on 2026-11-24 18:48 UTC (No triage).

## The user's words
When the user skips with the remote's right button past the buffered part of a video, the slider moves only forward to where the user skipped and the video plays from there.

## Why
The user skipped with the right button to about 3/4 of a video on the Android TV, then skipped more. The slider jumped back and forth, as if it followed the buffered part.

## Context
Test streams change real watch state (see .claude/memory.md).

## What I see
The slider jumps back and forth after several fast skips near 3/4 of the video.

## What I expect
The slider stays at the last skip target, and the video plays from there.

## Constraints
Do not change: A skip inside the buffer still seeks in the player without a new stream.
CLAUDE.md and the project rules hold.

## The command that proves the work
Done when: On the TV (adb 192.168.50.60:5555), a converted (HLS) stream skipped many times in a row past the buffer ends at the last skip target. The slider shows no jump back in screenshots or logged positions during the skips. Reproduce the bug before the fix.
The plan run names the commands that show it under Acceptance.

## Step lines for Dispatch

Dispatch shows the progress of this run to the user from these lines. Before you start each numbered item of the section Steps of the plan, write one line of text in your message, on its own line: `Step <number>: <what the step does, in at most 8 plain words>`. Write it once per step, as normal text and not through a tool. Use this form for nothing else.
