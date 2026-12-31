# CLAUDE.md

This file provides guidance to Claude Code when working in this repository.

# @rific/scanner

Full-screen barcode scanner for React Native - animated scan overlays, pinch-to-zoom, a capture timeout ring, and per-value scan tracking (auto-scan or manual capture, with a disabled-value set for "already handled" items).

Part of the `@rific` package ecosystem. Published at https://www.npmjs.com/package/@rific/scanner.

## Commands

```bash
npm run lint         # ESLint
npm run fix          # ESLint --fix
npm run build        # tsup, outputs CJS + ESM + types to dist/
npm run build:watch  # tsup --watch
npm test             # Jest (89 tests)
npm run test:watch   # Jest in watch mode
npm run typecheck    # TypeScript type check (tsc --noEmit)
npm run verify       # lint + test + typecheck + build, in that order
```

Always run `npm run lint` before finishing any task.

## Release

Tag-based, using npm trusted publishing (OIDC, no token required):

```bash
npm run release:patch   # npm version patch && git push --follow-tags (or release:minor / release:major)
```

`preversion` runs `npm run verify` first. `prepublishOnly` runs `npm run build`. The `publish.yml` workflow fires on `v*` tags and delegates to the shared reusable workflow (`infinitetoken/Workflows/.github/workflows/npm-publish.yml@v1`) with `id-token: write` permission for OIDC trusted publishing. `ci.yml` runs on every PR and push to `main` via the shared `npm-ci.yml` reusable workflow, which runs `npm run verify`.

## Architecture

```
src/
  index.ts                       - all public exports
  types.ts                       - hand-written structural mirrors of expo-camera/react-native-paper/react-native-safe-area-context's types (peer-optional injection pattern, see below), plus BarcodeScanResult/ScanResult/PhotoResult/PictureOptions
  Scanner.tsx                    - main component: camera view (or plain fallback view), pinch-to-zoom gesture, permission handling, capture button (photo or scan mode), timeout ring (`@rific/timer`); delegates scan/overlay state to useScanOverlays
  useScanOverlays.tsx            - hook: per-value scan animation state, auto-scan vs. manual-capture handling, disabled-value suppression, following each report and fading out stale overlays (see Scan overlays); returns handlePress/handleScan/resetScans/scanInView/scanNodes (`scanInView`, 0.7.0, reads every code in view past any hold in either mode, like tapping each box: SlingScan's scan button. 0.7.0 also fixed `resetScans()`, which replaced its timer and animation records, so the unmount cleanup, holding the old ones, left the timers of every code scanned after a reset running once the scanner was gone)
  Scan.tsx                       - one scan overlay: a full-screen box-none layer whose corners, icon and touch area are each moved into place with transforms; cross-fades between a scan icon and a check icon on press; memoized
  Bounds.tsx                     - the four corner brackets, each translated to its corner of the box
  place.ts                       - `place()`: the translate transform that puts a fixed-size square at a fraction along a box's animated origin, width and height
  smooth.ts                      - `smoother()`: a One Euro filter for one value, which useScanOverlays runs each report's bounds through
  scanIcon.ts                    - `defaultScanIcon()`: a code's box icon by type when the app gives none (`qrcode` for QR and Aztec, `data-matrix`, else `barcode`); `scanIconForType` overrides it per type
  buildDisabledScanValueSet.ts   - utility: builds a Set<string> of "treat as already scanned" values from an arbitrary item list + accessor, with an optional size limit
  ScannerConfig.tsx              - module-level mutable config (camera/paper/safeArea injections) via configureScanner()/getScannerConfig(), plus a ScannerProvider wrapper that calls configureScanner() synchronously during render
  __mocks__/
    expo-camera.ts                       - jest mock: CameraView stub, useCameraPermissions returning granted
    react-native-gesture-handler.ts      - jest mock: GestureHandlerRootView/GestureDetector passthrough, no-op Gesture.Pan/Pinch chain
    react-native-svg.ts                  - jest mock: Svg/Circle/G/Defs/Rect/Stop/ClipPath stubs
    react-native-worklets.ts             - jest mock: scheduleOnRN calls its function synchronously
    react-native.ts                      - jest mock: Animated (Value/ValueXY/add/multiply/timing/spring/parallel), Easing, StyleSheet, Platform, View/Text/Pressable/TouchableOpacity stubs
  __tests__/
    Scan.test.tsx
    Scanner.test.tsx
    ScannerConfig.test.tsx
    buildDisabledScanValueSet.test.ts
    useScanOverlays.test.tsx
    moduleShapes.typecheck.ts  - compile-time-only check that the real peer modules structurally satisfy types.ts's local mirrors; not a runtime test, always shows 0% in coverage (no exclude needed anymore - see Testing)
```

## Scan overlays (2026-11-15)

