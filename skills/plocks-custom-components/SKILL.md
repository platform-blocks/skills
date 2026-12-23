---
name: plocks-custom-components
description: Build your own components on top of @plocks/ui so they behave like the built-in ones. Use when writing a design-system component with the factory helper, giving it theme-level defaults (useProps, theme.components[Name].defaultProps, Component.extend, withProps), a Styles API (styles prop, useSlotStyles, theme.components[Name].styles), spacing and layout short props (useStyleProps), theme tokens (resolveSpacing, resolveRadius, getControlSize), variant colors (resolveVariantRoles), translated built-in labels (useI18n), accessibility props (a11yProps, useA11yId, announce), visibility props, or compound members (withStatics).
---

# Custom components on plocks

The helpers the library's own components are built with are root exports of
`@plocks/ui`. A component written with them picks up theme defaults, the
`styles` prop, spacing short props and visibility props the same way `Button`
or `Badge` does.

```tsx
import {
  factory, withStatics, useProps, useVisibility,
  useSlotStyles, type StylesApiProps, type StylesProp, type SlotStyles,
  useTheme, useStyleProps, extractStyleProps, resolveStyleProps,
  resolveSpacing, resolveRadius, resolveFontSize, getControlSize, resolveShadow, onColor,
  resolveVariantRoles, CORE_COLORS,
  useI18n, a11yProps, useA11yId, announce,
  createTheme, type BaseProps, type RadiusValue,
} from '@plocks/ui';
```

Two reference files sit alongside this one:

- `references/api.md` — signatures and the exact merge order of each helper.
- `references/patterns.md` — a complete component and how an app configures it.

## The shape of a component

```tsx
import { View } from 'react-native';
import { factory, Text, useStyleProps, type BaseProps } from '@plocks/ui';

export interface PanelProps extends BaseProps {
  title: string;
  children?: React.ReactNode;
}

export const Panel = factory<{ props: PanelProps; ref: View }>(
  (props, ref) => {
    const { title, children, style, testID } = props;
    const layout = useStyleProps(props);
    return (
      <View ref={ref} testID={testID} style={[layout, style]}>
        <Text fw="semibold">{title}</Text>
        {children}
      </View>
    );
  },
  { displayName: 'Panel' }
);
```

`factory(render, options)` gives the component:

- a forwarded `ref` (`render` receives `(props, ref)`);
- `React.memo` (turn it off with `{ memo: false }`, or pass `arePropsEqual`);
- the visibility props `lightHidden`, `darkHidden`, `hiddenFrom`,
  `visibleFrom`, handled before `render` runs and never passed to it;
- theme default props from `theme.components[displayName].defaultProps`;
- `Panel.extend(...)` and `Panel.withProps(...)`.

**Always pass `displayName`.** It is the key the theme entry is looked up by.
Without it the factory uses the render function's own name, and an anonymous
arrow function has none, so theme defaults silently do nothing.

`BaseProps` is the props contract: the spacing and layout short props, the
visibility props, `style` and `testID`.

## Theme-level default props

Props resolve in this order, later wins:

1. the component's own destructuring defaults (`variant = 'light'`);
2. `theme.components[Name].defaultProps`;
3. props passed at the call site.

A prop passed as `undefined` does not override a default.

```tsx
const theme = createTheme({
  components: {
    Button: Button.extend({ defaultProps: { radius: 'xl' } }),
    Panel: Panel.extend({ defaultProps: { p: 'lg' } }),
  },
});
```

`Component.extend(entry)` returns its argument unchanged; it exists to
type-check `defaultProps` against the component's props.

For a component written without `factory`, call `useProps`:

```tsx
function Tag(props: TagProps) {
  const { label, tone } = useProps('Tag', { tone: 'info' }, props);
  return <Text>{`${label}: ${tone}`}</Text>;
}

createTheme({ components: { Tag: { defaultProps: { tone: 'warning' } } } });
```

A `factory` component does not need `useProps`; the factory already applies
the theme layer.

`Component.withProps(fixed)` returns a copy with some props pre-set. They
become optional on the copy, and call-site props still win:

```tsx
const DangerButton = Button.withProps({ color: 'error', variant: 'outline' });
```

## Styles API

Name the parts, accept a `styles` prop, and append each resolved part style
after your own:

```tsx
type CardHeaderStylesNames = 'root' | 'title';

interface CardHeaderProps extends BaseProps, StylesApiProps<CardHeaderStylesNames, CardHeaderProps> {
  title: string;
}

// inside the component
const slots = useSlotStyles<CardHeaderStylesNames, CardHeaderProps>('CardHeader', props.styles, props);
```

`useSlotStyles(name, styles, props)` merges `theme.components[name].styles`
first and the instance's `styles` on top. Each may be an object keyed by part
name or a function `(theme, props) => object`. With neither set it returns a
shared empty object and does no work.

Callers then use it like a built-in:

```tsx
<Button styles={{ root: { borderWidth: 2 }, label: { letterSpacing: 1 } }} />
```

## Spacing and layout short props

`BaseProps` includes `m`, `mx`, `my`, `mt`, `mr`, `mb`, `ml`, `p`, `px`, `py`,
`pt`, `pr`, `pb`, `pl`, `w`, `h`, `miw`, `maw`, `mih`, `mah`, `bg` and
`opacity`. Use the short names only; there are no long aliases.

