state: done
needs: nothing
files: renderer/js/player.js, renderer/styles.css
plan: .dispatch/plans/holding-right-or-left-skips-faster-on.md

## What changed
- Windows and LG webOS player: a short press of the right or left arrow skips the step from the settings, as before.
- A held arrow skips again every 0.2 s. The step grows with the hold time: ×1 for the first 2 s, ×2 to 4 s, ×4 to 6 s, ×8 after 6 s. This is the same rule as on Android TV.
- On a converted video, the hold only moves a target. The stream restarts one time, after the release (key up, or 1 s without a key).
- Windows: the normal controls show during a hold. The time text and the slider show the hold target.
- webOS with hidden controls: a slim bar with the time shows during a hold. It goes away 2 s after the last step. It cannot take the focus.
- Commit `157ae63` on `main`. Nothing is pushed.

## Why
- Before the change, each held arrow event called `seekBy` with the same step. On a converted video, each call restarted the stream (`seekTo` → `destroyStream` + `startHls`).
- Measured before the change, 6 s hold to the right on a converted video: 121 stream restarts during the hold. To the left: 133. The step stayed the same (last second 690 s against 360 s in the first second, only from more key repeats).

## Files
- `renderer/js/player.js`: new `holdSkip` and `endHold` next to `seekBy`; `onKey` sends the arrows to `holdSkip`; a `keyup` listener; `updateUi` shows `holdTarget` when set; `stopInternal` clears the hold (`play` calls `stopInternal` first, so the reset is in one place); `build` adds `div.hold-bar`.
- `renderer/styles.css`: the `.hold-bar`, `.hold-time`, `.hold-track` and `.hold-fill` rules.

## Verification
- `node --check renderer/js/player.js; echo "exit=$?"` printed `exit=0`.
- `node webos/build.js --no-package` printed `Built D:\dev_projects\buffer-zone\webos\build\app`, exit 0. The built `player.js` and `styles.css` hold the new code.
- Test movie: "*Corpus Callosum" (1 h 33 min, MP4 H.264/AAC), not watched before. Test script: `node "$CLAUDE_JOB_DIR/tmp/hold-check.js" <port> <direct|hls> <right|left> <holdMs>`. It sends the keys over CDP (`rawKeyDown`, then `autoRepeat: true` every 33 ms, then `keyUp`), reads the spot from `app.player`, and counts `start.m3u8` requests.
- Windows, dev app on a test profile (`npx electron . --user-data-dir=... --remote-debugging-port=9333`), after the change:
  - Short press, right and left, Direct Play and converted: all 4 `short: OK`. Converted left: 1 restart after the release (`one restart: OK`); converted right stayed in the buffer, so no restart.
  - 6 s hold, Direct Play: right `faster: OK {"first":120.5,"last":480}`, left `{"first":39.6,"last":160}`; both `release: OK`.
  - 6 s hold, converted: right `faster: OK {"first":120,"last":480}`, left `{"first":40,"last":160}`; both `release: OK`; both `restarts during hold 0 after release 1`, `one restart: OK`.
  - The first converted right run took a screenshot during the hold. That paused the keys, and the run gave `faster: FAIL {"first":120,"last":360}` (limit 3 × 120). The run again without the screenshot gave `faster: OK` (above). The screenshot showed the controls with `31:04 / 1:32:44` and the slider at about 33 %; the video itself was still at 10:10.
- webOS build, served over `http://127.0.0.1:8765` in a test Electron window (CORS header added by the test window, `bz.token` and `bz.settings` in its localStorage, volume boost 100 % so Direct Play is possible):
  - The first round showed no movement: the test window had no keyboard focus, so CDP keys did not arrive. A key sent from inside the page worked. After `win.focus()` in the test window, keys arrived. That round also showed a bug in my test: "faster" passed for left with no movement. I fixed the check (`first > 0`).
  - Second round: short press right/left, Direct Play and converted: all `short: OK`; converted: `one restart: OK` (1 restart after the release each).
  - 6 s hold: Direct Play right `{"first":120.6,"last":600}`, left `{"first":39.6,"last":159.9}`; converted right `{"first":120,"last":480}`, left `{"first":40,"last":160}`. All `faster: OK` and `release: OK`; converted both `restarts during hold 0 after release 1`.
  - Screenshot 5 s into a converted hold, controls hidden: the slim bar with `31:04 / 1:32:44` and the fill shows; the full controls do not (`ui: false, bar: true`). Screenshot 3 s after the release: no bar (`bar: false`), the stream loads at the new spot.
  - FF key (417) and RW key (412), one press each: `ffrw: OK` with +30 s and −10 s, as before.
- Watch state of the test movie before: progress 0, not watched. After the tests: progress 3008 s. `app.plex.unscrobble('2635497')` reset it; a new read gave progress 0, not watched, no last-viewed time.
- Your `settings.json` has the same SHA-256 as before the test (`0de3202d…`). I deleted the test profiles, the token copies and the settings copy.
- `git diff --stat` before the commit showed only `renderer/js/player.js` and `renderer/styles.css` outside `.dispatch/`; the diff has no log line or test hook.
- No check was chosen in Dispatch, so I ran none.

## Follow-ups
- Release routine not done: version bump, `npm run build:all`, push and GitHub release. The plan keeps `package.json` unchanged, and a worker does not push.
- This Electron version plays HLS itself. So the webOS build used its "TV player" path in the test, not hls.js as the plan said. That path is closer to the TV, but it is still not LG's player.
- Short press on a converted video: the seek now waits for the key up, so it starts about 0.1 s later than before.

## Not tried
- A real LG TV and its remote. Some remotes may send a key up between the repeats. Then a hold would skip like single presses, without the speed-up.
- LG's own video player on the TV (the test used the desktop Chromium player).
- A held arrow while the volume slider or another control has the focus on Windows.
- A hold that reaches the start or the end of the video, and a hold across an intro or credits marker.
- An episode with the next-episode card on screen during a hold.
