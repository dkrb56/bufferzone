# Holding right or left skips faster on Windows and LG webOS (holding-right-or-left-skips-faster-on) — 2026-11-24

## Plan approved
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

## Stages

### STAGE: PLAN
### EVIDENCE: PLAN 2026-11-24T19:52:20.119Z
COMMAND: cat .dispatch/holding-right-or-left-skips-faster-on.models .dispatch/checks.txt 2>/dev/null; ls .dispatch .dispatch/plans | head -80; git show --stat HEAD~1 | head -30
EXIT: 0
OUTPUT:
    when-i-add-show-to-wathclist-there.md
    when-i-add-show-to-wathclist-there.models
    when-i-add-show-to-wathclist-there.session
    when-i-add-show-to-wathclist-there.state
    work-flags.txt
    worker-settings.json
    worker.ps1
    
    .dispatch/plans:
    add-loading-indicator-when-search-is.md
    android-tv-install-updates-from-inside.md
    android-tv-start-waits-6-seconds-for-a.md
    commit 787c93b88285c1f89a579447e0f50c7c83faf5c5
    Author: dani <10598301+dkrb56@users.noreply.github.com>
    Date:   Tue Nov 24 20:51:36 2026 +0100
    
        Android TV: holding right/left skips faster the longer it is held; slim time bar while holding (holding-the-right-or-left-button-skips)
    
     .../java/com/dkrb56/bufferzone/PlayerScreen.kt     | 62 ++++++++++++++++++++--
     1 file changed, 57 insertions(+), 5 deletions(-)