- `useStyleProps(props)` returns the resolved `ViewStyle`, memoized on the
  prop values.
- `extractStyleProps(props)` splits them off (`{ styleProps, otherProps }`) so
  the rest can be spread on a host element; resolve `styleProps` with
  `resolveStyleProps(styleProps, theme)`.

Horizontal spacing resolves to logical properties (`ml` → `marginStart`), so
it flips in RTL with no extra work.

## Tokens

`theme.spacing`, `theme.radii` and `theme.fontSizes` hold CSS px strings
(`'16px'`). Resolve them to numbers for React Native styles:

| Helper | Returns |
| --- | --- |
| `resolveSpacing(theme, 'md')` | px number (`'auto'` stays `'auto'`; numbers pass through) |
| `resolveRadius(theme, 'md' \| 'none' \| 'full' \| number)` | px number |
| `resolveFontSize(theme, size)` / `resolveLineHeight(theme, size)` | px number |
| `getControlSize(theme, size)` | the metrics a control of that size uses, including `height`, `paddingX`, `fontSize`, `gap` |
| `resolveShadow(theme, token)` | a `ViewStyle` |
| `onColor(theme, fill)` | a readable text color for an arbitrary fill |

Read `useTheme()` for colors: `theme.text.primary`, `theme.backgrounds.surface`,
`theme.colors.primary[5]`.

## Variant colors

```tsx
const roles = resolveVariantRoles(theme, { variant: 'light', color: 'success' });
// { fill, border, text }
```

`variant` is `'filled' | 'outline' | 'light' | 'subtle' | 'surface' |
'gradient'`. `color` is a theme palette name (`CORE_COLORS`, or `'monochrome'`)
or any CSS color. Use the result for fill, border and text so the component
matches `Button`, `Badge` and `Alert` on any theme and scheme. Do not pick
palette indices by hand; contrast flips between schemes.

## Built-in labels

Text a component supplies itself (a close button's name, an empty state) should
be translatable. Read it with `useI18n()` and let a prop override it:

```tsx
const { t } = useI18n();
const label = dismissLabel ?? t('callout.dismiss');
```

The app provides the string through `PlocksProvider i18nResources`
(`{ en: { translation: { callout: { dismiss: 'Dismiss' } } } }`). The
library's own keys live under `plocks.*`; use your own namespace.

For text that depends on a number, pass `count` and define one key per plural
form (0.5.0). `t` picks `key_one`, `key_other` or another CLDR category for
the active locale with `Intl.PluralRules`, falling back to `key_other` and
then to the plain `key`:

```tsx
// resources: { en: { translation: { callout: {
//   items_one: '{{count}} item', items_other: '{{count}} items' } } } }
const summary = t('callout.items', { count: items.length });
```

Do not build plurals by appending "s"; languages such as Polish need `few`
and `many` forms, which a translator can add as `items_few` / `items_many`
without a code change.

## Accessibility

- `a11yProps(options)` turns one options object (`role`, `label`, `hint`,
  `disabled`, `checked`, `selected`, `expanded`, `pressed`, `busy`, `value`,
  `labelledBy`, `describedBy`, …) into the right props for the platform. Spread
  the result on the host element.
- `useA11yId(props.id)` returns a stable, SSR-safe id for wiring
  `labelledBy` / `describedBy` / `controls`.
- `announce(message, { politeness })` speaks a message through the screen
  reader. It is safe to call anywhere.

## Compound members

```tsx
const Panel = withStatics(PanelRoot, { Header: PanelHeader, Footer: PanelFooter });
// <Panel.Header />
```

## Pitfalls

1. **No `displayName`, no theme defaults.** See above.
2. **Theme entries are matched by name.** Two components with the same
   `displayName` share one entry. Do not reuse a built-in name such as
   `Button` for your own component.
3. **Reading the theme entry yourself.** Use `useProps` or `useSlotStyles`;
   they read a dedicated context, so the component does not re-render on
   unrelated theme changes.
4. **`styles` is not `style`.** `style` is the root element's style and is
   merged last. `styles` targets named parts.
5. **Passing `theme.spacing.md` to a React Native style.** It is a string.
   Use `resolveSpacing`.
6. **Visibility props in a non-factory component.** They are not handled for
   you. Call `useVisibility(props)` and return `null` when it is `false`.

## Anything this skill does not cover

This skill covers the authoring helpers. plocks is much larger — 100+ core UI
components, 30 chart types, and 85 documented hooks. Do not guess an API for
something outside this scope; fetch the generated docs instead:

| What you need | Where |
| --- | --- |
| Index of every page, one line each | `https://plocks.dev/llms.txt` |
| One component or chart | `https://plocks.dev/llms/components/<Name>.md` |
| One hook | `https://plocks.dev/llms/hooks/<useName>.md` |
| Guides | `https://plocks.dev/llms/guides/{getting-started,accessibility,localization}.md` |

Notably outside this skill:

- **The theme object, palettes, surfaces and dark mode** → `plocks-theming`.
- **Layout primitives** (`Flex`, `Grid`, `Block`) → `plocks-layout`.
- **Testing a custom component** → `plocks-testing`.
