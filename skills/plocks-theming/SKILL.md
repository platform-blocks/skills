---
name: plocks-theming
description: Theme the @plocks/ui React Native library. Use when customizing the plocks theme (brand colors, ramps, spacing, radii, shadows), implementing dark mode or light/dark/auto color-scheme switching, defining custom color palettes, working with surfaces/elevation, resolving variant colors (filled/outline/light/subtle/surface/gradient), reading theme tokens in custom components, setting theme-wide component defaults and part styles (theme.components, Component.extend, the styles prop), generating OKLCH palettes with generateColors, or styling web output via the injected --plocks-* CSS variables and html classes.
---

# plocks Theming

plocks theming is a single `PlocksTheme` object distributed by
`PlocksProvider` through React context. Two complete themes ship with the
library (`DEFAULT_THEME` light, `DARK_THEME` dark) and the provider switches between
them automatically. For custom colors in both schemes, pass a `theme` pair
with `light` and `dark` overrides.

All public APIs import from the package root:

```tsx
import {
  PlocksProvider,
  useTheme, useThemeVisuals, useThemeLayout, useThemeMode, useColorScheme,
  createTheme, DEFAULT_THEME, DARK_THEME,
  resolveVariantRoles, CORE_COLORS,
  withAlpha, readableTextOn, contrastRatio, composite, pickReadable,
  Surface, useSurfaceLevel,
  type PlocksTheme, type PlocksThemeOverride,
  type ThemeModeConfig, type ColorSchemeMode,
} from '@plocks/ui';
```

## Core workflow

1. **Mount the provider once** at the app root. With no `theme` prop it renders
   `DEFAULT_THEME` in light and `{...DEFAULT_THEME, ...DARK_THEME, colorScheme: 'dark'}`
   in dark, following the OS by default (`colorSchemeMode="auto"`).
2. **Add user-controlled light/dark/auto** by passing `themeModeConfig` (see
   `ThemeModeConfig` in api.md). That mounts `ThemeModeProvider` internally and makes
   `useThemeMode()` available anywhere below: `{ mode, setMode, cycleMode, actualColorScheme }`.
3. **Customize colors/tokens** with a partial override, which is merged over
   the built-in theme of whichever scheme is active, or pass `{ light, dark }`
   overrides when the two schemes need different values (a brand ramp does).
   `colors` takes a partial map, so `{ colors: { primary: ramp } }` replaces
   one palette and keeps the rest. See patterns.md.
4. **Read tokens in custom components** with `useTheme()` (full theme), or the
   granular `useThemeVisuals()` / `useThemeLayout()` slices to avoid unrelated re-renders.
5. **Express elevation** with the `Surface` component (`level={0..3}` or `raised`)
   instead of hand-picking backgrounds; it consumes `theme.surfaces`.
6. **Color custom components** with `resolveVariantRoles(theme, { variant, color })`
   so your fills/borders/text match Button/Chip/Badge on any theme.

## Theme resolution rules (verify against these before advising)

The provider resolves the active theme in this exact order
(`PlocksProvider.tsx`):

- A `{ light, dark }` theme pair selects the override for the resolved scheme.
  Each override merges over that scheme's built-in theme.
- A single theme with `colorScheme` pins that scheme. A single partial override
  without `colorScheme` follows the resolved scheme and merges over its built-in
  theme.
- no `theme` prop → scheme comes from `themeModeConfig` (its resolved
  `actualColorScheme`) if provided, else from the `colorSchemeMode` prop
  (`'auto' | 'light' | 'dark'`, default `'auto'` = OS preference); dark resolves to
  the built-in dark theme, light to `DEFAULT_THEME`.
- When `themeModeConfig` is passed, the `colorSchemeMode` prop is ignored.

## Key concepts

**Theme anatomy** — `primaryColor`, `colorScheme`, `colors` (10-shade ramps:
`primary`, `secondary`, `tertiary`, `surface`, `success`, `warning`, `error`, `gray`,
`highlight`, plus optional `pink/purple/violet/cyan/lime/sky/amber/indigo/teal/monochrome`),
`text` (primary/secondary/muted/disabled/link/onPrimary), `backgrounds`
(base/subtle/surface/elevated/border/borderStrong/hover/pressed/selected/disabled/
mark/scrim, optional track), optional `surfaces` (elevation ladder 0-3), optional
`textRoles`, optional `states`
(focusRing/textSelection/highlightText/highlightBackground/disabledOpacity),
`fontFamily`, `fontFamilyMono`, `fontSizes`/`spacing`/`radii` (xs..3xl), `shadows`
(xs..xl), `controlSizes` (read with `getControlSize`), `zIndices` (read with
`getZIndex`), `breakpoints`, `motion`, `components`, `other`, `designTokens`.
There is no `theme.semantic`; it was removed. Use `backgrounds`, `states` and
`colors` for the roles it held.
Full annotated shape in references/api.md.

