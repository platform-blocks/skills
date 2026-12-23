# plocks feedback & overlays — API reference

All symbols import from `@plocks/ui`. Verified against
`packages/ui/src` (Toast, Dialog, Popover, Menu, Tooltip, ContextMenu, Alert,
Overlay, LoadingOverlay, Loader, Progress, Ring, Skeleton,
core/providers/OverlayProvider, hooks/useDisclosure).

## Root exports

```ts
// Toast
Toast, ToastProvider, useToast, useToastApi, toasts,
onToastsRequested, useToastViewportOffset, setToastViewportOffset
type ToastProps, ToastViewportOffset

// Dialog
Dialog, DialogProvider, DialogRenderer, useDialog, useDialogApi, useDialogs,
useSimpleDialog, onDialogsRequested
useDialogCloseGuard
type DialogProps, DialogConfig, DialogAutoFocus, UseSimpleDialogOptions

// Drawer and Tour
Drawer                       // Drawer.Footer
Tour, TourTarget, useTour    // Tour.Target, Tour.remeasure()
type DrawerProps, DrawerPosition, DrawerSize
type TourProps, TourTargetProps, TourStep, TourStepContext, TourController, TourCloseReason

// Anchored overlays
Popover                      // Popover.Target, Popover.Dropdown
Menu, MenuDropdown, MenuItem, MenuLabel, MenuDivider, MenuSub   // also Menu.Dropdown, Menu.Item, …
MenuEmpty, MenuLoadMore, MenuScrollArea                         // Menu.Empty, Menu.LoadMore, Menu.ScrollArea
Tooltip, resolveTooltipProps, getTooltipText
ContextMenu
type PopoverProps, PopoverTargetProps, PopoverDropdownProps,
     MenuProps, MenuItemProps, MenuSubProps, TooltipProps, ContextMenuProps

// Inline + loading
Alert
Overlay, LoadingOverlay, Loader, Skeleton, Ring
Progress, ProgressRoot, ProgressSection, ProgressLabel

// Overlay engine + state
OverlayProvider, useOverlay, useOverlayApi, useOverlays
useDisclosure, useOverlayMode, useEscapeKey
```

## Provider wiring

`PlocksProvider` mounts `OverlayProvider` + `OverlayRenderer` when
`withOverlays` is `true` (the default), and a `ToastProvider` configured by its
`toast` prop (`toast={false}` leaves it out). `DialogProvider` is **not**
included — mount it yourself inside `PlocksProvider`, with one
`<DialogRenderer />` inside it to draw the dialogs it holds.

`ToastProviderProps`: `defaultPosition`, `limit` (max toasts per position),
`autoHide` (ms), `defaultVariant`, `defaultSize`, plus a static viewport offset
(a dynamic offset published via `setToastViewportOffset` /
`useToastViewportOffset` wins per-axis).

## useDisclosure

```ts
const [opened, { open, close, toggle }] = useDisclosure(
  initialState = false,
  callbacks?: { onOpen?: () => void; onClose?: () => void },
);
```

Callbacks fire only on real transitions — `open()` on an already-open value is a
no-op and does not call `onOpen`.

## Toast API

`useToast()` (and the standalone `toasts` object) return:

| Method | Signature | Notes |
| --- | --- | --- |
| `show` / `send` | `(options: ToastOptions) => string` | `send` is an alias |
| `info` `success` `warning` `warn` `error` | `(options: ToastShortcut) => string` | `ToastShortcut = string \| Omit<ToastOptions, 'severity'>` |
| `hide` | `(id: string) => void` | |
| `hideAll` | `() => void` | |
| `hideGroup` | `(groupId: string) => void` | |
| `update` | `(id: string, options: Partial<ToastOptions>) => void` | |
| `batch` | `(toasts: ToastOptions[]) => string[]` | |
| `promise` | `<T>(p: Promise<T>, { pending, success, error }) => Promise<T>` | `success`/`error` may be functions of the value/error |

`ToastOptions extends Omit<ToastProps, 'visible' \| 'onClose' \| 'position'>`
plus `id`, `position`, `autoHide`, `message`, `priority`, `groupId`.

### ToastProps

