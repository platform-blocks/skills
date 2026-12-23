# @plocks/charts — Chart catalog and core APIs

All components and types below are exported from the package root:
`import { LineChart, ChartThemeProvider, ... } from '@plocks/charts';`

## Chart catalog

| Component | Primary data prop | Description |
|---|---|---|
| `LineChart` | `data: ChartDataPoint[]` or `series: LineChartSeries[]` | Trends over a continuous x axis; smoothing, fills, crosshair, pan/zoom, annotations. |
| `AreaChart` | same as `LineChart` + `layout` | Line chart with filled areas; `layout: 'overlap' \| 'stacked' \| 'stackedPercentage'`. |
| `StackedAreaChart` | `series: LineChartSeries[]` | Multiple series stacked to show cumulative contributions. |
| `BarChart` | `data: BarChartDataPoint[]` (+ optional `series`) | Category comparison; vertical/horizontal, grouped/stacked layouts, value labels, thresholds. |
| `GroupedBarChart` | `series: StackedBarSeries[]` | Side-by-side bars per category for series comparison. |
| `StackedBarChart` | `series: StackedBarSeries[]` | Part-to-whole per category with stacked segments. |
| `PieChart` | `data: PieChartDataPoint[]` | Proportions as slices; labels with leader lines, gradients, multi-ring `layers`. |
| `DonutChart` | `data: DonutChartDataPoint[]` or `rings: DonutChartRing[]` | Pie with center content; multi-ring, center label/value formatters, `isolateOnClick`. |
| `ScatterChart` | `data: ChartDataPoint[]` or `series: ScatterSeries[]` | Correlation of two variables; trendlines, quadrant overlays, pan/zoom. |
| `BubbleChart` | `data: T[]` + `dataKey` mapping | Scatter where bubble area encodes a third dimension; generic record data with key mapping. |
| `SparklineChart` | `data: number[] \| SparklinePoint[]` | Minimal inline trend line for KPI tiles; last-value bubble, extrema markers, thresholds, bands. |
| `HistogramChart` | `data: number[]` | Distribution of raw values split into bins; emits `HistogramBinSummary` via `onBinFocus`/`onBinBlur`. |
| `CandlestickChart` | `series: CandlestickSeries[]` | Financial OHLC candles (`{ x, open, high, low, close, volume? }`); moving-average overlays. |
| `ComboChart` | `layers: ComboChartLayer[]` | Mixed layers on shared axes; layer `type: 'bar' \| 'line' \| 'area' \| 'histogram' \| 'density'`, per-layer `targetAxis: 'left' \| 'right'`. |
| `ParetoChart` | `data: ParetoChartDatum[]` | Bars sorted by impact plus cumulative-percentage line (built on ComboChart). |
| `RadarChart` | `series: RadarChartSeries[]` (`data: RadarAxisPoint[]` per series, `{ axis, value }`) | Multivariate profiles on radial axes. |
| `RadialBarChart` | `data: RadialBarDatum[]` (`{ value, max?, label?, color? }`) | Values as concentric circular bars. |
| `HeatmapChart` | `data: HeatmapCell[] \| HeatmapMatrixInput` | Color-coded matrix; cells `{ x, y, value }` or `{ rows, cols, values[][] }`. |
| `FunnelChart` | `series: FunnelChartSeries \| FunnelChartSeries[]` (`steps: { label, value }[]`) | Progressive stage reduction (conversion pipelines). |
| `RidgeChart` | `series: DensitySeries[]` (`values: number[]` per series) | Layered density curves (joyplot) comparing distributions. |
| `ViolinChart` | `series: ViolinDensitySeries[]` | Distribution with kernel density plus statistic markers (median/mean/quartiles/whiskers). |
| `SankeyChart` | `nodes: SankeyNode[]`, `links: SankeyLink[]` | Flow volumes between nodes; links `{ source, target, value }`. |
| `NetworkChart` | `nodes: NetworkNode[]`, `links: NetworkLink[]` | Graph relationships; force/coordinate/circular/radial layouts, `onNodeFocus`/`onLinkFocus`. |
| `MarimekkoChart` | `data: MarimekkoCategory[]` | Mosaic of variable-width columns: categorical mix vs. overall weight. |
| `TreemapChart` | `data: TreemapNode[]` (`{ name, value?, color?, children? }`) | Hierarchy as nested tiles sized by value; `zoomOnClick` drills into a group with a breadcrumb. Added in 0.5.0. |
| `SunburstChart` | `data: SunburstNode[]` (`{ name, value?, color?, children? }`) | Hierarchy as concentric rings, one ring per level; `zoomOnClick` re-roots on a segment. |
| `WaffleChart` | `data: WaffleChartCell[]` (`{ name, value, color? }`) | Part-to-whole as a grid of cells (10 × 10 by default); `total` leaves the rest empty for progress toward a goal. |
| `BulletChart` | `value` + `target` + `ranges`, or `data: BulletChartItem[]` | One measure against a target and qualitative bands; several bullets share one scale. |
| `MatrixChart` | `data: MatrixChartCell[]` (`{ x: string, y: string, value: number \| null }`) | Categorical grid of colored cells with row and column labels; missing pairs render empty. |
| `CalendarHeatmapChart` | `data: Record<'YYYY-MM-DD', number>` or `{ date, value }[]` | Daily values on a week-column calendar (contribution graph). |

