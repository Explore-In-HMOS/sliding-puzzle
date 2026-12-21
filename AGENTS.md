# Sliding Puzzle

HarmonyOS smart watch sliding tile game drawn on a Canvas, with three modes (Classic 3x3, Challenge 4x4, Timed Sprint with a 120 s limit), saved session, run history and best results, haptic feedback and an optional shake to reshuffle. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a `navDestination` builder; game logic in plain TypeScript |
| SDK | HarmonyOS 6.0.0(20), target and compatible (`build-profile.json5`) |
| Kits | ArkUI (Canvas), ArkData (`preferences`), Sensor Service Kit (`vibrator`, `sensor`), Ability Kit, Basic Services Kit, Performance Analysis Kit |
| Permissions | `ohos.permission.VIBRATE`, `ohos.permission.ACCELEROMETER` |
| Tests | Only the DevEco template tests exist (`src/test`, `src/ohosTest`) |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Hosts `Navigation`, maps `APP_ROUTES` to pages |
| `entry/src/main/ets/pages/Home.ets`, `entry/src/main/ets/pages/Game.ets`, `entry/src/main/ets/pages/Stats.ets`, `entry/src/main/ets/pages/Settings.ets` | The four screens |
| `entry/src/main/ets/game/game.ts` | Pure puzzle rules: create, shuffle, move, completion check, session and run records |
| `entry/src/main/ets/game/slidingpuzzlegame.ets` | `SlidingPuzzleCanvas`: input, redraw loop, session timer, result overlay |
| `entry/src/main/ets/game/puzzlerenderer.ets`, `entry/src/main/ets/game/puzzlecontroller.ets` | Drawing, and tap or swipe to move mapping |
| `entry/src/main/ets/models/GameModels.ts` | `PUZZLE_MODES`, `DEFAULT_SETTINGS`, session types and tolerant session parsing |
| `entry/src/main/ets/services/GameSessionService.ets`, `entry/src/main/ets/services/PreferencesService.ets` | In-memory state and its storage in the `slidingPuzzlePrefs` preferences |
| `entry/src/main/ets/services/GameLaunchService.ets` | Passes mode and resume flag from Home to Game |
| `entry/src/main/ets/services/HapticsService.ets`, `entry/src/main/ets/services/MotionService.ets` | Vibration presets with a timed fallback; accelerometer shake detection |

## How the game works

- `PuzzleState` is immutable: `moveTile` returns a new state, or `null` for an illegal move. Shuffling plays random legal moves from the solved board, so every board is solvable.
- Directions name the way the tile moves, not the empty cell.
- The canvas is redrawn every 16 ms from the current state; `CANVAS_SIZE` in `game/constants.ts` is computed for a 233 vp round screen.
- Every move and every second calls `onSessionChange`, which saves the session. A finished run is added to the history (at most 40) and clears the saved session.
- Hint and Peek are not wired to the UI: `getHintText`, `markHintUsed` and `markPreviewUsed` have no caller and `previewEnabled` is never set to true.
- Add a mode by adding an entry to `PUZZLE_MODES`; Home, Stats and Settings read that list.

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator; haptics and shake need a physical watch. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Keep the rules in `game/game.ts` free of ArkUI imports.
- Unsubscribe the accelerometer (`motionService.stop()`) and clear timers in `aboutToDisappear`.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
