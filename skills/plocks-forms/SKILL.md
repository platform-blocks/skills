---
name: plocks-forms
description: Build forms with the @plocks/ui React Native library. Use when composing form screens with Form/Form.Field/Form.Input/Form.Submit or FormLayout/ControlField, wiring input components (Input, PasswordInput, TextArea, NumberInput, Select, AutoComplete, Checkbox, Switch, RadioGroup, SegmentedControl, Slider, PinInput, PhoneInput, DatePickerInput, TimePickerInput, ColorInput, FileInput), using the headless useForm hook (FormController, nested paths, list helpers, schemaResolver), implementing validation (validationSchema, validationRules, validateValue, on-submit/on-blur with React state), choosing controlled vs uncontrolled inputs (value/onChangeText vs onChange, defaultValue/defaultChecked), or handling keyboards (KeyboardAwareLayout, KeyboardManagerProvider) and form accessibility.
---

# plocks Forms

Form building with `@plocks/ui` for React Native (iOS/Android/Web). Everything below imports from the package root unless noted:

```tsx
import { Form, Input, Select, Checkbox, Button, KeyboardAwareLayout } from '@plocks/ui';
```

Four reference files sit alongside this one:

- `references/api.md` — the curated API: how the pieces compose, the union
  types, the defaults that bite. **Read this first.**
- `references/props.md` — generated, exhaustive prop tables for every component
  in this skill. Look here for the complete surface of a single prop.
- `references/icons.md` — generated, every `name` the built-in `Icon` registry
  accepts. Check it before writing `<Icon name="…">`; unlisted names render
  nothing.
- `references/patterns.md` — complete copy-paste screens.

## The form model

**1. Plain React state (recommended default).** Every input is a controlled component. Hold values and errors in `useState`, validate on submit and/or blur, pass `error` strings back into the inputs. This works uniformly across all control types.

**2. Built-in `Form` compound.** `Form` is a real (but thin) state container: a context provider (`FormProvider`) holding `values`, `errors`, `touched`, `isSubmitting`, plus a plain `<View>`. It is geared toward **text inputs** — its field binding speaks `value`/`onChangeText`/`onBlur`.

```tsx
<Form
  initialValues={{ email: '' }}
  validationSchema={{ email: [
    { type: 'required', message: 'Email is required' },
    { type: 'pattern', value: /^[^\s@]+@[^\s@]+\.[^\s@]+$/, message: 'Invalid email' },
  ]}}
  onSubmit={async (values) => { /* called only when validation passes */ }}
>
  <Form.Field name="email">
    <Form.Input label="Email" placeholder="ada@example.com" />
  </Form.Field>
  <Form.Submit>Create account</Form.Submit>
</Form>
```

`FormProps`: `initialValues`, `validationSchema` (`{ [field]: ValidationRule[] }`), `onSubmit(values)`, `validate(values) => errorsMap` (sync or async), `disabled`, `validateOnChange` (default `true`), `validateOnBlur` (default `true`).

Submission (`Form.Submit` press or `submitForm()`): marks all schema fields touched, runs `validate` + the schema, stores errors, and calls `onSubmit(values)` **only if there are no errors**.

Async validation keeps the latest field response and discards obsolete responses after edits or resets. Submit validates a snapshot, cancels that submission if values change during validation, and deduplicates repeated presses. Rejected custom validators use their rule message. `Form` infers values from `initialValues`; use `useFormContext<Values>()` to type-check field names and values in custom controls.

### Form gotchas (verified against source)

