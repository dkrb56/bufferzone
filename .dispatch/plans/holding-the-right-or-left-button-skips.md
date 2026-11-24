# Plan: holding-the-right-or-left-button-skips

## Summary
On Android TV, holding right or left in the player skips in bigger steps the longer it is held; a short press stays the same.
1 file changes now (PlayerScreen.kt); Windows and LG webOS follow as Part 1.
3 decisions, no HOLD.

## Goal
In the Android TV player, a short press of right or left skips the step from the settings, as today. Holding the button skips again and again, and the step grows with the time held. A slim bar with the time shows where the skip goes. When the user lets go, the video plays from that spot. Windows and LG webOS get the same behaviour in Part 1.

## TL;DR
- Today a held button repeats the same small skip, so a long video needs many presses or a long wait.
- After the change, holding the button skips faster and faster, up to 8 times the normal step.
- A thin bar with the time shows where you are while you hold. Let go, and the video plays from there.
- A short press works as before, with the skip lengths from your settings.

## Acceptance
- `cd android && gradlew.bat assembleDebug` (with `JAVA_HOME` = `C:\Program Files\Android\Android Studio\jbr` when not set) → `BUILD SUCCESSFUL`.
- `gradle -p android test` → run as written (chosen check); then `android/gradlew.bat -p android test` → `BUILD SUCCESSFUL`.
- `adb connect 192.168.50.60:5555` → `connected to 192.168.50.60:5555`; `adb -s 192.168.50.60:5555 install -r android/app/build/outputs/apk/debug/app-debug.apk` → `Success`.
- Before the change: start a video, hide the controls, `adb -s 192.168.50.60:5555 logcat -c`, send a held right key for 6 s (see Notes), then `adb -s 192.168.50.60:5555 logcat -d -v time -s BufferZone` → the temporary `hold` lines show the step and the repeat rate of today; record them.
- Short press after the change: one `adb -s 192.168.50.60:5555 shell input keyevent 22` → one temporary `hold` line with `step=<skipForward>`; the position 3 s later is the old position + skipForward + playback time (± 2 s). Same with `keyevent 21` and skipBack.
- Long hold after the change, right and left, on a Direct Play video and on a converted (HLS) video: a script in `$CLAUDE_JOB_DIR/tmp` reads the logcat and prints `faster: OK` (seconds skipped per second of hold in the last second ≥ 3 × those in the first second), `release: OK` (position 5 s after the release within 3 s of the last target plus playback time) and `one reload: OK` (HLS only: one new stream after the release, none during the hold).
- Focused slider (controls shown, slider focused): a 6 s hold → the same script prints `faster: OK` with a base step of 10 s.
- Screenshot during a hold with hidden controls: `adb -s 192.168.50.60:5555 exec-out screencap -p > $CLAUDE_JOB_DIR/tmp/hold.png` → the slim bar and the time show, the full controls do not. A screenshot 3 s after the release shows no bar.
- `git diff --stat` before the commit → only `android/app/src/main/java/com/dkrb56/bufferzone/PlayerScreen.kt`, and no temporary log line or test hook in it.

## Checks
- [x] android/gradle tests — the change is in the Android player; the build and the existing tests must still pass.

## Files to change
- `android/app/src/main/java/com/dkrb56/bufferzone/PlayerScreen.kt`, root `onPreviewKeyEvent` (anchor: `AKey.KEYCODE_DPAD_RIGHT -> { pb.seekBy(App.store.skipForward.toDouble()); true }`). A KeyDown with repeat count 0 does today's `seekBy` with the normal step and records the hold start. A repeat KeyDown applies one step at most every 200 ms; the step is the normal step × the factor from decision 1. Reason: the brief asks for a step that grows with the hold time, and a short press must not change.
- Same file, `SeekBar` `onKeyEvent` (anchor: `AKey.KEYCODE_DPAD_RIGHT -> { pb.seekBy(10.0); onInput(); true }`). The same hold rule with a base of 10 s, if decision 3 is Default. Reason: the focused slider is the other place where right and left skip.
- Same file, new small composable for the hold bar: a thin bar with the position and the time text at the bottom, not focusable. It shows while a hold is on with hidden controls, and hides 2 s after the last step (decision 2). Reason: with hidden controls the user sees no slider today.
- Same file, the hold state (hold start, time of the last applied step, key code, time of the last step for the bar). Reset it on a KeyDown with repeat count 0 and on a different key. Reason: a missed KeyUp must not leave a fast hold.

