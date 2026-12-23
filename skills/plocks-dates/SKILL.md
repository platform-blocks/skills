---
name: plocks-dates
description: Pick dates and times with @plocks/dates in a React Native or Expo app. Use when adding a Calendar or inline DatePicker, a date field (DatePickerInput, MaskedDateInput, MonthPickerInput, YearPickerInput, WeekPickerInput, QuarterPickerInput, TimePickerInput), the combined DateTimePicker / DateTimePicker.Inline, range or multiple selection, presets, responsive dropdownType (popover, sheet, modal), applyOnSubmit drafts, pills display, min/max limits, locale and first day of week, or when choosing @plocks/schedule for an event calendar.
---

# plocks Dates

`@plocks/dates` is a separate package from `@plocks/ui`. It has only a root
export, and its peers are `@plocks/ui`, `react` and `react-native`:

```tsx
import {
  Calendar, MiniCalendar, DatePicker, MonthPicker, YearPicker, WeekPicker, QuarterPicker, TimePicker,
  DatePickerInput, MaskedDateInput, MonthPickerInput, YearPickerInput,
  WeekPickerInput, QuarterPickerInput, TimePickerInput,
  DateTimePicker, InlineDateTimePicker, formatDateTime,
  type CalendarValue, type CalendarType, type TimePickerValue, type DatePreset, type DatePickerPreset,
} from '@plocks/dates';
```

Three reference files sit alongside this one:

- `references/api.md` — every component, its value type and the props that
  matter. **Read this first.**
- `references/patterns.md` — complete copy-paste examples.
- `references/props.md` — generated, exhaustive prop tables for every component
  in this skill.

## Pick the right component

| Need | Use |
| --- | --- |
| A month grid on the page | `Calendar` (controlled only) or `DatePicker` (adds `defaultValue`) |
| A one-week strip | `MiniCalendar` |
| A form field that opens a calendar | `DatePickerInput` |
| A field the user types into, segment by segment | `MaskedDateInput` |
| A month, year, week or quarter | `MonthPickerInput`, `YearPickerInput`, `WeekPickerInput`, `QuarterPickerInput` (inline: `MonthPicker`, `YearPicker`, `WeekPicker`, `QuarterPicker`) |
| A time of day | `TimePickerInput` (inline: `TimePicker`) |
| A date and a time as one `Date` | `DateTimePicker` (inline: `DateTimePicker.Inline`) |
| Events laid out on a day, week or month | `Schedule` from `@plocks/schedule`, not this package |

Every `*Input` except `MaskedDateInput` takes the shared field props (`label`,
`description`, `error`, `helperText`, `required`, `disabled`, `readOnly`, `size`,
`radius`, `variant`) plus `placeholder`, `clearable`, `startSection` and
`endSection`, and its ref is a `FieldHandle` (`focus()`, `blur()`, `clear()`).
`MaskedDateInput` takes a smaller set (`label`, `description`, `error`,
`helperText`, `required`, `disabled`, `readOnly`, `size`) and no ref.

## Values

- `type` is `'single'` (default), `'multiple'` or `'range'` on `Calendar`,
  `DatePicker`, `DatePickerInput`, `WeekPicker(Input)` and `QuarterPicker(Input)`.
- `CalendarValue` is `Date | Date[] | [Date | null, Date | null] | null`.
  `onChange` is typed with the whole union, so narrow it for your `type`:
  `onChange={(next) => setRange(next as [Date | null, Date | null])}`.
- A range in progress is `[start, null]`. Do not treat it as complete until both
  entries are set.
- Week and quarter values are local midnight on the first day of the period.
- `MonthPickerInput`, `YearPickerInput`, `MaskedDateInput` and `DateTimePicker`
  use `Date | null`. `TimePickerInput` uses `TimePickerValue`
  (`{ hours, minutes, seconds? }`, hours 0–23), not a `Date`.
- All of them are controlled with `value` + `onChange` or uncontrolled with
  `defaultValue`, except `Calendar`, which has no `defaultValue`.

## Limits, locale and the calendar grid

