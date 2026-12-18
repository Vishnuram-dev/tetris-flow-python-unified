# Tetris Flow Unified — Python + pygame-ce

One Python application supplies the game rules, controller, renderer, menus, themes and animations on Android, Windows and browsers. No Kivy or JavaScript gameplay implementation is included. The browser uses Pygbag-generated JavaScript/WebAssembly loader infrastructure and a service worker for offline caching.

## Play / download

- Web: https://vishnuram-rr.github.io/tetris-flow-python-unified/v1.0.1/
- Android APK: https://github.com/Vishnuram-rr/tetris-flow-python-unified/releases/download/v1.0.1/Tetris-Flow-Unified-1.0.1.apk
- Windows ZIP: https://github.com/Vishnuram-rr/tetris-flow-python-unified/releases/download/v1.0.1/Tetris-Flow-Unified-Windows-1.0.1.zip

Android package: com.tetrisflow.tetrisunified (Android 8+ ARM64). It installs separately from previous Tetris versions and the PoC. Windows: extract the entire ZIP, then run Tetris-Flow-Unified/Tetris-Flow-Unified.exe; keep _internal beside it. The APK is debug/test signed with this project's persistent test key; Windows is unsigned. These are playable test releases, not Play Store submissions.

Browser: tap the loading screen once if prompted. The initial Python/runtime download is larger than a JavaScript game. Complete the first online load before offline use; runtime and game assets are cached. Install as a PWA through your browser if offered. Browser saves are local to the origin/profile, native saves are private to each app; they do not synchronize or automatically import old app data.

## Features / controls

10x20 board, seven-bag pieces, clockwise/counterclockwise rotation with wall kicks, instant Drop, ghost, next 3, lock delay, level 1-25 starting selection, progressively faster gravity (800 to 55 ms/row), scoring/levels/lines, top-five local leaderboard with name entry, saved-game Continue/Pause/Resume, keyboard rebinding, two themes, music/SFX/mute/volume, optional vibration, row flash, hard-drop/Tetris particles and transitions. Hold remains absent as requested for the existing game.

Keyboard: Left/Right move, Up or X clockwise, Z counterclockwise, Space Drop, P or Esc pause/back, R restart, M mute, minus/equal volume. Enter starts from main menu. Settings > Keyboard controls changes bindings and restores defaults. On game-over name entry use text input, Backspace and Enter/Save. Touch: Left, Right, Rotate, Drop, plus Pause and all menu/settings buttons.

Higher levels keep scoring progression above 25; falling speed is capped at level 25. Settings apply starting level to the next game; a current paused game is retained.

## Run from source

```powershell
python -m venv .venv
.venv/Scripts/python.exe -m pip install -r requirements-build.txt
.venv/Scripts/python.exe app/main.py
```

## Build

Android: Docker Desktop using Linux containers, then `powershell -ExecutionPolicy Bypass -File scripts/build-android.ps1`. The pinned image and custom pygame-ce recipe reuse the successfully phone-tested PoC approach. The build uses only independent tetris-unified-* Docker volumes; original project directories/caches are not mounted writable. It checks the vendored pygame-ce source hash, builds through setuptools (including build_py), refreshes a changed custom recipe's assembled distribution, and signs/verifies the output. Set JAVA_HOME and ANDROID_HOME for Windows verification tools; their current defaults read the pre-existing local SDK/JDK without changing it. Never publish .signing/; the key is for test updates, not production release.

Web:

```powershell
.venv/Scripts/python.exe -m pygbag --build --PYBUILD 3.12 --width 480 --height 900 --no_opt --disable-sound-format-error --title "Tetris Flow Python" app
.venv/Scripts/python.exe scripts/finish_web.py
.venv/Scripts/python.exe -m http.server 4182 --directory app/build/web
```

Windows (use an absolute assets path if placing the spec in build/):

```powershell
.venv/Scripts/python.exe -m PyInstaller --noconfirm --clean --onedir --windowed --name Tetris-Flow-Unified --distpath dist/windows --workpath build/windows --specpath build --add-data "D:/Tetris-Unified/app/assets;assets" app/main.py
```

## Architecture

- app/tetrisflow/: reused pure Python rules, 7-bag, scoring, controller/input repeat, save validation/storage.
- app/ui.py: single pygame-ce renderer, layout, menus, animations and input UI.
- app/services.py: native/browser storage, audio, vibration, native splash and host-theme adapters.
- app/main.py: shared asyncio event/update/render loop. Browser yields to Pygbag; native frames are paced at 60 FPS.
- app/assets/: bundled fonts, icon and generated WAV sounds; all native asset paths are absolute.
- recipes/pygame-ce/: Android SDL2 custom build/install recipe; no Kivy dependency.
- scripts/: isolated builds, signing, artifact verification, browser/device tests and publishing.
- tests/: rule/controller/storage/UI tests plus a seeded replay for native/WebAssembly comparison.
- logs/: build/test evidence and screenshots. dist/: actual APK and Windows distribution.

## Tested runtime versions

Android: CPython 3.14.2, pygame-ce 2.5.8, SDL 2.30.11, SDK 36/minimum 26/NDK 28c. Windows: CPython 3.14.7, pygame-ce 2.5.8. Browser: Pygbag 0.9.3 prebuilt CPython 3.12.12 and pygame-ce 2.5.7. The game source is shared; platform runtime binaries differ. A seeded 160-state replay and all 25 speed intervals are compared between native and actual WebAssembly Python.

## Validation

Python: `$env:PYTHONPATH="app"; .venv/Scripts/python.exe -B -m unittest discover -s tests -v`.

Browser test scripts use Playwright/Chrome (development tooling only). The original environment's Playwright module is read-only; install @playwright/test in a fresh environment and adjust its module path. `scripts/test_android.py` targets the connected Moto g86 at its observed resolution; adapt serial/geometry for another phone. Artifact checks assert pygame Python modules as well as native libraries, private app assets, signature and 16KB alignment. `scripts/check_originals.py` audits hashes of the four existing projects, excluding private signing/dependency/cache/output directories.

Phone-specific fixes found during migration: explicitly dismiss p4a's configured native splash after the first frame; use fast SDL canvas scaling because the ARM generic smoothscale path took about 770 ms/frame; avoid extra display flips during menu dispatch. Pygbag's obsolete browserfs preload was removed because it returned 404 and blocked offline activation.

All old projects are preserved. The old desktop/browser/APK implementations are not imported at runtime. User data stays locally on each device/profile. No backend, cloud database, ads or analytics is part of the game.


## 1.0.1 UI and gravity fixes

The uninitialized pygame timer previously returned zero on native platforms. The loop now initializes pygame, reads a monotonic clock and advances bounded simulation steps independently of input. Idle falling is tested in the real browser, packaged desktop executable and physical Android app.

Settings has clearly selected Light/Dark buttons and numeric minus/value/plus controls for starting level and sound volume. Host background, browser theme-color, transitions, board flash and all UI chrome follow the selected palette. Colorful tetrominoes retain their identity in both themes. Soft Drop is removed from touch, keyboard bindings and game scoring; old custom bindings migrate while discarding only the retired action. Drop lands immediately for two points per row, as before.

The versioned web link bypasses stale game files from the previous PWA cache while preserving origin-local scores and saved progress.