- `Form.Field` shares `name`/`disabled`/`required` through context with `Form.Input`, `Form.Label`, and `Form.Error`. A plain `<Input>` inside `Form.Field` renders but is **not bound** to form state — use `Form.Input`, or bind manually with `useFormContext().getFieldProps(name)`.
- `getFieldProps(name)` returns `{ value, onChangeText, onBlur, error, name }` — `error` is only exposed once the field is `touched`, and `value` falls back to `''`. That contract fits `Input`/`PasswordInput`/`TextArea`/`AutoComplete`. Other controls use different prop names (below), so wire them with `values`, `setFieldValue`, `setFieldTouched` from `useFormContext()` instead.
- `Form.Submit` renders a `Button` with its children and shows loading while submission is pending. It disables itself while `isSubmitting`, when the form is `disabled`, or when `isValid` is false.
- `Form.Field`'s `dependsOn` (show/hide/enable/disable/require based on other fields) works; `validation` adds field-level rules, and `validateWhen` conditionally runs them alongside `validationSchema`.
- `Input`'s own `validation` prop (`ValidationRule[]`) works outside a `Form`: the rules run after the field is first blurred and then on every change (debounced by `debounceMs`), and the first failing message is shown while no `error` prop is given. It does not report to a `Form` or block its submit; use `validationSchema` for that.
- A `required` rule passes for `false` (it only rejects `undefined`/`null`/`''`), so validate checkboxes with a `custom` rule: `{ type: 'custom', validator: (v) => v === true, message: '...' }`.

## `useForm` — the headless form hook (0.5.0)

`useForm` is a third option, independent of the `Form` compound: a form store
with no UI. Use it for larger forms, nested values, lists, or schema
validation. It is uncontrolled by default, so a keystroke re-renders only the
field that subscribes to it.

```tsx
import { Button, Checkbox, FormController, Input, isEmail, isNotEmpty, useForm } from '@plocks/ui';

function SignIn() {
  const form = useForm({
    initialValues: { email: '', password: '', remember: false },
    validate: {
      email: isEmail('Enter a valid email'),
      password: isNotEmpty('Enter your password'),
    },
  });

  return (
    <>
      <FormController form={form} name="email">
        {(field) => <Input label="Email" {...field.inputProps} />}
      </FormController>
      <FormController form={form} name="remember" type="checkbox">
        {(field) => <Checkbox label="Remember me" {...field.inputProps} />}
      </FormController>
      <Button loading={form.submitting} onPress={form.onSubmit((values) => save(values))}>
        Sign in
      </Button>
    </>
  );
}
```

- **Bind a field** with `<FormController form={form} name="path">` and spread
  `field.inputProps`. Pass `type="checkbox"`, `"switch"`, `"select"` or
  `"number"` for controls that do not use `value` / `onChangeText`.
  `form.getInputProps(path, { type })` returns the same binding without the
  per-field subscription.
- **Paths are dotted**: `team.name`, `members.0.email`. List helpers
  (`insertListItem`, `removeListItem`, `reorderListItem`) move errors with
  their items. Read a list to render it with `useWatchValue(form, 'members')`.
- **`validate`** is a rules record that mirrors the values, a function
  returning every error, or a Standard Schema (zod, valibot, arktype), directly
  or through `schemaResolver(schema)`. Built-in rules: `isNotEmpty`, `isEmail`,
  `matches`, `isInRange`, `hasLength`, `matchesField`, and
  `when(condition, rule)` for conditional rules.
- **Validation runs on submit by default.** Opt in per field with
  `validateInputOnBlur` / `validateInputOnChange` (`true` or a list of paths).
- **`form.onSubmit(onValid, onInvalid?)`** returns a handler for a `Button`'s
  `onPress`. `form.submitting` is true while the handler's promise is pending.
  `form.focusInput(path)` focuses a field, for example the first invalid one.

### `<Form form={form}>`: the compound on the hook's store

Pass the object `useForm` returns as `form` and the `Form` compound runs on that
store. Field names are paths, lists work, and each part re-renders only for its
own value or error.

