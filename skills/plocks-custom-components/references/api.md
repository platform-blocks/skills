# plocks custom components — API reference

Every name below is a root export of `@plocks/ui`. Verified against
`packages/ui/src/core/factory` and `packages/ui/src/core/theme` at 0.5.0.

## factory

```ts
function factory<Payload extends { props: object; ref: unknown; staticComponents?: object }>(
  ui: (props: Payload['props'], ref: React.ForwardedRef<Payload['ref']>) => React.ReactNode,
  options?: {
    displayName?: string;
    memo?: boolean;            // default true
    arePropsEqual?: (prev: Payload['props'], next: Payload['props']) => boolean;
  }
): PlocksComponent<Payload>;
```

The returned component:

| Member | Behaviour |
| --- | --- |
| `ref` | Forwarded to `ui` |
| `lightHidden`, `darkHidden`, `hiddenFrom`, `visibleFrom` | Accepted on every instance, stripped before `ui` runs. The component renders `null` while hidden |
| `displayName` | From `options.displayName`, else the name of `ui` |
| `extend(entry)` | Returns `entry` unchanged, typed as `{ defaultProps?: Partial<Props>; [key]: unknown }` |
| `withProps(fixed)` | A copy with `fixed` pre-set. Fixed props become optional; call-site props win. Its `displayName` is `WithProps(Name)` |

Theme default props are looked up as `theme.components[displayName]`. A
component with no name gets none.

`hiddenFrom="md"` hides at `md` and wider; `visibleFrom="md"` shows only at
`md` and wider. Changing a visibility prop between unset and set remounts the
component.

`withStatics(component, statics)` assigns compound members and returns the
intersection type.

## useProps

```ts
function useProps<Props extends object, Defaults extends Partial<Props>>(
  name: string,
  defaultProps: Defaults | undefined,
  props: Props
): Props & Required<Pick<Props, keyof Defaults & keyof Props>>;
```

Layers `defaultProps`, then `theme.components[name].defaultProps`, then
`props`. Keys whose value is `undefined` are skipped at every layer. The result
is memoized on the three inputs, so define `defaultProps` at module scope.

## Theme entry

```ts
interface ComponentTokenOverride {
  defaultProps?: Record<string, unknown>;
  styles?: Record<string, unknown> | ((theme, props) => Record<string, unknown>);
  [key: string]: unknown;
}
```

Set under `components` in `createTheme({ components: { Name: entry } })` and
pass the theme to `PlocksProvider`. A nested `PlocksProvider` with its own
`components` scopes the entries to its subtree.

## Styles API

```ts
type SlotStyle = StyleProp<ViewStyle | TextStyle | ImageStyle>;
type SlotStyles<Slot extends string> = Partial<Record<Slot, SlotStyle>>;
type StylesProp<Slot extends string, Props> =
  | SlotStyles<Slot>
  | ((theme: PlocksTheme, props: Props) => SlotStyles<Slot>);
interface StylesApiProps<Slot extends string, Props> { styles?: StylesProp<Slot, Props> }

function useSlotStyles<Slot extends string, Props>(
  name: string,
  styles: StylesProp<Slot, Props> | undefined,
  props?: Props
): SlotStyles<Slot>;
```

Merge order per part: the component's own style, then
`theme.components[name].styles`, then the instance's `styles`. When both
sources style the same part the value is an array `[fromTheme, own]`, so append
it to a style array rather than spreading it.

Built-in components with a `styles` prop in 0.5.0: `Button`, `IconButton`,
`Input`, `PasswordInput`, `TextArea`, `NumberInput`, `Select`, `AutoComplete`,
`Cascader`, `TreeSelect`, `ColorInput`, `FileInput`, `PinInput`, `PhoneInput`,
`Search`, `Checkbox`, `Radio`, `Switch`, `Rating`, `Slider`, `RangeSlider`,
`Badge`, `Chip`, `Card`, `SegmentedControl`, `Progress`, `ControlField`,
`Form.Field` and every input in `@plocks/dates`. Part names for the fields are
in the `plocks-forms` and `plocks-dates` skills; the others are `Button`
(`root`, `label`, `startSection`, `endSection`, `loader`), `IconButton`
(`root`, `icon`, `loader`), `Badge` (`root`, `label`, `startSection`,
`endSection`), `Chip` (`root`, `label`, `dot`, `startSection`, `endSection`),
`Card` (`root`, `section`) and `Progress` (`root`, `track`, `bar`, `label`,
`description`, `error`).

## Style props

| Function | Use |
| --- | --- |
| `useStyleProps(props)` | Hook. Resolves the short props against the current theme |
| `extractStyleProps(props)` | `{ styleProps, otherProps }`. Visibility props stay in `otherProps` |
| `resolveStyleProps(styleProps, theme?)` | Pure. Defaults to the built-in theme when `theme` is omitted |

Edge props win over the shorthands that cover them (`mt` over `my` over `m`).
A component that gives one of these names its own meaning should destructure
it before calling `extractStyleProps`.

## Themed style tables

- `useThemedStyles((theme) => StyleSheet.create({...}), deps)` — builds a
  style table once per theme and `deps`.
- `createThemedStyles((theme, ...args) => StyleSheet.create({...}))` — a
  module-level factory cached per theme and argument list. Extra arguments
  must be primitives.

## Variant roles

```ts
function resolveVariantRoles(
  theme: PlocksTheme,
  options?: {
    variant?: 'filled' | 'outline' | 'light' | 'subtle' | 'surface' | 'gradient'; // default 'filled'
    color?: string;                                                              // default 'primary'
    gradientStops?: [string, string];
  }
): { fill: string; border: string; text: string };
```

`fill` and `border` may be `'transparent'` or an `rgba()` tint. For
`'gradient'` the caller draws the gradient and passes its stops; the function
only picks a legible text color.

## i18n

`useI18n()` returns `{ locale, setLocale, t, formatNumber, formatDate,
formatRelativeTime, hasKey }`. `t(key, params?)` resolves a dot-separated key
in the active locale, then the fallback locale. Resources have the shape
`{ [locale]: { translation: { ... } } }`.

With a numeric `count` in `params`, `t` tries a plural form of the key first:
`key_<category>`, where the category is the locale's CLDR plural category from
`Intl.PluralRules` (`zero`, `one`, `two`, `few`, `many` or `other`), then
`key_other`, then the plain `key`. Each locale in the chain (active, fallback,
built-in English) is searched with its own rules. Without `Intl.PluralRules`,
1 is `one` and everything else is `other`. The `PluralCategory` type is a root
export.

## Accessibility

- `a11yProps(options)` — options include `role`, `roleDescription`, `label`,
  `labelledBy`, `hint`, `describedBy`, `id`, `disabled`, `checked`, `selected`,
  `expanded`, `busy`, `pressed`, `current`, `hasPopup`, `controls`, `invalid`,
  `required`, `readOnly`, `level`, `orientation`, `live`, `modal`, `hidden`,
  `value`.
- `useA11yId(explicitId?, prefix?)` — `explicitId` when given, otherwise a
  sanitized `useId()`.
- `announce(message, { politeness?: 'polite' | 'assertive' })`.