`Calendar` owns these props: `minDate`, `maxDate`, `excludeDate(date)`,
`locale` (default `'en-US'`), `firstDayOfWeek` (0 = Sunday, the default),
`weekendDays`, `numberOfMonths`, `highlightToday`, `hideOutsideDates`,
`consistentWeeks` and `withNativeLevelSelect`.

`DatePicker` and `DatePickerInput` do not repeat them. Pass them through
`calendarProps`:

```tsx
<DatePickerInput
  label="Start date"
  calendarProps={{ minDate: today, locale: 'de-DE', firstDayOfWeek: 1 }}
/>
```

`MaskedDateInput` and `DateTimePicker` take `minDate`, `maxDate` and `locale`
directly. `DateTimePicker` limits are moments: a time outside them is moved to
the limit.

`consistentWeeks` defaults to `true` (always six week rows, so the height does
not jump). Set it to `false` to render only the weeks the month touches.

## Presentation: `dropdownType` and `applyOnSubmit`

Every picker input opens a panel. `dropdownType` chooses how:

- `'modal'` — a centered card. The default for every input except
  `MaskedDateInput`, whose default is `'popover'`.
- `'sheet'` — a bottom sheet.
- `'popover'` — a dropdown anchored to the field on desktop web. On native and
  on phone or tablet browsers it becomes the centered card.
- A responsive object: `{ base: 'sheet', md: 'popover' }`.

`applyOnSubmit` turns the selection into a draft while the panel is a sheet or
modal: the value changes when the user presses Apply, and closing the panel
discards it. It has no effect on a popover. It defaults to `false`, except on
`DateTimePicker`, where it defaults to `true`. Labels: `applyLabel` and
`cancelLabel` (`DateTimePicker` uses `submitButtonLabel` instead of `applyLabel`).

## Presets

- `DatePickerInput presets` — `{ label, value }[]`. `value` is a `Date`, a date
  string, a function returning a `Date`, or for `type="range"` a `[start, end]`
  pair (or a function returning one).
- `MaskedDateInput` and `DateTimePicker` `presets` — `{ label, value }[]` where
  `value` is a `Date`, a date string, or `() => Date`.
- `TimePicker` and `TimePickerInput` `presets` — 24-hour `'HH:mm'` or
  `'HH:mm:ss'` strings, or `{ label, values }[]` groups.
- `closeDropdownOnPresetSelect` (default `false`) closes the panel on a pick.

Use a function for relative presets (`() => new Date()`), so "Today" is resolved
when it is pressed and not when the module loads.

## Multiple values as pills

With `type="multiple"`, `valueDisplay="pills"` draws each value as a removable
pill, and `maxDisplayedValues` collapses the rest into "+N". It works on
`DatePickerInput`, `WeekPickerInput` and `QuarterPickerInput`.

## Styling parts: the `styles` prop (0.5.0)

Every input in this package takes `styles`, a style per named part (or a
function of `(theme, props)`), and `theme.components[Name].styles` applies the
same overrides theme-wide.

```tsx
<DatePickerInput
  label="Launch date"
  placeholder="Pick a date"
  styles={{
    label: { textTransform: 'uppercase', letterSpacing: 1 },
    frame: { borderWidth: 2, borderRadius: 0 },
    input: { fontWeight: '600' },
  }}
/>
```

| Component | Parts |
| --- | --- |
| `DatePickerInput`, `MonthPickerInput`, `YearPickerInput`, `WeekPickerInput`, `QuarterPickerInput`, `DateTimePicker` | `root`, `label`, `description`, `error`, `helperText`, `frame` (the bordered trigger box), `input` (the formatted value or placeholder), `startSection`, `endSection` (the trailing icon), `pills`, `pill`, `dropdown` |
| `TimePickerInput` | the same without `pills` and `pill` |
| `MaskedDateInput` | `root`, `label`, `description`, `error`, `helperText`, `frame`, `input` (one segment), `separator` (the text between two segments) |

`pills` and `pill` are the row and the single pill of `valueDisplay="pills"`.
**`dropdown` styles the anchored popover only**, which is the panel of
`dropdownType="popover"` on desktop web. A sheet or modal panel, including the
centered card a popover falls back to elsewhere, is not styled by it.

