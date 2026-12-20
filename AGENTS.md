# How To Use Timer Functionality

HarmonyOS smart watch codelab built as a habit timer. The home screen is a swiper of five preset habits (Reading, Exercise, Meditation, Study, Practice), switchable by swipe or Digital Crown, with a stopwatch (Start/Stop, Reset), today's and lifetime totals per habit. Stopping a session saves it, posts a notification and adds a row to a local database; the History page shows the last 7 days per habit as bars. A `dataTransfer` background task keeps the timer alive while the wrist is down. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with `NavPathStack`, MVVM (view models with callbacks) |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`) |
| Kits | ArkData (`preferences`, `relationalStore`), Background Tasks Kit (`backgroundTaskManager`, `DATA_TRANSFER`), Notification Kit, Ability Kit (`wantAgent`), ArkUI (`onDigitalCrown`, `Swiper`), Basic Services Kit, Performance Analysis Kit |
| Permissions | `ohos.permission.KEEP_BACKGROUND_RUNNING`; `EntryAbility` declares `backgroundModes: ["dataTransfer"]`. Notifications are enabled at runtime with `requestEnableNotification` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `Navigation` host with `HomePage` and `HistoryPage` destinations; back on Home terminates the app |
| `entry/src/main/ets/pages/HomePage.ets` | Habit swiper, timer display, Start/Stop, Reset, History, crown handling |
| `entry/src/main/ets/pages/HistoryPage.ets` | 7-day history list with relative bars |
| `entry/src/main/ets/viewmodels/HomeViewModel.ets`, `HistoryViewModel.ets` | Page state, crown threshold (`CROWN_THRESHOLD = 10`), formatting |
| `entry/src/main/ets/services/HabitService.ets` | Timer, background task start/stop, daily reset, session commit, notification |
| `entry/src/main/ets/services/HistoryService.ets` | RelationalStore `habit_timer.db`, table `daily_record`, 7-day query aggregated per date |
| `entry/src/main/ets/services/PreferencesService.ets` | Preferences `habit_timer_prefs` with JSON object helpers |
| `entry/src/main/ets/services/NavigationService.ets` | Singleton `NavPathStack` |
| `entry/src/main/ets/models/`, `constants/` | `Habit`, `TimerState`, `DailyRecord`, `DEFAULT_HABITS`, table and preference keys |

## Data model

- Preferences keys (`StorageKeys`): `habits` (JSON array with `todayDuration`, `totalDuration`), `timer_state`, `last_date`. A new date resets every `todayDuration` on init.
- Each stopped session inserts one `daily_record` row (`habit_id`, `date` as `YYYY-MM-DD`, `duration` in seconds); `getLast7Days` sums rows per date.
- A running timer is not restored after the app is killed: `init` reloads the saved state with `isRunning: false`.
- `HistoryViewModel` reads the `HistoryService` instance from `AppStorage` (`historyService`), set by `HomeViewModel.init`.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch; the crown and background behavior need a real device. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Stop the background task (`stopBackgroundRunning`) whenever the timer stops or resets; keep start and stop paired.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