| Prop | Type | Default |
| --- | --- | --- |
| `variant` | `'light' \| 'filled' \| 'outline'` | `'light'` |
| `color` | `'primary' \| 'secondary' \| 'success' \| 'warning' \| 'error' \| 'gray' \| string` | `'gray'` |
| `severity` | `'info' \| 'success' \| 'warning' \| 'error'` | — |
| `size` | `ComponentSizeValue` (`xs`–`3xl` or number) | `'md'` |
| `title` | `string` | — |
| `children` | `ReactNode` | — |
| `icon` | `ReactNode` | — |
| `withCloseButton` | `boolean` | `true` |
| `closeButtonLabel` | `string` | `'Close notification'` |
| `loading` | `boolean` | `false` |
| `autoHide` | `number` (ms, `0` = never) | `4000` |
| `persistent` | `boolean` | `false` |
| `position` | `'top' \| 'bottom' \| 'left' \| 'right'` | `'top'` |
| `actions` | `{ label: string; onPress: () => void; color?: string }[]` | — |
| `action` | one `{ label, onPress, color? }`; the snackbar spelling of `actions` | — |
| `presentation` | `'toast' \| 'snackbar'` (compact one-line bar, at most one action, no close button by default) | `'toast'` |
| `withAutoCloseProgress` / `autoCloseProgressPosition` | `boolean` / `'top' \| 'bottom'` | `false` / `'bottom'` |
| `dismissOnTap` | `boolean` | `false` |
| `transitionDuration` | `number` (takes precedence over `animationDuration`) | `300` |
| `maw` | `number` | — |
| `keepMounted` | `boolean` | `true` |
| `swipeConfig` / `onSwipeDismiss` | swipe-to-dismiss | — |
| `titleProps` / `bodyProps` | `Omit<TextProps, 'children'>` | — |

Swipe-to-dismiss needs `react-native-gesture-handler`; without it the toast
still renders and the gesture is disabled.

## Dialog

| Prop | Type | Default |
| --- | --- | --- |
| `opened` | `boolean` | — |
| `children` | `ReactNode` | **required** |
| `variant` | `'modal' \| 'bottomsheet' \| 'fullscreen'` | — |
| `title` | `string \| null` | — |
| `onClose` | `() => void` | — |
| `closable` | `boolean` | — |
| `backdrop` / `backdropClosable` | `boolean` | — |
| `shouldClose` | `boolean` | triggers the close animation |
| `showHeader` | `boolean` | `true` |
| `w` / `h` / `radius` | `number` | — |
| `transitionDuration` | `number` (`0` = instant; always `0` under reduced motion) | `300` |
| `autoFocus` | `DialogAutoFocus` = `boolean \| RefObject<any>` | `false` |
| `trapFocus` | `boolean` (web only) | `true` |
| `bottomSheetSwipeZone` | `'container' \| 'handle' \| 'none'` | — |
| `titleProps` | `Omit<TextProps, 'children'>` | — |
| `footer` | `ReactNode` (or a direct child `<Dialog.Footer>`) | — |
| `onBeforeClose` | `(reason) => boolean \| Promise<boolean>` | — |
| `snapPoints` | `ReadonlyArray<number \| string>` (bottom sheet) | — |
| `activeSnapPoint` / `defaultActiveSnapPoint` / `onActiveSnapPointChange` | index into `snapPoints` | `defaultActiveSnapPoint` `0` |
| `withHandle` | `boolean` (bottom sheet) | shown when the sheet can be dragged |
| `fullScreenBelow` | breakpoint key or `number` | — |
| `stickyHeader` / `stickyFooter` | `boolean` | `true` |
| `scrollable` | `boolean` (modal and fullscreen): body in the scroll view from the start, so a footer added later does not remount it | `false` |
| `withStackTransform` / `maxStackDepth` | `boolean` / `number` | off |

`useDialogCloseGuard(guard | null)` registers a close guard with the nearest
`Dialog` or `Drawer` from any descendant. Outside one it does nothing. A
programmatic `setOpened(false)` does not run guards; they cover user-initiated
closes.

## Drawer

| Prop | Type | Default |
| --- | --- | --- |
| `opened` / `onClose` | `boolean` / `() => void` | — |
| `position` | `'left' \| 'right' \| 'top' \| 'bottom' \| 'start' \| 'end'` | `'right'` |
| `size` | `number \| 'xs' \| 'sm' \| 'md' \| 'lg' \| 'xl' \| 'auto' \| '40%'` | `'md'` |
| `title` / `accessibilityLabel` | `string` | — |
| `withOverlay` | `boolean` (`false` = non-modal) | `true` |
| `withCloseButton` / `closeOnBackdropPress` / `closeOnEscape` | `boolean` | `true` |
| `trapFocus` / `returnFocus` | `boolean` (web) | `withOverlay` / `true` |
| `withSwipe` | `boolean` | `true` on iOS and Android, `false` on web |
| `footer` | `ReactNode` (or a direct child `<Drawer.Footer>`) | — |
| `onBeforeClose`, `fullScreenBelow`, `keepMounted`, `radius`, `transitionDuration` | | |
| `zIndex` | `number` (non-modal or kept-mounted drawers) | theme `modal` layer |

