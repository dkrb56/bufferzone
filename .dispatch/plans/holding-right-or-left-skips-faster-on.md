# Plan: holding-right-or-left-skips-faster-on

## Summary
On Windows and LG webOS, holding right or left in the player skips in bigger steps the longer it is held; a short press stays the same.
2 files change (renderer/js/player.js, renderer/styles.css); a converted stream loads once, after the release.
0 decisions, no HOLD: the user decisions of the Android ticket apply.

## Goal
In the Windows and LG webOS player, a short press of the right or left arrow skips the step from the settings, as today. Holding the arrow skips again and again, and the step grows with the time held, with the same rule as Android TV: one step every 0.2 s, ×1 for the first 2 s, ×2 to 4 s, ×4 to 6 s, ×8 after 6 s. On a converted video the stream loads once, after the release. The slider (Windows) or a slim time bar (webOS, hidden controls) shows the spot during the hold. After the release the video plays from that spot.

## TL;DR
- Today a held arrow on Windows and LG TV repeats the same skip, and a converted video reloads at every skip.
- After the change, holding the arrow skips faster and faster, up to 8 times the normal step, as on Android TV.
- On the LG TV a thin bar with the time shows where you are. On Windows the normal time bar shows it.
- A converted video loads once, when you let go. A short press works as before.

## Acceptance
- `node --check renderer/js/player.js; echo "exit=$?"` → `exit=0`.
- `node webos/build.js --no-package` → ends with `Built …webos\build\app`, exit 0.
- Before the change (Windows, Direct Play and converted): the test script `node "$CLAUDE_JOB_DIR/tmp/hold-check.js" 9333 <direct|hls> <right|left>` (see Notes) prints the step pattern of today and `one restart: FAIL` on the converted video; record the lines.
- Windows after the change, short press: one ArrowRight keyDown + keyUp → the script prints `short: OK` (position 3 s later = old position + skipForward + playback time, ± 2 s). Same with ArrowLeft and skipBack. On a converted video also `one restart: OK` (exactly 1 new `start.m3u8` request).
- Windows after the change, 6 s hold, right and left, Direct Play and converted: the script prints `faster: OK` (seconds moved in the last second of the hold ≥ 3 × those in the first second), `release: OK` (position 5 s after the release between target − 1 s and target + 6 s) and, converted only, `one restart: OK` (0 `start.m3u8` requests during the hold, 1 after it).
- webOS build after the change (served over `http://127.0.0.1`, see Notes), controls hidden: the same 4 tests print `short: OK`, `faster: OK`, `release: OK` and, converted, `one restart: OK`.
- webOS screenshot (CDP `Page.captureScreenshot`) 5 s into a hold with hidden controls → the slim bar and the time show, the full controls do not. A screenshot 3 s after the release → no bar.
- Windows screenshot 5 s into a hold → the normal controls show, and the time text shows the hold target, not the old position.
- FF/RW keys on the webOS build (keyCode 417 and 412, one press each) → one step of skipForward or skipBack, as before.
- `git diff --stat` before the commit → only `renderer/js/player.js` and `renderer/styles.css`; no temporary log line or test hook.

## Checks
- [ ] android/gradle tests — this task changes no Android file.

