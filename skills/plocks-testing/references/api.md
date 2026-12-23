# plocks testing — configuration reference

Derived from the plocks repository's own test setup
(`packages/ui/jest.config.cjs`, `jest.web.config.cjs`, `jest.setup.cjs`,
`jest.web.setup.cjs`) and the starter templates' Jest configuration.

## Native tests (jest-expo)

```json
{
  "preset": "jest-expo",
  "resolver": "react-native-worklets/jest/resolver.js",
  "transformIgnorePatterns": [
    "/node_modules/(?!(.pnpm|react-native|@react-native|@react-native-community|expo|@expo|@plocks|@tabler/icons-react-native))"
  ]
}
```

Dev dependencies: `jest`, `jest-expo`, and either `react-test-renderer`
(what the templates use) or `@testing-library/react-native`. Match
`react-test-renderer` to the installed React version.

Add `@shopify/flash-list`, `react-native-svg`, `react-native-gesture-handler`
and any other untranspiled native package the app imports to the allowlist.

### What the plocks repository does differently

The library's own native suite uses `@react-native/jest-preset` with the node
test environment and mocks three peers in its setup file:

| Module | Replaced with |
| --- | --- |
| `react-native-reanimated` | An internal mock: shared values persist across renders, `withTiming(to)` is `to`, completion callbacks fire at once |
| `react-native-gesture-handler` | Every handler and button is a `View` |
| `react-native-svg` | Every element is a `View` that keeps its props |

None of these mocks is published with `@plocks/ui`. If an app needs
instant animations in native tests, it has to provide its own mock of
`react-native-reanimated`.

The same setup file replaces `requestAnimationFrame` with a cancelable version
and clears pending frames after each test. Without that, a frame scheduled
during a render can fire after Jest has torn the environment down and fail an
unrelated suite. Copy it if you see that failure:

```js
const scheduledFrames = new Set();
global.requestAnimationFrame = (callback) => {
  const id = setTimeout(() => {
    scheduledFrames.delete(id);
    callback(Date.now());
  }, 0);
  scheduledFrames.add(id);
  return id;
};
global.cancelAnimationFrame = (id) => {
  scheduledFrames.delete(id);
  clearTimeout(id);
};
afterEach(() => {
  scheduledFrames.forEach((id) => clearTimeout(id));
  scheduledFrames.clear();
});
```

## Web DOM tests (react-native-web + jsdom)

A second Jest project renders the same components through `react-native-web`,
so assertions see the DOM a browser gets. This is the library's own
configuration with its paths removed:

```js
// jest.web.config.cjs
module.exports = {
  displayName: 'web',
  testEnvironment: 'jsdom',
  testMatch: ['<rootDir>/src/**/__web_tests__/**/*.web.test.(ts|tsx)'],
  // Resolve platform files the way a web bundler does: .web.* first.
  moduleFileExtensions: ['web.tsx', 'web.ts', 'web.js', 'tsx', 'ts', 'js', 'jsx', 'json'],
  moduleNameMapper: {
    '^react-native$': 'react-native-web',
  },
  transform: {
    // Reanimated runs for real on web and needs the worklets Babel plugin.
    '^.+\\.(js|jsx|ts|tsx|mjs|cjs)$': ['babel-jest', { plugins: ['react-native-worklets/plugin'] }],
  },
  transformIgnorePatterns: [
    'node_modules/(?!(?:\\.pnpm/[^/]+/node_modules/)?(react-native|@react-native|react-native-web|expo|@expo|react-native-svg|@plocks|react-native-reanimated|react-native-worklets|react-native-gesture-handler|react-native-safe-area-context|@tabler)/)',
  ],
  setupFilesAfterEnv: ['<rootDir>/jest.web.setup.cjs'],
  globals: { __DEV__: true },
};
```

```js
// jest.web.setup.cjs
// jsdom has no matchMedia; reduced motion and the responsive helpers use it.
if (typeof window !== 'undefined' && !window.matchMedia) {
  window.matchMedia = (query) => ({
    matches: false,
    media: query,
    onchange: null,
    addEventListener: () => {},
    removeEventListener: () => {},
    addListener: () => {},
    removeListener: () => {},
    dispatchEvent: () => false,
  });
}

// jsdom has no ResizeObserver; react-native-web's onLayout uses it when present.
if (typeof window !== 'undefined' && !window.ResizeObserver) {
  window.ResizeObserver = class ResizeObserver {
    observe() {}
    unobserve() {}
    disconnect() {}
  };
}
```

Dev dependencies: `jest-environment-jsdom`, `react-native-web`, `react-dom`,
`@testing-library/react`, `@testing-library/dom`. Run it with
`jest -c jest.web.config.cjs`. The library keeps native tests in `__tests__`
and DOM tests in `__web_tests__`, and the native project ignores the second
folder.

In this project `Platform.OS` is `'web'`, `.web.*` files win over their native
siblings, and Reanimated is not mocked.

## What `PlocksProvider` does in a test

| Service | Behaviour in a test | Prop |
| --- | --- | --- |
| Theme | Follows the OS scheme (`'auto'`); pin it for a test | `theme`, `colorSchemeMode` |
| Safe area | Mounts a `SafeAreaProvider` with zero insets, unless one is already above | `withSafeAreaProvider` |
| Overlays | Mounts the overlay layer that anchored overlays such as `Popover` render into | `withOverlays` |
| Toasts | Mounts a `ToastProvider`, so `useToast()` works | `toast` |
| i18n | English built-in labels | `locale`, `fallbackLocale`, `i18nResources` |
| Direction | Detected from the platform | `direction` (`{ initialDirection }` or `false`) |
| Reduced motion | Follows the system (`'system'`) | `reducedMotion` (`true`, `false`, `'system'`) |
| Haptics | Mounted; pass `false` to leave it out | `haptics` |

`DialogProvider` is not mounted by `PlocksProvider`. For code that calls
`useDialog()` or `useSimpleDialog()`, add it with a `<DialogRenderer />` inside
it; without the renderer the dialog is never drawn.

## Queries that work in both environments

| Target | Query |
| --- | --- |
| `Button` | `getByRole('button', { name })` |
| `Input`, `TextArea` and other labelled fields | `getByLabelText(label)` |
| Visible text | `getByText` / `findByText` |
| Anything else | `getByTestId(testID)` |

Web only: `getByRole('dialog', { name: title })`,
`getByRole('heading', { name: title })`, and attribute assertions such as
`aria-modal`, `aria-expanded`, `aria-disabled` and `aria-busy`.
