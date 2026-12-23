---
name: plocks-feedback-overlays
description: Show feedback and overlays with the @plocks/ui React Native library. Use when raising notifications with Toast/ToastProvider/useToast, opening modals, bottom sheets or confirm prompts with Dialog/DialogProvider/useDialog/useSimpleDialog (sticky footer, close guard, snap points), sliding side panels with Drawer, product walkthroughs with Tour, attaching anchored overlays (Popover, Menu/MenuDropdown/MenuItem, Tooltip, ContextMenu), rendering inline messages with Alert, or showing loading and progress state (Loader, LoadingOverlay, Overlay, Progress, Ring, Skeleton), including open-state management with useDisclosure.
---

# plocks Feedback & Overlays

Everything that appears *over* or *about* the current screen in
`@plocks/ui` — notifications, modals, anchored dropdowns, inline
messages, and loading state. All imports are from the package root:

```tsx
import {
  ToastProvider, useToast, toasts, Toast,
  Dialog, DialogProvider, DialogRenderer, useDialog, useSimpleDialog, useDialogCloseGuard,
  Drawer, Tour, useTour,
  Popover, Menu, MenuDropdown, MenuItem, Tooltip, ContextMenu,
  Alert, Overlay, LoadingOverlay, Loader, Progress, Ring, Skeleton,
  useDisclosure,
} from '@plocks/ui';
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

## Pick the right component

| Need | Use |
| --- | --- |
| Transient "it worked" / "it failed" message | `useToast()` |
| Blocking decision or a form over the screen | `Dialog` (or `useSimpleDialog`) |
| A side panel (filters, details, navigation) | `Drawer` |
| A guided walkthrough of the screen | `Tour` |
| Persistent message *inside* the page flow | `Alert` |
| Rich content anchored to a trigger | `Popover` |
| A list of actions anchored to a trigger | `Menu` |
| Short text hint on hover/focus | `Tooltip` |
| Right-click / long-press actions | `ContextMenu` |
| Block a region while it loads | `LoadingOverlay` |
| Placeholder while content loads | `Skeleton` |
| Determinate progress | `Progress` (bar) or `Ring` (circular) |
| Indeterminate spinner | `Loader` |
| A bare dimming layer you position yourself | `Overlay` |

## Providers — what is and is not mounted for you

`PlocksProvider` mounts `OverlayProvider` + `OverlayRenderer` for you
(controlled by `withOverlays`, default `true`). So **`Popover`, `Menu`,
`Tooltip` and `ContextMenu` work with no extra setup.**

It also mounts a `ToastProvider`, so `useToast()` works with no setup.
Configure it with the `toast` prop, or pass `toast={false}` to leave it out.
A `ToastProvider` you mount yourself still works: inside `PlocksProvider` it
takes over, and above it the built-in one is skipped.

`DialogProvider` is **not** mounted automatically. If you use `useDialog()`
or `useSimpleDialog()`, add it inside `PlocksProvider` **together with one
`DialogRenderer`**. The provider only holds the list of open dialogs; the
renderer is what draws them. A declarative `<Dialog opened>` needs neither.

```tsx
<PlocksProvider toast={{ defaultPosition: 'top', limit: 3 }}>
  <DialogProvider>
    <App />
    <DialogRenderer />
  </DialogProvider>
</PlocksProvider>
```

## Toast

`useToast()` returns the toast API. Every method returns the toast's `id`:

```tsx
const toast = useToast();

toast.success('Saved');                       // string shortcut
toast.error({ title: 'Upload failed', message: 'Try again.' });
toast.info('Synced');                         // also: warning, warn (alias), info

