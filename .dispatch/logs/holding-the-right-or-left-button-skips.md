# Holding the right or left button skips faster the longer it is held (holding-the-right-or-left-button-skips) — 2026-11-24

## Plan approved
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

## Stages

### STAGE: PLAN
### EVIDENCE: PLAN 2026-11-24T19:30:01.045Z
COMMAND: ls; ls .claude .dispatch; cat .dispatch/checks.txt; cat .dispatch/holding-the-right-or-left-button-skips.models; cat .claude/memory.md 2>/dev/null | head -50
EXIT: 0
OUTPUT:
    when-i-add-show-to-wathclist-there.session
    when-i-add-show-to-wathclist-there.state
    work-flags.txt
    worker-settings.json
    worker.ps1
    android/gradle tests | gradle -p android test
    plan opus high
    # Project memory
    
    - Plex HLS with `copyts=1` and `offset>0`: the playlist covers the whole file from 0, and segments before the offset are 188-byte PAT-only stubs. hls.js must start at `startPosition = offset`, and med…
    - Testing via CDP: do not mute the test video. Chromium pauses muted media when the window is not visible, which looks like a playback stall.
    - Plex Discover watchlist: `X-Plex-Container-Size` above 100 gives status 400, so page by 100. The list has no `watchlistedAt`; get it from `/library/metadata/{ratingKey}/userState`. Match items to th…
    - Moving a `<video>` element to a new parent pauses it. Multi-view redraws must call `play()` again on tiles that were playing.
    - Multi-view tiles use volume 0, not `muted`, for the same Chromium reason as above.
    - Plex ends an idle HLS transcode session after about 3 minutes (measured: 404 after 210 s idle, 200 with a ping every 30 s). A paused player must keep sending the timeline and `/video/:/transcode/uni…
    - Embedded text subtitles on this server: with `protocol=hls&subtitles=auto` the decision says `location=segments-subs`, the HLS master has no subtitle playlist, and `/video/:/transcode/universal/subt…
    - Web Audio boost needs `video.crossOrigin = 'anonymous'`, or direct-play media is tainted and the graph outputs silence. Tested: HLS and direct play both give sound through the gain node.
    - Test streams change real watch state: the "stopped" timeline from `exit()` can arrive after a `scrobble`, and every scrobble adds to `viewCount`. Reset with a `stopped` timeline at time 0, then scro…
    - The friend's Plex server answers a browser GET with `Access-Control-Allow-Origin: https://app.plex.tv` for any other origin (also `null`), so a packaged TV web app cannot call it with fetch. plex.tv…
    - User rule (2026-10-25): every update and feature goes to all supported platforms (Windows desktop, Android TV, LG webOS). After each task: bump the patch version in the root `package.json` (Android …

### EVIDENCE: PLAN 2026-11-24T19:30:05.048Z
COMMAND: sed -n 50,200p .claude/memory.md; echo ----; cat .claude/mistakes.md | head -80; echo ----; ls .claude; cat .claude/project-rules.md .claude/agents-override.md 2>/dev/null | head -60; ls renderer android webos scripts; cat package.json | head -40
EXIT: 0
OUTPUT:
          },
          {
            "from": "THIRD_PARTY_NOTICES.txt",
            "to": "THIRD_PARTY_NOTICES.txt"
          }
        ],
        "files": [
          "main.js",
          "preload.js",
          "renderer/**/*",
          "build/icon.png"
        ],
        "directories": {
          "output": "dist"
        },
        "win": {
          "target": [
            "nsis",
            "portable"
          ],

### EVIDENCE: PLAN 2026-11-24T19:30:07.435Z
COMMAND: cat .claude/triage.md | head -40; echo ----; cat .dispatch/plans/slider-jumps-back-and-forth-after.md; echo ----; cat .dispatch/slider-jumps-back-and-forth-after.md
EXIT: 0
OUTPUT:
    ## Deviations from the plan
    - `stopInternal` also raises the load number. This stops a load that is still in progress when the user leaves the player or starts another title. Without it, that load could start the old video after…
    - In `load`, the pending target is cleared only when no new far press is waiting. Otherwise the slider could jump back for a moment between two bursts.
    
    ## Follow-ups
    - The check command `gradle -p android test` in `.dispatch/checks.txt` fails here because `gradle` is not on PATH. `android/gradlew.bat -p android test` works.
    - The TV app settings now have one new key: `lastLibrary.show = "3"`. I opened the TV Shows library by mistake while I looked for the Movies library. The other settings are the same as the backup copy…
    - The server still has "last viewed today" for "Creepies". The app buttons cannot reset that.
    - Windows and LG webOS keep the old behaviour (decision 2). A new ticket can check them.
    - Project memory asks for a version bump, `npm run build:all`, push and release. A worker does not push, so these steps stay for the user.
    - In the first session, my app install closed the app on the TV. The second home screen showed Slow Horses "watched today 20:16", so somebody watched it on another device. I cannot tell if somebody al…
    
    ## Not tried
    - Nobody tested a paused video during fast far skips.
    - Nobody tested far skips backward (left button) or a mix of left and right presses.
    - Nobody tested the remote's fast-forward key or the focused slider (10 s steps).
    - Nobody tested a slow network or a server that does not answer during a far skip.
    - Nobody tested Direct Play skips again. That code did not change.
    - Nobody tested a change of audio, subtitles or quality while a far skip waits or loads.
    - Nobody tested Multi-view tiles.

### EVIDENCE: PLAN 2026-11-24T19:30:10.337Z
COMMAND: ls android/app/src/main/java/com/dkrb56/bufferzone/ android/app/src/test -R 2>/dev/null | head -40; ls renderer/js webos/src; cat webos/build.js | head -60
EXIT: 0
OUTPUT:
      css = css.replace(/\/\*[\s\S]*?\*\//g, '');
      while (i < css.length) {
        const open = css.indexOf('{', i);
        if (open < 0) break;
        const sel = css.slice(i, open).trim();
        let depth = 1, j = open + 1;
        while (j < css.length && depth) { if (css[j] === '{') depth++; else if (css[j] === '}') depth--; j++; }
        if (!sel.startsWith('@')) out.push({ sel, body: css.slice(open + 1, j - 1) });
        i = j;
      }
      return out;
    }
    function decls(body) {
      const out = {};
      for (const d of body.split(';')) {
        const k = d.indexOf(':');
        if (k > 0) out[d.slice(0, k).trim()] = d.slice(k + 1).trim();
      }
      return out;
    }

### EVIDENCE: PLAN 2026-11-24T19:31:16.684Z
COMMAND: (which adb || ls "$LOCALAPPDATA/Android/Sdk/platform-tools/adb.exe") 2>&1; ADB=$(which adb 2>/dev/null || echo "$LOCALAPPDATA/Android/Sdk/platform-tools/adb.exe"); timeout 15 "$ADB" connect 192.168.50.60:5555; timeout 10 "$ADB" -s 192.168.50.60:5555 shell getprop ro.build.version.sdk; timeout 10 "$ADB" -s 192.168.50.60:5555 shell input 2>&1 | grep -i keyevent -A3
EXIT: unknown
OUTPUT:
    Permission to use Bash has been denied because Claude Code is running in don't ask mode. IMPORTANT: You *may* attempt to accomplish this action using other tools that might naturally be used to accomp…

### 1. PLAN — ok
On Android TV, holding right or left in the player skips in bigger steps the longer it is held; a short press stays the same.
Files: .dispatch/plans/holding-the-right-or-left-button-skips.md
Blockers: How fast should a held button get?; With the controls hidden, what do you see while you hold?; Should holding also speed up when the time bar of the controls has the focus?

### STAGE: WORK

### 2. WORK — nothing-to-do
No report yet.
Files: none
Blockers: none

## What changed
none

## Why
none

## Files
none

## Verification
none

## Follow-ups
none

### Token usage
| Model | Input | Cache write | Cache read | Output | Total |
|---|---|---|---|---|---|
| claude-opus-5-5 | 32 | 63894 | 623770 | 17191 | 704887 |