## Files read
- `.dispatch/briefs/holding-the-right-or-left-button-skips.md` — hold right/left skips with a growing step; a short press uses the settings step; release plays from the slider spot.
- `android/.../PlayerScreen.kt:205-224` — root key handler: only KeyDown counts; with hidden controls left/right call `pb.seekBy(∓skipBack/±skipForward)` for each event, also for repeats.
- `android/.../PlayerScreen.kt:216` — with controls, a popup, the next card or an error shown, the root handler returns `false`, so arrows move the focus.
- `android/.../PlayerScreen.kt:212-213` — the media fast-forward and rewind keys also call `seekBy`; the brief names only right and left.
- `android/.../PlayerScreen.kt:345-379` — `SeekBar` is focusable; right/left call `pb.seekBy(±10.0)` and `onInput()`; it draws `pb.position` over `pb.duration`.
- `android/.../PlayerScreen.kt:185-187` — the controls hide 4 s after `lastInput` while playing.
- `android/.../PlayerScreen.kt:112,128` — `controls` starts `true`; `lastInput` is a remembered long.
- `android/.../Playback.kt:327-340` — `seekTo` clamps to 0…duration−1; Direct Play seeks at once; HLS outside the buffer sets `seekTarget` and starts one reload 500 ms (`SEEK_WAIT_MS`) after the last call.
- `android/.../Playback.kt:403` — the timer does not overwrite `position` while `seekTarget` is set.
- `android/.../Playback.kt:435` — `stopInternal` clears `seekJob` and `seekTarget`.
- `android/.../Store.kt:54-55` — defaults: skipBack 10 s, skipForward 30 s.
- `android/.../SettingsScreen.kt:108-109` — the settings offer skipBack 5–60 s and skipForward 10–120 s.
- `renderer/js/player.js:612-631,964-995` — Windows and webOS: `seekBy` per keydown; HLS `seekTo` outside the buffer restarts the stream at each call, with no wait.
- `webos/src/tvnav.js:139-140` — webOS FF/RW keys call `seekBy`; arrows with shown controls move the focus.

## Notes for the work run
- `Playback.kt` needs no change: HLS `seekTo` already waits 500 ms after the last call and loads once, so steps every 200 ms during a hold give one reload after the release.
- Direct Play `seekTo` seeks at once, so the picture follows the hold; the release needs no extra call.
- Read the repeat count with `ev.nativeKeyEvent.repeatCount`; Compose `KeyEvent` has no own field for it.
- Count steps by time (one step per 200 ms), not per repeat event: the repeat rate differs per remote. Measure today's rate first.
- Factor for decision 1 Default: ×1 for the first 2 s of the hold, ×2 to 4 s, ×4 to 6 s, ×8 after 6 s.
- A hold must keep `controls` false; the root handler returns `false` once controls show, and the arrows would then move the focus.
- `adb shell input keyevent --longpress 22` sends only one repeat. Check `adb shell input` help on the TV for `--duration` (Android 13+).
- If `--duration` gives no repeat events, try `sendevent` to the remote's device (`adb shell getevent -pl`). Else add a temporary debug hook that sends repeat KeyEvents in the app; remove it before the commit.
- Temporary log for the proof only: `App.log("hold code=… rep=… step=… target=…")` at each applied step. Remove it before the commit.
- Test videos change real watch state (`.claude/memory.md`): stay below 90 %, read the view state first and reset it after the test.
- A converted stream needs a quality other than Direct Play. Use the one-time quality choice on the detail page, so the saved quality setting stays (`.claude/mistakes.md`).
- `gradle -p android test` failed with `gradle: command not found` in the last task; run it as written, then run `android/gradlew.bat -p android test`.
- Project memory asks for a version bump, `npm run build:all`, push and release after each task. A worker does not push; name this in Follow-ups.