That is all 30 chart components the package exports. `ChartBrush`, also a root
export, is a range-selection strip to pair with a chart, not a chart itself.

## Common data shapes (verbatim from source)

```ts
// XY charts (Line/Area/Scatter, and Sparkline points)
interface ChartDataPoint {
  id?: string | number;
  x: number;
  y: number;
  label?: string;
  color?: string;
  size?: number;
  data?: any;            // custom payload surfaced in interaction events
}

interface LineChartSeries {
  id?: string | number;
  name?: string;
  data: ChartDataPoint[];
  color?: string;
  thickness?: number;    // alias: lineThickness
  style?: 'solid' | 'dashed' | 'dotted';  // alias: lineStyle
  showPoints?: boolean;
  pointSize?: number;
  pointColor?: string;
  visible?: boolean;
  areaFill?: boolean;    // area charts
  fillColor?: string;
  fillOpacity?: number;
  smooth?: boolean;
}

// Bar family
interface BarChartDataPoint {
  id?: string | number;
  category: string;
  value: number;
  color?: string;
  data?: any;
}
interface BarChartSeries { id: string; name?: string; color?: string; data: BarChartDataPoint[]; }
interface StackedBarSeries { id?: string | number; name?: string; data: BarChartDataPoint[]; color?: string; visible?: boolean; }

// Pie / Donut
interface PieChartDataPoint {
  id?: string | number;
  value: number;
  label: string;
  color?: string;
  data?: any;
  style?: PieChartSliceStyle;   // stroke, fillOpacity, cornerRadius, gradient, shadow
}
interface DonutChartDataPoint { id?: string | number; label: string; value: number; color?: string; data?: any; }
interface DonutChartRing {
  id?: string | number;
  label?: string;
  data: DonutChartDataPoint[];
  padAngle?: number; startAngle?: number; endAngle?: number;
  thickness?: number; thicknessRatio?: number; innerRadiusRatio?: number;
  colorPalette?: string[]; showInLegend?: boolean;
}

// Scatter
interface ScatterSeries {
  id?: string; name?: string; color?: string;
  data: ChartDataPoint[];
  pointSize?: number; pointColor?: string;
}

// Sparkline
interface SparklinePoint { x: number; y: number; }
// SparklineChartProps.data: number[] | SparklinePoint[]
// Key props: color, fill, fillOpacity, strokeWidth, smooth, showPoints,
//   domain?: { x?: [number, number]; y?: [number, number] },
//   highlightLast, highlightExtrema (bool or SparklineExtremaHighlight),
//   valueFormatter, liveTooltip, multiTooltip,
//   thresholds?: SparklineThreshold[], bands?: SparklineBand[],
//   animation?: { enabled?, duration?, delay?, easing?: 'linear' | 'easeOutCubic' | 'easeInOutCubic' | 'easeOutQuad' }
```

## Notable per-chart props

- `LineChart`: `lineColor`, `lineThickness`, `lineStyle`, `smooth`, `fill`,
  `fillColor`, `fillOpacity`, `areaFillMode: 'single' | 'series'`,
  `enableSeriesToggle`, `xScaleType`/`yScaleType: 'linear' | 'log' | 'time'`,
  `enableBrushZoom` (shift+drag, web), `annotations: ChartAnnotation[]`,
  `decimationThreshold`, `disableAnimations`.
- `BarChart`: `barColor`, `barSpacing`, `barBorderRadius`,
  `orientation: 'vertical' | 'horizontal'`, `layout: 'single' | 'grouped' | 'stacked'`,
  `stackMode: 'normal' | '100%'`, `valueFormatter`, `valueLabel` (config),
  `thresholds: BarChartThreshold[]`, `colorScale(ctx)`, `legendToggleEnabled`.
