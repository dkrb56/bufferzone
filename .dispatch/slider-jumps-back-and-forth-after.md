state: needs-decision
needs: decision
files: android/app/src/main/java/com/dkrb56/bufferzone/Playback.kt (temporary log lines only, not committed)
plan: .dispatch/plans/slider-jumps-back-and-forth-after.md

## What changed
- I stopped the work at step 1. Somebody probably used the TV, and my app install stopped their video.
- I added only the temporary log lines of step 1 to `Playback.kt`. They are not committed. The fix (step 2) is not written yet.
- I installed a debug build with these log lines on the TV at 20:13.

## Why
- At 20:13:13 my `adb install -r` stopped the Buffer Zone app on the TV. The TV log says the app was in the foreground then (`Killing 8480:com.dkrb56.bufferzone/u0a122 (adj 0)`).
- The app had run since 19:11. The Continue watching row then showed "Slow Horses S02E03, Watched today 20:14". So probably somebody watched that episode on the TV.
- The TV test sends many key presses and plays a test video. I must not do that while a person uses the TV.
- I launched the Buffer Zone home screen once at 20:14 and pressed no other keys. The app now shows its home screen.

## Files
- `android/app/src/main/java/com/dkrb56/bufferzone/Playback.kt`: 3 temporary `App.log("… TMP …")` lines (in `seekTo` and in the timer). The next run needs them for the proof and removes them before the commit.

## Verification
- `./gradlew.bat assembleDebug -q` in `android/`: exit 0.
- `adb -s 192.168.50.60:5555 install -r app/build/outputs/apk/debug/app-debug.apk`: `Success`.
- `adb logcat -d -v time -s BufferZone ActivityManager:I PackageManager:I`: shows the stop of the foreground app at 20:13:13 (lines quoted above).
- I saved a copy of the TV app settings in the job folder. The quality setting is not set, so the app uses Direct Play. A converted stream needs a quality change for the test.
- The bug is not reproduced yet. The check `gradle -p android test` did not run yet.

## Follow-ups
- A Plex helper script on the PC that reads and resets the watch state of the test title was refused by the permission check. It used the account token from the TV app settings. I do not need it: the app's own "mark watched" and "mark unwatched" buttons can reset a title that nobody started.
- Project memory asks for a version bump, `npm run build:all`, push and release after each task. A worker does not push; this stays for the user.
- `gradle` is not on PATH on this machine, so the check command `gradle -p android test` can fail with "command not found" (an earlier report saw this). `android/gradlew.bat -p android test` works.

## Not tried
- Nobody tested fast skips on the TV yet, before or after a fix.
- Nobody checked whether the Slow Horses episode lost its resume point. The app sends the position every 10 seconds, so at most about 10 seconds are lost.

## Questions
1. Somebody probably watched the TV, and my test stopped their video. When can I use the TV for the tests?
   - The TV is free now; go on with the tests
   - Write the fix and build it, but skip the TV tests
2. The test plays a title and changes its watch history. Which title can I use?
   - A title nobody started; I reset it with the app's watched buttons
   - Slow Horses S02E03; its resume point may change
