# plocks dates — API reference

Everything imports from `@plocks/dates`. Verified against
`packages/dates/src` at 0.5.0. For the complete prop table of one component,
fetch `https://plocks.dev/llms/components/<Name>.md`.

## Shared types

```ts
type CalendarType = 'single' | 'multiple' | 'range';
type CalendarValue = Date | Date[] | [Date | null, Date | null] | null;
type CalendarLevel = 'month' | 'year' | 'decade';

interface TimePickerValue { hours: number; minutes: number; seconds?: number } // hours 0-23

interface DatePreset { label: string; value: Date | string | (() => Date) }
interface DatePickerPreset {
  label: string;
  value: DatePreset['value'] | readonly [Date | string, Date | string] | (() => readonly [Date, Date]);
}

type PickerDropdownKind = 'popover' | 'sheet' | 'modal';
type PickerDropdownType = PickerDropdownKind | { base?: PickerDropdownKind; xs?: ...; sm?: ...; md?: ...; lg?: ...; xl?: ... };
```

Date-only preset strings (`'2026-03-10'`, `'3/10/2026'`) resolve to local
midnight. A preset outside `minDate` / `maxDate` is disabled; one that cannot be
parsed is skipped.

## Inline components

### Calendar

Controlled only (`value` + `onChange`); there is no `defaultValue`.

| Prop | Type | Default | Notes |
| --- | --- | --- | --- |
| `type` | `CalendarType` | `'single'` | |
| `value` / `onChange` | `CalendarValue` / `(value) => void` | — | |
| `date` / `defaultDate` / `onDateChange` | `Date` | — | The month in view, separate from the selection |
| `level` / `defaultLevel` / `onLevelChange` | `CalendarLevel` | `'month'` | |
| `minDate` / `maxDate` | `Date` | — | |
| `excludeDate` | `(date) => boolean` | — | Return `true` to disable a day |
| `locale` | `string` | `'en-US'` | Month and weekday names, day labels |
| `firstDayOfWeek` | `0–6` | `0` | 0 = Sunday |
| `weekendDays` | `number[]` | — | |
| `numberOfMonths` | `number` | `1` | |
| `consistentWeeks` | `boolean` | `true` | `false` renders four to six rows |
| `highlightToday`, `hideOutsideDates`, `hideWeekdays`, `withCellSpacing` | `boolean` | — | |
| `withNativeLevelSelect` / `yearsSelectRange` | `boolean` / `[number, number]` | — | Month and year `<select>` in the header; web only |
| `getDayProps` / `renderDay` | `(date) => Partial<DayProps>` / `(date) => ReactNode` | — | Per-day state or content |
| `size` / `fullWidth` / `static` | | | `static` turns off navigation and selection |

### DatePicker

`Calendar` with its own state: `value`, `defaultValue`, `onChange`, `type`,
`calendarProps` (any `Calendar` prop), `withNativeLevelSelect`,
`yearsSelectRange`, `accessibilityLabel`, `accessibilityHint`.

### MiniCalendar

A strip of days: `value`, `defaultValue`, `onChange` (`Date | null`),
`numberOfDays` (default `7`), `defaultDate`, `minDate`, `maxDate`, `locale`,
`getDayProps`, `renderDay`, `nextControlProps`, `previousControlProps`.

### MonthPicker / YearPicker

`value` / `onChange` (`Date | null`), `minDate`, `maxDate`, `size`. `MonthPicker`
adds `year`, `onYearChange`, `locale`, `monthLabelFormat` (`'short' | 'long'`),
`monthsPerRow`, `withNativeLevelSelect`, `yearsSelectRange`.

### WeekPicker / QuarterPicker

Period pickers: `type`, `value`, `defaultValue`, `onChange` with
`CalendarValue`. `WeekPicker` takes the other `Calendar` props (so
`firstDayOfWeek` decides where a week starts). `QuarterPicker` takes `year`,
`onYearChange`, `minDate`, `maxDate`, `size` and
`formatQuarter(quarter, year)` (default `'Q' + quarter`).

### TimePicker

Scroll columns for hours, minutes, optional seconds and AM/PM.

| Prop | Type | Default |
| --- | --- | --- |
| `value` / `defaultValue` | `TimePickerValue \| null` | — |
| `onChange` | `(next: TimePickerValue) => void` | — |
| `onChangeComplete` | `(next: TimePickerValue) => void` | — |
| `format` | `12 \| 24` | `24` |
| `withSeconds` | `boolean` | `false` |
| `minuteStep` | `number` | `5` |
| `secondStep` | `number` | `5` |
| `presets` | `string[] \| { label, values }[]` | — |
| `columnWidth` / `columnHeight` / `disabled` | | |

### DateTimePicker.Inline (also exported as `InlineDateTimePicker`)

`value` / `defaultValue` (`Date | null`), `onChange(value: Date)`,
`onPresetSelect(value, preset)`, `disabled`, plus the panel props below.

## Inputs

### Props every picker input shares

| Prop | Type | Default | Notes |
| --- | --- | --- | --- |
| `dropdownType` | `PickerDropdownType` | `'modal'` | `'popover'` on `MaskedDateInput` |
| `applyOnSubmit` | `boolean` | `false` | `true` on `DateTimePicker`. Sheet and modal only |
| `applyLabel` / `cancelLabel` | `string` | `'Apply'` / `'Cancel'` | `DateTimePicker` has `submitButtonLabel` instead of `applyLabel` |
| `onOpen` / `onClose` | `() => void` | — | Not on `MaskedDateInput` |

### DatePickerInput

