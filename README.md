# @rific/scanner

Full-screen barcode scanner with animated overlays, pinch zoom, timeout ring, and scan tracking for React Native. Uses `expo-camera` for barcode scanning when injected.

**[Overview](https://rific.jaydeaton.com/packages/scanner)**: an info page in the Rific Starter showcase, since this is an optional package with no runnable demo there.

## Installation

```sh
npm install @rific/scanner @rific/core @rific/timer react-native-gesture-handler react-native-worklets react-native-svg expo-camera
```

Optional (for richer UI):
```sh
npm install react-native-paper react-native-safe-area-context
```

None of `expo-camera`, `react-native-paper`, or `react-native-safe-area-context` are auto-detected. Configure them once, near your app root: every `<Scanner>` picks them up automatically, with nothing to repeat per screen:

```tsx
import { configureScanner } from '@rific/scanner'
import * as ExpoCamera from 'expo-camera'
import * as RNPaper from 'react-native-paper'
import * as SafeAreaContext from 'react-native-safe-area-context'

configureScanner({ camera: ExpoCamera, paper: RNPaper, safeArea: SafeAreaContext })
```

Or mount `ScannerProvider` instead: it's a thin wrapper that just calls `configureScanner()` for you, for consistency with how the other `@rific` packages configure their own optional integrations:

```tsx
import { ScannerProvider } from '@rific/scanner'

<ScannerProvider camera={ExpoCamera} paper={RNPaper} safeArea={SafeAreaContext}>
  {/* your app */}
</ScannerProvider>
```

Either way, this is one-time setup, not reactive state: call it once, before your first `<Scanner>` renders. Omit any of the three and you get a working fallback for just that one: no camera feed (a plain colored view instead), a simple fallback dot instead of Paper's icon buttons, and a fixed iOS-style top padding instead of real device insets.

`camera`/`paper`/`safeArea` are also available as per-instance props on `<Scanner>`, for the rare case where one particular screen needs something different from the configured default: a prop always overrides the configured value. `getScannerConfig()` returns what was configured (a `ScannerConfig`, `{ camera?, paper?, safeArea? }`).

## Usage

```tsx
import { Scanner } from '@rific/scanner'

<Scanner
  accentColor='#6200ee'
  autoScan
  timeout={30}
  onScan={({ data, type }) => console.log(data, type)}
  onClose={() => navigation.goBack()}
  onSound={() => playBoop()}
  onVibrate={() => vibrate()}
  onTimeout={() => navigation.goBack()}
/>
```

### With custom menu

`renderMenu` accepts a plain `ReactNode` rendered in the header. To let it toggle facing/torch, manage that state yourself and pass it back into `Scanner` via the `facing`/`torch` props:

```tsx
import { useState } from 'react'
import { Scanner } from '@rific/scanner'

const [facing, setFacing] = useState<'front' | 'back'>('back')
const [torch, setTorch] = useState(false)

<Scanner
  onScan={handleScan}
  facing={facing}
  torch={torch}
  renderMenu={
    <MyMenu
      facing={facing}
      onFacingToggle={() => setFacing(facing === 'back' ? 'front' : 'back')}
      torch={torch}
      onTorchToggle={() => setTorch(!torch)}
    />
  }
/>
```

## Props

| Prop | Type | Default | Description |
|---|---|---|---|
| `onScan` | `(result: ScanResult) => void` | required | Called with `{ data, type }` for each captured scan |
| `accentColor` | `string` | `'#6200ee'` | Color for overlays, timer ring, and buttons |
| `autoScan` | `boolean` | `true` | Auto-capture on detect; `false` = manual press |
| `backgroundColor` | `string` | `'black'` | Camera background color |
| `barcodeTypes` | `string[]` | all | Barcode types to detect (e.g. `['qr', 'ean13']`) |
| `camera` | `CameraModule` | `configureScanner()`'s value | Overrides the configured `camera` for this one instance. See [Installation](#installation). |
| `captureIcon` | `IconSource` | | Icon for the capture button (string, `ImageSourcePropType`, or `(props: { color, size }) => ReactNode`) |
| `children` | `ReactNode` | | Rendered over the camera |
| `closeIcon` | `IconSource` | | Icon for the close button |
| `disabledScanValues` | `string[]` | | Values to show as already-scanned (checked state) |
| `disabledScanValueSet` | `ReadonlySet<string>` | | Set version of `disabledScanValues` (preferred for large lists) |
| `facing` | `'front' \| 'back'` | `'back'` | Which camera to use |
| `mode` | `'scan' \| 'photo'` | `'scan'` | `'scan'` detects barcodes; `'photo'` turns the capture button into a shutter that calls `onPhoto` |
| `onClose` | `() => void` | | Shows a close button; called on press |
| `onDisabledScan` | `(value: string) => void` | | Called when a disabled value is pressed |
| `onPermissionDenied` | `() => void` | | Called when camera permission is denied |
| `onPhoto` | `(photo: PhotoResult) => void` | | Called with the captured photo when `mode='photo'` |
| `onSound` | `() => void` | | Called on successful scan; play a sound here |
| `onTimeout` | `() => void` | | Called when the timeout ring completes |
| `onVibrate` | `() => void` | | Called on successful scan; trigger haptics here |
| `paper` | `ScannerPaperModule` | `configureScanner()`'s value | Overrides the configured `paper` for this one instance. See [Installation](#installation). |
| `pictureOptions` | `PictureOptions` | | Options passed to `takePictureAsync` when `mode='photo'` |
| `renderCapture` | `(handlers: { onPress, onPressIn, onPressOut }) => ReactNode` | | Fully custom capture button; receives the press handlers to wire up |
| `renderClose` | `(handlers: { onPress }) => ReactNode` | | Fully custom close button; receives the press handler to wire up |
| `renderMenu` | `ReactNode` | | Custom content rendered in the header (e.g. a menu of torch/facing controls) |
| `safeArea` | `SafeAreaModule` | `configureScanner()`'s value | Overrides the configured `safeArea` for this one instance. See [Installation](#installation). |
| `scanIcon` | `IconSource` | the type's | Icon shown on every unscanned overlay target. Without it, each code gets the icon for its type: `qrcode` for a QR or Aztec code, `data-matrix` for a Data Matrix, and `barcode` for the rest |
| `scanIconForType` | `(type: string) => IconSource \| undefined` | | Picks an unscanned target's icon from its code's type (expo-camera's, `qr`, `ean13`), ahead of `scanIcon` |
| `scanTimeout` | `number` | `0` | Seconds before a scanned value reverts to unscanned; `0` = never |
| `scannedIcon` | `IconSource` | | Icon shown on an already-scanned overlay target |
| `style` | `ViewStyle` | | Style for the camera view |
| `timeout` | `number` | `0` | Seconds before `onTimeout`/`onClose` fires; `0` = no timeout |
| `torch` | `boolean` | `false` | Whether the torch/flashlight is enabled |

## Scan overlays

Each code the camera reports gets a box around it. Each report's bounds are smoothed (a One Euro filter: hard while the code holds still, so the box doesn't wobble with the camera's noise, and lightly while it moves, so the box keeps up), and the box glides to them over a little longer than the time since the code's last report, so it moves steadily with the camera on iOS (every frame) and Android (as fast as ML Kit reads). Once the camera stops reporting a code, its box waits a few reports' worth (80 to 400ms, depending on how often that code was reported) and fades out. Every overlay animation runs on the native driver, so a busy JS thread doesn't stall the box. Tapping a box reads its code again.

### `useScanOverlays`

The same boxes, for an app that renders its own camera view instead of `Scanner`. It takes the overlay props from the table above (`onScan`, `accentColor`, `autoScan`, `disabledScanValues`, `disabledScanValueSet`, `onDisabledScan`, `onSound`, `onVibrate`, `paper`, `scanIcon`, `scanIconForType`, `scanTimeout`, `scannedIcon`), plus `onCapture`, called after each scan is reported (`Scanner` starts its timeout ring there). It doesn't read `configureScanner()`'s value, so pass `paper` (`getScannerConfig().paper`, say) for Paper's icon buttons.

```tsx
import { useScanOverlays } from '@rific/scanner'
import { CameraView } from 'expo-camera'

const { handleScan, handlePress, resetScans, scanInView, scanNodes } = useScanOverlays({ onScan, autoScan: false })

<Pressable style={StyleSheet.absoluteFill} onPress={handlePress}>
  <CameraView style={StyleSheet.absoluteFill} onBarcodeScanned={handleScan} />
  {scanNodes}
</Pressable>
```

- `handleScan` takes expo-camera's barcode reports, and draws and follows a box for each code.
- `scanNodes` are the boxes, positioned in the camera view's coordinates, so render them over it in the same frame.
- `handlePress` reads every code in view that can be read, for a manual capture (`autoScan: false`); with `autoScan` on, it does nothing.
- `scanInView()` reads every code in view right away, in either mode and past any `scanTimeout` hold, the same as tapping each one's box (a disabled value goes to `onDisabledScan`). For a scan button that should always read what's in front of it.
- `resetScans()` clears every box and every scanned mark.

### `buildDisabledScanValueSet`

Builds `disabledScanValueSet` from your own records, skipping empty values and duplicates, and stopping once `limit` values are in (no limit by default):

```ts
import { buildDisabledScanValueSet } from '@rific/scanner'

const disabledScanValueSet = useMemo(() => buildDisabledScanValueSet(items, { getValues: (item) => [item.barcode, item.altBarcode] }), [items])
```

`getValues` can return one string, an iterable of them, or `null`/`undefined` for a record with none.

## ScanResult

```ts
type ScanResult = {
  data: string   // barcode value
  type: string   // barcode format (e.g. 'QR', 'EAN13')
}
```

## PhotoResult

```ts
type PhotoResult = {
  uri: string
  width: number
  height: number
  base64?: string
}
```

## PictureOptions

```ts
type PictureOptions = {
  quality?: number
  base64?: boolean
  exif?: boolean
  skipProcessing?: boolean
}
```

## Peer dependencies

Required:
- `@rific/core >= 0.5.0`
- `@rific/timer >= 0.3.0`: draws the timeout ring
- `react >= 19.0.0`
- `react-native >= 0.76.0`
- `react-native-gesture-handler >= 2.0.0 < 4.0.0`: 2.x or 3.x, so Expo SDK 58 apps (gesture-handler 3.3) are covered
- `react-native-worklets >= 0.5.0`
- `react-native-svg >= 15.0.0`

Optional, none are auto-detected: configure them via `configureScanner()`/`ScannerProvider` (see [Installation](#installation)):
- `expo-camera >= 55.0.0`: barcode scanning; without it the camera renders as a blank view
- `react-native-paper >= 5.0.0`: richer scan-overlay icon buttons; without it falls back to a plain dot
- `react-native-safe-area-context >= 5.0.0`: proper notch/safe area handling; without it falls back to a fixed iOS top padding

---

Made by [Infinite Token](https://www.infinitetoken.com), the team behind [Lumber](https://lumber.infinitetoken.com): end-to-end encrypted logging.
