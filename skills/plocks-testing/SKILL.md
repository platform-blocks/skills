---
name: plocks-testing
description: Test apps and components built with @plocks/ui. Use when configuring Jest for an Expo or React Native app that uses plocks (jest-expo, transformIgnorePatterns, the worklets resolver), setting up react-native-web DOM tests with jsdom, wrapping renders in PlocksProvider (theme, color scheme, direction, reduced motion), querying by role and accessible name with React Native Testing Library or @testing-library/react, testing overlays (Dialog, Toast, Popover), handling timers and animations, or dealing with optional native modules in tests.
---

# Testing with plocks

plocks components render through `PlocksProvider`, so a test is an ordinary
React Native test with one wrapper. There are two environments, and they see
different trees:

| | Native tests | Web DOM tests |
| --- | --- | --- |
| Renderer | `react-test-renderer` (host tree) | `react-native-web` into jsdom (real DOM) |
| Library | `@testing-library/react-native` | `@testing-library/react` |
| Press | `fireEvent.press` | `fireEvent.click` |
| Type | `fireEvent.changeText` | `fireEvent.change` with `{ target: { value } }` |
| Best for | behaviour, callbacks, native-only paths | roles, ARIA attributes, focus, keyboard |

Two reference files sit alongside this one:

- `references/api.md` — the Jest configuration for each environment, and what
  the provider does in a test.
- `references/patterns.md` — complete test files.

## `@plocks/test-utils` (0.5.0)

Start here for a new setup. The package supplies the Jest configuration, the
mocks and the render helper that the rest of this skill builds by hand.

```sh
npm install --save-dev @plocks/test-utils @testing-library/react-native
```

```js
// jest.config.js
module.exports = { preset: '@plocks/test-utils' };
```

```tsx
import { fireEvent, renderWithPlocks, screen, selectOption } from '@plocks/test-utils/native';

renderWithPlocks(<SportForm onSave={onSave} />, { colorScheme: 'dark' });
await selectOption('Sport', 'Tennis');
fireEvent.press(screen.getByRole('button', { name: 'Save' }));
```

- For web DOM tests use `preset: '@plocks/test-utils/web'` and import from
  `@plocks/test-utils/web`. Both entry points re-export their Testing Library.
- `renderWithPlocks` turns animation off by default. Options include `theme`,
  `colorScheme`, `direction`, `locale`, `messages` and `dialogs`.
- Dialogs: `findDialog(name)`, `queryDialog()`, `pressBackdrop()`,
  `pressEscape()` (web), `pressAndroidBack()` (native). `findDialog` works in
  native tests, where `getByRole('dialog')` finds nothing.
- Toasts: `findToast(name)`, `waitForToastToHide(name)`. Pass the message; a
  toast has no marker of its own.
- Time: `enableFakeTimers()`, `advanceTimers(ms)`, `restoreRealTimers()`.
- Sliders: `await dragSlider(thumb, 60)`.
- State: `expectA11yState(element, { selected: true, disabled: false })`.

The sections below are the manual setup, for a project that cannot use the
package or that needs to change one part of it.

## Native: Jest configuration

Use `jest-expo` in an Expo app. This is the configuration the plocks starter
templates ship:

```json
{
  "preset": "jest-expo",
  "resolver": "react-native-worklets/jest/resolver.js",
  "transformIgnorePatterns": [
    "/node_modules/(?!(.pnpm|react-native|@react-native|@react-native-community|expo|@expo|@plocks|@tabler/icons-react-native))"
  ]
}
```

- `@plocks` must be in the `transformIgnorePatterns` allowlist. The packages
  ship ES modules and Jest has to transform them.
- The built-in icons ship inside `@plocks/ui`, so they need nothing extra.
  `@tabler/icons-react-native` is in the templates' allowlist for apps that
  import additional Tabler icons themselves; it is not a plocks peer.
- Keep the worklets resolver when Reanimated 4 is installed.
- Add the other native packages your app uses to the allowlist.

## Wrap every render

```tsx
import { render } from '@testing-library/react-native';
import { PlocksProvider } from '@plocks/ui';

type ProviderProps = Partial<React.ComponentProps<typeof PlocksProvider>>;

export const renderWithPlocks = (ui: React.ReactElement, props: ProviderProps = {}) =>
  render(<PlocksProvider {...props}>{ui}</PlocksProvider>);
```

One root `PlocksProvider` is enough for almost every test. It mounts the theme,
overlays, toasts, i18n, direction, reduced motion and a `SafeAreaProvider` that
starts at zero insets in a test environment. Mount `DialogProvider`, with a
`DialogRenderer` inside it, only when the code under test calls `useDialog()`
or `useSimpleDialog()`.

Set the conditions of a test through provider props:

