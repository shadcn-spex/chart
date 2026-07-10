# CHART: Implementation Requirements

## Intent

This file states the implementation-facing requirements for the shadcn/ui `chart` wrapper: exported parts, dependencies, the `ChartConfig` contract, exact class tables, CSS variable generation, and config-key resolution.
The reference implementation is [chart.tsx](../../reference/typescript/chart.tsx).

### CHART-11

The chart module shall export exactly the parts in the table below, and `ChartContainer` shall be the only part that renders a `data-slot` attribute.

| Export | Kind | `data-slot` |
| ------ | ---- | ----------- |
| `ChartContainer` | component | `chart` |
| `ChartTooltip` | re-export of Recharts `Tooltip` | — |
| `ChartTooltipContent` | component | — |
| `ChartLegend` | re-export of Recharts `Legend` | — |
| `ChartLegendContent` | component | — |
| `ChartStyle` | component | — |
| `ChartConfig` | TypeScript type | — |

### CHART-12

The package shall declare the npm dependencies `recharts@3.8.0` and `lucide-react`, and the registry dependency `card`.
`lucide-react` is declared by the upstream registry item although `chart.tsx` itself imports only `react`, `recharts`, and `cn`.

### CHART-13

The `ChartConfig` type shall map string keys to entries of shape `{ label?: React.ReactNode; icon?: React.ComponentType }` intersected with exactly one of `{ color?: string; theme?: never }` or `{ color?: never; theme: Record<"light" | "dark", string> }`.
When an entry supplies both `color` and `theme`, the type shall fail to type-check.

### CHART-14

`ChartContainer` shall provide its `config` to descendants via React context.
When `ChartTooltipContent` or `ChartLegendContent` is rendered outside a `ChartContainer`, it shall throw an `Error` with the message `useChart must be used within a <ChartContainer />`.

### CHART-15

The container `div` shall carry the base classes `flex aspect-video justify-center text-xs` plus the descendant style overrides in the table below, with any consumer `className` merged after them.

| Descendant selector | Override class |
| ------------------- | -------------- |
| `.recharts-cartesian-axis-tick text` | `fill-muted-foreground` |
| `.recharts-cartesian-grid line[stroke='#ccc']` | `stroke-border/50` |
| `.recharts-curve.recharts-tooltip-cursor` | `stroke-border` |
| `.recharts-dot[stroke='#fff']` | `stroke-transparent` |
| `.recharts-layer` | `outline-hidden` |
| `.recharts-polar-grid [stroke='#ccc']` | `stroke-border` |
| `.recharts-radial-bar-background-sector` | `fill-muted` |
| `.recharts-rectangle.recharts-tooltip-cursor` | `fill-muted` |
| `.recharts-reference-line [stroke='#ccc']` | `stroke-border` |
| `.recharts-sector` | `outline-hidden` |
| `.recharts-sector[stroke='#fff']` | `stroke-transparent` |
| `.recharts-surface` | `outline-hidden` |

### CHART-16

`ChartStyle` shall emit, for each theme in the table below, one CSS block `<prefix> [data-chart=<id>] { --color-<key>: <value>; }` where `<value>` resolves as `entry.theme[<theme>] ?? entry.color`, skipping entries whose value resolves to nothing.

| Theme | Selector prefix |
| ----- | --------------- |
| `light` | (none) |
| `dark` | `.dark` |

Where no config entry defines a `color` or `theme`, `ChartStyle` shall return null and render no element.

### CHART-17

The tooltip and legend parts shall carry exactly the classes in the table below, with consumer `className` merged onto the panel and legend containers.

| Element | Classes |
| ------- | ------- |
| Tooltip panel | `grid min-w-[8rem] items-start gap-1.5 rounded-lg border border-border/50 bg-background px-2.5 py-1.5 text-xs shadow-xl` |
| Tooltip row | `flex w-full flex-wrap items-stretch gap-2 [&>svg]:h-2.5 [&>svg]:w-2.5 [&>svg]:text-muted-foreground`, plus `items-center` when `indicator` is `"dot"` |
| Tooltip indicator (base) | `shrink-0 rounded-[2px] border-(--color-border) bg-(--color-bg)` with inline `--color-bg` and `--color-border` set to the resolved indicator color |
| Tooltip indicator (`dot`) | `h-2.5 w-2.5` |
| Tooltip indicator (`line`) | `w-1` |
| Tooltip indicator (`dashed`) | `w-0 border-[1.5px] border-dashed bg-transparent`, plus `my-0.5` when the label is nested |
| Tooltip series name | `text-muted-foreground` |
| Tooltip value | `font-mono font-medium text-foreground tabular-nums` |
| Legend container | `flex items-center justify-center gap-4`, plus `pb-3` when `verticalAlign` is `"top"`, otherwise `pt-3` |
| Legend entry | `flex items-center gap-1.5 [&>svg]:h-3 [&>svg]:w-3 [&>svg]:text-muted-foreground` |
| Legend swatch | `h-2 w-2 shrink-0 rounded-[2px]` with inline `backgroundColor` set to the item's color |

### CHART-18

The parts shall resolve the config lookup key per the table below, then, where the payload item (or its nested `payload`) holds a string at that key, use that string as the config key, falling back to the key itself.

| Context | Lookup key |
| ------- | ---------- |
| Tooltip label | `labelKey ?? item.dataKey ?? item.name ?? "value"` |
| Tooltip row | `nameKey ?? item.name ?? item.dataKey ?? "value"` |
| Legend entry | `nameKey ?? item.dataKey ?? "value"` |

The tooltip indicator color shall resolve as `color` prop `?? item.payload.fill ?? item.color`.

### CHART-19

The chart parts shall consume only the semantic theme tokens in the table below, so that the component recolors under any theme defining them.

| Token | Consumed via |
| ----- | ------------ |
| `--background` | `bg-background` (tooltip panel) |
| `--border` | `border-border/50`, `stroke-border`, `stroke-border/50` (panel border, grid lines, tooltip cursors, reference lines) |
| `--muted` | `fill-muted` (radial-bar background, rectangular tooltip cursor) |
| `--muted-foreground` | `text-muted-foreground`, `fill-muted-foreground` (axis ticks, series names, icons) |
| `--foreground` | `text-foreground` (tooltip values) |

### CHART-20

Where no `initialDimension` prop is provided, the container shall pass `{ width: 320, height: 200 }` to the embedded Recharts `ResponsiveContainer` as its pre-measurement dimensions; where an `initialDimension` prop is provided, the container shall pass that value instead.
