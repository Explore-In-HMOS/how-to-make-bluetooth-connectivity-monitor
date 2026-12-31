> **Note:** To access all shared projects, get information about environment setup, and view other guides, please visit [Explore-In-HMOS Index](https://github.com/Explore-In-HMOS/hmos-index).
>
> **Catalog:** See this project with related samples on the [catalog website](https://explore-in-hmos.github.io/projects/how-to-make-bluetooth-connectivity-monitor/), or [browse all samples](https://explore-in-hmos.github.io/). New here? Read the [introduction article](https://medium.com/huawei-developers/600-open-source-samples-for-building-harmonyos-apps-24bbb370caf6).

# How to monitor Bluetooth Connectivity

A HarmonyOS ArkTS application that monitors Bluetooth connectivity state, notifies the user, and runs in the background for continuous service availability. Includes a splash screen with Lottie animation.

# Preview
<div>
<img src="screenshots/preview.gif" width="25%" />
</div>

# Use Cases

-   Display splash animation before entering the app
-   Monitor Bluetooth state (ON/OFF) in real-time
-   Notify user when Bluetooth is required but turned off
-   Start/stop service with background running support
-   Clean UI optimized for wearables

# Technology

## Stack

-   **Languages:** ArkTS (TypeScript)
-   **UI:** ArkUI (`@kit.ArkUI`)
-   **Tools/IDE:** DevEco Studio **5.1.0.260**
-   **SDK:** HarmonyOS SDK **5.1.0.54**
-   **Libraries:** ConnectivityKit, AbilityKit, BackgroundTasksKit,
    NotificationKit, BasicServicesKit
-   **Animation:** Lottie

## Required Permissions

-   `ohos.permission.DISTRIBUTED_DATASYNC`
-   `ohos.permission.NOTIFICATION_CONTROLLER`

# Directory Structure

    entry/
    └── ets/
        ├── animation/
        │   └── LottieAnimation.ets
        ├── entryability/
        │   └── EntryAbility.ets
        ├── entrybackupability/
        │   └── EntryBackupAbility.ets
        ├── pages/
        │   ├── Index.ets
        │   └── SplashPage.ets
        ├── util/
        │   └── ConstantUI.ets
        └── AdapterManager.ets

# Constraints and Restrictions

## Supported Device

-   Huawei Watch 5

## App Limits

-   Runs continuously with background service
-   Optimized for Bluetooth connectivity monitoring
-   ArkUI navigation with transitions

# LICENSE 

**Bluetooth Connectivity Monitor** is distributed under the terms of the
MIT License. See the [LICENSE](./LICENSE) for more information.
