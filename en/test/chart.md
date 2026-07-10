# CHART: Acceptance Tests

## Intent

This file states Given-When-Then acceptance tests for the shadcn/ui `chart` wrapper, mapped to GEARS (Given → Where/While, When → When, Then → shall).
Each item cites the [user](../user/chart.md) or [dev](../dev/chart.md) items it verifies.

### CHART-21

Verifies: [CHART-1](../user/chart.md#chart-1), [CHART-2](../user/chart.md#chart-2)

Where a page renders `ChartContainer` with `id="sales"`, a config, and a Recharts `BarChart` child, when the page mounts, the DOM shall contain a `div[data-slot="chart"][data-chart="chart-sales"]` whose class list includes `aspect-video`, containing the rendered chart surface.

### CHART-22

Verifies: [CHART-2](../user/chart.md#chart-2)

Where a page renders two `ChartContainer` instances without `id` props, when the page mounts, the two container `div`s shall carry non-empty, distinct `data-chart` values, each prefixed `chart-`.

### CHART-23

Verifies: [CHART-3](../user/chart.md#chart-3), [CHART-16](../dev/chart.md#chart-16)

Where a `ChartContainer` mounts with `config = { desktop: { color: "#2563eb" }, mobile: { theme: { light: "#60a5fa", dark: "#1e3a8a" } } }`, when the page mounts, the container shall contain a `<style>` element whose rules set `--color-desktop: #2563eb` under both the unprefixed and the `.dark`-prefixed `[data-chart=<chart id>]` selectors, and set `--color-mobile` to `#60a5fa` under the unprefixed selector and `#1e3a8a` under the `.dark`-prefixed selector.

### CHART-24

Verifies: [CHART-4](../user/chart.md#chart-4)

Where a `ChartContainer` mounts with a config whose entries define only `label` values, when the page mounts, the container shall contain no `<style>` element.

### CHART-25

Verifies: [CHART-5](../user/chart.md#chart-5)

Where a chart renders `ChartTooltip` with `content={<ChartTooltipContent />}` over two series, while the pointer is outside the plot area, the DOM shall contain no tooltip panel; when the pointer moves over a data point, the DOM shall contain a tooltip panel with exactly two rows.

### CHART-26

Verifies: [CHART-6](../user/chart.md#chart-6)

Where the config defines `january: { label: "January" }` and the hovered tooltip receives the string label `"january"`, when the tooltip panel opens, its label shall display `January`; where `hideLabel` is set, the panel shall display no label; where `labelFormatter` returns `"Q1 – January"`, the panel shall display `Q1 – January` in the label position.

### CHART-27

Verifies: [CHART-7](../user/chart.md#chart-7)

While the tooltip panel is open, when `indicator` is unset, each row's indicator shall carry classes `h-2.5 w-2.5`; when `indicator="line"`, it shall carry `w-1`; when `indicator="dashed"`, it shall carry `w-0 border-[1.5px] border-dashed bg-transparent`; when `hideIndicator` is set, the row shall render no indicator element; when the matched config entry defines an `icon`, the row shall render that icon component instead of an indicator.

### CHART-28

Verifies: [CHART-8](../user/chart.md#chart-8)

Where the tooltip payload holds an item with numeric value `1234`, an item with value `null`, and an item with `type: "none"`, when the panel opens under an en-US locale, the panel shall display `1,234` in a `font-mono tabular-nums` span for the first item, display no value span for the null item, and render no row for the `"none"` item; where a `formatter` prop is provided, the first row shall display the formatter's output in place of the default indicator, name, and value.

### CHART-29

Verifies: [CHART-9](../user/chart.md#chart-9), [CHART-18](../dev/chart.md#chart-18)

Where a chart renders `ChartLegend` with `content={<ChartLegendContent />}` and a two-series config with labels, when the page mounts, the legend shall display two entries, each with a square swatch whose inline `backgroundColor` equals the item's color, followed by the config label; where an entry's config defines an `icon` and `hideIcon` is set, the entry shall display the swatch instead of the icon; where `nameKey` names a payload field whose string value matches a config key, the entry shall display that config entry's label.

### CHART-30

Verifies: [CHART-9](../user/chart.md#chart-9)

Where `ChartLegendContent` receives `verticalAlign="top"`, when the legend mounts, its container class list shall include `pb-3`; where `verticalAlign` is unset, the class list shall include `pt-3`; where the legend payload is empty, the legend shall render nothing.

### CHART-31

Verifies: [CHART-10](../user/chart.md#chart-10)

While a rendered chart's container or descendants have focus, when `Tab`, `Enter`, `Space`, or any arrow key is pressed, the DOM rendered by the chart parts shall be unchanged, and no chart part shall expose an ARIA role or state attribute of its own.

### CHART-32

Verifies: [CHART-14](../dev/chart.md#chart-14)

When `ChartTooltipContent` or `ChartLegendContent` is rendered outside a `ChartContainer`, rendering shall throw an `Error` with the message `useChart must be used within a <ChartContainer />`.

### CHART-33

Verifies: [CHART-11](../dev/chart.md#chart-11), [CHART-12](../dev/chart.md#chart-12)

When the chart module is imported, it shall expose the named exports `ChartContainer`, `ChartTooltip`, `ChartTooltipContent`, `ChartLegend`, `ChartLegendContent`, and `ChartStyle`; when the registry item is inspected, it shall declare npm dependencies `recharts@3.8.0` and `lucide-react` and registry dependency `card`.

### CHART-34

Verifies: [CHART-20](../dev/chart.md#chart-20)

Where a `ChartContainer` renders before its container has been measured (e.g. server-side or first client paint), when no `initialDimension` prop is provided, the embedded chart shall render at 320 by 200; when `initialDimension={{ width: 600, height: 300 }}` is provided, the embedded chart shall render at 600 by 300.
