# How To Implement Realtime Inclinometer

HarmonyOS smart watch codelab: a realtime inclinometer that fuses accelerometer and gyroscope data with a complementary filter, shows pitch and roll in degrees and moves a circular level indicator by the fused angles. It checks sensor availability first, integrates the gyroscope by sample timestamps, samples sensors at a requested 50 Hz while updating the UI at about 30 Hz, and stops the sensors when the page is hidden or the app goes to the background. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page (`pages/InclinometerPage`) |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`); hvigor model 6.1.1 |
| Kits | Sensor Service Kit (`sensor.getSensorList`, `on`, `off`), ArkUI, Ability Kit |
| Permissions | `ohos.permission.ACCELEROMETER`, `ohos.permission.GYROSCOPE` |
| Third-party packages | None |
| Tested on | Huawei Watch 5 (README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/InclinometerPage.ets` | Level indicator and angle readouts; registers the controller in `onPageShow`, releases it in `onPageHide`/`aboutToDisappear` |
| `entry/src/main/ets/sensor/InclinometerController.ets` | Sensor checks and subscriptions (`SENSOR_INTERVAL_NS` 20 ms), gyro `dt` from timestamps, UI throttle (`UI_INTERVAL_MS` 33), static hooks for ability foreground/background |
| `entry/src/main/ets/sensor/ComplementaryFilter.ets` | Initializes angles from gravity, integrates gyro, fuses with `ALPHA` 0.98; ignores gaps over `MAX_DT_SECONDS` 0.25 |
| `entry/src/main/ets/model/InclinometerReading.ets` | `InclinometerReading` (pitch, roll, status) and `MeasurementStatus` |
| `entry/src/main/ets/entryability/EntryAbility.ets` | Loads `pages/InclinometerPage`; calls `abilityForeground`/`abilityBackground` |
| `entry/src/main/ets/pages/Index.ets` | Unused template page, not listed in `main_pages.json` |

## Sensor rules

- Every `sensor.on` has a matching `sensor.off` in `stop()`; keep the pair when adding sensors.
- `start()` bumps a `generation` counter so a late async result from an older session is ignored.
- Pitch is `atan2(-ax, sqrt(ay^2 + az^2))`, roll is `atan2(ay, az)`; axis signs were set for the watch and should be checked on a device after changes.
- The emulator and Previewer do not give realistic motion data; test on a watch.

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a physical watch. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