The box around each code follows the camera on the native driver and fades out soon after the code leaves view. Until 0.6.4 it sprang after each report on the JS driver (`Animated.spring`'s default, about 100ms behind a moving code plus overshoot, and every frame a layout commit from the JS thread), and stayed 250ms after the last report, then vanished.

- **Following:** each report starts a linear `Animated.timing` toward the code's smoothed bounds, lasting 1.25 times the code's report interval (33 to 150ms). The interval is a running average (each gap counts a quarter), so a few reports arriving together after the JS thread was busy don't shrink the glide to a snap, and the glide outlasts the gap so the box is still moving when the next report comes instead of stopping to wait for a late one. iOS reports every frame (AVFoundation, about 33ms) and Android as fast as ML Kit reads.
- **Smoothing (0.6.5):** a camera's bounds wobble a few points every report even while the code holds still, and 0.6.4's glide went to each report's exact bounds, so on a phone the box shook. Each report now goes through a One Euro filter (`smooth.ts`; Casiez, Roussel and Vogel, 2012): exponential smoothing whose cutoff rises with the value's speed, so a still code's box holds still and a moving one's keeps up. The box's center (`beta` 0.03) and size (`beta` 0.01, since a size changes slowly and iOS's 1D codes wobble most in height) are filtered separately, all with a 1Hz minimum cutoff, and reports under 8ms apart count as 8ms. Tuned on a simulation of noisy 30Hz reports with missed frames and bunched deliveries, drawn at 120Hz (4pt of noise): the box moves 0.3pt a frame while the code holds still, against 1.2pt for 0.6.4 and 0.2pt for 0.6.3's spring, and trails a code sweeping 300pt (peaking at 900 and at 1500pt a second) by about 49pt on average, against 36pt for 0.6.4 and 80pt for the spring. Not run on a simulator or a phone yet: the noise a real camera adds is the open question.
- **Fading:** after a code's last report the box waits 2.5 reports' worth (80 to 400ms; 250ms for a code reported only once), then fades over 100ms and is removed. A report during the fade brings it back in full. expo-camera sends nothing when a code leaves view, so this timer is the only signal.
- **Transforms only:** the native driver can't animate width, height, top or left, so `Scan` is a full-screen `box-none` layer, and the corners, the icon and a 100pt touch square scaled to the box are each translated into place (`place.ts`, `Animated.add`/`multiply`, all native-supported).
- **Touch:** the scaled square is the only thing that takes a touch. The press goes to the full-screen `TouchableOpacity` around it (`accessible={false}`, `pointerEvents: 'box-none'` in its style), which dims the whole box. The responder being full-screen matters: Pressability measures the responder to decide whether a moving finger left it, and a native-driven transform isn't in the shadow tree, so measuring the square would miss. The square carries the accessibility role and an `activate` action. A code with no bounds (iOS's ZXing types: PDF417, Code 39, Codabar) gets no square: scaled to nothing, it could catch taps in the screen's top-left corner.
- **Checked on the iOS 27 simulator (2026-11-15),** in a SlingScan debug build with this source copied into its `node_modules` and a temporary harness feeding `handleScan` a 160pt QR code every 33ms: still for 1.5s, moving in a circle for 1.5s, gone for 1.5s. Measured frame by frame from a screen recording:
  - **Following:** 5 to 8pt per frame while the code moved, its own speed, with no jumps, overshoot or stalls, and no drift while it held still.
  - **Fading:** the box held about 85ms after the last report, faded over about 65ms and was gone, three times out of three, and came straight back with the code.
  - **Touch:** a press dimmed the box to `TouchableOpacity`'s 0.2 while it kept following the code under the finger, and the release read the code (SlingScan's "Already scanned" toast 0.2s later; none in 12s without a tap).
  - **Not checked yet:** Android (its report rate is ML Kit's), and a real camera on either platform.

## Public API

From `src/index.ts`:

- `Scanner`, `ScannerProps` - the main component
- `useScanOverlays`, `UseScanOverlaysOptions`, `UseScanOverlaysResult` - the overlay/scan-state hook, for consumers who want to build their own camera UI around it
- `configureScanner`, `getScannerConfig`, `ScannerConfig`, `ScannerProvider`, `ScannerProviderProps` - one-time peer-module injection (camera/paper/safeArea)
- `buildDisabledScanValueSet`, `BuildDisabledScanValueSetOptions` - builds the `disabledScanValueSet` passed to `Scanner`
- `CameraModule`, `CameraPermissionResult`, `IconSource`, `PhotoResult`, `PictureOptions`, `SafeAreaModule`, `ScannerPaperModule`, `ScanResult` (types only)

## Peer Dependencies

- `react` >=19.0.0, `react-native` >=0.76.0 - required
- `@rific/core` >=0.5.0 - required. `createModuleConfig()` backs `configureScanner()`/`getScannerConfig()`, and `useWorkletCallback`/`callWorkletCallback` carry the pinch zoom back to JS (a direct `scheduleOnRN(setZoom)` kept every Scanner ever mounted in memory)
- `react-native-gesture-handler` >=2.0.0 <4.0.0 - required. Pinch-to-zoom (`Gesture.Pinch()`, the builder API that 3.x deprecates; see TODO.md). The cap was raised from <3.0.0 on 2026-10-18 so Expo SDK 58 apps (gesture-handler 3.3) can use it
- `@rific/timer` >=0.3.0 - required. Its `Timer` is the timeout ring around the capture button. Until 2026-12-30 this package had an older copy of it (`TimerRing.tsx`)
- `react-native-svg` >=15.0.0 - required, by `@rific/timer`, whose floor this is. Nothing here imports it
- `react-native-worklets` >=0.5.0 - required. Schedules the pinch gesture's zoom updates back onto the JS thread (`scheduleOnRN`)
- `expo-camera` >=55.0.0 - optional (`peerDependenciesMeta`). Injected via `camera` prop/config for the live camera feed and permission handling; omit to render a plain colored view with no camera
- `react-native-paper` >=5.0.0 - optional. Injected via `paper` prop/config to render scan-overlay icons as real Paper `IconButton`s instead of a plain fallback dot
- `react-native-safe-area-context` >=5.0.0 - optional. Injected via `safeArea` prop/config for real device inset handling; omit to fall back to a fixed iOS-style top padding

None of the three optional peers are auto-detected at the module level - Metro doesn't rewrite a `require()`-in-`try/catch` into its module graph inside an ESM build, so they're injected explicitly via props/config instead (see `types.ts`).

## Testing

- Framework: Jest (`@infinitetoken/jest-config/react-native`), jsdom environment
- Mocks in `src/__mocks__/` for `expo-camera`, `react-native-gesture-handler`, `react-native-svg` (for `@rific/timer`'s real `Timer`), `react-native-worklets`, `react-native`
- 85 tests across 6 suites (`Scan.test.tsx`, `Scanner.test.tsx`, `ScannerConfig.test.tsx`, `buildDisabledScanValueSet.test.ts`, `smooth.test.ts`, `useScanOverlays.test.tsx`)
- Coverage floor meets the fleet's 70% default on all four metrics with real margin - measured 98.29/93.14/98.3/98.81% (statements/branches/functions/lines) as of 2026-08-30, including `moduleShapes.typecheck.ts`'s always-0% lines in the denominator; `Scanner.tsx` and `useScanOverlays.tsx` are the weakest-tested files (both still short of 100% branch coverage). No local `collectCoverageFrom`/`coverageThreshold` override - the shared preset's defaults are enough now that coverage has real margin.
- `moduleShapes.typecheck.ts` is a compile-only structural check (`tsc --noEmit` catches drift between `types.ts`'s local mirrors and the real peer modules) - it has no runtime assertions and doesn't match `testMatch`, so it always shows 0% in the coverage report; a local `collectCoverageFrom` exclude used to hide it from the aggregate when coverage was lower, but it's gone now - the file's permanent 0% no longer drags the aggregate below the 70% floor on any metric. (An in-file `/* istanbul ignore file */` was considered as an alternative - tested directly and confirmed it does **not** work in this fleet's setup: files transformed via `ts-jest`, not `babel-jest`, never pass through the Babel pipeline that honors istanbul directives, so the file still reports 0% either way.)

## Code Style

Enforced by ESLint + Prettier, run `npm run lint` before finishing any task.

**Prettier config:**
- Single quotes, JSX single quotes
- No semicolons
- No trailing commas
- Print width: 1000 (effectively disabled)

**ESLint rules (warnings unless noted):**
- `simple-import-sort` - imports and exports must be sorted
- `react-native/no-inline-styles` - no inline style objects
- `react-native/no-unused-styles` - no unused StyleSheet entries
- `no-console` - no console statements
- `@typescript-eslint/no-unused-vars` - `varsIgnorePattern`/`argsIgnorePattern`/`caughtErrorsIgnorePattern: '^_'` (unused vars/args/caught errors prefixed `_` are allowed)
- `@typescript-eslint/no-explicit-any` - off in `__tests__/`/`__mocks__/`; on in `src/` proper. `Scanner.tsx` and `Scan.tsx` disable it file-wide (camera ref, gesture event casts, icon resolution); `types.ts` disables it inline just for `CameraView`'s `ComponentType<any>`
- `react-hooks/rules-of-hooks` - error, not a warning
- `react-hooks/exhaustive-deps`, `react-hooks/refs`, `react-hooks/immutability`, `react-hooks/preserve-manual-memoization`, `react-hooks/set-state-in-effect`
- `package-json/order-properties`, `package-json/sort-collections` - on `package.json` itself

`tsconfig.json` sets `noUnusedLocals: false` (all other strict overrides removed) - the one genuinely load-bearing exception, needed for `moduleShapes.typecheck.ts`'s deliberately-unused `const` type-constraint declarations; TypeScript doesn't honor an eslint-style `_`-prefix exemption for `noUnusedLocals`.
