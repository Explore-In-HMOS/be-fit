# WearableBeFit

Smart wearable (HarmonyOS watch) workout tracker. The home screen is an `ArcSwiper` with three panes: workout history, routines and profile. Users build custom routines from an exercise list, run a workout recording weight, sets and repetitions per exercise while heart rate is read from the sensor, and get a workout analysis (total volume, effort, workload per muscle group) stored in a local database. The profile leads to membership information with a QR code, an account page and a list of nearby gyms that opens Petal Maps navigation. A reminder can be scheduled for the next workout. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS (plus `.ts` for the registry decorators) with ArkUI, Stage model; one `@Entry` page hosting a `Navigation` stack (`navStack`, provided and consumed) |
| SDK | Compatible HarmonyOS 5.1.1(19), target 6.0.1(21) (`build-profile.json5`) |
| Kits | ArkUI (`ArcList`, `ArcSwiper`, `QRCode`), ArkData (`relationalStore`), Sensor Service Kit (`sensor` heart rate, `vibrator`), Notification Kit, Background Tasks Kit (`reminderAgentManager`), Ability Kit (`abilityAccessCtrl`, `startAbility`), Core File Kit, Performance Analysis Kit |
| Permissions | `ohos.permission.READ_HEALTH_DATA`, `ohos.permission.VIBRATE`, `ohos.permission.PUBLISH_AGENT_REMINDER`, `ohos.permission.LOCATION`, `ohos.permission.APPROXIMATELY_LOCATION`, `ohos.permission.INTERNET`. The code uses no location or network API |
| Bundle name | `com.hmosdemos.wearable.be_fit` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/myabilitystage/MyAbilityStage.ets` | Module `srcEntry`; builds `MainRegistry` with the application context |
| `entry/src/main/ets/di/MainRegistry.ets` | Registers the services (`NotificationService`, `VibrationService`, `PersistentStorageService`, `ReminderService`, `Rdb`) with `@Register` |
| `entry/src/main/ets/registry/` | Small DI container: `@Register` factory methods, `@Resolve` property injection, eager or lazy services |
| `entry/src/main/ets/pages/Index.ets` | `Navigation` host; `pageMap` routes `/` (home), `ExercisePage`, `RoutineExercises`, `ExerciseDefinition`, `CustomRoutine`, `ExerciseList`, `RoutineName`, `WorkoutAnalysis`, `HistoryDetail`, `QRGenerateComponentPage`, `MembershipInformation`, `NearByGyms`, `Account` |
| `entry/src/main/ets/components/HomeContent.ets` | `ArcSwiper` with `WorkoutHistory`, `Routines`, `Profile` |
| `entry/src/main/ets/components/exercise/`, `custom_routine/` | Workout flow and routine builder |
| `entry/src/main/ets/viewmodel/` | `RoutinesVM`, `HistoryVM` (database), `HeartRateVM` (`sensor.on(HEART_RATE)` / `sensor.off`) |
| `entry/src/main/ets/rdb/Rdb.ets` | `relationalStore` with tables `routines` (name, exerciseIds, exerciseGoals) and `workouts` (name, totalVolume, time, categoryVolumes, effort, date); version set to 1 on creation |
| `entry/src/main/ets/model/` | `Routine`, `Analysis` |
| `entry/src/main/ets/util/` | `PermissionHandler` (runtime request for `READ_HEALTH_DATA` and notifications), reminder, notification, vibration, `PersistentStorage` wrapper, `Logger` |

## Before it runs

- Gym names and coordinates in `NearByGyms.ets` are hard-coded samples; "GO" starts `com.huawei.hmos.maps.app` with `maps://navigation`, so Petal Maps must be installed on the watch.
- Heart rate needs a real watch and the user's consent for `READ_HEALTH_DATA`, requested when a routine's exercises open.

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- New services: add a factory method with `@Register(Class)` in `MainRegistry` and inject with `@Resolve(Class)`; services extend `Injectable`.
- Always pair `sensor.on` with `sensor.off` when the workout page closes.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS".
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