| Prop | Type | Default |
| --- | --- | --- |
| `value` / `defaultValue` / `onChange` | `CalendarValue` | — |
| `type` | `CalendarType` | `'single'` |
| `calendarProps` | `Partial<CalendarProps>` | — |
| `displayFormat` | `string` | `'MMMM d, yyyy'` |
| `valueDisplay` | `'text' \| 'pills'` | `'text'` |
| `maxDisplayedValues` | `number` | `Infinity` |
| `presets` | `readonly DatePickerPreset[]` | — |
| `closeDropdownOnPresetSelect` | `boolean` | `false` |
| `closeOnSelect` | `boolean` | `true` for `single` |
| `modalTitle` | `string` | by `type` |
| `placeholder` | `string` | `'Pick date'` |
| `clearable` | `boolean` | `false` |
| `withNativeLevelSelect` / `yearsSelectRange` | | |

### MaskedDateInput

A typed date field with one segment per part and an optional calendar button.
`value` / `defaultValue` / `onChange` (`Date | null`), `locale` (default: the
provider's), `fieldOrder`, `separator` (default `'/'`), `withTime`,
`withCalendar` (default `true`), `minDate`, `maxDate`, `invalidMessage`,
`presets` (`readonly DatePreset[]`), `closeDropdownOnPresetSelect`,
`dropdownType` (default `'popover'`), `applyOnSubmit`.

### MonthPickerInput / YearPickerInput

`value` / `defaultValue` / `onChange` (`Date | null`), `formatValue(date)`,
`closeOnSelect`, `modalTitle`. `MonthPickerInput` adds `locale` (default
`'en-US'`), `formatOptions`, `withNativeLevelSelect`, `yearsSelectRange` and
`monthPickerProps`; `YearPickerInput` adds `yearPickerProps`.

### WeekPickerInput / QuarterPickerInput

`type`, `value`, `defaultValue`, `onChange` (`CalendarValue`), `locale`,
`formatValue(date)`, `valueDisplay`, `maxDisplayedValues`, `closeOnSelect`
(default `true` unless `type="multiple"`), `modalTitle`. Pass picker options
through `weekPickerProps` / `quarterPickerProps`.

### TimePickerInput

`value` / `defaultValue` (`TimePickerValue | null`), `onChange(next | null)`,
`allowInput` (default `true`: the user can type `hh:mm`), `format`,
`withSeconds`, `minuteStep`, `secondStep`, `presets`,
`closeDropdownOnPresetSelect`, `autoClose`, `title` (default `'Select time'`),
`pickerButtonLabel`.

### DateTimePicker

| Prop | Type | Default |
| --- | --- | --- |
| `value` / `defaultValue` | `Date \| null` | — |
| `onChange` | `(value: Date \| null) => void` | — |
| `valueFormat` | `string` | `'MMM d, yyyy HH:mm'` |
| `withSeconds` | `boolean` | `false` |
| `timeFormat` | `12 \| 24` | `24` |
| `minuteStep` / `secondStep` | `number` | `1` |
| `minDate` / `maxDate` | `Date` | — |
| `presets` | `readonly DatePreset[]` | — |
| `closeDropdownOnPresetSelect` | `boolean` | `false` |
| `locale` | `string` | `'en-US'` |
| `calendarProps` | `Calendar` props except value, type, limits and `numberOfMonths` | — |
| `timePickerProps` | `{ columnWidth?, columnHeight? }` | — |
| `applyOnSubmit` | `boolean` | `true` |
| `submitButtonLabel` / `cancelLabel` | `string` | — |
| `modalTitle` | `string` | `'Select date and time'` |
| `placeholder` | `string` | `'Pick date and time'` |

The default `valueFormat` gains `:ss` with `withSeconds` and becomes
`hh:mm A` with `timeFormat={12}`.

## @plocks/schedule

`import { Schedule, MonthView, WeekView, DayView, AgendaView, MobileMonthView } from '@plocks/schedule';`

```ts
interface ScheduleEvent<TData = unknown> {
  id: string | number;
  title: string;
  start: Date | string | number;   // DateInput
  end: Date | string | number;     // for allDay, the last day (inclusive)
  allDay?: boolean;
  color?: string;                  // palette name ('primary', 'success', 'primary.7') or a CSS color
  resourceId?: string | number;
  data?: TData;
}
```

Props every view shares: `events`, `date` / `defaultDate` / `onDateChange`,
`locale` (default: the provider's), `firstDayOfWeek` (default: the locale's),
`weekendDays`, `withWeekendDays`, `highlightToday`, `minDate`, `maxDate`,
`labels`, `renderEvent`, `onEventPress(event)`, `withHeader`.

`Schedule` adds `view` / `defaultView` (default `'month'`) / `onViewChange`,
`views` (default `['day', 'week', 'month', 'agenda']`), `compact`,
`headerSection`, and per-view overrides (`monthViewProps`, `weekViewProps`,
`dayViewProps`, `agendaViewProps`, `mobileMonthViewProps`). Below the `md`
breakpoint the month is shown as `MobileMonthView`.

`DayView`, `WeekView` and `Schedule` take the time-grid props: `slotDuration`
(default `30`), `slotHeight`, `minTime`, `maxTime`, `businessHours`,
`withAllDayRow`, `withCurrentTimeIndicator`, `onSlotPress(slot)`,
`onDayPress(date)`, `withEventsDragAndDrop`, `withEventResize`,
`onEventDrop(info)`, `onEventResize(info)`, where `info` is
`EventChangeInfo` (`{ event, start, end }`).
