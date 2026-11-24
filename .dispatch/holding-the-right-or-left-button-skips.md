state: done
needs: nothing
files: android/app/src/main/java/com/dkrb56/bufferzone/PlayerScreen.kt
plan: .dispatch/plans/holding-the-right-or-left-button-skips.md

## What changed
- On Android TV, a short press of right or left still skips the step from the settings (30 s forward, 10 s back by default).
- When you hold the button, the player skips one step every 0.2 s. The step doubles every 2 s of holding: 1×, 2×, 4×, then 8× after 6 s (decision 1).
- With hidden controls, a slim bar with the time shows at the bottom while you hold. It goes away 2 s after the last skip (decision 2).
- The focused time bar of the controls uses the same rule, from its 10 s step (decision 3).
- When you let go, the video plays from the new spot. A converted stream loads once, after you let go.
- Commit `787c93b` on `main`. It is not pushed.

## Why
- The user wants to move through a long video faster without many presses.
- Measured before the change: a held button repeated after 0.4 s, then every 0.05 s, and each repeat skipped the same 30 s. The check script said `faster: FAIL` (390 s skipped in the first second, 600 s in the last second).

## Files
- `android/app/src/main/java/com/dkrb56/bufferzone/PlayerScreen.kt`: new `HoldSkip` class (time-based step from the key event times), new `HoldBar` composable, hold handling in the root key handler and in `SeekBar`.

## Verification
- Test title: "Creepies" (2004, 1 h 32 min), the test film of the last task. It had no resume point at the start.
- The TV rejects writes to its remote input device (`sendevent: Permission denied`). A virtual keyboard opened the TV's keyboard setup wizard. A virtual remote (HID consumer control, Menu Left/Right) through the TV's `hid` tool gave real held keys with system repeats. Scripts in the job folder made the holds and read temporary log lines from `adb logcat`.
- Short press, Direct Play: one right press gave one step of 30 s; position 3.4 s later was within 0.66 s of the expected value: OK. One left press gave one step of 10 s; within 1.16 s: OK.
- Left hold 7 s, Direct Play: steps 10 s ×9, 20 s ×10, 40 s ×10, 80 s ×5. First second 40 s, last second 400 s: `faster: OK`. `release: OK` (target 2546.4, position 2550.5 after 5 s).
- Second left hold 7 s, Direct Play: same steps, `faster: OK`, `release: OK` (1474.0 → 1478.2).
- Right hold 6 s, Direct Play: steps 30 s ×9, 60 s ×10, 120 s ×10. First second 120 s, last second 600 s: `faster: OK`. `release: OK` (3560.2 → 3564.2).
- Focused time bar, controls shown, left hold 6 s: steps 10 s ×9, 20 s ×10, 40 s ×10. `faster: OK`, `release: OK` (2893.2 → 2897.5). A screenshot showed the full controls with the focused time bar and no extra bar.
- Converted stream ("Original quality", chosen once on the detail page), left hold 7 s: `faster: OK`, `release: OK` (1838.3 → 1841.4), `one reload: OK` (0 during the hold, 1 after it, at 1838.3).
- Converted stream, right hold 6 s: `faster: OK`, `release: OK` (3925.0 → 3928.2), `one reload: OK`.
- Screenshot 6 s into a hold with hidden controls: the slim bar showed "38:13 / 1:32:00", no full controls. Screenshot 7 s later (about 3 s after release): no bar.
- `release` rule in my script: position 5 s after the last step between target − 1 s and target + 6 s.
- I removed all temporary log lines (`grep -c TMP` = 0 in every Kotlin file). `git diff --stat` showed only `PlayerScreen.kt`.
- Chosen check `gradle -p android test`: exit 127, `gradle: command not found`. Gradle is not on PATH on this machine.
- `android/gradlew.bat -p android test`: `BUILD SUCCESSFUL`, exit 0.
- `./gradlew.bat assembleDebug` in `android/`: `BUILD SUCCESSFUL`, exit 0. I installed this clean build on the TV and opened the app home screen.
- Watch state: all positions stayed below 72 %, so no "watched" mark was sent. After the tests I pressed the watched button two times. The app showed "Marked unwatched", and the page showed "Play" with no resume point.
- The saved settings on the TV have no `quality`, `skipBack` or `skipForward` key, so they are still the defaults.

## Deviations from the plan
- The holds ran 7 s for left and 6 s for right, not 6 s for all. A 7 s hold reaches the 8× step; a 7 s right hold would have passed 90 % of the film.
- The plan's TL;DR says that today a held button "repeats the same small skip". On this TV the old repeats came every 0.05 s, so a held button already moved about 10 minutes per second. With the new rule the start of a hold is slower (2.5 minutes per second for the first 2 s), and after 6 s it is faster (20 minutes per second). I kept the plan's 0.2 s rule.

## Follow-ups
- The check command `gradle -p android test` in `.dispatch/checks.txt` fails here because `gradle` is not on PATH. `android/gradlew.bat -p android test` works.
- Windows and LG webOS do not have this yet. Part 1 of the plan covers them.
- Project memory asks for a version bump, `npm run build:all`, push and release. A worker does not push, so these steps stay for the user.
- The server still has "last viewed today" for "Creepies". The app buttons cannot reset that.
- During the test, "Slow Horses S02E03" moved from "32 min left" to "26 min left" on the home screen. Somebody watched it on another device. The TV app was on my test the whole time.
- If the start of a hold feels too slow with the real remote, a shorter step time (for example 0.1 s) is a small change.

## Not tried
- Nobody held the real TV remote. All holds came from a virtual remote. A real remote can repeat at another rate; the step rule uses time, so the speed should stay the same.
- Nobody tested a paused video during a hold.
- Nobody tested a hold that reaches the start or the end of the film.
- Nobody tested a hold over an intro or credits marker, or into the next-episode card.
- Nobody tested the remote's fast-forward and rewind keys; they did not change.
- Nobody tested a slow network during a hold on a converted stream.
- Nobody tested an episode, only a film.