## Files to change
- `renderer/js/player.js`, `onKey` (anchor: `arrowleft: () => this.seekBy(-this.skipBack), arrowright: () => this.seekBy(this.skipForward),`). Send ArrowLeft and ArrowRight to a new hold method instead of `seekBy`. Reason: the hold rule needs the key event (key, time, repeat), and `seekBy` must stay as it is for the buttons and the FF/RW keys.
- Same file, new hold method next to `seekBy` (anchor: `seekBy(sec) { this.seekTo(this.time() + sec); }`). A new press (other key, no keyup seen yet is false, or more than 1 s since the last keydown) takes one normal step from the pending target or else `time()`. A repeat applies one step at most every 200 ms; the factor comes from the time since the first keydown (×1 < 2 s, ×2 < 4 s, ×4 < 6 s, else ×8). The target is clamped to 0 … duration − 1. Direct Play: `seekTo(target)` at each step. Converted (`mode === 'hls'`): only store the target; seek on release. Reason: the brief wants the Android speed rule and one stream restart after the release.
- Same file, release handling: a `keyup` listener for ArrowLeft/ArrowRight next to `document.addEventListener('keydown', (e) => this.onKey(e));`, plus a fallback timer of 1 s after the last arrow keydown. Both end the hold; with a pending target they call `seekTo(target)` once and clear the target. Reason: a missed keyup must not leave a hold or a target behind.
- Same file, `updateUi` (anchor: `const t = this.time();` in `updateUi`). Use the pending target when one is set, so the time text and the slider show the hold spot. Reason: in converted mode the video stays at the old spot until the release.
- Same file, `stopInternal` and `play`: clear the hold state, the pending target and both timers. Reason: a new video or an exit must not seek to an old target.
- Same file, `build`: a new non-focusable element `div.hold-bar` (time text + thin fill) appended to `this.root`. Shown only when `sofa.tv` and the controls are hidden, at each repeat step of a hold (not at a first press); hidden 2 s after the last step. Reason: Android decision 2; on webOS the controls stay hidden during a seek.
- `renderer/styles.css`, after the `.seek-…` rules (anchor: `.seek:hover .seek-hover { opacity: 1; }`). Rules for `.hold-bar` and its `.on` state: bottom of the player, full width, dark gradient, time text, 4 px track with the accent fill; hidden by default; `pointer-events: none`. Reason: the shared CSS goes into the webOS build too.

## Files read
- `.dispatch/briefs/holding-right-or-left-skips-faster-on.md` — Windows and webOS get the Android hold rule; a converted video restarts once after the release.
- `.dispatch/plans/holding-the-right-or-left-button-skips.md` — user decisions: ×1/×2/×4/×8 every 2 s; slim bar with hidden controls, gone 2 s after the release; focused slider same rule.
- `.dispatch/holding-the-right-or-left-button-skips.md` — Android report: steps every 0.2 s by event time; the TV repeated every 0.05 s after 0.4 s.
- `android/.../PlayerScreen.kt` (commit 787c93b) — `HoldSkip`: a new press or other key takes the normal step; `lastStep` drives the bar only for repeats.
- `renderer/js/player.js:612` — `seekBy` = `seekTo(time() + sec)`; also used by the ← → buttons and by `tvnav.js` FF/RW.
- `renderer/js/player.js:617-631` — `seekTo`: Direct Play sets `currentTime`; HLS outside the buffer destroys the stream and starts a new transcode at each call.
- `renderer/js/player.js:605` — `time()` = `video.currentTime`, or the HLS `offset` before the stream starts.
- `renderer/js/player.js:930-954` — `updateUi` draws `time()` into `timeEl`, `seekFill` and `seekThumb`; `onTick` calls it on each `timeupdate`.
- `renderer/js/player.js:964-996` — `onKey`: on a TV with shown controls the arrows only `poke()`; else arrows call `seekBy`; on a TV the arrows do not show the controls, on Windows `poke()` shows them.
- `renderer/js/player.js:153` — the keydown listener is on `document`; no keyup listener exists.
- `renderer/js/player.js:956-962` — `poke()` shows the controls (`show-ui`) and hides them 3 s later while playing.
- `webos/src/tvnav.js:139-140` — FF/RW call `p.seekBy`; they must not change.
- `webos/src/tvnav.js:155-156` — the arrow handler is on `window` (bubble) and returns when `defaultPrevented`; the player handler on `document` runs first.
- `renderer/styles.css:415-448` — `.p-controls` fade with `.vp.show-ui`; the `.seek` rules; the seek bar is a `div` and cannot take the focus.
- `webos/src/shim.js:155-157` — `sofa.tv = true`, `sofa.nativeHls = true`; `http` falls back to the TV service only when `PalmServiceBridge` exists.
- `webos/build.js:110-160` — copies `renderer/` and `styles.css` into `webos/build/app`, lowers JS to Chromium 68, replaces only `inset: 0;` in CSS; `--no-package` skips the ipk.
- `.claude/memory.md:12-13` — test the webOS build over `http://127.0.0.1`; every feature goes to all platforms.

