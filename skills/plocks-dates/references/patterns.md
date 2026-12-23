# plocks dates — copy-paste patterns

Every example imports from `@plocks/dates` (and `@plocks/ui` where shown).

## Date field with a minimum date and an error

```tsx
import { useMemo, useState } from 'react';
import { DatePickerInput } from '@plocks/dates';

export function DueDateField() {
  const [value, setValue] = useState<Date | null>(null);
  const today = useMemo(() => {
    const date = new Date();
    date.setHours(0, 0, 0, 0);
    return date;
  }, []);

  return (
    <DatePickerInput
      label="Due date"
      placeholder="Select a date"
      value={value}
      onChange={(next) => setValue(next as Date | null)}
      error={value && value < today ? 'Date cannot be in the past' : undefined}
      calendarProps={{ minDate: today, highlightToday: true }}
      clearable
      fullWidth
    />
  );
}
```

## Range field: sheet on phones, popover on desktop, applied on submit

```tsx
import { useState } from 'react';
import { DatePickerInput } from '@plocks/dates';

type Range = [Date | null, Date | null];

export function StayField() {
  const [range, setRange] = useState<Range>([null, null]);

  return (
    <DatePickerInput
      type="range"
      label="Stay"
      value={range}
      onChange={(next) => setRange((next as Range | null) ?? [null, null])}
      dropdownType={{ base: 'sheet', md: 'popover' }}
      applyOnSubmit
      fullWidth
    />
  );
}
```

With `applyOnSubmit`, `onChange` fires once, when the user presses Apply in the
sheet. On the desktop popover it fires on every pick, so `[start, null]` can
reach your state there.

## Presets

```tsx
import { DatePickerInput } from '@plocks/dates';

const inDays = (days: number) => () => {
  const date = new Date();
  date.setDate(date.getDate() + days);
  return date;
};

export function DuePresets() {
  return (
    <DatePickerInput
      label="Due date"
      presets={[
        { label: 'Today', value: inDays(0) },
        { label: 'Tomorrow', value: inDays(1) },
        { label: 'In a week', value: inDays(7) },
      ]}
      closeDropdownOnPresetSelect
      fullWidth
    />
  );
}
```

## Multiple dates as pills

```tsx
import { DatePickerInput } from '@plocks/dates';

export function DaysOff() {
  return (
    <DatePickerInput
      type="multiple"
      label="Days off"
      valueDisplay="pills"
      maxDisplayedValues={2}
      displayFormat="MMM d"
      defaultValue={[new Date(2026, 2, 3), new Date(2026, 2, 10), new Date(2026, 2, 17)]}
      fullWidth
    />
  );
}
```

## Date and time in one field

```tsx
import { useState } from 'react';
import { DateTimePicker } from '@plocks/dates';

export function DepartureField() {
  const [value, setValue] = useState<Date | null>(null);

  return (
    <DateTimePicker
      label="Departure"
      value={value}
      onChange={setValue}
      timeFormat={12}
      minDate={new Date(2026, 2, 5, 9, 0)}
      maxDate={new Date(2026, 2, 25, 18, 0)}
      presets={[{ label: 'Now', value: () => new Date() }]}
      dropdownType={{ base: 'sheet', md: 'popover' }}
      submitButtonLabel="Set departure"
      fullWidth
    />
  );
}
```

## Inline date and time panel

```tsx
import { useState } from 'react';
import { DateTimePicker } from '@plocks/dates';

export function InlinePanel() {
  const [value, setValue] = useState<Date | null>(new Date(2026, 2, 10, 14, 30));

  return <DateTimePicker.Inline value={value} onChange={setValue} minuteStep={5} />;
}
```

## Inline range calendar, two months, Monday first

```tsx
import { useState } from 'react';
import { DatePicker } from '@plocks/dates';

type Range = [Date | null, Date | null] | null;

export function RangeCalendar() {
  const [value, setValue] = useState<Range>(null);

  return (
    <DatePicker
      type="range"
      value={value}
      onChange={(next) => setValue(next as Range)}
      calendarProps={{ numberOfMonths: 2, firstDayOfWeek: 1, locale: 'en-GB', consistentWeeks: false }}
    />
  );
}
```

## Typed date with a calendar button

```tsx
import { MaskedDateInput } from '@plocks/dates';

export function BirthDate() {
  return <MaskedDateInput label="Date of birth" maxDate={new Date()} />;
}
```

## Time, week, month and quarter fields

```tsx
import {
  MonthPickerInput, QuarterPickerInput, TimePickerInput, WeekPickerInput,
} from '@plocks/dates';

export function PeriodFields() {
  return (
    <>
      <TimePickerInput
        label="Meeting time"
        presets={['09:00', '10:30', '13:00', '15:30', '17:00']}
        closeDropdownOnPresetSelect
        fullWidth
      />
      <WeekPickerInput type="range" label="Reporting period" clearable />
      <MonthPickerInput label="Billing cycle" placeholder="Select a month" clearable fullWidth />
      <QuarterPickerInput label="Quarter" />
    </>
  );
}
```

## Event calendar with drag and drop (`@plocks/schedule`)

```tsx
import { useState } from 'react';
import { Schedule, type EventChangeInfo, type ScheduleEvent } from '@plocks/schedule';

const initial: ScheduleEvent[] = [
  { id: 1, title: 'Standup', start: new Date(2026, 2, 10, 9), end: new Date(2026, 2, 10, 10) },
  { id: 2, title: 'Design review', start: new Date(2026, 2, 11, 13), end: new Date(2026, 2, 11, 15), color: 'success' },
];

export function TeamCalendar() {
  const [events, setEvents] = useState(initial);
  const apply = ({ event, start, end }: EventChangeInfo) =>
    setEvents((current) => current.map((item) => (item.id === event.id ? { ...item, start, end } : item)));

  return (
    <Schedule
      events={events}
      defaultDate={new Date(2026, 2, 10)}
      defaultView="week"
      withEventsDragAndDrop
      withEventResize
      onEventDrop={apply}
      onEventResize={apply}
      h={560}
    />
  );
}
```