```tsx
const form = useForm({
  initialValues: { team: { name: '' }, members: [{ email: '' }] },
  validate: { team: { name: isNotEmpty('Name the team') }, members: { email: isEmail('Enter a valid email') } },
  validateInputOnBlur: true,
});

<Form form={form} onSubmit={values => save(values)}>
  <Form.Field name="team.name" label="Team name">
    <Form.Input />
  </Form.Field>
  <Form.Field name="members.0.email" label="Member 1">
    <Form.Input />
  </Form.Field>
  <Form.Submit>Create team</Form.Submit>
</Form>
```

In this mode:

- The `useForm` options own the values and validation timing. `initialValues`,
  `validate`, `validateOnChange` and `validateOnBlur` on `<Form>` are ignored.
- Errors show as soon as they exist, not only after the field is touched.
- A failed submit focuses the first invalid field that has an input.
- `Form.Submit` is disabled while any error exists.
- `useFormContext().form` is the `useForm` object, for custom fields that use
  `getInputProps` or `useFormField`.

Without the `form` prop, `<Form>` keeps its own state and a `useForm` object
elsewhere on the screen is unrelated to it: a `FormController` inside a plain
`<Form>` is not seen by `Form.Submit`. See `references/api.md` for the full
surface.

## Field anatomy: labels, help text, errors

Text-family inputs (`Input`, `PasswordInput`, `TextArea`, `NumberInput`, `Slider`, `PinInput`, `PhoneInput`, `DatePickerInput`, `TimePickerInput`, `FileInput` — all extend `BaseInputProps`) share:

- `label` — rendered above the field; `required` + `withAsterisk` add the `*` indicator
- `description` — short text directly under the label (above the field)
- `helperText` — text below the field; on `Input` it is hidden while an error shows
- `error` — **string** message below the field; also switches the field into error styling
- `labelProps` / `descriptionProps` — style overrides for the label/description `<Text>`

`Select`, `AutoComplete`, `ColorInput`, `Checkbox`, `Switch` and `Radio` have their own props but the same `label`/`description`/`helperText`/`error` names. `ControlField` has `label`, `description`, and `error` (no `helperText`); `SegmentedControl` has `label` and `description` only.

## Controlled vs uncontrolled + prop-name cheat sheet

Prop names differ per control — React Native text inputs use `onChangeText`, most others use `onChange`. Omit `value`/`checked` and use the `default*` prop for uncontrolled usage where listed.

| Component | Value prop | Change handler | Uncontrolled |
| --- | --- | --- | --- |
| `Input`, `PasswordInput`, `TextArea`, `AutoComplete` | `value: string` | `onChangeText(text)` | `defaultValue` |
| `NumberInput` | `value?: number` | `onChange(value: number \| undefined)` | `defaultValue` |
| `Select<T>` | `value?: T \| null` | `onChange(value, option)` | `defaultValue` |
| `Checkbox`, `Switch` | `checked: boolean` | `onChange(checked)` | `defaultChecked` |
| `ControlField` | `checked: boolean` | `onChange(checked)` | `defaultChecked` |
| `Radio`, `RadioGroup`, `SegmentedControl` | `value: string` | `onChange(value)` | `defaultValue` (SegmentedControl) |
| `Slider` / `RangeSlider` | `value: number` / `[number, number]` | `onChange(value)` | `defaultValue` |
| `PinInput` | `value: string` | `onChange(pin)` + `onComplete(pin)` | `defaultValue` |
| `PhoneInput` | `value: string` (national digits) | `onChange(raw, formatted, meta)` — `meta.e164` is submittable | `defaultValue` |
| `DatePickerInput` | `value: CalendarValue` (`Date \| Date[] \| [Date\|null, Date\|null] \| null`) | `onChange(value)` | `defaultValue` |
| `MonthPickerInput`, `YearPickerInput` | `value?: Date \| null` | `onChange(value)` | `defaultValue` |
| `TimePickerInput` | `value?: TimePickerValue \| null` (`{hours, minutes, seconds?}`) | `onChange(next)` | `defaultValue` |
| `ColorInput` | `value: string` (hex) | `onChange(color)` | `defaultValue` |
| `FileInput` | `value` (`FileInputFile[]`) | `onChange(files: FileInputFile[])` | `defaultValue` |

