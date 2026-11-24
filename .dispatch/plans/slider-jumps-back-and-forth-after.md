# Plan: slider-jumps-back-and-forth-after

## Summary
The Android TV player keeps the slider at the last skip target while a converted stream restarts, and only the newest skip restarts the stream.
1 file changes (Playback.kt). Windows and LG webOS stay as they are.
2 decisions, no HOLD.

## Goal
On Android TV, several fast right-button skips past the buffered part of a converted (HLS) stream end at the last skip target. The slider moves only forward during the skips and never jumps back to the old spot. A skip inside the buffer still seeks in the player without a new stream.

## TL;DR
- When you skip far ahead, the TV app must start a new stream from the server, and this takes a moment.
- During that moment the slider went back to the old spot, and the next press counted from there. Older skips could also finish last and win.
- After the fix the slider stays at your last skip, and only your last skip starts the new stream.
- Short skips inside the loaded part work as before, with no new stream.

## Acceptance
- `cd android && gradlew.bat assembleDebug` (with `JAVA_HOME` = `C:\Program Files\Android\Android Studio\jbr` when not set) → `BUILD SUCCESSFUL`.
- `gradle -p android test` → `BUILD SUCCESSFUL`, existing tests pass.
- `adb connect 192.168.50.60:5555` → `connected to 192.168.50.60:5555`.
- `adb -s 192.168.50.60:5555 install -r android/app/build/outputs/apk/debug/app-debug.apk` → `Success`.
- Before the fix (bug reproduced): start a converted stream, hide the controls, `adb -s 192.168.50.60:5555 logcat -c`, then `adb -s 192.168.50.60:5555 shell input keyevent 22 22 22 22 22 22 22 22`, wait 15 s, then `adb -s 192.168.50.60:5555 logcat -d -v time -s BufferZone` → the temporary `seekpos` lines show at least one position that is more than 5 s lower than the line before it, or an end position that is not the last skip target.
- After the fix, the same steps 3 times (one of them near 3/4 of the video) → a script in `$CLAUDE_JOB_DIR/tmp` reads the logcat file and prints `no jump back: OK` (no `seekpos` value more than 2 s lower than the one before it) and `end at last target: OK` (the position 10 s after the last press is within 3 s of the last target, or later than it by playback time only).
- Inside-buffer skip after the fix: one `keyevent 22` with less than 30 s ahead in the buffer → the temporary log says `seek path=buffer`, and no new `/transcode/universal/decision` call appears for it.
- One screenshot after the last skip: `adb -s 192.168.50.60:5555 exec-out screencap -p > <job tmp>/after.png` with the controls shown → the time text is at the last target.
- `git diff --stat` before the commit → only `android/app/src/main/java/com/dkrb56/bufferzone/Playback.kt`, and no temporary log line in it.

## Checks
- [x] android/gradle tests — the change is in the Android player; the build and the existing tests must still pass.

