# Production Readiness — Quick Actions for Unity

Per-feature traceability: every feature is listed once, with the test(s) that
cover it, the review that signed it off, and what (if anything) still gates it
for production. Honest status — nothing marked "ready" that wasn't actually
exercised.

The short version — how far each Unity line is verified, and how little of the
physical-device work is done — is the **Status** section of the
[README](./README.md#status). This file is the per-feature breakdown behind it;
the two must not disagree.

**Legend — Verified by:**
`unit` = headless NUnit (`dotnet test`, 173 tests) · `unity-test` = Unity Test
Runner only (JsonUtility) · `static` = compiles in the stub harness (11 configs) ·
`review` = code review, several adversarial rounds (see git log) ·
`device` = **requires a real physical device** — Android partially done
(Moto G Play 2024: static + dynamic shortcuts render 2026-08-07, a tap arrives
as `Performed` 2026-09-17 without cold/warm being distinguished); iOS not done. See "Exact remaining steps" below ·
`editor-2022.3` = **executed in a real licensed Unity 2022.3.9f1 Editor
(2026-07-17)** — import 0 errors, Test Runner 35/35 (historical count), real
player builds (incl. Android APKs); re-run on **2022.3.62f3** — import 0
errors, **Test Runner 74/74**, Android player build with the trampoline
injected on the `UnityPlayerActivity` path. ·
`editor-6.x` = **executed in real licensed Unity 6000.3.20f1 (6.3 LTS) and
6000.0.79f1 (6.0 LTS) Editors (2026-07-17)** — each: import 0 errors, Test
Runner 35/35 (historical count), both menus register, managed-gate Standalone
builds (define ON → dll present; OFF → zero trace). The 6.3 line was re-run on
the newer **6000.3.21f1** patch — import 0 errors, **Test Runner 74/74**,
Android build on the `UnityPlayerGameActivity` path, define-off build clean,
Xcode compile clean, plus a full **iOS Simulator runtime run**. Where this file
says "6.3" for work dated later than 2026-07-17, the Editor was `6000.3.21f1`.

## 1. Runtime API (managed) — fully testable, GREEN

| Feature | Verified by | Test(s) | Status |
|---|---|---|---|
| `Add` (valid / invalid / duplicate / null-throws) | unit + review | `Add_NewItem…`, `Add_InvalidItem…`, `Add_DuplicateId…`, `Add_Null_Throws` | ✅ |
| `AddList` (batch, single OS push, skips bad) | unit + review | `AddList_ValidItems_PushesToOsExactlyOnce`, `AddList_SkipsInvalidAndDuplicates`, `AddList_AllInvalid…`, `AddList_WithNullElement…` | ✅ |
| `Remove` / `RemoveById` | unit + review | `RemoveById_RemovesWhenPresent…`, `Remove_ByItem_UsesId` | ✅ |
| `RemoveAll` (OS-first ordering, throw-safe) | unit + review | `RemoveAll_ClearsEverything`, `RemoveAll_WhenBridgeThrows_LeavesInMemoryStateIntact`, `RemoveAll_ThenAdd_DoesNotResurrect…` | ✅ |
| `GetAll` (copy, insertion order) | unit + review | `GetAll_ReturnsCopy…`, `GetAll_PreservesInsertionOrder` | ✅ |
| `GetById` (match / missing / null / empty) | unit + review | `GetById_ReturnsMatch_NullForMissingOrNullOrEmpty` | ✅ |
| `IsAdded(item)` / `IsAdded(string)` | unit + review | covered across Add/Remove tests | ✅ |
| `Performed` event (fires once, ignores null/empty) | unit + review | `Dispatch_RaisesPerformedExactlyOnce`, `Dispatch_NullOrEmpty_DoesNotRaise` | ✅ |
| `LastPerformed` (pull-based) | unit + review | `LastPerformed_ReflectsBridgeValue` | ✅ |
| `ResetLastPerformed` | unit + review | `ResetLastPerformed_ClearsViaBridge` | ✅ |
| `IsPlatformSupported` | unit + review | `IsPlatformSupported_ReflectsBridge_FalseOnNoOpBridge` | ✅ |
| `LoggingEnable` | review | trivial property; exercised indirectly | ✅ |
| OS reconcile on first access (dedup, drop invalid) | unit + review | `FirstAccess_Reconciles…`, `Reconcile_DropsInvalidAndDuplicate…` | ✅ |
| Re-entrancy guard during load | unit + review | `EnsureLoaded_ReentrantBridge…` | ✅ |
| Pull-channel drain (ordered, once, idempotent) | unit + review | `Drain_DeliversBufferedIdsInOrderExactlyOnce` | ✅ |

## 2. Data types — fully testable, GREEN

| Feature | Verified by | Test(s) | Status |
|---|---|---|---|
| `QuickActionItem` ctor / `IsValid` / equality-by-id | unit + review | `Constructor_SetsFields`, `IsValid_RequiresIdAndTitle`, `Equality_IsByIdOnly` | ✅ |
| `IconType` pinned 0..29 (native contract) | unit + review | `IconType_EveryValueIsPinned`, `IconType_NoneIsZero…` | ✅ |
| JSON contract `{"items":[{"Id"…}]}` (exact keys, Icon as int) | unity-test + review + **editor-2022.3 + editor-6.x** | `SerializationTests` (6 tests) — **executed for real on 2022.3, 6.0 and 6.3** (the whole suite was 35/35 at the time; see Sign-off for today's counts) | ✅ |

## 3. Bridges / native (compiled; behavior is device-only, except the iOS path now proven on the Simulator)

| Feature | Verified by | Status / gate |
|---|---|---|
| iOS P/Invoke signatures + string malloc/free pairing | static + review + **real iOS SDK compile** | ✅ compiles & reviewed. `Plugins/iOS/QuickActions.mm` builds against the current iOS SDK (ARC, arm64, deployment target iOS 13) with **0 deprecation and 0 availability errors**. **device**: runtime behavior |
| iOS app-delegate lifecycle (no scene manifest) — `UnityAppController` swizzle + cold/warm capture | review + **CI mock-host coexistence leg (Testbed2022 2022.3.62f3, iOS Simulator)** | ✅ **CI** — `ios-simulator-coex (2022.3-coex)` launches the manifest-less export under a mock host that is at once an `IMPL_APP_CONTROLLER_SUBCLASS` subclass, a vendor-style category swizzle and a GoogleUtilities-style isa proxy, and requires by name: the package's install line, `lifecycle-app-delegate`, the cold launch item queued exactly once with `NO` returned and the host's discarded `NO` not double-delivering, the warm redelivery of that item collapsed by the consume-once marker with its completion run once, a warm tap through the proxied delegate queued once with one completion, and an unmarked item's completion run once. Its first run (2026-09-02) also measured that the mock's category `+load` ran BEFORE the package's class `+load` on this export (after it on Unity 6), so the leg records the order and asserts composition in either. Synthetic sends there; the `ios-springboard (2022.3)` leg adds SpringBoard's own tap on the same export — run 77 (2026-09-15): an XCUITest bundle long-pressed the icon, tapped the context-menu row `daily_reward`, the app cold-started and the id reached `Performed` (the testbed's marker file) 35–43 s after the touch, iOS 18.6; run 78, with the 120 s window, `PASS` (41 s); run 94 added a second tap per leg on `runtime_add`, a row `QuickActions.Add` published at runtime rather than one `Info.plist` baked — `PASS` 5 s after the tap on iOS 26.2, with all four rows (three static, one runtime) in the one menu SpringBoard opened. The older "Unity 6.3" Simulator run is credited to neither lifecycle (no patch number, `Info.plist` never inspected). ⏳ **device** — physical-hardware confirmation still open |
| iOS UIScene lifecycle (2022.3.72f1+ / 6000.0.68f1+ / 6000.3.8f1+ — on the 2022.3 line that patch is XLTS-branded and absent from Unity Hub's picker, which lists 2022.3.62f3 as its newest; see the README's iOS note) — scene-delegate discovery + cold/warm capture | review + **CI mock-host coexistence leg (Testbed6 6000.3.21f1, iOS Simulator)** | ✅ **CI** (first run 2026-09-02) — `ios-simulator-coex (unity6-coex)` launches the scene-manifest export twice under a mock host that is at once an `IMPL_APP_CONTROLLER_SUBCLASS` subclass, a vendor-style category swizzle and a GoogleUtilities-style isa proxy: on the default launch the package's configuration wrapper installs the scene hooks on `UnityScene` before `willConnect` (`[QuickActions] iOS scene hooks installed on UnityScene via configuration`); on the second, where the host shadows `application:configurationForConnectingSceneSession:options:` without calling super, the `UISceneWillConnectNotification` fallback installs them (`via notification`). Both launches pass by name: `lifecycle-scene`, `scene-delegate-is-unityscene`, `scene-config-delegate-class`, `scene-warm-hook-installed`, the cold launch item queued once with `NO` returned and the host's discarded `NO` not double-delivering, a warm tap through `windowScene:performActionForShortcutItem:` queued once with one completion, an unmarked item's completion run once. Synthetic sends there; the `ios-springboard (unity6)` leg adds SpringBoard's own tap on this export — run 77 (2026-09-15): an XCUITest bundle long-pressed the icon, tapped the context-menu row `daily_reward`, the app cold-started and the id reached `Performed` (the testbed's marker file) 41–54 s after the touch, iOS 26.5; run 78, with the 120 s window, `PASS` (46 s) — the first cold tap UIKit itself has delivered on the scene manifest (the app was not running, so UIKit could only hand it over in `connectionOptions`; the test does not see the hook itself); run 94 added a second tap per leg on `runtime_add`, published by `QuickActions.Add` at runtime rather than baked into `Info.plist` — `PASS` 5 s after the tap on iOS 26.5, all four rows in one menu. The `unity6-xcode27` canary took the same tap on iOS 27.0 and nothing arrived: UIKit had restored the scene session and skipped the configuration call, so the hooks came late, from the notification. The package now also installs them from `application.openSessions` in `didFinishLaunching` (`via session`), and the coex leg checks all three routes. Run 152 (2026-12-22, `workflow_dispatch` on the fix branch): the canary passed all three taps on Xcode 27.1 / iOS 27.2 — `runtime_add` 11 s after the tap, in a process that logged `via session` — one run, on 27.2, not the 27.0 that failed. Not covered: the first cold tap in the shadowed shape, any device |
| Android JNI bridge + `ShortcutManager` + manifest-collision guard + JNI-safe reads | static + review | ✅ Java compiles (SDK stubs) & reviewed; **device**: real `ShortcutManager` |
| Android trampoline (version-proof, foreground task) | review + **editor-2022.3 + editor-6.x** (declared in real APKs on both activity paths — see §4 injector row) | ⏳ **device** — injection is build-proven on the `UnityPlayerActivity` path (2021.3, 2022.3) **and** the Unity 6 `UnityPlayerGameActivity` path (6.3); tap delivery is proven on **CI emulators** — the adb smoke starts the exported trampoline with a registered id on 2021.3/2022.3 (API 30) and Unity 6 (API 35), and both a warm tap and a post-`force-stop` cold tap arrive as `Performed`, which also exercises the ownership gate. Those taps are `am start` copies of the intents the OS stores — the static `new_game`'s baked `PERFORM.<id>` action with the flags the platform adds, and the dynamic-only `daily`'s VIEW + `ACTION_ID` extra — built by the script; the capture tail now also taps a row of the **launcher's own popup** after force-stopping the app and requires the id to arrive, but only when the launcher actually opened the sheet (otherwise it records SKIPPED and the run stays green), so it is opportunistic evidence rather than a gate. **First run 2026-09-11 (PR #23): `PASS` on all four legs** — 2021.3, 2022.3 and 2022.3-release on API 30, unity6 on API 35 — each one a real long press, a real tap on the "Claim today" row and `Performed quick action 'daily'` from a force-stopped app, the minified release build included; ⏳ **device** — on a Moto G Play 2024 / Android 14 (2026-09-17) a tap on the runtime-added `daily` row of the `quickactions-demo-apk-2022.3` artifact arrived as `Performed`; that run did not record whether the app had been force-stopped, so cold and warm are not distinguished on hardware |
| Cold + warm delivery end-to-end | review + **editor-6.x iOS Simulator run** (cold half) + **CI emulator smoke** (Android, all three lines) | ⏳ **device** — the iOS **cold** path is proven on the Simulator: by hand on 6.3, and by CI's `ios-springboard` legs (run 77, 2026-09-15) on 2022.3.62f3 / iOS 18.6 and 6000.3.21f1 / iOS 26.5, where SpringBoard's own context-menu tap cold-started the app and `daily_reward` reached `Performed`; on Android both warm and cold delivery are proven on emulators (2021.3/2022.3 API 30, Unity 6 API 35 — the run that exposed and then confirmed the GameActivity beat). iOS **warm** re-entry is proven on the Simulator too — `ios-springboard`'s third pass per leg (run 110, 2026-09-18) taps `daily_reward` on an app that is already running: `PASS` on 2022.3.62f3 / iOS 18.6 and 6000.3.21f1 / iOS 26.5, the id reaching `Performed` 1 s after the tap with the app's pid unchanged either side (28398 and 32706), so a re-entry rather than a relaunch; multiple buffered taps are still unobserved there; on hardware a Moto G Play 2024 tap arrived as `Performed` on 2026-09-17, without cold and warm being distinguished, and no iPhone has run any of it |

## 4. Editor / build-time features (Unity-only)

| Feature | Verified by | Status / gate |
|---|---|---|
| Static shortcuts → iOS `Info.plist` (`PBXProject`/`PlistDocument`) | static + review + **editor-6.x iOS Simulator run** | ✅ run for real on 6.3: the baker wrote the static shortcuts into the generated Xcode project's `Info.plist`, and they appear on the Simulator home screen with their SF Symbol icons (alongside one added at runtime through the C# API) |
| Static-shortcut `{placeholder}` interpolation + build-code hooks (`QuickActionsStaticBuild`: `Customize`, `RegisterPlaceholder`) | unit + static | 17 headless tests pin the engine — escaping, case-insensitivity, unknown-token verbatim, override/custom precedence, per-locale rows, throwing resolvers, the customizer contract, copy-not-mutate on subscriber items — and both bakers consume the prepared list. The resolved strings ride the two bake paths proven above/below. Since run 100 (2026-09-17) the demo carries one — `Continue`'s subtitle is `Resume v{version} ({build})` in every testbed — and three CI checks read the resolved `Resume v1.4.0 (37)` back: the exported `Info.plist` (all three Unity lines, and it also rejects a raw brace in any baked label), the APK resource table via `aapt2` (all four Android legs), and the labels of the menu SpringBoard opens. Both platforms **render** it: the emulator popup drew it on 2021.3/2022.3/Unity 6, SpringBoard's menu listed `Continue, Resume v1.4.0 (37)` on iOS 26.2 and 26.5. ⏳ **device** — no handset or iPhone has shown it. |
| Static shortcuts → Android `res/xml` + strings + meta-data (escaping, real `applicationId`) | static + review + **editor-2022.3 REAL APK** | ✅ **build-proven 2026-07-17**: 4 static shortcuts (with hostile escaping inputs — embedded `"`, `'`, `&`, `<>`, leading `@`/`?`, `\`, edge whitespace) baked into a real dev APK. `aapt dump`: `res/xml/quickactions_shortcuts.xml` present, each `<shortcut>` intent targets `QuickActionsTrampolineActivity` with action `…PERFORM.<id>` and `targetPackage` = the real `applicationId` from the launcher `build.gradle`; launcher activity has the `android.app.shortcuts` meta-data; every string round-tripped exactly and aapt2 accepted them (a wrong `EscapeResValue` would fail the resource compile). |
| Built-in Android icons → drawable/ + drawable-anydpi-v26/ic_quickaction_builtin_{add,compose,favorite,play}.xml (+ the two adaptive layers each) | unit + static + CI (aapt2 + shrinker + emulator) | ⏳ **device** — 16 harness tests pin the verbatim write of every file into its own res/ bucket, well-formed vectors, the dynamic-only and no-launcher cases, idempotence, that a project's own `ic_quickaction_*` is never touched wherever it lives, the static `@drawable` reference for the four (and its absence for the rest), `AndroidDrawable` precedence, the opt-out and the define-off sweep's exact reach; and, for the API 26+ variant, the qualifier each file lands under, the exact names its `<adaptive-icon>` references (both written), a full-bleed background, and every foreground coordinate inside the 66-of-108 safe zone. The Java smoke pins the lookup order (project's name first, then the built-in); every CI APK is read back with aapt2 for all four names and their eight layers on all three lines, with the demo's `new_game` referencing one; the shrink job requires the export to carry a `-v26` bucket and holds every shipped name unchanged through `shrinkResources`; the emulator smoke requires `dumpsys shortcut` to show an icon resource on the registered items. Seen on both emulator launchers, never on a device: PR #18 run 61's `longpress-2022.3` (API 30) and PR #19 run 64's `longpress-unity6` (API 35) photographed the popup with `add` and `favorite` drawn as white glyphs on the blue background, masked round — the `-v26` adaptive variant, which both images resolve. The README screenshot predates them, and no automated check reads the picture. |
| Icon keep rule → res/raw/quickactions_keep.xml (resource shrinker) | unit + static + CI shrinker run | ✅ **CI** — 8 headless tests pin that it is written on every enabled Android build (zero static shortcuts included), its parsed tools:keep value, idempotence, and that the static-shortcut cleanup leaves it alone; and `android-shrink-verify` runs the real AGP shrinker per push. First verdict 2026-08-29 (run 33): probe `ic_quickaction_probe` 990 → 990 bytes, control `zz_shrink_control` 990 → 67 (AGP's dummy). Control shrunk, probe intact. |
| Unity 6 incremental Android build keeps every baked output | **CI (unity6 leg builds twice)** | ✅ **CI** — the unity6 `android-build` leg runs the player build a second time over the same project directory and runs the identical aapt2/manifest/dex assertions on the second APK; first measured 2026-09-02 (PR #16): 54,951,386 vs 54,951,670 bytes, all assertions green on both. |
| Consumer `.androidlib` icons reach the APK (Assets/ and inside a UPM package) | **CI (2022.3 leg)** | ✅ **CI** — Testbed2022 ships a bare `.androidlib` under `Assets/` and one inside an embedded package; `ic_quickaction_search` and `ic_quickaction_frompkg` must be in the resource table and a decoy under `src/main/res/` must not. The first run (2026-09-02) inverted the README recipe — a bare `.androidlib` takes manifest and `res/` at its root — and the docs were corrected from the measurement. |
| Trampoline `<activity>` injector (`QuickActionsTrampolineInjectorAndroid`, gated) | static + review + **editor-2022.3 REAL APK** + **editor-6.x REAL BUILD** | ✅ **build-proven 2026-07-17**: real Gradle dev build (define ON) → `aapt dump xmltree` shows the trampoline `<activity>` with exported/translucent/taskAffinity=""/excludeFromRecents/noHistory. Since re-proven on the `UnityPlayerActivity` path (2021.3.45f2, 2022.3.62f3) **and** on the Unity 6 `UnityPlayerGameActivity` path (6000.3.21f1). (The injector exists because a real build proved Unity does **not** merge a loose `AndroidManifest.xml` from inside a UPM package — the pre-fix dev APK had no trampoline at all.) |
| Project Settings ▸ Quick Actions UI (+ asset create, dup-id warning) | static + review | ⏳ **Unity** — Editor GUI |
| Editor Simulator (warm tap + Play-Mode cold-launch seed, play-session state reset) | unit + static + review + **editor-2022.3 + editor-6.x** (both `Window ▸ Quick Actions ▸ Simulator/About` menus execute on 2022.3, 6.0 and 6.3) | ⏳ interactive Play-Mode flow still manual |

## 5. Dev-only `QUICKACTIONS_ENABLED` gate (the headline guarantee)

| Aspect | Verified by | Status / gate |
|---|---|---|
| Managed: gated asmdefs, define-OFF compiles to nothing | static + review + **editor-2022.3 + editor-6.x REAL BUILDS** | ✅ **build-proven 2026-07-17 on 2022.3, 6.0 and 6.3**: define ON → `EminDeniz99.QuickActions.dll` in the built Standalone player; define OFF → zero package trace in the entire build output (`grep -ri quickactions` = 0 hits) |
| iOS: `.mm` `#if`-wrapped + macro injector (gated) + ungated cleanup (macro + plist strip when OFF) | static + review + **CI define-off export** | ✅ **CI** — the `gate-off` job in `unity-ci.yml` exports the 2022.3 testbed for the iOS Simulator with the define OFF on every code push and requires the `.pbxproj` to carry no `QUICKACTIONS_ENABLED` and Info.plist no marked `UIApplicationShortcutItems`, with the define-ON export from the same run as the positive control (the check fails itself if the control does not fire). Not covered: an *Append* build over a stale project (the cleanup path) — hand-run only. |
| Android: trampoline `<activity>` absent when OFF (never injected + stripper defense-in-depth) | review + **CI define-off APK** + earlier hand-run builds | ✅ **CI** — the same `gate-off` job builds a define-OFF IL2CPP APK in `android-build`'s exact configuration and requires: no trampoline `<activity>` and no `android.app.shortcuts` in the manifest, no `quickactions_*` / `qa_*` / `ic_quickaction_builtin_*` resources, nothing of the package's assembly (image name, namespaces) in the IL2CPP metadata (the define-ON APK is the positive control) — then diffs the two APKs entry by entry (plus the whole-file size), which is the package's **measured footprint**, printed in the job summary and capped at 1 MiB — 144,061 bytes (140.7 KiB) compressed on run 52's APK pair (2022.3, IL2CPP arm64+armv7): two IL2CPP libraries, 31 KiB of metadata, 47 KiB of `libunity.so`, ~10 KB of resources. Hand-proven before CI: real prod Gradle build (define OFF) on 2022.3, re-proven on 2021.3.45f2 and 6000.3.21f1 (2026-07-17). Since 0.7.0 the two plugin `.java` classes (trampoline + bridge, ~20 KB of bytecode) are **gated too**: the ungated stripper deletes the sources Unity stages at `unityLibrary/src/main/java/com/emindeniz99/quickactions/` before Gradle reads the source set, and the job requires **0** dex references to that package on the define-off APK (the define-on count is the control). Through 0.6.x they remained as dead code unless R8 minified them, counted rather than gated. |
| Release-configuration player: Managed Stripping Level **High** + R8 `minifyEnabled` | **CI (`2022.3-release` build + smoke legs)** | ✅ **CI** — first run 2026-09-02 (PR #19 run 64), green. A fourth `android-build` matrix leg builds Testbed2022 through `TestbedBuilder.BuildAndroidPhoneRelease`: no `BuildOptions.Development`, `SetManagedStrippingLevel(Android, High)`, `PlayerSettings.Android.minifyRelease = true`, and the keep rule README.md documents — `-keep class com.emindeniz99.quickactions.** { *; }` in `Assets/Plugins/Android/proguard-user.txt`, checked into all three testbeds, with Publishing Settings ▸ Custom Proguard File (`useCustomProguardFile`) switched on by that same build method — so what is under test is the documented recipe rather than a CI-only variation of it. What that run's APK showed: UnityLinker ran with `--rule-set=Experimental` (the High rule set) and `global-metadata.dat` went from 1,700,348 to 1,176,152 bytes; R8 ran — the development build's four `classes*.dex` collapsed into one, with 15 one-or-two-letter class names where the development APK has none — while `QuickActionsBridge`, `QuickActionsBridge$1` and `QuickActionsTrampolineActivity` kept their names; the APK came out at 14,183,406 bytes against the development build's 23,690,490. The minified APK passed the identical aapt2/manifest/dex assertions, and `android smoke (2022.3-release)` then ran it on the API 30 emulator: `AUTOTEST=add3` registered three shortcuts, and a warm tap plus a post-`force-stop` cold tap each came back as `Performed`. So the documented recipe holds under R8, and stripping High removed nothing the `[Serializable]` DTOs (`QuickActionList` / `QuickActionItem`) need — no `link.xml` was required. Not covered: whether the keep rule is *necessary* (nothing builds minified without it), resource shrinking (`shrinkResources` stays off — that is `android-shrink-verify`'s question), and physical hardware. |

## Sign-off

- **Headless gate (closable without a Unity Editor): GREEN.** `tools~/verify.sh` → **VERIFY: PASS** —
  11 C# configs compile with **0 warnings**, **173 unit tests pass** (`dotnet test`),
  the Android plugin compiles and its Java smoke test passes **150 checks, 0
  failed**, and every asset has a stable `.meta`. Every managed feature has a
  dedicated, intent-encoding test. Reviewed feature by feature across repeated
  adversarial rounds; every confirmed finding was fixed or explicitly
  documented, and **no ship-blocker remains open**.
- **Test inventory (where each number comes from).** 128 distinct C# tests:
  - **71 shared** — `Tests/Editor/QuickActionsApiTests.cs` (65) and
    `QuickActionItemTests.cs` (6). Run by BOTH `dotnet test` and the Unity Test
    Runner.
  - **6 Unity-only** — `Tests/Editor/SerializationTests.cs`. Needs real
    `JsonUtility`, so the headless harness excludes it (see the `Compile Include`
    list in `.verify/QuickActions.Tests.csproj`).
  - **51 headless-only** — `.verify/EditorTests/AndroidStaticLocalizationTests.cs`
    (4), `AndroidKeepRulesTests.cs` (8), `AndroidBuiltInIconsTests.cs` (16),
    `BuiltInIconSetTests.cs` (6) and `StaticBuildPlaceholdersTests.cs` (17).
    Live in the harness because
    the code under test sits in Editor assemblies a Unity test assembly cannot
    reference (the Android post-processor's asmdef is `defineConstraints`-gated
    to `UNITY_ANDROID`; the runtime-referencing test asmdef can't see the Editor
    assembly the placeholder pipeline lives in).

  So `dotnet test` reports **127** (76 + 51) and a Unity Test Runner run reports
  **82** (76 + 6). The measured Test Runner results: **74/74** on 2021.3.45f2,
  2022.3.62f3 and 6000.3.21f1 at the suite size of that day, **76/76** on
  the 2026-09-01 CI run (run 38), and **77/77** on 6000.6.0f1 in run 88
  (2026-09-16), the last one taken before the five `SetList` tests landed — 82
  is not yet a measured number. The `35/35` real-editor runs cited below predate
  every test added from 2026-07-17 onward (cap-reconcile, failed-read/failed-write
  contracts, empty-accepted, and the later waves), so wherever `35/35` appears it
  is a historical measurement, not the current count. The only line not re-run
  at the current suite size is **6.0** (`6000.0.79f1`).
- **Real-Editor gate (2022.3): CLOSED 2026-07-17** in a licensed
  Unity 2022.3.9f1 Editor: package imports with **0 console
  errors**, **Unity Test Runner 35/35**, both menus registered, the managed
  QUICKACTIONS_ENABLED gate proven in **real player builds** (ON → assembly
  present; OFF → zero trace), and the **Android target end-to-end** — a real
  Gradle build produced a **dev APK** (define ON) whose merged manifest carries
  the trampoline `<activity>` and whose assets carry the managed dll, and a
  **prod APK** (define OFF) with **no** trampoline `<activity>`, **no** managed
  dll, and **zero** `quickactions` files (only the dead `.java` as ~4
  unreachable dex strings). This surfaced and fixed a real shipping bug: Unity
  does not merge a loose UPM-package `AndroidManifest.xml`, so the trampoline is
  now injected by a gated build post-processor. The **static-shortcuts baker**
  is also build-proven: a real APK carries `res/xml/quickactions_shortcuts.xml`,
  the launcher `android.app.shortcuts` meta-data, and correctly-escaped string
  resources (validated with deliberately hostile inputs that aapt2 accepted).
  (**35/35** is the historical suite size at that date; a later run on
  **2022.3.62f3** imported clean, passed the Test Runner **74/74**, and built an
  Android player with the trampoline injected.) The iOS target pass and the
  other editor lines, listed as open here on 2026-07-17, have since been done —
  see the Unity 6 and 2021.3 entries below.
- **Unity 6 lines (6.0 and 6.3): CLOSED 2026-07-17** in real licensed
  Unity 6000.0.79f1 and 6000.3.20f1 Editors. For **each**: a fresh project + the package as a `file:` UPM
  dependency **imports with 0 compile errors** on Unity 6, **Unity Test Runner
  35/35**, both `Window ▸ Quick Actions` menus register, and the managed gate is
  proven in **real Standalone builds** (define ON → `EminDeniz99.QuickActions.dll`
  present; OFF → zero `quickactions` trace in the whole build tree). This
  confirms no Unity-6 API deprecation breaks the package. (**35/35** is the
  historical suite size at that date; the suite is 82 in the Test Runner now.)
  The 6.x **Android** Gradle pass (GameActivity era) **has since been run**, on
  `6000.3.21f1`: the player builds with the trampoline `<activity>` injected on
  the `UnityPlayerGameActivity` path, and the define-off build carries no trace
  of it. The same 6.3 run also compiled the generated Xcode project cleanly and
  completed a full **iOS Simulator runtime run**: static shortcuts baked into
  `Info.plist` plus one added at runtime through the C# API both appear on the
  Simulator home screen with their SF Symbol icons, and tapping one
  cold-launches the app with the action id arriving on the C# `Performed` event
  (confirmed in SpringBoard's own log and the app console). What the device
  matrix still covers on this line is behavior on real hardware.
- **Unity 2021.3: VERIFIED (2021.3.45f2) — and it found a real bug.** The
  declared minimum is now proven in a real Editor: **74/74 tests pass**, an
  Android player builds with the trampoline `<activity>` injected on the old
  `UnityPlayerActivity` path, the same build with the define removed contains
  **no trace** of it, and the generated Xcode project compiles with
  `xcodebuild` against the device SDK with **zero warnings from
  `QuickActions.mm`**.

  The first attempt did not compile: `SystemLanguage.Hindi` (added in Unity
  2022.2) was used ungated in the localization mapping, so the package had
  never been compilable on its own declared minimum. It is now behind
  `UNITY_2022_2_OR_NEWER`.

  The reason nothing caught this earlier is worth keeping: the stub harness's
  `SystemLanguage` enum mirrored a NEWER Editor than the declared minimum
  (it included `Hindi = 42`), so all nine compile configs and every CI run went
  green against an API 2021.3 does not have. The stub now mirrors the
  **minimum**; anything newer belongs behind a `UNITY_x_OR_NEWER` gate and is
  verified in a real Editor, not in the harness.

  **The 2021.3 Simulator has not been tried.** Unity 2021.3's iOS support ships
  a simulator runtime for **x86_64 only** (`baselib-amd64.a`; every arm64
  library in that install is a device build, and nothing in it is named
  `*sim*`). That alone does not rule it out on Apple silicon: CI's 2022.3 and
  Unity 6 Simulator apps were x86_64-only until the ARM64 switch on
  2026-09-16. In run 77, SpringBoard's tap cold-started them on the iOS 18.6
  and 26.5 simulators of the arm64 macOS 15 and 26 runners, and run 78 passed
  on the same legs. The iOS 27 simulator does refuse an x86_64-only app (run
  76). Whether a 2021.3 player installs and runs there is unknown. For
  contrast, Unity 6.3 ships `libiPhone-lib-sim-arm64`, `-sim-x64` and
  `-sim-x64arm64`, so a native arm64 Simulator app is possible on that line,
  where the Simulator run described above was done (Unity added arm64
  Simulator support in Unity 6 and has said it will not backport it to 2021
  LTS; 2022.3 does ship arm64 simulator libraries). So far the 2021.3 runtime
  path is covered by the device gate, not by a Simulator run; its build-time
  path (post-processor, Info.plist, Xcode compile of the plugin) IS verified
  above.

  **Licensing note for anyone reproducing this:** `2021.3.45f2` is the newest
  2021.3 build a Personal/Pro licence can run. Later patches (`.46f1` onward,
  through `.58f1`) are **Extended LTS** and require Industry or Enterprise —
  the Editor refuses to launch with `com.unity.editor.access.xlts` missing.
  Unity's public release API lists only `.45f1` and `.45f2` for this line,
  which is the cheapest way to tell before downloading ~10 GB.
- **Device gate: PARTLY OPEN — one Android handset, nothing on iOS.** The 2026-08-07
  Moto G Play run (below) confirmed static shortcuts on a cold install, dynamic
  `Add` and the same-id collision rule, and a 2026-09-17 tap on the same handset
  arrived as `Performed`; which of cold and warm that tap was, and every iPhone
  check, remain undone. The rest of this bullet is what is still missing on either
  platform.** Everything marked ⏳ above needs each claimed Unity line (2021.3,
  2022.3, 6.0, 6.3 — full pass on all) + an iOS device (via macOS/Xcode) + an
  Android API-25+ device. Editor coverage so far: **2022.3.9f1** — managed gate
  + real Android APKs (trampoline injection dev/prod + static-shortcuts baker);
  **2022.3.62f3** — import 0 errors, Test Runner **74/74**, Android player build
  with the trampoline injected (`UnityPlayerActivity` path); **6.0.79f1** and
  **6.3.20f1** — managed gate + tests + menus; **6000.3.21f1 (6.3)** — Test
  Runner 74/74, Android build on the `UnityPlayerGameActivity` path, define-off
  build clean, Xcode compile clean, **plus a full iOS Simulator runtime run**
  (static shortcuts from `Info.plist` and one added at runtime both on the
  Simulator home screen with their SF Symbol icons; tapping one cold-launches
  the app and the id arrives on `Performed`); **2021.3.45f2** — 74/74, Android
  trampoline injected / absent without the define, and a clean `xcodebuild`
  compile of the generated Xcode project (see above). The one remaining gap is
  **physical-device taps on both platforms** — the true blocker to a `1.0.0`
  "production-ready" stamp.

### Exact remaining steps to close the device gate

Steps 1 and 2 below are **DONE** for `2021.3.45f2` and `6000.3.21f1`, and the
iOS runtime path is done on the Simulator (see the Editor-coverage list above).
What is left is physical hardware.

1. ~~Open the package in EACH claimed line; switch to iOS + Android targets →
   confirm 0 console errors and that the gated Editor asmdefs'
   `precompiledReferences` resolve.~~ Done on 2021.3, 2022.3 (`.62f3`) and 6.3;
   6.0 was covered by the earlier Editor runs.
2. ~~Dev build (define ON) + prod build (define OFF) on each platform; diff the
   output for `QuickActionsTrampolineActivity`.~~ Done on 2021.3 and 6.3:
   present with the define, absent without it, in the built APK's manifest.
   (On 2022.3.62f3 only the define-ON half was rebuilt; the define-OFF half
   there is the earlier 2022.3.9f1 prod APK.)

   Note for whoever repeats this: the define must be flipped in a **separate
   Editor invocation** from the build. The package refuses to build otherwise
   — the Editor assemblies would still carry the define and the player would
   quietly keep the dev-only pieces, which is exactly the false "no trace"
   result this check exists to prevent.
3. On a physical device: cold + warm taps, static + dynamic shortcuts, both
   OSes. The Android half is scripted in
   [`tools~/device-smoke/`](https://github.com/emindeniz99/unity-quick-actions/blob/main/tools~/device-smoke/README.md); iOS is manual (no
   adb analog).

   **Android, partially closed 2026-08-07** — Moto G Play 2024 (Android 14,
   arm64), sideloaded APK built from `Examples~/Testbed2021` with 2021.3.45f2,
   IL2CPP, `arm64-v8a` + `armeabi-v7a`. Confirmed on hardware:
   - **Static shortcuts on a cold, never-opened install**: long-pressing the
     icon straight after installing showed all three baked shortcuts. This is
     the manifest-merge + `res/xml/quickactions_shortcuts.xml` path, which no
     simulator or stub run had ever exercised.
   - **Dynamic add**: "Add 3 shortcuts" and "Add 'settings'" both published.
   - **Same-id collision, exactly as documented** in README "Static shortcuts"
     ("on Android the colliding dynamic item is dropped"): `new_game`
     and `continue` exist in both the static and dynamic sets, and the launcher
     kept the *manifest* entries while the dynamic duplicates were dropped —
     the remaining slots went to the dynamic-only `daily` and `settings`, with
     static `daily_reward` pushed out by the launcher's four-item cap.
   - **Android renders the long label** (our `Subtitle`), not the short one, so
     the popup reads "Start a fresh run" rather than "New Game" — the README's
     opening screenshot caption and the `Subtitle` row of the field table both
     say so, and it is worth knowing when authoring labels for Android.

   **Tap delivery, closed 2026-09-17** — same handset, the
   `quickactions-demo-apk-2022.3` artifact from CI. Long-pressing the icon and
   tapping the runtime-added `daily` row ("Claim today", the long label Android
   renders) delivered the id into the game as `Performed`. Every earlier tap
   observation was an emulator's or the iOS Simulator's.

   Still open on Android: **which launch state that tap was**. The run did not
   record whether the app had been force-stopped, so cold and warm delivery are
   not distinguished on hardware — the emulator smoke asserts each separately,
   and the hardware run covers one of them without saying which. Re-running it
   twice, once after `adb shell am force-stop`, would close it.

Until step 3 passes on both platforms, ship honestly as a **`0.x`
pre-device-validation release** (the first public one is `0.4.0`, tagged and
released 2026-08-07 with the `.unitypackage` attached), not `1.0.0`.
