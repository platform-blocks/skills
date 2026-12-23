# plocks testing — patterns

The native examples use `@testing-library/react-native`; the web examples use
`@testing-library/react` under the jsdom project from `api.md`.

## Render helper

```tsx
import React from 'react';
import { render } from '@testing-library/react-native';
import { PlocksProvider } from '@plocks/ui';

type ProviderProps = Partial<React.ComponentProps<typeof PlocksProvider>>;

export const renderWithPlocks = (ui: React.ReactElement, props: ProviderProps = {}) =>
  render(<PlocksProvider {...props}>{ui}</PlocksProvider>);
```

For web DOM tests the helper is the same with `render` imported from
`@testing-library/react`.

## Smoke test without Testing Library

What the starter templates ship: `react-test-renderer` only.

```tsx
import renderer, { act } from 'react-test-renderer';
import { PlocksProvider, Text } from '@plocks/ui';

test('renders app content', async () => {
  let tree: renderer.ReactTestRenderer;
  await act(async () => {
    tree = renderer.create(
      <PlocksProvider>
        <Text>Hello plocks</Text>
      </PlocksProvider>
    );
  });

  expect(JSON.stringify(tree!.toJSON())).toContain('Hello plocks');

  await act(async () => {
    tree!.unmount();
  });
});
```

## Button and field (native)

```tsx
import { fireEvent, screen } from '@testing-library/react-native';
import { Button, Input } from '@plocks/ui';
import { renderWithPlocks } from './renderWithPlocks';

test('presses a button found by role and name', () => {
  const onPress = jest.fn();
  renderWithPlocks(<Button title="Save" onPress={onPress} />);

  fireEvent.press(screen.getByRole('button', { name: 'Save' }));

  expect(onPress).toHaveBeenCalledTimes(1);
});

test('types into a field found by its label', () => {
  const onChangeText = jest.fn();
  renderWithPlocks(<Input label="Email" value="" onChangeText={onChangeText} />);

  fireEvent.changeText(screen.getByLabelText('Email'), 'ada@example.com');

  expect(onChangeText).toHaveBeenCalledWith('ada@example.com');
});
```

## Toast (native)

`PlocksProvider` mounts the toast provider, so the component under test only
needs `useToast()`.

```tsx
import { fireEvent, screen } from '@testing-library/react-native';
import { Button, useToast } from '@plocks/ui';
import { renderWithPlocks } from './renderWithPlocks';

function SaveButton() {
  const toast = useToast();
  return <Button title="Save" onPress={() => toast.success('Saved')} />;
}

test('shows a toast after saving', async () => {
  renderWithPlocks(<SaveButton />);

  fireEvent.press(screen.getByRole('button', { name: 'Save' }));

  expect(await screen.findByText('Saved')).toBeTruthy();
});
```

## Toast auto-hide with fake timers (native)

```tsx
import { act, fireEvent, screen } from '@testing-library/react-native';
import { Button, useToast } from '@plocks/ui';
import { renderWithPlocks } from './renderWithPlocks';

beforeEach(() => jest.useFakeTimers());
afterEach(() => {
  act(() => {
    jest.runOnlyPendingTimers();
  });
  jest.useRealTimers();
});

/** Advances in steps so timers scheduled by each step's re-render also run. */
function advance(ms: number, step = 250) {
  for (let elapsed = 0; elapsed < ms; elapsed += step) {
    act(() => {
      jest.advanceTimersByTime(step);
    });
  }
}

function SaveButton() {
  const toast = useToast();
  return <Button title="Save" onPress={() => toast.show({ message: 'Saved', autoHide: 2000 })} />;
}

test('the toast leaves after autoHide', () => {
  renderWithPlocks(<SaveButton />);
  fireEvent.press(screen.getByRole('button', { name: 'Save' }));

  advance(250);
  expect(screen.getByText('Saved')).toBeTruthy();

  advance(4000);
  expect(screen.queryByText('Saved')).toBeNull();
});
```

The last assertion holds when Reanimated is mocked so that animations finish at
once. With the real library the toast is removed when its exit animation
completes, so wait for it with `waitFor` instead of asserting right after the
advance.

## Dialog (native)