- `AreaChart`: everything from `LineChart` plus `layout`, `areaOpacity`,
  `stackOrder: 'normal' | 'reverse'`.
- `PieChart`: `innerRadius`, `outerRadius`, `startAngle`, `endAngle`, `padAngle`,
  `showLabels`, `labelPosition`/`labelStrategy`, `wrapLabels`, `showLeaderLines`,
  `labelFormatter`, `showValues`, `valueFormatter(value, total)`,
  `highlightOnHover`, `onSliceHover`, `layers`, `legendToggleEnabled`,
  `keyboardNavigation`, `ariaLabelFormatter`.
- `DonutChart`: `size`, `innerRadiusRatio`, `thickness`, `ringGap`,
  `centerLabel`/`centerSubLabel` (string or formatter), `centerValueFormatter`,
  `renderCenterContent(ctx)`, `isolateOnClick`, `labels: DonutChartLabelsConfig`,
  `inheritColorByLabel`, `primaryRingIndex`, `legendRingIndex`, `emptyLabel`.
- `ScatterChart`: `pointSize`, `pointColor`, `pointOpacity`, `allowAddPoints`,
  `showTrendline: boolean | 'overall' | 'per-series'`, `trendlineColor`,
  `quadrants: ScatterQuadrantConfig` (`x`, `y`, `fills`, `labels`, `showLines`).

## Hierarchy, grid and KPI charts

The data and mark types named in this section (`TreemapNode`,
`TreemapChartTile`, `SunburstNode`, `SunburstChartSegment`, `WaffleChartCell`,
`WaffleChartSegment`, `BulletChartItem`, `BulletChartRange`,
`BulletChartDatum`, `MatrixChartCell`, `CalendarHeatmapChartEntry`,
`CalendarHeatmapChartDay`) are type exports of the package root.

These six take `ChartInteractionCallbacks` (`onPress`, `onDataPointPress`) and
a `tooltip` whose `formatter` receives the resolved mark named below. None of
them take the cartesian `xAxis` / `yAxis` / `grid` config or the pan/zoom
props.

### TreemapChart and SunburstChart

Both take the same tree. A leaf needs a `value`; a parent without one takes
the sum of its children.

```ts
interface TreemapNode {   // SunburstNode has the same fields
  name: string;
  value?: number;
  color?: string;         // descendants without a color take a tint of it
  children?: TreemapNode[];
  data?: any;
}
```

- `TreemapChart`: `gap` (2), `padding` (0), `radius`, `colors`, `withLabels`
  (true), `withValues` (true), `labelColor`, `labelFontSize`, `valueFormatter`,
  `zoomOnClick` (false), `rootLabel` (`'All'`), `onZoomChange(node | null, path)`,
  `onNodePress(node, path)`, `legend`, `disableAnimation`. Tooltip and press
  callbacks receive a `TreemapChartTile`.
- `SunburstChart`: `innerRadius` (0.2, a ratio of the outer radius), `ringGap`
  (0), `padAngle` (0, degrees), `strokeColor`, `strokeWidth` (1), `maxDepth`,
  `withLabels` (true), `labelColor`, `labelFontSize`, `zoomOnClick` (false),
  `onSegmentPress(node, path)`, `valueFormatter`, `legend`,
  `disableAnimation`. Tooltip and press callbacks receive a
  `SunburstChartSegment`.
- A tile and a segment carry the same fields: `key` (index path such as
  `"0/2/1"`), `name`, `value`, `color`, `depth` (1 = top level), `node`,
  `path`, `parentValue`, `total`, `shareOfParent`, `shareOfTotal`,
  `hasChildren`, `data`.
- The `legend` lists the top-level branches and is hidden unless
  `legend={{ show: true }}`.
- With `zoomOnClick`, a treemap shows a breadcrumb to go back up; a sunburst
  goes up one level when its center is pressed.

```tsx
import { SunburstChart, TreemapChart } from '@plocks/charts';

// TreemapNode[]; the same array is a valid SunburstNode[]
const disk = [
  { name: 'Media', children: [{ name: 'Photos', value: 72 }, { name: 'Videos', value: 26 }] },
  { name: 'Apps', children: [{ name: 'Xcode', value: 12 }, { name: 'Chrome', value: 1.5 }] },
  { name: 'Documents', value: 22 },
];

<TreemapChart data={disk} zoomOnClick h={320} />
<SunburstChart data={disk} zoomOnClick maw={400} />
```