### EVIDENCE: PLAN 2026-11-24T19:52:23.677Z
COMMAND: cat .dispatch/plans/holding-the-right-or-left-button-skips.md; echo ======; cat .dispatch/holding-the-right-or-left-button-skips.md; echo =====; git show HEAD~1 -- '*.kt'
EXIT: 0
OUTPUT:
     private fun SeekBar(pb: Playback, onInput: () -> Unit, onHide: () -> Unit) {
         val interaction = remember { MutableInteractionSource() }
         val focused by interaction.collectIsFocusedAsState()
    +    val hold = remember { HoldSkip() }
         val d = pb.duration.coerceAtLeast(1.0)
         Box(
             Modifier.fillMaxWidth().height(24.dp).focusable(interactionSource = interaction)
                 .onKeyEvent { ev ->
                     if (ev.type != KeyEventType.KeyDown) return@onKeyEvent false
                     when (ev.key.nativeKeyCode) {
    -                    AKey.KEYCODE_DPAD_LEFT -> { pb.seekBy(-10.0); onInput(); true }
    -                    AKey.KEYCODE_DPAD_RIGHT -> { pb.seekBy(10.0); onInput(); true }
    +                    AKey.KEYCODE_DPAD_LEFT, AKey.KEYCODE_DPAD_RIGHT -> {
    +                        val s = hold.step(ev.nativeKeyEvent, 10.0)
    +                        if (s > 0) pb.seekBy(if (ev.key.nativeKeyCode == AKey.KEYCODE_DPAD_RIGHT) s else -s)
    +                        onInput(); true
    +                    }
                         AKey.KEYCODE_DPAD_CENTER, AKey.KEYCODE_ENTER -> { pb.togglePlay(); true }
                         AKey.KEYCODE_DPAD_UP -> { onHide(); true }
                         else -> false

### EVIDENCE: PLAN 2026-11-24T19:52:25.997Z
COMMAND: wc -l renderer/js/player.js webos/src/tvnav.js; ls .claude webos webos/src renderer renderer/js; cat package.json | head -40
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

### EVIDENCE: PLAN 2026-11-24T19:52:32.145Z
COMMAND: sed -n 1,80p .dispatch/slider-jumps-back-and-forth-after.md; echo ====; cat .dispatch/checks.txt; echo; cat .dispatch/plan-flags.txt; echo; ls .dispatch/plans; cat webos/build.js | head -60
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

### EVIDENCE: PLAN 2026-11-24T19:52:37.156Z
COMMAND: grep -n "show-ui\|\.seek\b\|\.seek \|\.seek-\|\.seek{\|p-controls\|p-bottom\|\.vp\b\|\.vp " renderer/styles.css webos/src/webos.css | head -60; grep -n "seek\|tabindex\|tabIndex" webos/src/shim.js | head; grep -rn "class.*seek\|\.seek\b" webos/src/*.js | head; grep -n "keyup" -r renderer/js webos/src | head
EXIT: 0
OUTPUT:
    renderer/styles.css:408:.vp.show-ui .subs { bottom: max(var(--sub-bottom, 8%), 130px); }
    renderer/styles.css:409:.vp.tracks-open .subs { right: 500px; }
    renderer/styles.css:415:.p-controls { position: absolute; inset: 0; display: flex; flex-direction: column; justify-content: space-between; opacity: 0; transition: opacity .25s ease; pointer-events: no…
    renderer/styles.css:416:.vp.show-ui .p-controls { opacity: 1; }
    renderer/styles.css:417:.vp.show-ui .p-controls > * { pointer-events: auto; }
    renderer/styles.css:424:.p-bottom { height: 240px; display: flex; flex-direction: column; justify-content: flex-end; padding: 0 22px 14px; background: linear-gradient(transparent, rgba(0,0,0,.88)); }
    renderer/styles.css:438:.seek { position: relative; height: 18px; cursor: pointer; display: flex; align-items: center; }
    renderer/styles.css:439:.seek::before { content: ""; position: absolute; left: 0; right: 0; height: 4px; background: rgba(255,255,255,.2); border-radius: 2px; }
    renderer/styles.css:440:.seek:hover::before, .seek:hover .seek-fill, .seek:hover .seek-buf, .seek:hover .mk { height: 6px; }
    renderer/styles.css:441:.seek-buf, .seek-fill { position: absolute; left: 0; height: 4px; border-radius: 2px; }
    renderer/styles.css:442:.seek-buf { background: rgba(255,255,255,.32); }
    renderer/styles.css:443:.seek-fill { background: var(--accent); }
    renderer/styles.css:444:.seek-thumb { position: absolute; width: 14px; height: 14px; margin-left: -7px; border-radius: 50%; background: #fff; box-shadow: 0 1px 3px rgba(0,0,0,.5); pointer-events: none…
    renderer/styles.css:445:.seek-markers { position: absolute; left: 0; right: 0; height: 100%; pointer-events: none; }
    renderer/styles.css:447:.seek-hover { position: absolute; bottom: 22px; transform: translateX(-50%); background: rgba(0,0,0,.85); padding: 2px 7px; border-radius: 5px; font-size: 12px; font-variant-nu…
    renderer/styles.css:448:.seek:hover .seek-hover { opacity: 1; }
    renderer/styles.css:487:.vp .spinner { position: absolute; left: 50%; top: 50%; margin: -27px 0 0 -27px; display: none; z-index: 2; pointer-events: none; }
    renderer/styles.css:488:.vp .spinner.on { display: block; }
    renderer/styles.css:510:.tile .vp { position: absolute; inset: 0; cursor: pointer; }
    renderer/styles.css:511:.tile .p-controls, .tile .skip-btn, .tile .next-card, .tile .p-pop, .tile .p-stats { display: none !important; }

### EVIDENCE: PLAN 2026-11-24T19:53:06.167Z
COMMAND: grep -ln "127.0.0.1" .dispatch/*.md .dispatch/plans/*.md; grep -n "127.0.0.1\|remote-debugging\|CDP\|9222" .dispatch/*.md .dispatch/plans/*.md | head -20; grep -n "tv\b\|tv:\|nativeHls\|sofa = \|window.sofa" webos/src/shim.js | head -20; grep -n "remote-debugging\|commandLine" main.js | head
EXIT: 0
OUTPUT:
    .dispatch/plans/holding-the-right-or-left-button-skips.md
    .dispatch/continue-watched.md:29:- `npx electron . --user-data-dir="$CLAUDE_JOB_DIR/tmp/bz-profile" --remote-debugging-port=9333` started the dev app on a separate test profile (copies of your setting…
    .dispatch/plans/holding-the-right-or-left-button-skips.md:118:   - Context: Use the same speed rule and the same hold bar as the Android plan of ticket holding-the-right-or-left-button-skips and its u…
    1:// webOS replacement for the Electron preload bridge (window.sofa), plus polyfills for older TV browsers
    155:  window.sofa = {
    156:    tv: true,
    157:    nativeHls: true,

### EVIDENCE: PLAN 2026-11-24T19:53:08.503Z
COMMAND: sed -n 20,60p .dispatch/continue-watched.md; sed -n 1,40p webos/src/shim.js; sed -n 140,200p webos/src/shim.js; grep -n "user-data-dir\|userData\|setPath" main.js | head
EXIT: 0
OUTPUT:
        tv: true,
        nativeHls: true,
        version: '__BZ_VERSION__',   // set by build.js
        device: 'LG webOS',
        http,
        luna,
        getSettings: async () => read(),
        setSettings: async (patch) => { const s = Object.assign(read(), patch); write(s); return s; },
        getToken: async () => { try { return localStorage.getItem('bz.token'); } catch (e) { return null; } },
        setToken: async (t) => { try { if (t) localStorage.setItem('bz.token', t); else localStorage.removeItem('bz.token'); } catch (e) {} return true; },
        // A TV has no browser for these pages; tell the user where to go instead.
        openExternal: async (url) => {
          const short = String(url).replace(/^https:\/\/(app\.)?/, '').replace(/#.*$/, '');
          if (window.Sofa && Sofa.toast) Sofa.toast(`Open ${short} on a phone or computer.`, 6000);
        },
        fullscreen: async () => true,
        log: async (...args) => console.log('[bz]', ...args)
      };
    })();
    8:const userDir = app.getPath('userData');

### EVIDENCE: PLAN 2026-11-24T19:53:13.855Z
COMMAND: grep -n "ares\|ipk\|execFileSync" webos/build.js | head; grep -rn "ares-\|webos.*192.168\|LG TV" .claude/*.md webos/INSTALL.md .dispatch/plans/*.md 2>/dev/null | head; ls scripts; git log --oneline -40 | grep -i "webos\|lg" | head
EXIT: 0
OUTPUT:
    4://   dist/com.dkrb56.bufferzone_<version>_all.ipk
    8:const { execFileSync } = require('child_process');
    106:  execFileSync(require(path.join(ROOT, 'node_modules', 'electron')), [script], { stdio: 'inherit' });
    165:  execFileSync(process.execPath, [path.join(__dirname, 'node_modules', '@webos-tools', 'cli', 'bin', 'ares-package.js'), OUT, path.join(__dirname, 'service'), '-o', DIST], { stdio: 'inherit' });
    webos/INSTALL.md:1:# Buffer Zone for LG TVs (webOS) — how to install
    webos/INSTALL.md:4:- An LG TV with webOS 5 or newer (2020 models and later).
    webos/INSTALL.md:31:ares-setup-device --add tv --info "{'host':'192.168.1.50','port':'9922','username':'prisoner'}"
    webos/INSTALL.md:32:ares-novacom --device tv --getkey
    webos/INSTALL.md:33:ares-install --device tv com.dkrb56.bufferzone_0.1.0_all.ipk
    webos/INSTALL.md:69:| A video does not play directly and shows "Converted" | The TV cannot decode this file (for example, DTS audio is missing on many 2020–2021 LG TVs, or the subtitles are images). T…
    .dispatch/plans/add-loading-indicator-when-search-is.md:19:- `node build.js` in `webos/`: ends without an error, prints the `ares-package` output, and `dist/com.dkrb56.bufferzone_0.2.8_all.ipk` exists…
    .dispatch/plans/android-tv-start-waits-6-seconds-for-a.md:15:- The Windows and LG TV apps already go on at the first answer, so they do not change.
    .dispatch/plans/on-android-tv-app-keeps-playing-even-if.md:67:10. The desktop and LG TV apps are not changed: the ticket is about Android TV, and nobody saw the fault on LG TV. Write under Follow-ups …
    .dispatch/plans/on-android-tv-app-keeps-playing-even-if.md:79:8. Write the report `.dispatch/on-android-tv-app-keeps-playing-even-if.md` with Follow-ups: version bump and release, background ping (Not…
    build-all.js
    build-icons.js

### EVIDENCE: PLAN 2026-11-24T19:53:16.593Z
COMMAND: cat .gitignore; sed -n 95,170p webos/build.js; grep -n "keyCode\|e.key\b" renderer/js/*.js | head -20
EXIT: 0
OUTPUT:
    }
    
    main().catch((e) => { console.error(e); process.exit(1); });
    renderer/js/app.js:90:      if ((e.ctrlKey && e.key.toLowerCase() === 'f') || (e.key === '/' && !typing)) {
    renderer/js/app.js:93:      } else if (e.key === 'Backspace' && !typing) {
    renderer/js/multiview.js:17:        if (this.isOpen && e.key === 'Escape' && !this.app.palette.isOpen) { e.preventDefault(); this.close(); }
    renderer/js/player.js:967:      const k = e.key.toLowerCase();
    renderer/js/search.js:30:      // The key hints are buttons too. Mouse down does not take the focus, so typing and the arrow keys go on working.
    renderer/js/search.js:193:      if (e.key === 'Escape') { e.preventDefault(); this.close(); }
    renderer/js/search.js:194:      else if (e.key === 'ArrowDown') { e.preventDefault(); this.move(1); }
    renderer/js/search.js:195:      else if (e.key === 'ArrowUp') { e.preventDefault(); this.move(-1); }
    renderer/js/search.js:196:      else if (e.key === 'Enter') { e.preventDefault(); this.choose(this.active, e.ctrlKey); }
    renderer/js/settings.js:79:      // Step 5: one remote key press moves 5 (the full hue circle is 72 presses).
    renderer/js/ui.js:118:      input.addEventListener('keydown', (e) => { if (e.key === 'Enter') submit(); if (e.key === 'Escape') close(null); });
    renderer/js/ui.js:133:      input.addEventListener('keydown', (e) => { if (e.key === 'Enter') submit(); if (e.key === 'Escape') close(null); });
    renderer/js/ui.js:146:      const key = (e) => { if (e.key === 'Escape') close(false); if (e.key === 'Enter' && !bg.contains(e.target)) close(true); };
    renderer/js/views.js:159:      if (e.key === 'ArrowDown') { cur = Math.min(rowsEls.length - 1, cur + 1); mark(); rowsEls[cur].el.scrollIntoView({ block: 'nearest' }); e.preventDefault(); }
    renderer/js/views.js:160:      else if (e.key === 'ArrowUp') { cur = Math.max(0, cur - 1); mark(); rowsEls[cur].el.scrollIntoView({ block: 'nearest' }); e.preventDefault(); }
    renderer/js/views.js:161:      else if (e.key === ' ' || e.key === 'Enter') { e.preventDefault(); this.play(rowsEls[cur].item); }
    renderer/js/views.js:518:      const el = h('button.tab' + (active ? '.active' : ''), { onclick: () => toggle(key), title: key === 'all' ? 'Show all titles' : 'Click to add or remove this folder' },

### EVIDENCE: PLAN 2026-11-24T19:53:47.053Z
COMMAND: sed -n 40,140p webos/src/shim.js
EXIT: 0
OUTPUT:
    
      // One call to a TV service; resolves with its parsed answer (a failure has returnValue false).
      function luna(uri, params = {}, timeout = 5000) {
        return new Promise((resolve) => {
          if (typeof window.PalmServiceBridge === 'undefined') return resolve({ returnValue: false, errorText: 'no service bridge' });
          const bridge = new window.PalmServiceBridge();
          bridges.add(bridge);
          let done = false;
          const finish = (m) => { if (done) return; done = true; clearTimeout(timer); bridges.delete(bridge); resolve(m); };
          const timer = setTimeout(() => finish({ returnValue: false, errorText: 'service timeout' }), timeout);
          bridge.onservicecallback = (text) => {
            try { finish(JSON.parse(text)); } catch (e) { finish({ returnValue: false, errorText: 'bad service answer' }); }
          };
          bridge.call(uri, JSON.stringify(params));
        });
      }
    
      async function viaFetch({ url, method = 'GET', headers = {}, timeout = 15000 }) {
        const ctrl = typeof AbortController !== 'undefined' ? new AbortController() : null;
        const timer = ctrl ? setTimeout(() => ctrl.abort(), timeout) : null;

### 1. PLAN — ok
On Windows and LG webOS, holding right or left in the player skips in bigger steps the longer it is held; a short press stays the same.
Files: .dispatch/plans/holding-right-or-left-skips-faster-on.md
Blockers: none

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
| claude-opus-5-5 | 24 | 74321 | 556271 | 15452 | 646068 |