```tsx
import { useState } from 'react';
import { fireEvent, screen } from '@testing-library/react-native';
import { Button, Dialog, Text } from '@plocks/ui';
import { renderWithPlocks } from './renderWithPlocks';

function Confirm() {
  const [opened, setOpened] = useState(false);
  return (
    <>
      <Button title="Delete" onPress={() => setOpened(true)} />
      <Dialog opened={opened} onClose={() => setOpened(false)} title="Delete project?">
        <Text>This cannot be undone.</Text>
      </Dialog>
    </>
  );
}

test('opens the dialog', async () => {
  renderWithPlocks(<Confirm />);
  expect(screen.queryByText('Delete project?')).toBeNull();

  fireEvent.press(screen.getByRole('button', { name: 'Delete' }));

  expect(await screen.findByText('Delete project?')).toBeTruthy();
  expect(screen.getByText('This cannot be undone.')).toBeTruthy();
  expect(screen.getByLabelText('Close dialog')).toBeTruthy();
});
```

## Dialog (web DOM)

```tsx
import { useState } from 'react';
import { fireEvent, render, screen, waitFor } from '@testing-library/react';
import { Button, Dialog, PlocksProvider, Text } from '@plocks/ui';

function Confirm() {
  const [opened, setOpened] = useState(false);
  return (
    <>
      <Button title="Delete" onPress={() => setOpened(true)} />
      <Dialog opened={opened} onClose={() => setOpened(false)} title="Delete project?">
        <Text>This cannot be undone.</Text>
      </Dialog>
    </>
  );
}

test('is a modal dialog named by its title and closes', async () => {
  render(
    <PlocksProvider>
      <Confirm />
    </PlocksProvider>
  );

  fireEvent.click(screen.getByRole('button', { name: 'Delete' }));

  const dialog = await screen.findByRole('dialog', { name: 'Delete project?' });
  expect(dialog.getAttribute('aria-modal')).toBe('true');

  fireEvent.click(screen.getByRole('button', { name: 'Close dialog' }));

  // The dialog stays mounted until its exit animation ends.
  await waitFor(() => expect(screen.queryByRole('dialog')).toBeNull());
});
```

## Popover (web DOM)

```tsx
import { act, fireEvent, render, screen } from '@testing-library/react';
import { Button, PlocksProvider, Popover, Text } from '@plocks/ui';

// jsdom has no layout; give every element a box so the dropdown can be placed.
const originalRect = Element.prototype.getBoundingClientRect;
beforeAll(() => {
  Element.prototype.getBoundingClientRect = () =>
    ({ x: 20, y: 40, top: 40, left: 20, right: 180, bottom: 80, width: 160, height: 40, toJSON: () => ({}) }) as DOMRect;
});
afterAll(() => {
  Element.prototype.getBoundingClientRect = originalRect;
});

/** Lets positioning (async measure and a debounced re-measure) settle. */
const settle = () =>
  act(async () => {
    await new Promise((resolve) => setTimeout(resolve, 150));
  });

test('opens the dropdown', async () => {
  render(
    <PlocksProvider>
      <Popover>
        <Popover.Target>
          <Button title="Filters" />
        </Popover.Target>
        <Popover.Dropdown>
          <Text>Filter options</Text>
        </Popover.Dropdown>
      </Popover>
    </PlocksProvider>
  );
  expect(screen.queryByText('Filter options')).toBeNull();

  fireEvent.click(screen.getByRole('button', { name: 'Filters' }));
  await settle();

  expect(screen.getByText('Filter options')).toBeTruthy();
});
```

## Direction and color scheme

```tsx
import { screen } from '@testing-library/react-native';
import { Text, useDirection, useTheme } from '@plocks/ui';
import { renderWithPlocks } from './renderWithPlocks';

function Probe() {
  const { isRTL } = useDirection();
  const theme = useTheme();
  return <Text>{`${isRTL ? 'rtl' : 'ltr'} ${theme.colorScheme}`}</Text>;
}

test('renders right-to-left in the dark scheme', () => {
  renderWithPlocks(<Probe />, {
    direction: { initialDirection: 'rtl' },
    colorSchemeMode: 'dark',
  });

  expect(screen.getByText('rtl dark')).toBeTruthy();
});
```