Where a drawer renders:

- Modal (`withOverlay`, the default) and not `keepMounted`: a native modal
  window, like `Dialog`.
- Non-modal (`withOverlay={false}`): an overlay layer. If a `Dialog` or modal
  drawer is open at the moment it opens, it renders inside that dialog's
  window, above it. The choice is made once per opening, so a non-modal drawer
  that is already open stays under a dialog opened later.
- `keepMounted`: an overlay layer, fixed to where it was first mounted. Inside
  a `Dialog` it shows above that dialog; outside one it sits below any open
  `Dialog` on iOS and Android, because a native modal window draws over the
  app's root view.

## Tour

`Tour`, `Tour.Target` (also exported as `TourTarget`), `useTour` and the
static `Tour.remeasure()`.

```ts
interface TourStep {
  id: string;
  title?: ReactNode;
  content: ReactNode | ((context: TourStepContext) => ReactNode);
  target?: string | (() => Element | null);   // a Tour.Target id; omitted = centered
  placement?: PlacementType;                  // default 'bottom'
  spotlightPadding?: number;
  spotlightRadius?: number;
  allowTargetInteraction?: boolean;
  scrollIntoView?: boolean;                   // default true
  scrollRef?: RefObject<unknown>;             // overrides the Tour.Target's scrollRef
  onEnter?: (step, index) => void;
  onLeave?: (step, index) => void;
}

type TourCloseReason =
  | 'finish' | 'skip' | 'close-button' | 'escape-key'
  | 'backdrop-press' | 'back-button' | 'programmatic';
```

On web `target` may also be a CSS selector or a function returning an element.

`TourProps`: `controller`, `id`, `children`, `steps`, `opened` /
`defaultOpened` / `onOpenChange`, `step` / `defaultStep` / `onStepChange`,
`onFinish()`, `onSkip(step, index)`, `onClose(reason, step, index)`,
`renderCard`, `labels`, `withProgress` (`false`), `withCounter`, `withSkip`,
`withCloseButton` (all `true`), `scrimOpacity`, `scrimColor`,
`closeOnScrimPress` (`false`), `closeOnEscape` (`true`; Escape on web, hardware
back on Android), `withKeyboardNavigation` (`true`, arrow keys on web),
`spotlightPadding` (`6`), `spotlightRadius` (`8`), `offset` (`12`),
`cardWidth` (`320`), `targetTimeout` (`600` ms) and `onTargetMissing(step,
index)`, `transitionDuration` (`250`), `withinPortal` (`true`), `zIndex`.
With `controller` set, `id` and the state props and callbacks are ignored:
pass them to `useTour`.

`TourTargetProps`: `id`, `tour` (a controller, a tour `id`, or `null`),
`scrollRef`, `disabled`, plus the base style props. A target inside
`<Tour>…</Tour>` belongs to that tour; `tour` assigns one from anywhere else;
`tour={null}` shares a target that sits inside a `<Tour>`. A tour resolves a
step's target among its own targets first, then among shared ones, and never
among another tour's.

`useTour(options)` takes `id`, `steps` and the same state props and callbacks,
and returns a `TourController`: `id`, `opened`, `step`, `index`, `total`,
`steps`, `isFirst`, `isLast`, `start(index?)`, `next()`, `back()`,
`goTo(indexOrId)`, `finish()`, `skip()`, `close(reason = 'programmatic')` and
`remeasure()`. `close('finish')` and `close('skip')` also call `onFinish` /
`onSkip`.

`onClose` runs for every close the tour makes itself and before `onFinish` /
`onSkip`. It does not run when a controlled `opened` is set to `false` from
outside.

`labels` overrides `back`, `next`, `finish`, `skip`, `close` and
`counter(current, total)`. The defaults are translated through the i18n keys
`plocks.back`, `plocks.next`, `plocks.finish`, `plocks.skip`, `plocks.close`
and `plocks.step_of`.

## Imperative dialogs

Both hooks need a `DialogProvider` with one `DialogRenderer` inside it.
Neither throws without them; nothing is shown.

`useDialog()` → `{ dialogs, openDialog(config) => id, closeDialog(id, options?),
removeDialog(id), closeAllDialogs() }`. `closeDialog(id)` skips close guards;
`closeDialog(id, { guarded: true })` runs them first with the reason
`'programmatic'`.