**Ramps invert between schemes.** Light ramps run lightest `[0]` → darkest `[9]`;
dark ramps run the reverse. Index `[5]` is always the vivid base, and a *higher*
index always means *more contrast against the current surface* in both schemes.
Never hardcode "low index = light".

**Surfaces ladder** — `theme.surfaces[0..3]` maps elevation to
`{ background, border, shadow }` as a set: 0 = page, 1 = resting cards, 2 = dropdowns/
popovers, 3 = dialogs/toasts. Light mode conveys elevation with shadow (fill stays
white); dark mode with a lighter fill + hairline border. Themes that omit `surfaces`
get a ladder derived from `backgrounds`. Use `<Surface level={n}>` or
`<Surface raised>` (parent level + 1, clamped at 3, read via `useSurfaceLevel()`).

**Variant roles** — `resolveVariantRoles(theme, { variant, color })` returns
`{ fill, border, text }` for `'filled' | 'outline' | 'light' | 'subtle' | 'surface' |
'gradient'`. `color` is one of `CORE_COLORS`
(`primary/secondary/success/warning/error/gray`) or any raw hex/CSS color. Text is
picked by measured WCAG contrast (`pickReadable`, `readableTextOn`), tints are alpha
washes over the live surface (`withAlpha`), so results stay legible on custom themes.

**Web only** — the provider injects `--plocks-*` CSS variables
(`withCSSVariables`, default true, under `cssVariablesSelector`, default `':root'`)
and always stamps `data-plocks-color-scheme="light|dark"` on `<html>`. With
`themeModeConfig`, a *manual* (non-auto) choice also adds class
`plocks-light` / `plocks-dark` and
`data-plocks-manual="light|dark"` to `<html>` (configurable via
`themeModeConfig.domConfig`). Mode persists to localStorage key
`plocks-theme-mode` by default. Variable list in api.md.

## Component defaults and part styles (0.5.0)

`theme.components` configures components theme-wide, keyed by component name:

```tsx
import { Button, Card, createTheme } from '@plocks/ui';

const theme = createTheme({
  components: {
    Button: Button.extend({
      defaultProps: { radius: 'xl' },
      styles: { label: { letterSpacing: 0.5 } },
    }),
    Card: Card.extend({ defaultProps: { shadow: 'none' } }),
  },
});
```

- **`defaultProps`** apply to every instance under that theme. Props passed at
  the call site win, and a prop passed as `undefined` does not override a
  default. `Component.extend(...)` returns its argument; it type-checks
  `defaultProps` against the component's props.
- **`styles`** sets styles per named part, or a function of
  `(theme, props)`. It applies to the components that accept a `styles` prop:
  `Button`, `IconButton`, `Input`, `PasswordInput`, `TextArea`, `NumberInput`,
  `Select`, `AutoComplete`, `Cascader`, `TreeSelect`, `ColorInput`,
  `FileInput`, `PinInput`, `PhoneInput`, `Search`, `Checkbox`, `Radio`,
  `Switch`, `Rating`, `Slider`, `RangeSlider`, `Badge`, `Chip`, `Card`,
  `SegmentedControl`, `Progress`, `ControlField`, `Form.Field` (theme key
  `FormField`) and every input in `@plocks/dates`. An instance's own
  `styles` prop is applied on top of the theme's. The part names of each
  field are listed in the `plocks-forms` and `plocks-dates` skills.
- **`dropdown` is the anchored popover only.** On the fields that open a
  panel, `styles.dropdown` styles the floating surface anchored to the field.
  When the same field opens as a bottom sheet or a modal, that panel is a
  dialog and `dropdown` does not apply to it.

To give your own components the same two features, see the
`plocks-custom-components` skill.

## Generated palettes and `monochrome` (0.5.0)

`generateColors(hex, options?)` builds a 10-shade ramp around one color, with
the shades spaced evenly in OKLCH lightness and returned as hex. The input
color is kept exactly at `baseShade` (default `5`). `generateColorPair(hex)`
returns `{ light, dark }` ramps, already in the right order for each scheme:

```tsx
import { PlocksProvider, generateColorPair, type PlocksThemePair } from '@plocks/ui';

const brand = generateColorPair('#375EAC');

// `colors` is a partial map: name only the palettes you replace.
// The others keep the built-in ramp of that scheme.
const theme: PlocksThemePair = {
  light: { colors: { primary: brand.light } },
  dark: { colors: { primary: brand.dark } },
};

<PlocksProvider theme={theme} themeModeConfig={{ initialMode: 'auto' }}>
  <App />
</PlocksProvider>
```

Also exported: `tintColors(palette, hex, amount)` (shift a ramp, usually gray,
toward a color without changing its lightness), `mixColors(a, b, amount)`,
`hexToOklch` and `oklchToHex`. `generateColors` throws for anything that is not
a 3- or 6-digit hex color.

`color="monochrome"` is a built-in palette: near-black in the light scheme and
near-white in the dark one. Use `monochromePalette(scheme)` as `primary` to
make a whole app monochrome.

