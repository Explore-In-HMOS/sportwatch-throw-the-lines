# Throw the Lines

SportWatch arcade game: tap to shoot pins into a rotating circle without hitting the pins already there. A start page with "New Game" opens the Canvas game page; each level rotates faster and needs more pins. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | SportWatch, `deviceType: ["liteWearable"]` in `entry/src/main/config.json` |
| Language | JavaScript with HML and CSS (lite JS framework). Not ArkTS: there is no `.ets` code and no `module.json5` |
| SDK | HarmonyOS 5.0.0(12) compatible, 6.0.1(21) target (`build-profile.json5`) |
| System modules | Navigation imports `@ohos.router`; Canvas 2D context |
| Permissions | None |
| Supported devices | Huawei Watch GT 4/5/6, GT 4/5 Pro, Watch Fit 3/4, Watch D2, Watch Ultimate (README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/config.json` | Bundle name, device type, page list |
| `entry/src/main/js/MainAbility/pages/index/index.js` | Start page |
| `entry/src/main/js/MainAbility/pages/game/game.js` | Creates renderer and controller, forwards touches |
| `entry/src/main/js/MainAbility/lib/game_controller.js` | Game state, 16 ms update loop, collision and level logic |
| `entry/src/main/js/MainAbility/lib/game_renderer.js` | All Canvas drawing |
| `entry/src/main/js/MainAbility/lib/constants.js` | `GAME_CONFIG` (geometry, speeds, pins per level) and `COLORS` |
| `entry/src/main/js/MainAbility/common/styles/base.css` | Shared styles imported by the start page |

## Before it runs

- Known issue (in the README): the UI is drawn with the Canvas component. It runs as expected on the SportWatch emulator, but Canvas rendering does not work reliably on physical SportWatch devices. Test on the emulator.
- The canvas and all coordinates are fixed to a 454 x 454 screen.

## How the game works

| Item | Detail |
|---|---|
| States | `waiting`, `shooting`, `gameover`, `levelcomplete` (`GameStatus`) |
| Level | `PINS_PER_LEVEL` 5 to 12 pins to shoot, `min(level + 2, 5)` pins already placed, rotation speed grows by `SPEED_INCREMENT` |
| Collision | Angle between the new pin and any stuck pin below `MIN_PIN_ANGLE` (0.30 rad) |
| Stuck pins | Stored as angles relative to the circle; add `rotationAngle` to draw them |

- A level advances by itself after 60 ticks (about 1 s); taps are ignored meanwhile. After a fail, a tap restarts from level 1. Levels past the eighth keep 12 pins and get faster.
- `GameController` is a singleton: `getInstance` keeps the first renderer and ignores the argument on later calls.
- `game.js` sets `bottomText`, but `game.hml` does not show it.
- `pages/index/index.js` calls `clearInitTimer()` in `onHide` and `onDestroy`, but the method does not exist.
- `i18n/` holds only template strings; UI texts are hard-coded.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later and let it sync.
2. `signingConfigs` in `build-profile.json5` is empty. Set up signing locally in DevEco Studio before installing on a device.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a SportWatch emulator: [Previewer and emulator](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#4-previewer-and-emulator). For a physical device, see [Run on a SportWatch](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#6-run-on-a-sportwatch) and the Canvas limitation above.

There are no automated tests in this repo.

## Conventions

- Lite JS only: no `@kit.*` imports, no ArkUI components. Prefer `@system.*` modules.
- Keep state in `game_controller.js` and drawing in `game_renderer.js`; tune numbers in `constants.js`.
- Stop the interval with `stopGame()` when the game page closes.
- New pages must be added to `module.js[0].pages` in `config.json`; the first entry is the start page.
- Write "SportWatch" in this repo. Keep `liteWearable` in `config.json` and `lite_wearable` in the bundle name: they are identifiers.
- Write "HarmonyOS", with no suffix and in this exact casing.
- The first line of `README.md` is the catalog index note; keep it first. The "Known issue" note stays right below it.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