`useSimpleDialog()` → `{ modal, bottomSheet, fullScreen, confirm, close, closeAll }`.
`modal`, `bottomSheet` and `fullScreen` take `(content, options?)`; each
returns the new dialog's id. `UseSimpleDialogOptions` is `{ title, closable,
backdrop, backdropClosable, width, height, p, autoFocus, trapFocus, footer,
onBeforeClose }`.

`confirm(message: string, options?)` adds `onConfirm`, `onCancel`,
`confirmText`, `cancelText`, `destructive` and `variant` (`'modal' |
'bottomsheet'`) to those options. Its Cancel and Confirm buttons call the
callback and then close the dialog. The default title and button labels are
the translated `plocks.confirm` and `plocks.cancel`. Closing the prompt any
other way calls neither callback.

By default `DialogRenderer` shows only the most recently opened dialog.
`<DialogProvider withStackTransform maxStackDepth={3}>` keeps the covered
ones visible behind it.

## Popover

`Popover` + `Popover.Target` + `Popover.Dropdown`.

| Prop | Type | Default |
| --- | --- | --- |
| `opened` / `defaultOpened` | `boolean` | `false` (uncontrolled) |
| `onChange` | `(opened: boolean) => void` | — |
| `onOpen` / `onClose` / `onDismiss` | `() => void` | `onDismiss` = outside click or Escape |
| `position` | `PlacementType` (`'top' \| 'bottom' \| 'left' \| 'right'` + `-start`/`-end`, `'auto'`) | `'bottom'` |
| `trigger` | `'click' \| 'hover'` | `'click'` |
| `withArrow` / `arrowSize` / `arrowRadius` / `arrowOffset` | arrow config | `withArrow` `false` |
| `closeOnClickOutside` / `closeOnEscape` | `boolean` | `true` |
| `trapFocus` / `returnFocus` | `boolean` (web) | `false` / `true` |
| `keepMounted` | `boolean` | `false` |
| `w` | `number \| 'target'` | — |
| `maw` / `miw` / `mah` / `mih` | `number` | — |
| `radius` / `shadow` / `zIndex` | | `zIndex`: the theme's `popover` layer |
| `disabled` | `boolean` | `false` |

## Menu

Trigger is `Menu`'s **first child**; the dropdown is `MenuDropdown`
(`Menu.Dropdown`). There is no `Menu.Target`. Every part is both a named
export and a member of `Menu`: `MenuItem` is `Menu.Item`.

| Prop | Type | Default |
| --- | --- | --- |
| `opened` / `defaultOpened` / `onChange` | `boolean` / `boolean` / `(opened) => void` | uncontrolled, closed |
| `trigger` | `'click' \| 'hover' \| 'contextmenu'` | `'click'` |
| `position` | same placement union as Popover | `'auto'` on web, `'top'` on native (flips below when needed) |
| `offset` | `number` | `4` |
| `closeOnClickOutside` / `closeOnEscape` | `boolean` | `true` |
| `onOpen` / `onClose` | `() => void` | — |
| `w` | `number \| 'target' \| 'auto'` | `'auto'` |
| `mah` | `number` | `300` |
| `shadow` / `radius` | `'none' \| 'sm' \| 'md' \| 'lg' \| 'xl'` | `'md'` |
| `strategy` | `'absolute' \| 'fixed' \| 'portal'` | web `'fixed'`, native `'portal'` |
| `disabled` | `boolean` | `false` |

`MenuItemProps`: `children`, `onPress`, `disabled`, `startSection`,
`endSection`, `color` (`'default' \| 'danger' \| 'success' \| 'warning'`),
`closeMenuOnClick`, `description` (a second line under the label), `testID`,
plus spacing props. `MenuLabel`, `MenuDivider`, `MenuSub` are siblings of
`MenuItem`.

For long or async lists: `Menu.Empty` (`loading`, `children`; a status row,
not an item), `Menu.LoadMore` (`onLoadMore`, `loading`, `disabled`; fires when
pressed or scrolled into view, one request at a time; its default label is the
translated `plocks.load_more`) and `Menu.ScrollArea` (a scrolling region
inside the dropdown; set `scrollable={false}` on `Menu.Dropdown` and `mah` on
the area).

## Tooltip

| Prop | Type | Default |
| --- | --- | --- |
| `label` | `ReactNode` | **required** |
| `children` | `React.ReactElement` | **required** — a single element |
| `position` | `TooltipPositionType` | `'top'` |
| `withArrow` | `boolean` | `false` |
| `offset` | `number` | `8` |
| `openDelay` / `closeDelay` | `number` (ms) | `0` |
| `opened` | `boolean` | controlled mode |
| `events` | `{ hover?, focus?, touch? }` | **`{ hover: true, focus: false, touch: true }`** |
| `w` / `maw` | `number` | `maw` `280` |
| `lineClamp` | `number` | — |
| `color` / `radius` | | `radius` `'md'` |
| `labelProps` | `Omit<TextProps, 'children'>` | — |


## ContextMenu

`children` is a **render prop**:
`(props: { onContextMenu: (e) => void; onPressIn: (e) => void }) => ReactNode`.

`ContextMenuItem` is `{ id: string; label: string; icon?: ReactNode;
disabled?: boolean; danger?: boolean; onSelect?: () => void }` — note `id` is
**required** and the handler is `onSelect`, not `onPress`.

Other props: `items: ContextMenuItem[]` (required), `closeOnSelect` (default
`true`), `longPressDelay` (native, `350` ms), `mah` (`280`), `opened` /
`defaultOpened`, `position: { x, y }`, `onOpen`, `onClose`, `style`.

## Alert

| Prop | Type | Default |
| --- | --- | --- |
| `variant` | `'light' \| 'filled' \| 'outline' \| 'subtle'` | `'light'` |
| `color` | `'primary' \| 'secondary' \| 'success' \| 'warning' \| 'error' \| 'gray' \| string` | `'primary'` |
| `severity` | `'info' \| 'success' \| 'warning' \| 'error'` | sets color **and** icon |
| `size` | `'sm' \| 'md' \| 'lg'` (density: padding, text and icon) | `'md'` |
| `title` | `string` | — |
| `icon` | `ReactNode \| string \| null \| false` | string = `Icon` name; only `false` removes it |
| `withCloseButton` / `closeButtonLabel` / `onClose` | | `withCloseButton` `false` |
| `fullWidth` | `boolean` | `false` |
| `titleProps` / `bodyProps` | `Omit<TextProps, 'children'>` | — |

## Loading, progress, placeholders

**`Loader`** — `size` (`SizeValue`, `'md'`), `color`, `variant`
(`'oval' \| 'dots' \| 'bars'`, `'oval'`), `speed` (ms, `1000`), spacing props.

**`Skeleton`** — `shape` (`'text' \| 'chip' \| 'avatar' \| 'button' \| 'card' \|
'circle' \| 'rectangle' \| 'rounded'`, `'rectangle'`), `w`/`h`, `size`
(overrides w/h), `radius`, `animate` (`true`), `animationDuration` (`1500`),
`colors: [string, string]`.

**`Progress`** — `value` **0–100** (required), `size`, `color`, `radius`,
`striped`, `animate`, `transitionDuration` (`0`), `orientation`
(`'horizontal' \| 'vertical'`; vertical fills bottom-up), `length`
(`number | '\${number}%'`; vertical defaults to 160), `trackColor` (defaults to
`gray[1]`). Compound parts `ProgressRoot` / `ProgressSection` / `ProgressLabel`
build segmented bars.

**`Ring`** — `value` (required), normalized by `min` (`0`) / `max` (`100`);
`size` (`100`), `thickness` (`12`), `label`, `subLabel`, `caption`, `showValue`
(`true`), `valueFormatter(value, percent)`, `trackColor`, `progressColor`
(string or `(value, percent) => string`), `colorStops` (`{ value: number; color: string }[]`, thresholds 0–100), `neutral`,
`roundedCaps` (`true`), `children` as node or `(context) => ReactNode`.

**`Overlay`** — `color`, `opacity` (`0.6`), `backgroundOpacity` (`1`),
`gradient` (web only), `blur` (web), `radius`, `zIndex`, `fixed`, `center`,
`children`.

**`LoadingOverlay`** — `visible` (`false`), `zIndex`, `overlayProps`,
`loaderProps`, `loader` (replaces the `Loader` entirely). Fills its nearest
positioned ancestor.

## OverlayProvider (low level)

`useOverlayApi()` → `{ openOverlay(config) => id, closeOverlay(id),
closeAllOverlays(), updateOverlay(id, updates) }`; `useOverlays()` returns the
live list. `OverlayConfig` covers `content`, `trigger`, `placement`, `offset`,
`anchor`, `anchorNode`, `pinEdge`/`pinOffset`, `width`/`maxWidth`/`maxHeight`,
`closeOnClickOutside`, `closeOnEscape`, `strategy`, `zIndex`, `viewport`.
Prefer `Popover`/`Menu`/`Tooltip` — reach for this only for custom overlays.

`useOverlayMode({ forceModal?, forceOverlay? })` reports whether the current
device should get a modal or an anchored overlay presentation.
`useEscapeKey(handler, enabled = true)` is a thin `useHotkeys` wrapper.