const id = toast.show({ title: 'Custom', severity: 'info', autoHide: 0 });
toast.update(id, { title: 'Updated' });
toast.hide(id);
toast.hideAll();
```

`toast.promise(promise, { pending, success, error })` drives one toast through a
promise's lifecycle; `success` and `error` may be functions of the resolved
value / thrown error. `toast.batch([...])` shows several at once and returns
their ids; `groupId` + `toast.hideGroup(groupId)` dismisses a set together.

Key `ToastOptions`: `title`, `message` (or `children`), `severity`
(`'info' | 'success' | 'warning' | 'error'`), `variant`
(`'light' | 'filled' | 'outline'`), `color`, `autoHide` (ms, `0` = never),
`persistent`, `position` (`'top' | 'bottom' | 'left' | 'right'`),
`actions: { label, onPress, color }[]`, `dismissOnTap`, `priority`, `groupId`.

`presentation: 'snackbar'` (0.5.0) renders the compact one-line form with at
most one button: `action: { label, onPress }`, or the first of `actions`.
Pressing it also dismisses the snackbar, and the close button is off by
default. `autoCloseProgressPosition` places the auto-close progress line
(default `'bottom'`).

`ToastProvider` sets the defaults: `defaultPosition`, `limit` (max per
position), `autoHide`, `defaultVariant`, `defaultSize`.

**Outside React** — import the module-level `toasts` object. It has the same
methods as `useToast()` and needs no hook, so it works in a service module or
an HTTP interceptor: `toasts.error('Session expired')`. Calls made before a
`ToastProvider` has mounted are queued and replayed when it does, except
`toasts.promise()` (pitfall 9).

## Dialog

Two ways to open one.

**1. Controlled component** — you own the state through `opened`.

```tsx
const [opened, { open, close }] = useDisclosure(false);

<Dialog opened={opened} onClose={close} title="Delete project" variant="modal">
  <Text>This cannot be undone.</Text>
</Dialog>
```

`variant`: `'modal'` | `'bottomsheet'` | `'fullscreen'`. Other useful props:
`closable`, `backdrop`, `backdropClosable`, `showHeader`, `w`/`h`, `radius`,
`transitionDuration` (`0` = instant), `autoFocus`, `trapFocus` (web, default
`true`), `bottomSheetSwipeZone` (`'container' | 'handle' | 'none'`).

**2. Imperative** — needs `DialogProvider` and `DialogRenderer`. `useDialog()` gives
`openDialog(config) => id`, `closeDialog(id)`, `closeAllDialogs()`.
`useSimpleDialog()` wraps it with `modal`, `bottomSheet`, `fullScreen`,
`confirm`, `close`, `closeAll`:

```tsx
const dialog = useSimpleDialog();
const id = dialog.modal(<Text>Body</Text>, { title: 'Details' });
dialog.close(id);
```

`confirm(message, options)` opens a prompt with Cancel and Confirm buttons
that close it:

```tsx
dialog.confirm('This permanently removes the project and its data.', {
  title: 'Delete project',
  confirmText: 'Delete',
  destructive: true,                 // confirm button in the error color
  onConfirm: () => remove(project.id),
  onCancel: () => track('delete-cancelled'),
});
```

Options: `onConfirm`, `onCancel`, `confirmText`, `cancelText` (both default to
the translated `plocks.confirm` / `plocks.cancel`), `destructive`, `variant`
(`'modal'` or `'bottomsheet'`), plus the shared options (`title`, `closable`,
`backdrop`, `backdropClosable`, `width`, `height`, `p`, `autoFocus`,
`trapFocus`, `footer`, `onBeforeClose`). See pitfall 4 for what `onCancel`
does not cover.

### Footer, close guard and snap points (0.5.0)

- **Sticky footer** — pass `footer`, or put `<Dialog.Footer>` as a direct
  child. It stays pinned while the body scrolls.
- **Close guard** — `onBeforeClose(reason)` runs before every user-initiated
  close (close button, Escape, backdrop press, swipe, Android back). Return or
  resolve `false` to keep the dialog open. A descendant such as a form can
  register its own guard with `useDialogCloseGuard(dirty ? guard : null)`. All
  guards must allow the close.
- **Snap points** — on `variant="bottomsheet"`, `snapPoints={[0.3, 0.6, 1]}`
  sets the heights the sheet rests at: fractions of the available height, px
  (numbers above 1), `'50%'`, or `'content'`. Control the index with
  `activeSnapPoint` / `onActiveSnapPointChange`, or set
  `defaultActiveSnapPoint`. A drag handle is shown (`withHandle`).
- **`fullScreenBelow`** — a breakpoint key or px width below which the dialog
  is full screen.
- **`scrollable`** — a modal or fullscreen dialog only moves its body into a
  scroll view once it has a footer to pin (or a non-sticky header), and that
  move remounts the body. Set `scrollable` when a footer may appear while the
  dialog is open, so the body keeps its state, scroll position and focus. A
  bottom sheet always scrolls. Leave it off around content that scrolls itself
  (a `FlatList`).
- **Visible stacking** is opt-in: `withStackTransform` and `maxStackDepth`.

```tsx
<Dialog opened={opened} title="New note" onBeforeClose={() => !dirty} onClose={close}>
  <Input label="Note" value={draft} onChangeText={setDraft} />
  <Dialog.Footer>
    <Button variant="secondary" onPress={close}>Cancel</Button>
    <Button onPress={save}>Save</Button>
  </Dialog.Footer>