## Validation

`ValidationRule`: `{ type: 'required' | 'minLength' | 'maxLength' | 'pattern' | 'custom' | 'passwordStrength', value?, message, validator? }`.

Rule builders and the runner are root exports (the `@plocks/ui/Input` subpath has them too):

```tsx
import { validationRules, validateValue } from '@plocks/ui';

const rules = [validationRules.required(), validationRules.email()];
const errors = await validateValue(email, rules); // Promise<string[]> of failed messages
```

Use them inside `validationSchema` (the `Form` runs `validateValue` per field: on change, on blur, and on submit — errors surface once a field is touched) or call `validateValue` yourself in plain-state forms. `validationRules` presets: `required`, `minLength`, `maxLength`, `email`, `url`, `number`, `passwordStrength`, `custom`. `PasswordInput` adds `showStrengthIndicator`, `showVisibilityToggle`, and `strengthValidation` (uses `calculatePasswordStrength`).

## Layout components

- **`ControlField` / `ControlField.Group`** (root export) — a pressable row combining label + description + a checkbox/radio/switch indicator (`variant`, default `'switch'`; `indicatorPosition` default `'right'`). `ControlField.Group` wraps rows in an iOS-settings-style surface with dividers, `title`, and `footer`. Compose `ControlField.Label/.Description/.Indicator/.Error` for full control.
- **`FormLayout` family** — `FormLayout`, `FormSection`, and `FormGroup` are root exports. The layout `FormField` is available from `@plocks/ui/FormLayout`; it is distinct from `Form.Field`. `FormLayout` centers a `maxWidth` column, `FormSection` groups fields under a title, and `FormGroup` arranges rows or columns.

## Styling the parts of a field: the `styles` prop (0.5.0)

`style` styles a field's root. `styles` targets its named parts, with a style
object per part or a function of `(theme, props)`. Since 0.5.0 every field
component takes it, and `theme.components[Name].styles` applies the same
overrides to every instance (see `plocks-theming`).

```tsx
<Select
  label="Favorite sport"
  options={sports}
  styles={{
    label: { textTransform: 'uppercase', letterSpacing: 1 },
    frame: { borderWidth: 2, borderRadius: 0 },
    input: { fontWeight: '600' },
    dropdown: { borderRadius: 0 },
  }}
/>
```

Every labelled field has the frame parts `root`, `label`, `description`,
`error` and `helperText`. Each component adds its own:

| Component | Parts besides the frame parts |
| --- | --- |
| `Input`, `PasswordInput`, `Search` | `frame` (the bordered box), `input` (the text), `startSection`, `endSection` |
| `TextArea` | `frame`, `input`, `startSection`, `endSection`, `bottomSection`, `counter` |
| `NumberInput` | `frame`, `input`, `startSection`, `endSection`, `controls` (the stacked up/down column), `control` (each step button) |
| `PhoneInput` | `frame`, `input`, `startSection`, `endSection`, `dialCode` |
| `Select` | `frame`, `input`, `startSection`, `endSection`, `dropdown` |
| `AutoComplete` | `frame`, `input`, `startSection`, `endSection`, `pill`, `dropdown`, `option` |
| `Cascader` | `frame`, `input`, `startSection`, `endSection`, `dropdown`, `option` |
| `TreeSelect` | `frame`, `input`, `startSection`, `endSection`, `pills`, `pill`, `dropdown` |
| `ColorInput` | `frame`, `input`, `startSection`, `endSection`, `preview`, `dropdown` |
| `FileInput` | `control` (the button or drop zone), `controlLabel`, `fileList`, `file` |
| `PinInput` | `cells` (the row), `cell` (one box), `input` (the character) |
| `Slider`, `RangeSlider` | `track`, `activeTrack`, `thumb`, `tick`, `activeTick`, `tickLabel`, `valueLabel` |
| `Form.Field` | none: the frame parts only |

