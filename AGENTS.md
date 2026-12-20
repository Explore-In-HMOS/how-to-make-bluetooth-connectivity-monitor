# How to monitor Bluetooth Connectivity

HarmonyOS smart watch codelab that watches the Bluetooth state. A Lottie splash (`bluetooth_splash.json`) plays for 2 seconds, then a `Navigation` stack replaces it with the service page. "Start" starts a `DATA_TRANSFER` continuous background task, reads `access.getState()` and subscribes to `access.on('stateChange')`; the page shows "Bluetooth Status: ON/OFF" and posts a notification ("You need to turn Bluetooth ON for phone connection.") whenever Bluetooth is off. "Stop" unsubscribes and stops the background task. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]`; `syscap.json` adds `SystemCapability.Communication.Bluetooth.Core` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with `NavDestination` |
| SDK | Target HarmonyOS 5.1.0(18), compatible 5.0.1(13) (`build-profile.json5`) |
| Kits | Connectivity Kit (`access`), Background Tasks Kit (`backgroundTaskManager`), Ability Kit (`wantAgent`), Notification Kit (`notificationManager`), Basic Services Kit |
| Permissions | `ohos.permission.USE_BLUETOOTH`, `ohos.permission.DISCOVER_BLUETOOTH`, `ohos.permission.KEEP_BACKGROUND_RUNNING`; `EntryAbility` declares `backgroundModes: ["dataTransfer"]` |
| OHPM packages | `@ohos/lottie` `^2.0.25` (root `oh-package.json5`) |
| Bundle name | `com.hmosdemos.wearable.how_to_make_bluetooth_connectivity_monitor` |
| Tested on | Huawei Watch 5 |

## Layout

Sources are under `entry/src/main/ets/`.

| Path | Role |
|---|---|
| `pages/SplashPage.ets` | `@Entry` page (loaded by `EntryAbility`); owns the `NavPathStack` (`@Provide('NavPathStack')`), plays the Lottie splash, then `replacePathByName('Index')` |
| `pages/Index.ets` | Service page (`NavDestination`): Start/Stop, Bluetooth listener, notification, background task |
| `animation/LottieAnimation.ets` | Canvas wrapper around `lottie.loadAnimation`, destroys the animation on disappear |
| `util/ConstantUI.ets` | Sizes, splash delay, transition durations, Lottie path `resources/rawfile/bluetooth_splash.json` |
| `entry/src/main/resources/rawfile/bluetooth_splash.json` | Splash animation |

## Gotchas

- `Index.ets` takes its context from `globalThis.abilityContext`, but nothing assigns it (`EntryAbility` does not). Notification permission, `wantAgent` and `startBackgroundRunning` all use that context; get it with `this.getUIContext().getHostContext()` instead when you touch this code.
- The Bluetooth state APIs in Connectivity Kit document `ohos.permission.ACCESS_BLUETOOTH`; the module declares only the older `USE_BLUETOOTH`/`DISCOVER_BLUETOOTH`.
- Always pair `access.on('stateChange')` with `access.off` (`stopBluetoothListener`) and stop the background task in `aboutToDisappear`, as the page does now.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install` for `@ohos/lottie`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a physical watch (Bluetooth and background tasks need real hardware). Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Unsubscribe from Bluetooth events and stop the background task whenever the service stops.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) 2025 Explore-In-HMOS`.