</Dialog>
```

## Drawer (0.5.0)

A panel that slides in from an edge. It is controlled like `Dialog`, and
shares its footer and close guard.

```tsx
<Drawer opened={opened} title="Notifications" onClose={() => setOpened(false)}>
  <Text>You are all caught up.</Text>
</Drawer>
```

- `position`: `'left' | 'right' | 'top' | 'bottom' | 'start' | 'end'` (default
  `'right'`; `start` / `end` follow the reading direction).
- `size`: px, a percentage (`'40%'`), a token (`xs` 280 to `xl` 680, default
  `'md'`), or `'auto'`.
- `withOverlay={false}` makes it non-modal: no scrim, no focus trap, and the
  page stays interactive.
- A non-modal drawer opened **while a `Dialog` (or modal drawer) is open**
  renders inside that dialog's window, above it. The host is picked once per
  opening: a non-modal drawer that was already open stays **under** a dialog
  opened later. Close and reopen it to bring it above.
- `keepMounted` keeps the content mounted while closed, and such a drawer
  stays in the layer it was first mounted in. Rendered inside a `Dialog` it
  shows above that dialog; rendered outside one it sits below any open
  `Dialog` on iOS and Android.
- `footer` / `<Drawer.Footer>`, `onBeforeClose`, `fullScreenBelow`,
  `keepMounted`, `withCloseButton`, `closeOnBackdropPress`, `closeOnEscape`.
- Swipe to dismiss is on by default on iOS and Android, off on web
  (`withSwipe`).

## Tour (0.5.0)

A step-by-step walkthrough that spotlights parts of the screen. Wrap each
target in `Tour.Target` with an `id`, and reference that id from a step. A
step with no `target` is shown centered.

```tsx
import { Button, Tour, type TourStep } from '@plocks/ui';

const steps: TourStep[] = [
  { id: 'welcome', title: 'Welcome', content: 'A quick look at the essentials.' },
  { id: 'create', target: 'tour-create', title: 'Create', content: 'Start a new project here.' },
];

<Tour.Target id="tour-create">
  <Button variant="outline">Create</Button>
</Tour.Target>
<Tour steps={steps} opened={opened} onOpenChange={setOpened} withProgress />
```

`Tour` is controlled with `opened` / `onOpenChange` (or `defaultOpened`) and
`step` / `onStepChange`. Display: `withProgress`, `withCounter`, `withSkip`,
`withCloseButton`, `labels`, `renderCard`. Per step: `placement`,
`spotlightPadding`, `spotlightRadius`, `allowTargetInteraction`, `onEnter`,
`onLeave`. `useTour({ steps })` returns a controller (`tour.start(0)`) to drive
a tour from elsewhere; pass it as `controller`, and pass the state props and
callbacks to `useTour` instead of `<Tour>`.

### Which callback fires when a tour closes

| Callback | Fires for |
| --- | --- |
| `onClose(reason, step, index)` | every close the tour makes itself; runs before the other two |
| `onFinish()` | the last step being completed, or `finish()` |
| `onSkip(step, index)` | the Skip button, or `skip()` |

`reason` is `'finish'`, `'skip'`, `'close-button'`, `'escape-key'`,
`'backdrop-press'` (only with `closeOnScrimPress`), `'back-button'` (Android)
or `'programmatic'` (`close()` with no argument). Escape, the close button and
the scrim are **not** skips: record "the user dismissed the tour" in `onClose`,
not in `onSkip`. `onClose` is not called when a controlled `opened` is set to
`false` from outside.

### Scoping targets to one tour

Targets are matched to steps by id, per tour. A `Tour.Target` belongs to a
tour when it is rendered inside `<Tour>…</Tour>` or names one with the `tour`
prop (a `useTour` controller or a tour `id`). Any other target is shared. A
tour uses its own target when it has one under the id and a shared one
otherwise; it never uses another tour's, so two tours can reuse the same ids.

```tsx
const editor = useTour({ steps: editorSteps });       // both step lists use target: 'save'
const settings = useTour({ steps: settingsSteps });

<Tour controller={editor}>
  <Tour.Target id="save"><Button variant="outline">Save draft</Button></Tour.Target>