## Display format

- `DatePickerInput displayFormat` — tokens `yyyy`, `yy`, `MMMM`, `MMM`, `MM`,
  `M`, `dd`, `d`. Default `'MMMM d, yyyy'`.
- `DateTimePicker valueFormat` — the same tokens plus `HH`, `H`, `hh`, `h`,
  `mm`, `ss`, `A`, `a`; text in `[brackets]` is literal. `formatDateTime` is the
  exported formatter behind it.
- `MonthPickerInput` — `locale` + `formatOptions`, or `formatValue(date)`.
- `YearPickerInput`, `WeekPickerInput`, `QuarterPickerInput` — `formatValue(date)`.

## Event calendars: `@plocks/schedule`

`@plocks/schedule` is a different package for showing events, not picking
dates. `Schedule` is the full calendar (header, view switcher, and day, week,
month and agenda views); `MonthView`, `WeekView`, `DayView`, `AgendaView` and
`MobileMonthView` are the views on their own.

```tsx
import { Schedule, type ScheduleEvent } from '@plocks/schedule';

const events: ScheduleEvent[] = [
  { id: 1, title: 'Standup', start: new Date(2026, 2, 10, 9), end: new Date(2026, 2, 10, 9, 30) },
  { id: 2, title: 'Offsite', start: new Date(2026, 2, 11), end: new Date(2026, 2, 12), allDay: true, color: 'warning' },
];

<Schedule events={events} defaultView="week" h={560} />
```

Keep the `events` array identity stable between renders; the layout is memoized
on it. Drag and drop is opt-in (`withEventsDragAndDrop`, `withEventResize`) and
reports through `onEventDrop` / `onEventResize`, which you apply to your own
state. See `references/api.md` for the shared view props.

## Pitfalls

1. **`minDate` on `DatePickerInput` is not a prop.** Put it in `calendarProps`.
2. **`onChange` is not narrowed by `type`.** Cast or check the value.
3. **`dropdownType="popover"` is not a popover everywhere.** It is the centered
   card on native and on small web viewports.
4. **`DateTimePickerProps` changed shape in 0.5.0.** It now describes the new
   field; code typed against the old shape needs updating.
5. **`withNativeLevelSelect` only changes the header on web.** Native platforms
   keep the level button.
6. **`TimePickerInput` does not return a `Date`.** Combine its
   `{ hours, minutes }` with a date yourself, or use `DateTimePicker`.
7. **`locale` on the calendar components defaults to `'en-US'`,** not to the
   provider's locale. Pass it explicitly. `MaskedDateInput`, `WeekPickerInput`
   and `QuarterPickerInput` do follow the provider's locale.
8. **`styles.dropdown` does nothing on a sheet or modal.** It only reaches the
   anchored popover (`dropdownType="popover"` on desktop web).

## Anything this skill does not cover

This skill covers `@plocks/dates` and points at `@plocks/schedule`. plocks is
much larger — 100+ core UI components, 30 chart types, and 85 documented hooks.
Do not guess an API for something outside this scope; fetch the generated docs
instead:

| What you need | Where |
| --- | --- |
| Index of every page, one line each | `https://plocks.dev/llms.txt` |
| One component or chart | `https://plocks.dev/llms/components/<Name>.md` |
| One hook | `https://plocks.dev/llms/hooks/<useName>.md` |
| Everything in one file (over 2 MB) | `https://plocks.dev/llms-full.txt` |

`<Name>` is the exact PascalCase export name — `.../llms/components/DatePickerInput.md`,
`.../llms/components/Schedule.md`. Each page carries the component's full prop
table and runnable examples, generated from the source.

Notably outside this skill:

- **Form state and validation** around a date field → `plocks-forms`.
- **Install and provider wiring** → `plocks-setup`.
- **The schedule views in depth** — custom event rendering, business hours,
  slot sizing and the layout utilities are on the `Schedule`, `WeekView`,
  `DayView`, `MonthView` and `AgendaView` pages.