| Condition | Prop |
| --- | --- |
| Dark scheme | `colorSchemeMode="dark"` |
| A custom theme | `theme={appTheme}` |
| Right-to-left | `direction={{ initialDirection: 'rtl' }}` |
| No animation | `reducedMotion` |
| Another locale | `locale="de"` with `i18nResources` |
| No toasts mounted | `toast={false}` |

Without a provider `useTheme()` does not throw; it returns the default light
theme. A test can pass for that reason while the app is missing its provider,
so keep the wrapper.

## Query by role and name

plocks components set their role and accessible name, so the same query works
in both environments:

```tsx
screen.getByRole('button', { name: 'Save' });
screen.getByLabelText('Email');
```

- `Button` is a `button` named by its `title` or text children. An icon-only
  button is named by its `tooltip` or `accessibilityLabel`.
- A field is found by its `label` (`getByLabelText`).
- On web a `Dialog` is `role="dialog"` named by its `title`, with
  `aria-modal="true"`.
- Built-in controls have English names by default, for example the dialog close
  button is `Close dialog`. They come from the i18n catalog, so they change when
  the test passes a different locale and resources.
- Use `testID` (`getByTestId`) for elements with no role or name.

## Overlays

`Dialog`, `Toast` and `Popover` do not render next to the element that opened
them; they render in layers that `PlocksProvider` mounts. Query the whole
screen (`screen.getBy…`), never a container scoped to the trigger.

- Opening is asynchronous. Use `await screen.findByText(...)` or wait before
  asserting.
- In web DOM tests Reanimated runs for real, so a closed overlay stays in the
  DOM until its exit animation ends. Wait for it:
  `await waitFor(() => expect(screen.queryByRole('dialog')).toBeNull())`.
- jsdom has no layout. `Popover` needs a measurable anchor, so stub
  `Element.prototype.getBoundingClientRect` in web tests that open one. See
  `references/patterns.md`.

## Timers and animation

- Native tests in the plocks repository replace `react-native-reanimated` with
  a mock in which animations finish at once. `@plocks/test-utils` publishes it
  as `@plocks/test-utils/mocks/reanimated` and its preset installs it. The
  templates run the real library through the worklets resolver.
- For time-based behaviour such as a toast's `autoHide`, use Jest fake timers
  and advance in steps inside `act`, so timers scheduled by each re-render also
  run. Call `jest.runOnlyPendingTimers()` in `act` before `jest.useRealTimers()`.
- In web DOM tests prefer real timers with `findBy…` / `waitFor` for anything
  that waits on an animation.

## Optional native modules

`expo-haptics`, `expo-linear-gradient`, `expo-clipboard`,
`expo-document-picker`, `@shopify/flash-list`,
`@react-native-masked-view/masked-view`,
`@react-native-async-storage/async-storage` and the other optional peers are
looked up at runtime. When one is missing the component falls back (a solid
fill for a gradient, a `ScrollView` for a virtualized list) and logs a
development warning. A test does not need them installed. Mock one with
`jest.mock` only when the test asserts on that module.

## Pitfalls

1. **`SyntaxError: Cannot use import statement outside a module` from
   `node_modules/@plocks/...`** — `@plocks` is missing from
   `transformIgnorePatterns`.
2. **A query scoped to a container misses the overlay.** Query `screen`.
3. **`getByRole('dialog')` in a native test.** It finds nothing; the
   `dialog` role is a web DOM assertion. In native tests assert on the
   dialog's title or content, or use `findDialog` from `@plocks/test-utils`.
4. **Asserting an overlay is gone right after closing it on web.** Wait for
   the exit animation with `waitFor`.
5. **A popover that never opens in jsdom.** Stub `getBoundingClientRect`.
6. **RTL on native logs a warning.** `direction={{ initialDirection: 'rtl' }}`
   calls `I18nManager.forceRTL`, which reports that a reload is needed.
   `useDirection().isRTL` is already `true`; the warning is expected in a test.
7. **`window.matchMedia is not a function` in jsdom.** Add the stubs from
   `references/api.md` to the web setup file.

## Anything this skill does not cover

This skill covers Jest setup and test patterns for apps that use plocks. Do not
guess a component's API in a test; fetch the generated docs instead:

| What you need | Where |
| --- | --- |
| Index of every page, one line each | `https://plocks.dev/llms.txt` |
| One component or chart | `https://plocks.dev/llms/components/<Name>.md` |
| One hook | `https://plocks.dev/llms/hooks/<useName>.md` |
| Accessibility guide | `https://plocks.dev/llms/guides/accessibility.md` |

Notably outside this skill:

- **Installing plocks and its peers** → `plocks-setup`.
- **End-to-end tests** (Maestro, Detox, Playwright) — set `testID` on the
  elements they need; nothing else is plocks-specific.
- **What each overlay does** → `plocks-feedback-overlays`.