</Tour>

<Tour.Target id="save" tour={settings}><Button variant="outline">Save settings</Button></Tour.Target>
<Tour controller={settings} />
```

Pass `tour={null}` to share a target that sits inside a `<Tour>`.

### Targets that move

The cut-out follows its target through layout changes on every platform, and
through scrolling and resizing on web. A native scroll container reports
nothing by itself. When a target can scroll while the tour is open, call
`remeasure()` from the container's `onScroll`, and give the target the
container's ref as `scrollRef` so the tour can scroll it into view first:

```tsx
const tour = useTour({ steps });
const scrollRef = useRef<ScrollView>(null);

<ScrollView ref={scrollRef} onScroll={tour.remeasure} scrollEventThrottle={16}>
  <Tour.Target id="export" scrollRef={scrollRef}>
    <Button variant="outline">Export</Button>
  </Tour.Target>
</ScrollView>
<Tour controller={tour} />
```

Without a controller, call the static `Tour.remeasure()`. Also call it after
moving a target with a transform. Steps with `allowTargetInteraction` are
followed frame by frame on native without it.

## Anchored overlays — note the two different shapes

`Popover` is a **namespace** compound and needs an explicit `Popover.Target`.
`Menu` treats its *first child* as the trigger — there is no `Menu.Target`.
Its parts are available both as flat exports (`MenuDropdown`, `MenuItem`) and
as members (`Menu.Dropdown`, `Menu.Item`); they are the same components:

```tsx
// Popover — namespaced, explicit target
<Popover position="bottom" withArrow>
  <Popover.Target><Button>Open</Button></Popover.Target>
  <Popover.Dropdown><Text>Anything</Text></Popover.Dropdown>
</Popover>

// Menu — first child is the trigger
import { Menu, MenuDropdown, MenuItem, MenuDivider, MenuLabel } from '@plocks/ui';

<Menu>
  <Button variant="outline">Actions</Button>
  <MenuDropdown>
    <MenuLabel>Account</MenuLabel>
    <MenuItem startSection={<Icon name="user" size="sm" />}>Profile</MenuItem>
    <MenuDivider />
    <MenuItem color="danger" onPress={signOut}>Log out</MenuItem>
  </MenuDropdown>
</Menu>
```

For long or async lists (0.5.0): `Menu.Empty` is a non-interactive row for
"nothing here" or loading (`loading` adds a spinner), `Menu.LoadMore` is a row
that calls `onLoadMore` when it is pressed or scrolled into view (`loading`,
`disabled`), and
`Menu.ScrollArea` scrolls part of a dropdown while labels above and items
below stay put (set `scrollable={false}` on the dropdown and `mah` on the
area). `MenuItem` takes a `description` line. `mah` on `Menu` caps the
dropdown height (default `300`).

`Tooltip` wraps a single element and takes `label`:

```tsx
<Tooltip label="Copy to clipboard" position="top" withArrow openDelay={300}>
  <IconButton icon="copy" onPress={copy} />
</Tooltip>
```

`ContextMenu` is a **render-prop**, not a wrapper — it hands you the handlers to
spread onto your trigger:

```tsx
<ContextMenu items={[{ id: 'rename', label: 'Rename', onSelect: rename }]}>
  {({ onContextMenu, onPressIn }) => (
    <Pressable onContextMenu={onContextMenu} onPressIn={onPressIn}>
      <Text>Right-click me</Text>
    </Pressable>
  )}
</ContextMenu>
```

## Alert

Inline, in-flow message — not an overlay. `severity` sets color *and* icon together:

```tsx
<Alert severity="error" title="Payment failed" withCloseButton onClose={dismiss}>
  Your card was declined.
</Alert>
```

`variant`: `'light'` (default) | `'filled'` | `'outline'` | `'subtle'`.
`icon` accepts a node or an `Icon` registry name string. Only `icon={false}`
removes it — `null`/`undefined` falls back to the `severity` icon. `size`
(0.5.0, default `'md'`) scales the padding and text.

## Loading and progress

```tsx
<Loader size="md" variant="oval" />              {/* 'oval' | 'dots' | 'bars' */}
<Skeleton shape="text" w="80%" />                {/* text|chip|avatar|button|card|circle|rectangle|rounded */}
<Progress value={62} striped animate />          {/* 0–100; orientation="vertical" fills bottom-up */}
<Ring value={62} size={120} thickness={12} />    {/* circular; showValue prints the % */}