## Steps
1. Add the temporary log line. Build, install, and record today's hold on the TV: repeat rate and step.
2. In `PlayerScreen.kt`, add the hold state and the time-based growing step in the root key handler and in `SeekBar`.
3. Add the hold bar for hidden controls, with the 2 s hide.
4. Build, install, and run the short press and long hold tests from Acceptance, on Direct Play and on HLS, right and left.
5. Run the focused slider test and take the two screenshots.
6. Reset the watch state of the test items.
7. Remove the temporary log line and any test hook. Run the chosen check, `gradlew.bat -p android test` and `assembleDebug` again.
8. Commit only `PlayerScreen.kt` with the ticket id in the message. Write the report.

## Decisions
1. How fast should a held button get?
   - Default: The step doubles every 2 seconds of holding, up to 8 times the normal step.
   Recommended: a 2-hour film takes about 10 seconds of holding, and the start stays easy to control.
   - Other: The step doubles every 2 seconds, up to 4 times the normal step.
   Not recommended: long films still need a long hold.
2. With the controls hidden, what do you see while you hold?
   - Default: A thin bar with the time at the bottom; it goes away 2 seconds after you let go.
   Recommended: you see where you are, and the remote keeps skipping.
   - Other: Nothing extra; you see only the picture jump.
   Not recommended: on converted videos the picture changes only after you let go.
3. Should holding also speed up when the time bar of the controls has the focus?
   - Default: Yes, same rule, starting from its 10-second step.
   Recommended: right and left then work the same way everywhere in the player.
   - Other: No, the time bar keeps its fixed 10-second step.
   Not recommended: the same button then acts differently in two places.

## Do not change
- The skip lengths in the settings and their defaults; a short press uses them as today.
- `Playback.kt` (seek, reload and wait logic), `Plex.kt`, `Store.kt`, `SettingsScreen.kt`.
- The media fast-forward and rewind keys.
- `renderer/`, `webos/` in this run; they are Part 1.
- The version in `package.json`; no build:all, push or release.

## Size
1 file (`PlayerScreen.kt`), about 50 lines.

## Work run
model: opus
effort: high
The code is small, but the hold must be sent to the TV in a way that makes real key repeats, and the proof needs careful timing.

## Parts
1. Holding right or left skips faster on Windows and LG webOS
   - Level: medium
   - Type: feature
   - Goal: In the Windows and LG webOS player, holding the right or left arrow skips with a step that grows with the hold time, as on Android TV.
   - Why: Project rule: every feature goes to all platforms (Windows desktop, Android TV, LG webOS).
   - Done when: A short arrow press skips the step from the settings. A 6 s hold skips clearly faster at its end than at its start. On a converted video the stream restarts once after the release, not during the hold. Releasing plays from the slider spot.
   - Do not change: The skip lengths in the settings. The Android files. The FF/RW media keys.
   - Context: Use the same speed rule and the same hold bar as the Android plan of ticket holding-the-right-or-left-button-skips and its user decisions. Both platforms use `renderer/js/player.js` (`onKey`, `seekBy`, `seekTo`, `updateUi`); `webos/src/tvnav.js` handles the arrows only when the controls show. Web HLS `seekTo` restarts the stream at each call, so a hold must keep a target and seek once after the release (keyup, or a short wait without repeats). `updateUi` must show the target during a hold. Test Windows with Electron and CDP `Input.dispatchKeyEvent` (`autoRepeat: true`); test the webOS build over `http://127.0.0.1` as `.claude/memory.md` says.

## User decisions

The user took these decisions in Dispatch on 2026-11-24 20:35. Each replaces the Default, HOLD and Other options of the decision with the same number.

1. How fast should a held button get?: The step doubles every 2 seconds of holding, up to 8 times the normal step
2. With the controls hidden, what do you see while you hold?: A thin bar with the time at the bottom; it goes away 2 seconds after you let go
3. Should holding also speed up when the time bar of the controls has the focus?: Yes, same rule, starting from its 10-second step

## Checks chosen

The user chose these checks in Dispatch on 2026-11-24 19:35 UTC. The work run runs each checked one with the command as written here, and names that exact command in Verification.

- [x] android/gradle tests — `gradle -p android test`