Two optional tokens, unset by default: `backgrounds.track` (the unfilled part
of `Slider`, `Switch` and `Progress`) and `states.disabledOpacity` (disabled
fields keep their colors and fade instead of turning gray).

## Pitfalls

1. **A theme with `colorScheme` pins that scheme.** Use a `{ light, dark }` pair
   for distinct palettes while keeping light/dark switching.
2. **A partial override without `colorScheme` follows the active scheme.** Check
   its contrast in both light and dark themes.
3. **`useThemeMode()` throws** unless `themeModeConfig` was passed to
   `PlocksProvider`.
4. **`persistence.get` must be synchronous** (`() => ColorSchemeMode | null`). The
   default localStorage persistence is a no-op on native — use a sync store like
   `react-native-mmkv`; `AsyncStorage` does not fit this API.
5. Use the package root exports `BUILT_IN_DARK_THEME`, `resolveSurface`, and
   `surfaceInteractionTint` when needed. `mergeTheme` and `CSSVariables` remain
   internal.
6. **`DARK_THEME` omits `designTokens`.** A `{ light, dark }` pair of partial
   overrides avoids the problem, because each side is merged over the complete
   built-in theme. Only when you need a complete `PlocksTheme` object yourself,
   spread `...DEFAULT_THEME` first, then `...DARK_THEME` (that is how the
   built-in dark theme is composed).
7. **Only some nested keys are partial in an override.** `colors`,
   `backgrounds`, `controlSizes` and `zIndices` accept a subset. `text`,
   `spacing`, `radii`, `fontSizes` and `shadows` are typed as complete objects:
   the provider still deep-merges a partial one at runtime, but TypeScript
   rejects it. Spread the base (`{ ...DEFAULT_THEME.radii, md: '10px' }`), and
   for `text` use a `{ light, dark }` pair so each side spreads its own scheme.
8. **A ramp replaces the built-in one wholesale.** Arrays are not merged, so
   supply all 10 shades. A ramp written lightest-first is a light-scheme ramp;
   in the dark scheme pass the reversed one (`generateColorPair` returns both).
9. **`theme.spacing`/`radii`/`fontSizes` are CSS px strings** (`'16px'`), not numbers.
   In React Native styles use `resolveSpacing`, `resolveRadius`, and
   `resolveFontSize` with the current theme.
10. **Keep a custom `theme` object referentially stable** (module scope or `useMemo`) —
   the provider assumes it is stable and re-renders the whole tree when it changes.
11. **`useTheme()` never throws** — outside a provider it silently returns
   `DEFAULT_THEME`, which can mask a missing provider during debugging.
12. **Don't hand-pick palette indices for text on tinted fills** — contrast flips
    between schemes. Use `resolveVariantRoles`, `pickReadable`, or `readableTextOn`.

## References

- **references/api.md** — full `PlocksTheme` shape, provider props and
  resolution logic, `ThemeModeConfig`, all hooks, surfaces/variant/color utilities,
  the complete CSS-variable list, and the root export map.
- **references/patterns.md** — complete copy-paste examples: provider setup, theme
  switcher UI, persisted mode config (web + native), custom brand palettes with and
  without dark mode, reading tokens, Surface elevation, variant-aware custom
  components, nested sub-tree themes, and web CSS integration.

## Anything this skill does not cover

This skill covers the theme object, color schemes, palettes, surfaces, and
variant color resolution. plocks is much larger — 100+ core UI components, 30 chart types,
and 85 documented hooks. Do not guess an API for something outside this scope;
fetch the generated docs instead:

| What you need | Where |
| --- | --- |
| Index of every page, one line each | `https://plocks.dev/llms.txt` |
| One component or chart | `https://plocks.dev/llms/components/<Name>.md` |
| One hook | `https://plocks.dev/llms/hooks/<useName>.md` |
| Guides | `https://plocks.dev/llms/guides/{getting-started,accessibility,localization}.md` |
| Everything in one file (over 2 MB) | `https://plocks.dev/llms-full.txt` |

`<Name>` is the exact PascalCase export name — `.../llms/components/DataTable.md`,
`.../llms/components/AreaChart.md`. Each page carries the component's full prop
table (type, required, default, description) plus runnable examples, generated
from the source, so it is authoritative where memory is not. When you are unsure
whether something exists or what it is called, read `llms.txt` first — it lists
every page with a one-line summary.

Import components from their owning package: `@plocks/ui` for core UI,
`@plocks/charts`, `@plocks/dates`, `@plocks/code`, `@plocks/media`,
`@plocks/qrcode`, and `@plocks/spotlight` for extensions. `FormLayout` is
also exported from `@plocks/ui`; the `Navigation` module uses the
`@plocks/ui/Navigation` subpath. Check the package barrel before importing.

Notably outside this skill:

- **Per-component styling props.** Which `variant`/`size`/`color` values a
  given component accepts is on that component's page — theming defines what the
  values mean, not which ones exist.
- **Install and provider wiring** → the `plocks-setup` skill. **Layout**
  → `plocks-layout`. **Chart theming** → `plocks-charts`.
