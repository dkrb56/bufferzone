state: done
needs: nothing
files: android/app/src/main/java/com/dkrb56/bufferzone/Playback.kt
plan: .dispatch/plans/slider-jumps-back-and-forth-after.md

## What changed
- On Android TV, fast far skips on a converted stream now end at the last skip target. The slider does not jump back.
- The app waits 0.5 s after the last far press and then starts one new stream (decision 1).
- When a newer load starts, an older load stops and closes its own server session. Only the newest load plays.
- A skip inside the loaded part still seeks in the player. It does not start a new stream.
- Commit `8d1008a` on `main`. It is not pushed.

## Why
- Before the fix, each far press started its own reload. The reloads finished in random order, and the slowest one won.
- Proof from the log before the fix: targets 90 … 270 s, loads finished at 120, 240, 270, then 180. Playback continued at 180 s. 10 s after the last press, the position was 189.3 s, but the target was 270.1 s.
- While a reload was loading, the timer also put the old position back on the slider.

## Files
- `android/app/src/main/java/com/dkrb56/bufferzone/Playback.kt`: added the pending seek target, the 0.5 s wait job and the load generation counter in `seekTo`, `startTimer`, `reload`, `load`, `play` and `stopInternal`.

## Verification
- Test title: "Creepies" (2004, 1 h 32 min). It was never started before the test. I used "Original quality" on its detail page. That choice is only for that one start, so the saved quality setting did not change.
- A script in the job folder (`check.py`) read the temporary log lines (`seek TMP …`, `seekpos TMP …`) from `adb logcat`.
- Before the fix, 8 fast presses: `no jump back: FAIL (2)` (270.1 → 120.1 and 270.1 → 180.1), `end at last target: FAIL` (189.3 s, target 270.1 s).
- After the fix, run 1 (8 presses, 287 → 497 s): `no jump back: OK`, `end at last target: OK` (504.7 s after 10 s).
- After the fix, run 2 (10 presses, 548 → 818 s): both `OK` (826.2 s after 10.4 s).
- After the fix, run 3: 110 presses to 4137 s (3/4 of the movie): both `OK`. Then 8 more presses to 4390 s: both `OK` (4399.3 s after 10.4 s).
- The log showed one target for each burst and one load per burst, not one load per press.
- One press inside the buffer: `seek TMP path=buffer t=4451.97`, and no log line had a pending target. I did not log the network calls, so the "no decision call" part rests on this code path.
- Screenshot with the controls shown, 6 s after the last target 4645 s (1:17:25): the time text was 1:17:31 / 1:32:00, and the stream was "Converted".
- I removed the temporary log lines (`grep -c TMP` = 0). `git diff --stat` showed only `Playback.kt`.
- Chosen check `gradle -p android test`: exit 127, `gradle: command not found`. Gradle is not on PATH on this machine.
- `android/gradlew.bat -p android test`: `BUILD SUCCESSFUL`, exit 0.
- `./gradlew.bat assembleDebug` in `android/`: `BUILD SUCCESSFUL`, exit 0. I installed this clean build on the TV and opened the app home screen.
- Watch state: the test stayed below 90 %, so the app sent no "watched" mark. After the test, I pressed the app's watched button two times. The app showed "Marked unwatched", and the page showed "Play" with no resume point.

## Deviations from the plan
- `stopInternal` also raises the load number. This stops a load that is still in progress when the user leaves the player or starts another title. Without it, that load could start the old video after the user exits.
- In `load`, the pending target is cleared only when no new far press is waiting. Otherwise the slider could jump back for a moment between two bursts.

## Follow-ups
- The check command `gradle -p android test` in `.dispatch/checks.txt` fails here because `gradle` is not on PATH. `android/gradlew.bat -p android test` works.
- The TV app settings now have one new key: `lastLibrary.show = "3"`. I opened the TV Shows library by mistake while I looked for the Movies library. The other settings are the same as the backup copy from before the test.
- The server still has "last viewed today" for "Creepies". The app buttons cannot reset that.
- Windows and LG webOS keep the old behaviour (decision 2). A new ticket can check them.
- Project memory asks for a version bump, `npm run build:all`, push and release. A worker does not push, so these steps stay for the user.
- In the first session, my app install closed the app on the TV. The second home screen showed Slow Horses "watched today 20:16", so somebody watched it on another device. I cannot tell if somebody also used the TV at 20:13.

## Not tried
- Nobody tested a paused video during fast far skips.
- Nobody tested far skips backward (left button) or a mix of left and right presses.
- Nobody tested the remote's fast-forward key or the focused slider (10 s steps).
- Nobody tested a slow network or a server that does not answer during a far skip.
- Nobody tested Direct Play skips again. That code did not change.
- Nobody tested a change of audio, subtitles or quality while a far skip waits or loads.
- Nobody tested Multi-view tiles.