<Block style={{ position: 'relative' }}>
  <LoadingOverlay visible={isLoading} />
  {content}
</Block>
```

`LoadingOverlay` fills its **nearest positioned ancestor** — give that container
`position: 'relative'`. Forward props with `overlayProps` / `loaderProps`, or
replace the spinner entirely with `loader={<YourThing />}`.

## Accessibility

- Toasts announce automatically; still give `actions` real labels.
- `Dialog` traps Tab focus on web (`trapFocus`, default `true`) and restores
  focus to the trigger on close. Use `autoFocus` to move focus in on open.
- `Popover`/`Menu`/`Tooltip`/`ContextMenu` close on Escape by default
  (`closeOnEscape`); `Popover` also takes `trapFocus` and `returnFocus`.
- `Tooltip` alone is never an accessible name — put `accessibilityLabel` on the
  trigger too, and enable `events.focus` (off by default) so keyboard users can
  see it at all.
- Set `accessibilityLabel` on `Loader`/`Progress` regions that convey status.

## Pitfalls (verified against source)

1. **`DialogProvider` is not mounted by `PlocksProvider`** — only
   `OverlayProvider` and `ToastProvider` are. Imperative dialogs need both
   `DialogProvider` and a `DialogRenderer` inside it; with the provider alone
   `openDialog()` returns an id and nothing appears. With `toast={false}` and
   no `ToastProvider` of your own, `useToast()` falls back to the module-level
   `toasts` queue (calls are buffered and never rendered).
2. **`Menu` has no `Menu.Target`.** Pass the trigger as `Menu`'s first
   child. The parts exist both as named exports (`MenuItem`, `MenuDropdown`,
   `MenuDivider`, `MenuLabel`, `MenuSub`) and as members (`Menu.Item`, …).
   `Popover` is the opposite — `Popover.Target` and `Popover.Dropdown` are
   namespaced and the target is required.
3. **`Dialog` is opened with `opened`** (default `false`; there is no
   `visible` prop) and is fully controlled — it has no `defaultOpened`. Pair
   it with `useDisclosure()`.
4. **`confirm()`'s `onCancel` only fires for the Cancel button.** Both
   buttons close the prompt, after calling `onConfirm` / `onCancel`. Dismissing
   it another way (close button, backdrop, Escape, Android back) closes it
   without calling either. When "not confirmed" must always be handled, pass
   `closable: false` and `backdropClosable: false`, or guard with
   `onBeforeClose`. The callbacks are synchronous: the prompt does not wait
   for a promise returned from `onConfirm`.
5. **`ContextMenu` takes a render function, not children.** Passing an element
   renders nothing.
6. **`LoadingOverlay` needs a positioned ancestor.** Without
   `position: 'relative'` on the wrapper it covers the wrong box.
7. **`Progress` `value` is 0–100, not 0–1.** `Ring` normalizes against
   `min`/`max` (0/100 by default) instead.
8. **`Toast`'s `autoHide` is milliseconds; `0` disables it** (it does not mean
   "hide immediately"). Use `persistent` for toasts the user must dismiss.
9. **`toasts.promise()` silently no-ops without a provider** — unlike the other
   standalone methods it is not queued; it just returns the promise untouched.
10. **`Tooltip` does not open on keyboard focus by default.** The `events`
    default is `{ hover: true, focus: false, touch: true }` — keyboard users get
    nothing. Pass `events={{ hover: true, focus: true, touch: true }}` on any
    tooltip carrying information, and give the trigger a real
    `accessibilityLabel` regardless. `Tooltip` also needs a single element child
    that can take a ref.

## Anything this skill does not cover

This skill covers notifications, modals, anchored overlays, inline messages, and
loading state. plocks is much larger — 100+ core UI components, 30 chart types,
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

- **Navigation components that also use overlays** — `Spotlight` (command
  palette), `Tabs`, `Stepper`, `Pagination`, `Breadcrumbs` → the
  `plocks-navigation` skill.
- **Tables, lists and other data display** — `Table`, `DataTable`, `Tree`,
  `Timeline`, `Accordion`, `Badge`, `Chip`, `Avatar` → the
  `plocks-data-display` skill.
- **Form inputs and validation** → `plocks-forms`. **Install and
  provider wiring** → `plocks-setup`. **Theme tokens and variant
  colors** → `plocks-theming`. **Screen layout** →
  `plocks-layout`.