### WaffleChart

```ts
interface WaffleChartCell { name: string; value: number; color?: string; data?: any }
```

Props: `total` (defaults to the sum of the values, which fills the grid; a
larger total leaves cells empty; a smaller one is ignored), `rows` (10),
`columns` (10), `gap` (4), `cellRadius` (2), `fillDirection`
(`'left-to-right' | 'right-to-left' | 'top-to-bottom' | 'bottom-to-top'`,
default `'bottom-to-top'`), `emptyColor`, `legend` (shown below the grid by
default; `{ show: false }` hides it), `disableAnimation`. Tooltip and press
callbacks receive a `WaffleChartSegment`: the cell plus resolved `color`,
`count` (grid cells allocated) and `percentage` (0–1 of `total`).

```tsx
import { WaffleChart } from '@plocks/charts';

<WaffleChart
  title="Migration progress"
  data={[
    { name: 'Migrated', value: 412 },
    { name: 'In review', value: 96 },
  ]}
  total={800}
  maw={360}
/>
```

### BulletChart

One bullet from `value`, `target`, `label` and `description`, or several on a
shared scale from `data`. With `data`, the chart-level `target` and `ranges`
are defaults for rows that omit their own.

```ts
interface BulletChartRange { value: number; color?: string; label?: string }  // value = the band's upper bound
interface BulletChartItem {
  label?: string;
  description?: string;
  value: number;
  target?: number;
  ranges?: BulletChartRange[];
  color?: string;
  targetColor?: string;
}
```

Props: `ranges` (cumulative upper bounds, lowest first), `min`, `max`
(defaults to the largest value, target or range, rounded up to a tick),
`orientation` (`'horizontal' | 'vertical'`, default `'horizontal'`),
`valueFormatter`, `color`, `targetColor`, `barThickness` (0.33, a fraction of
the band), `withAxis` (true), `ticks`, `disableAnimation`. Tooltip and press
callbacks receive a `BulletChartDatum`: `{ kind: 'value' | 'target' | 'range',
index, label, value, from?, color, item }`.

```tsx
import { BulletChart } from '@plocks/charts';

<BulletChart
  label="Revenue"
  description="USD, Q3"
  value={230000}
  target={250000}
  ranges={[
    { value: 150000, label: 'Poor' },
    { value: 225000, label: 'Average' },
    { value: 300000, label: 'Good' },
  ]}
  maw={520}
/>
```

### MatrixChart

```ts
interface MatrixChartCell { x: string; y: string; value: number | null; data?: any }
```