## Notes for the work run
- Android decision 3 (focused slider) has no web counterpart: the web seek bar is not focusable, and on webOS the arrows move the focus when the controls show. Keep that.
- Do not change `seekBy` or `seekTo`: the ← → buttons, FF/RW and the marker skips use them.
- Count time with `e.timeStamp` (ms), not with repeat events: the repeat rate differs per keyboard and remote.
- Detect a repeat by "same key, no keyup since the last keydown, last keydown < 1 s ago". Do not rely on `e.repeat` alone; the webOS remote may not set it.
- Keep the pending target in its own field. Do not change `time()`: `report`, `onTick` markers and the restarts use the real position.
- Converted: even the first press waits for the keyup; otherwise a hold gives a restart at its start and one after it. A short press then seeks about 0.1 s later.
- `poke()` stays as today: Windows shows the controls at each arrow press, webOS does not. The hold bar shows only on `sofa.tv` without `show-ui`.
- Windows dev app on a test profile: `npx electron . --user-data-dir="$CLAUDE_JOB_DIR/tmp/bz-profile" --remote-debugging-port=9333`, with copies of the settings, token and key file from `$APPDATA/Buffer Zone` (as in the report of continue-watched).
- Hold over CDP: `Input.dispatchKeyEvent` `rawKeyDown` with `key: 'ArrowRight'`, `code`, `windowsVirtualKeyCode: 39`; wait 500 ms; then the same with `autoRepeat: true` every 33 ms; then `keyUp`.
- Count restarts with CDP `Network.requestWillBeSent` on URLs with `/transcode/universal/start.m3u8`; hls.js loads them in the renderer. Read the shown spot from `app.player` via `Runtime.evaluate`.
- Play a converted video with `app.player.play(item, { quality: 'original' })`: `qualityOverride` does not save the quality setting (`.claude/mistakes.md`).
- webOS build in a browser: serve `webos/build/app` from a small static server in `$CLAUDE_JOB_DIR/tmp`; there is no `PalmServiceBridge`, so a test Electron script must add `Access-Control-Allow-Origin: *` to the Plex responses (`session.webRequest.onHeadersReceived`). Put the token and settings into its localStorage (`bz.token`, `bz.settings`).
- In a desktop browser the webOS build plays HLS with hls.js, not with the TV's own player (`canPlayType` is empty). The real TV player stays untested; name it under Not tried.
- Test videos change real watch state: stay below 90 %, read the watch state first and restore it after the test (`.claude/memory.md`, `.claude/mistakes.md`).
- Project memory asks for a version bump, `npm run build:all`, push and release after each task. A worker does not push; name this in Follow-ups.

## Steps
1. Start the dev app on a test profile. Write the CDP test script in `$CLAUDE_JOB_DIR/tmp`. Record today's hold on Direct Play and converted.
2. In `player.js`, add the hold method, the keyup listener, the 1 s fallback, the pending target in `updateUi`, and the reset in `play` and `stopInternal`.
3. Add the `div.hold-bar` element and its show/hide logic; add the `.hold-bar` rules to `styles.css`.
4. Run `node --check`. Restart the dev app and run the Windows tests of Acceptance: short press, 6 s hold right and left, Direct Play and converted, and the screenshot.
5. Run `node webos/build.js --no-package`. Serve the build over `http://127.0.0.1` and run the same tests, the two hold bar screenshots and the FF/RW press.
6. Restore the watch state of the test items. Delete the test profile and the token copies.
7. Check `git diff --stat` and that no temporary code remains.
8. Commit only `renderer/js/player.js` and `renderer/styles.css` with the ticket id in the message. Write the report.

## Decisions
None.

## Do not change
- The skip lengths in the settings and their defaults; a short press uses them as today.
- `seekBy`, `seekTo` and the HLS restart logic in `player.js`.
- The FF/RW media keys and the rest of `webos/src/tvnav.js`.
- All files under `android/`.
- The version in `package.json`; no `build:all`, push or release.

## Size
2 files (`renderer/js/player.js` about 50 lines, `renderer/styles.css` about 5 lines).

## Work run
model: opus
effort: high
The code is small, but the tests need a CDP script that holds keys with real timing, and the webOS build must run in a browser.

## Checks chosen

The user chose these checks in Dispatch on 2026-11-24 19:55 UTC. The work run runs each checked one with the command as written here, and names that exact command in Verification.

- [ ] android/gradle tests
