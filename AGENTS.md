# How to Build Ability Start

Smart wearable (HarmonyOS watch) codelab for Ability Kit launch APIs, built as a "notification deep link router". The Route Trigger screen offers three triggers: Health Notification (requests `ohos.permission.ACTIVITY_MOTION`, then `startAbility()` into `MockHealthAbility`), Message Notification (`startAbilityForResult()` into `MockMessagingAbility`, which answers with `terminateSelfWithResult()`) and Custom Universal Link (`UIAbilityContext.openLink()`). Toggles set `StartOptions` (`withAnimation`, fullscreen vs split-primary `windowMode`) and `OpenLinkOptions` (`appLinkingOnly`, `hideFailureTipDialog`); every launch carries a `CompletionHandler`. A Route Result screen shows the status (Success, Fallback (Browser), Failed, Permission Denied), the options used and any `AbilityResult`. All targets are mock abilities inside this app. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model; three `UIAbility`s, `Navigation` for the result screen |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`) |
| Kits | Ability Kit (`startAbility`, `startAbilityForResult`, `openLink`, `abilityAccessCtrl`), ArkUI (`display`, `ArcList`), Basic Services Kit, Performance Analysis Kit |
| Permissions | `ohos.permission.ACTIVITY_MOTION` (user grant, requested only by the Health route) |
| Abilities | `EntryAbility` (exported, launcher), `MockHealthAbility`, `MockMessagingAbility` (both not exported), `EntryBackupAbility` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Route Trigger screen: three triggers, settings toggles, `Navigation` host; pushes `RouteResultPage` by name |
| `entry/src/main/ets/pages/RouteResultPage.ets` | Result view and its `NavDestination` wrapper (not in `main_pages.json`, reached through `Navigation`) |
| `entry/src/main/ets/service/AbilityLaunchService.ets` | Permission check, `startAbility` / `startAbilityForResult` / `openLink`, `CompletionHandler`, maps outcomes to `RouteResultData` |
| `entry/src/main/ets/model/LinkRouteResolver.ets` | Maps a trigger to a `Want` (bundle name constant, ability name, parameters) or a URL |
| `entry/src/main/ets/model/StartOptionsBuilder.ets` | Builds `StartOptions` (`displayId` from `display.getDefaultDisplaySync()`, `windowMode`, `withAnimation`) |
| `entry/src/main/ets/model/RouteModels.ets` | Trigger, status, settings and result types; the Health route permission |
| `entry/src/main/ets/mockability/` | `MockHealthAbility`, `MockMessagingAbility`: hand `want.parameters` to their page through `LocalStorage` |
| `entry/src/main/ets/pages/MockHealthPage.ets`, `MockMessagingPage.ets` | Mock target UIs; the messaging page replies with `terminateSelfWithResult()` |

## How the routes work

- `LinkRouteResolver` hard-codes `BUNDLE_NAME`; it must equal `bundleName` in `AppScope/app.json5`, or both Want routes fail.
- The Custom Link route has no verified App Linking domain, so `openLink()` can only fall back (Deep Linking or browser); with `appLinkingOnly` on it fails by design. The URL comes from `LinkRouteResolver.resolve()`; the UI string in `string.json` describes `example.com/watch/promo`.
- `windowMode` split-primary is accepted by the API but a watch always renders fullscreen.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- A new target ability needs an entry in `module.json5` and a route in `LinkRouteResolver`.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
