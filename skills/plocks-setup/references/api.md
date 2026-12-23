# Setup reference

The source package manifest is authoritative for ranges and optional peers. The table below summarizes the current `@plocks/ui` contract; use `npx expo install` to choose SDK-compatible native versions.

## Required peers

| Package | Why |
| --- | --- |
| `react`, `react-native` | Runtime and renderer |
| `react-native-reanimated` | Animation engine |
| `react-native-safe-area-context` | Inset-aware overlays and layout |
| `react-native-svg` | Icons and visual components |

The built-in `Icon` glyphs ship inside `@plocks/ui`. `@tabler/icons-react-native` is not a peer; install it only to use additional Tabler icons of your own.

Reanimated 4 also needs `react-native-worklets` and the Worklets Babel plugin, last in the plugin list.

`@plocks/ui` is ESM-only: use `import` through a React Native or Expo bundler. `require('@plocks/ui')` is not supported.

## Optional peers

The current manifest marks these optional: `@react-native-async-storage/async-storage`, `@react-native-community/netinfo`, `@react-native-masked-view/masked-view`, `@shopify/flash-list`, `expo-clipboard`, `expo-document-picker`, `expo-file-system`, `expo-haptics`, `expo-image-manipulator`, `expo-linear-gradient`, `expo-navigation-bar`, `expo-sensors`, `expo-sharing`, `expo-status-bar`, `expo-video`, `react-native-gesture-handler`, and `react-native-worklets`. Install only those needed by the components and platforms in the app. For example, FlashList supplies virtualization, masked-view supplies native gradient text, and Expo document picker supplies native file selection. Five were added in 0.5.0: `expo-file-system` and `expo-sharing` for `DownloadTrigger`, `expo-image-manipulator` for `ImageCropper`, `expo-sensors` for `Tilt`, and `@react-native-community/netinfo` for `useNetwork`. Without them the web paths still work, and the native paths report what to install or fall back.

## Provider

```tsx
import { PlocksProvider } from '@plocks/ui';

<PlocksProvider themeModeConfig={{ initialMode: 'auto' }}>
  <App />
</PlocksProvider>
```

The root provider supplies the theme, overlays, i18n, safe area, haptics, direction, and reduced-motion context. `withSafeAreaProvider` defaults to `true`. A nested `PlocksProvider` scopes a theme to its subtree without remounting app-level services. It also mounts a `ToastProvider`, configured by `toast` (`toast={false}` leaves it out). `DialogProvider` is opt-in and belongs inside the root provider, with one `<DialogRenderer />` inside it.

`ThemeModeConfig` accepts an initial mode (`'auto' | 'light' | 'dark'`) and optional synchronous persistence `{ get, set }`. On web, the default storage key is `plocks-theme-mode`; the resolved scheme is stamped as `data-plocks-color-scheme` on `<html>`, and manual choices use `plocks-light` or `plocks-dark` classes. Keep the pre-hydration script consistent with these names.

## Consumer Jest configuration

```json
{
  "preset": "jest-expo",
  "resolver": "react-native-worklets/jest/resolver.js",
  "transformIgnorePatterns": [
    "/node_modules/(?!(.pnpm|react-native|@react-native|@react-native-community|expo|@expo|@plocks|@tabler/icons-react-native))"
  ]
}
```

Adapt the transform allowlist to the native dependencies used by the app. Keep the Worklets resolver when using Reanimated 4.

## Source references

- [UI manifest](https://github.com/platform-blocks/plocks/blob/HEAD/packages/ui/package.json)
- [Expo Router template](https://github.com/platform-blocks/expo-template)
- [Minimal Expo template](https://github.com/platform-blocks/expo-min-template)
- [Getting started](https://plocks.dev/getting-started/)