`x` is the column and `y` the row. Use it when both axes are categories;
`HeatmapChart` covers numeric coordinates and the `{ rows, cols, values }`
matrix form. Props: `xLabels` / `yLabels` (order and labels; default to the
distinct values in data order), `withXLabels` / `withYLabels` (true),
`xLabelsPosition` (`'top' | 'bottom'`, default `'bottom'`), `xLabelsRotation`
(degrees, 0), `xLabelsHeight`, `yLabelsWidth`, `fontSize` (11), `colors`
(interpolated low to high; four shades of the first accent color by default),
`domain` (defaults to the data's min and max), `emptyColor`, `cellSize`
(defaults to what fits the width, between 12 and 40), `gap` (2), `cellRadius`
(2), `getCellProps(cell)` (per-cell SVG attributes: `fill`, `fillOpacity`,
`stroke`, `strokeWidth`, `opacity`, `rx`, `ry`), `legend`
(`{ show, labels: [low, high], align }`).

```tsx
import { MatrixChart } from '@plocks/charts';

// MatrixChartCell[]
const visitors = [
  { x: '8 AM', y: 'Mon', value: 14 },
  { x: '12 PM', y: 'Mon', value: 30 },
  { x: '8 AM', y: 'Tue', value: 16 },
  { x: '12 PM', y: 'Tue', value: null },
];

<MatrixChart
  title="Visitors by hour"
  data={visitors}
  tooltip={{ formatter: ({ x, y, value }) => `${y} ${x}: ${value === null ? 'No data' : `${value} visitors`}` }}
/>
```

### CalendarHeatmapChart

`data` is a record keyed by `'YYYY-MM-DD'`, or an array of
`{ date: string | Date, value: number }` (entries that share a day are
summed). Keys are read as local calendar dates, never as UTC instants. Days
with no entry, or a value of `0`, are drawn in `emptyColor`.

Props: `startDate` (defaults to 364 days before `endDate`), `endDate`
(defaults to today), `firstDayOfWeek` (`0` Sunday or `1` Monday, default `1`),
`rectSize` (10), `gap` (1), `rectRadius` (2), `colors` (buckets low to high;
four shades of the first accent color by default), `domain`, `emptyColor`,
`withMonthLabels` (true), `monthLabels` (January first), `monthLabelsPosition`
(`'top' | 'bottom'`), `withWeekdayLabels` (false), `weekdayLabels` (Sunday
first, whatever `firstDayOfWeek` is), `weekdaysLabelsWidth`,
`monthsLabelsHeight`, `fontSize` (11), `withOutsideDates` (true),
`splitMonths` (false), `getRectProps(date, value)`, `legend`
(`{ show, labels, align }`; labels default to `Less` and `More`). Tooltip and
press callbacks receive `{ date: 'YYYY-MM-DD', value: number | null }`.

```tsx
import { CalendarHeatmapChart } from '@plocks/charts';

<CalendarHeatmapChart
  title="Contributions"
  data={{ '2025-03-10': 4, '2025-03-11': 9, '2025-03-14': 2 }}
  startDate="2025-01-01"
  endDate="2025-12-31"
  withWeekdayLabels
  legend={{ show: true }}
/>
```

## Shared config objects (BaseChartProps and friends)

Every chart extends `BaseChartProps`:
`w`, `h`, `aspectRatio`, `maw`, `miw`, `mah`, `mih`, `testID`, `style`,
spacing (`m mt mr mb ml mx my p pt pr pb pl px py`), `accessibility`,
`accessible`, `accessibilityLabel`, `accessibilityHint`, `accessibilityRole`,
`importantForAccessibility`, `animationDuration`, `animationEasing`, `disabled`,
`title`, `subtitle`, `useOwnInteractionProvider`, `suppressPopover`.

Cartesian charts also take:

```ts
xAxis / yAxis: ChartAxis   // show, color, thickness, showTicks, ticks[], tickColor,
                           // tickLength, showLabels, labelFormatter, labelColor,
                           // labelFontSize, title, titleColor, titleFontSize
grid: ChartGrid            // show, color, thickness, style, showMajor/Minor, major/minorLines
legend: ChartLegend        // show, position: 'top'|'bottom'|'left'|'right',
                           // align: 'start'|'center'|'end', items?, textColor, fontSize
tooltip: ChartTooltip<T>   // show, formatter(dataPoint) => string | ReactNode,
                           // backgroundColor, textColor, fontSize, borderRadius, padding
animation: ChartAnimation  // duration, delay, easing, stagger,
                           // type: 'fade'|'scale'|'slide'|'draw'|'drawOn'|'spiral'|'bounce'|'elastic'|'wave'
annotations: ChartAnnotation[]  // shape: 'vertical-line'|'horizontal-line'|'point'|'range'|'text'|'box'
```

Interaction callbacks (`ChartInteractionCallbacks<T>`): `onPress(event)`,
`onDataPointPress(dataPoint, event)` where `event: ChartInteractionEvent<T>`
carries `nativeEvent`, normalized `chartX`/`chartY`, `dataX`/`dataY`,
`dataPoint`, `distance`.

## Theme API

```ts
import { ChartThemeProvider, useChartTheme, useNumberFormatter } from '@plocks/charts';
import type { ChartTheme, HostThemeBridge } from '@plocks/charts';

interface HostThemeBridge {
  textPrimary?: string;
  textSecondary?: string;
  background?: string;
  grid?: string;
  accentPalette?: string[];
  fontFamily?: string;
}

interface ChartTheme {
  colors: { textPrimary; textSecondary; background; grid; accentPalette: string[] };
  fontSize: { xs: number; sm: number; md: number; lg: number };
  radius: number;
  fontFamily?: string;
  numberFormat?: 'compact' | 'full' | ((value: number) => string);
}
```

`<ChartThemeProvider value={partialTheme} hostThemeBridge={bridge}>` merges
defaults ← `value` ← `hostThemeBridge` (bridge wins). Built-in categorical
palettes (8 hues, fixed slot order, CVD-validated) exist for light and dark
surfaces; the provider picks the dark set automatically when the resolved
`background` is dark and no explicit `accentPalette` is given. The active
palette is also pushed into the module color scheme via
`setDefaultColorScheme(palette)` (exported, along with `colorSchemes` and
`getColorFromScheme`).

`numberFormat` controls numbers a chart renders without a formatter of its own
— axis ticks, value/data labels and donut center values. The default,
`'compact'`, abbreviates: 9000 → "9K", 1,250,000 → "1.3M". Axis ticks only
abbreviate when every tick stays exact (0 / 2.5K / 5K), otherwise the axis
renders full numbers (1,200 / 1,210 / 1,220). `'full'` restores grouped digits
(9,000). Tooltips and accessibility labels always show full values, and any
per-chart `labelFormatter` / `valueFormatter` still wins. The helpers are
exported too: `formatCompactNumber(value, decimals = 1)`,
`createTickFormatter(ticks, format)`, and `useNumberFormatter()` for custom
components.

## Interaction engine

```ts
import {
  ChartsProvider, GlobalChartsRoot,        // shared interaction root (alias)
  ChartActiveTooltip,                       // the single shared popover
  ChartGestureSurface, useChartPointer,     // lower-level pointer plumbing
  useOptionalChartInteraction, useElementOffset, normalizePointer,
} from '@plocks/charts';
```

`ChartsProviderProps`: `config?: InteractionConfig`, `withPopover?: boolean`
(default true — auto-renders `ChartActiveTooltip`), plus `ViewProps`.

`InteractionConfig` (all optional): `enablePanZoom` (default true),
`zoomMode: 'x' | 'y' | 'both'` (default 'x'), `minZoom` (0.1),
`wheelZoomStep` (0.1), `resetOnDoubleTap` (true), `enableWheelZoom` (false),
`wheelZoomPixelThreshold`, `wheelMinZoom` (0.05), `clampToInitialDomain`,
`enableCrosshair`, `liveTooltip`, `multiTooltip`, `invertPinchZoom`,
`invertWheelZoom`, `popoverPortal` (web, default true), `pointerRAF` (true),
`pointerPixelThreshold`, `aggregatorMaxSeries` (8).

`ChartActiveTooltipProps`: `render(target, rows)`,
`renderEntry(target, defaultNode)`, `renderHeader(rows)`,
`filterEntry(target, index, all)`, `sortEntries(a, b)`, `maxEntries`, `style`,
`offset` (default `{ x: 14, y: 14 }`). Rows are `ActiveTarget`s:
`{ seriesId, markId, kind, datum, pixel, value, distance, label?, color?, formattedValue?, dataX?, dataY?, ... }`.

Per-chart opt-in to a shared context: `useOwnInteractionProvider={false}` and
`suppressPopover` (auto-suppressed when the former is false and this is
undefined).

## Hooks

| Hook | Signature / returns |
|---|---|
| `useStreamingData(initialData?, { maxDataPoints?, updateInterval?, smoothTransitions?, onDataOverflow? })` | `{ data, addDataPoint(point \| points[]), startStreaming(), stopStreaming(), clearData(), isStreaming, queueSize }` |
| `useChartData(data?, series?)` | `{ normalizedSeries, xDomain, yDomain, flattenedData, isEmpty }` (memoized normalization + domains) |
| `useDataDecimation(data, threshold = 1000)` | LTOB-decimated `ChartDataPoint[]` preserving visual trend |
| `useDomains({ xDomain, yDomain })` | current `{ x, y }` domains from the interaction context (initializes them if unset) |
| `usePanZoom(state, setState, opts)` | `{ startPan, updatePan, endPan, startPinch, updatePinch, endPinch, wheelZoom }` — low-level domain math for custom charts |
| `useChartAnimation(data, { duration?, delay?, stagger?, disabled?, easing? })` | Reanimated shared values with staggered progress |

## Building blocks (for custom charts)

`ChartRoot`, `ChartContainer`, `ChartTitle`, `ChartLegend`, `ChartGrid`,
`Axis`, `ChartPlot`, `ChartLayer`, hit-testing (`createHitTester`,
`PointSeriesHitTester`, `BandCategoryHitTester`, `CellGridHitTester`,
`AngularSliceHitTester`, `RadarAxisHitTester`), scale/geometry utilities
(`scaleLinear`, `scaleLog`, `scaleTime`, `generateTicks`, `generateLogTicks`,
`generateTimeTicks`, `createSmoothPath`, `findClosestDataPoint`, ...).

Generated per-chart docs (props tables + examples) live at
`https://plocks.dev/charts/<ChartName>` — e.g.
`/charts/LineChart`.