## Files to change
- `android/app/src/main/java/com/dkrb56/bufferzone/Playback.kt`, function `seekTo` (anchor: `if (t >= position - 30 && t <= bufferedTo) { player.seekTo((t * 1000).toLong()); position = t; return }`). Add a pending seek target. While a target is pending, a new skip counts from the target, skips the in-buffer test (the old item's buffer no longer applies), and restarts the wait. The reload starts once, after a short wait after the last press (decision 1). Reason: today each far skip launches its own `reload`, and the next press counts from a position the timer has set back.
- Same file, function `startTimer` (anchor: `position = player.currentPosition / 1000.0`). Do not overwrite `position` while a seek target is pending. Reason: until `setMediaItem` runs, `currentPosition` is the old spot, so the slider jumps back every 500 ms.
- Same file, functions `reload` / `load` (anchor: `player.setMediaItem(item, (startAt * 1000).toLong())`). Add a load generation counter: each `reload` takes a new number; `load` checks after each network call that its number is still the newest, and else stops its own new transcode session (if it made one) and returns without `setMediaItem`. Clear the pending target when the newest load calls `setMediaItem`. Reason: parallel reloads finish in any order, so an older target can win; the losing transcode session must not stay open on the server.
- Same file, `stopInternal` / `release`: cancel the pending seek job and clear the target.

## Files read
- `.dispatch/briefs/slider-jumps-back-and-forth-after.md` — symptom: slider jumps back and forth after several fast far skips near 3/4 of a video on the TV.
- `android/.../Playback.kt:310-318` — HLS `seekTo` outside the buffer sets `position = t` and launches `reload(t)` with no guard; each press makes a new parallel reload.
- `android/.../Playback.kt:378-392` — the timer sets `position = player.currentPosition / 1000.0` every 500 ms, also while a reload is still in its network calls.
- `android/.../Playback.kt:299-303` — `reload` runs `stopTranscode` then `load`; both suspend on network calls.
- `android/.../Playback.kt:182-224` — `load` sets `transcodeSession`, calls `selectStreams` and the decision (both in `runCatching`), then `setMediaItem` at `startAt`.
- `android/.../Playback.kt:320` — `seekBy(d)` is `seekTo(position + d)`, so a reset `position` gives a wrong base for the next press.
- `android/.../Playback.kt:286,295,330,342,349` — the 404 restart, the HLS fallback, audio, subtitle and quality changes also call `reload`.
- `android/.../Plex.kt:202-203,294,370` — `request` is a blocking call in `withContext(Dispatchers.IO)`; `stopTranscode` wraps `get` in `runCatching`.
- `android/.../PlayerScreen.kt:220-221,356-357` — right/left with hidden controls call `seekBy(±skipForward/skipBack)`; on the focused seek bar they call `seekBy(±10)`.
- `android/.../PlayerScreen.kt:367,373` — the seek bar draws `player.bufferedPosition` and `pb.position`.
- `android/.../Store.kt:45,55` — default quality is `direct`; default skip forward is 30 s.
- `android/.../AppState.kt:103` — `App.log` writes `Log.i("BufferZone", …)`.
- `renderer/js/player.js:605,617-631` — Windows/webOS: `time()` falls back to the HLS offset while the new stream loads; no debounce and no generation guard. Not tested for this bug.

## Notes for the work run
- Root cause 1: between a far skip and `setMediaItem`, the timer copies the old `currentPosition` into `position`, so the slider jumps back.
- Root cause 2: `seekBy` then counts from that old spot, and the in-buffer test uses the old item's `bufferedPosition`, so a later press can seek the old item backwards.
- Root cause 3: each far press launches a parallel `reload`; the one whose network calls end last calls `setMediaItem` last and wins, even with an older target.
- `Job.cancel()` alone does not stop `load`: `runCatching` around `selectStreams` and the decision swallows `CancellationException`, and `setMediaItem` is not suspending. Use the generation counter.
- Cancelling the wait job during `delay()` is safe: `delay` throws outside any `runCatching`.
- The other `reload` callers (404 restart, fallback, audio, subtitle, quality) must also take a new generation, so a late seek reload cannot overwrite them. They do not need the wait.
- `transcodeSession` is one field; a superseded `load` must stop the session id it created itself, not the field value.
- Keep `position = t` at the press, so the slider moves at once.
- Direct mode (`mode == "direct"`) is not touched: `player.seekTo` there is synchronous.
- A converted stream needs a quality other than Direct Play. The quality dialog writes `App.store.quality` (the user's real setting): read it first and set it back after the test (`.claude/mistakes.md`). Or pick a file that falls back to HLS.
- Test streams change real watch state (`.claude/memory.md`): skips past 90 % scrobble. Read the item's view state first and reset it after the test as the memory says.
- Temporary log lines for the proof only: `App.log("seekpos t=… pos=… target=…")` in the timer tick and `App.log("seek path=buffer|reload t=…")` in `seekTo`. Remove them before the commit.
- `adb shell input keyevent 22 22 22 …` sends the presses within about 1 s; that is the fast-skip case.
- Plex may start the new stream at a keyframe a little before the target; a back step under 2 s right after `setMediaItem` is that, not the bug.
- Project memory asks for a version bump, `npm run build:all`, push and release after each task. A worker does not push; name this in Follow-ups.

## Steps
1. Add the temporary log lines. Build, install, and reproduce the bug on the TV with the fast key presses. Save the logcat and record the jump in the report.
2. In `Playback.kt`, add the pending seek target, the wait job and the load generation counter as in Files to change.
3. Build, install, and run the fast skips 3 times, once near 3/4 of the video. Run the check script on each logcat; both lines must say `OK`.
4. Do one short skip inside the buffer and check the log says `seek path=buffer` with no new decision call.
5. Take one screenshot with the controls shown after the last skip.
6. Restore the quality setting and the watch state of the test item.
7. Remove the temporary log lines. Run `gradle -p android test` and `assembleDebug` again.
8. Commit only `Playback.kt` with the ticket id in the message. Write the report.

## Decisions
1. After fast skips far ahead, when should the TV start loading the new spot?
   - Default: Wait about half a second after your last press, then load once.
   Recommended: the server does the work once, and the slider still moves at once.
   - Other: Start loading at each press, and drop the older loads.
   Not recommended: the server starts and stops a stream for each press.
2. Should this task also fix Windows and the LG TV app?
   - Default: Only the Android TV app now; check the others in a new ticket.
   Recommended: the bug was seen on Android TV, and the other apps use a different player.
   - Other: Also check and fix Windows and the LG TV app in this task.
   Not recommended: it adds two more test setups that the ticket does not ask for.

## Do not change
- A skip inside the buffered part: it still seeks in the player without a new stream.
- Direct Play seeking.
- `PlayerScreen.kt` (key handling, seek bar drawing), `Plex.kt`, `renderer/`, `webos/`.
- The HLS parameters in `hlsParams` and the 404 restart limit.
- The version in `package.json`; no build:all, push or release.

## Size
1 file (`Playback.kt`), about 30 lines.

## Work run
model: opus
effort: high
The code change is small, but the order of parallel loads is easy to get wrong, and the proof needs careful tests on the TV.

## User decisions

The user took these decisions in Dispatch on 2026-11-24 20:12. Each replaces the Default, HOLD and Other options of the decision with the same number.

1. After fast skips far ahead, when should the TV start loading the new spot?: Wait about half a second after your last press, then load once
2. Should this task also fix Windows and the LG TV app?: Only the Android TV app now; check the others in a new ticket

## Checks chosen

The user chose these checks in Dispatch on 2026-11-24 19:12 UTC. The work run runs each checked one with the command as written here, and names that exact command in Verification.

- [x] android/gradle tests — `gradle -p android test`