The choice controls have a different frame, `root`, `body` (the row holding
the control and its label block), `label`, `description`, `error` and
`helperText`, plus:

| Component | Parts |
| --- | --- |
| `Checkbox`, `Radio` | `control`, `indicator` |
| `Switch` | `control`, `track`, `thumb` |
| `Rating` | `control` (the row of stars), `item` (one star) |

Two have their own set: `ControlField` is `root`, `control` (the pressable
row), `label`, `description`, `indicator` and `error`; `SegmentedControl` is
`root`, `indicator`, `item`, `itemLabel`, `label` and `description`.

- **`dropdown` styles the anchored popover only.** It is the floating surface
  anchored to the field. When the field presents its options as a sheet or
  modal instead of an anchored dropdown, that panel is not styled by it.
- Parts drawn by your own render prop are not styled: `pill` is not applied to
  `renderSelectedValue` / `renderPill` output, `option` not to `renderItem`,
  and `file` not to `PreviewComponent`.
- Precedence: `style` wins over `styles.root`, and `labelProps` /
  `descriptionProps` win over `styles.label` / `styles.description`.
- The date and time fields take `styles` too; their parts are in the
  `plocks-dates` skill.

## Keyboard handling

- Wrap form screens in **`KeyboardAwareLayout`** (root export): `KeyboardAvoidingView` + `ScrollView` with keyboard-height padding. Defaults: `scrollable` `true`, `keyboardShouldPersistTaps="handled"`, `enabled` `true`; tune with `behavior`, `keyboardVerticalOffset`, `extraScrollHeight`, `contentContainerStyle`, `scrollRef`.
- Mount **`KeyboardManagerProvider`** near the app root to enable keyboard state tracking. `useKeyboardManager()` gives `isKeyboardVisible`, `keyboardHeight`, `dismissKeyboard()`, and `refocus(componentId)`; inputs opt in to focus restoration via their `keyboardFocusId` prop.
- Per-input keyboard control: `keyboardType`/`inputMode`, `returnKeyType`/`enterKeyHint`, `blurOnSubmit`, `autoFocus`, `showSoftInputOnFocus`, and `onEnter` (fired on submit/enter). `Select` has `keyboardAvoidance` for dropdown positioning.
- `Input type="email" | "password" | "tel" | "number" | "search"` presets keyboard type, secure entry, capitalization, and autocomplete.

## Accessibility

- All `BaseInputProps` inputs accept `accessibilityLabel` (falls back to the string `label`) and `accessibilityHint` (falls back to `helperText`). `Input` announces the label + "required" on focus, renders errors with `role="alert"` + a live region, and announces them assertively on blur.
- `Checkbox`, `Switch`, and `ControlField` accept `accessibilityLabel` for when there is no visible text label. `ControlField` makes the whole row a single pressable/accessible target.
- Always set `testID` on fields you need to reach in tests.

## Anything this skill does not cover

This skill covers form composition, input components, validation, and keyboard
handling. plocks is much larger — 100+ core UI components, 30 chart types, and
85 documented hooks. Do not guess an API for something outside this scope;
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

- **Reporting submit results** — `Toast` (via `useToast`), `Alert`,
  `LoadingOverlay`, `Dialog`. A form screen almost always needs one of these.
- **Date and time pickers in depth** — presets, `dropdownType`, range and
  multiple selection, `DateTimePicker`, and the inline `Calendar`,
  `DatePicker` and `TimePicker` → the `plocks-dates` skill.
- **Tables and lists** for showing submitted data — `DataTable`, `DataList`,
  `Table`.
- **Install and provider wiring** → the `plocks-setup` skill. **Screen
  layout** → `plocks-layout`. **Theme tokens** →
  `plocks-theming`.
