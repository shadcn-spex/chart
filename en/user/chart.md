# CHART: Composable Chart Wrapper

## Intent

This package pins the user-visible behavioral contract of the official shadcn/ui `chart` component: the parts `ChartContainer`, `ChartTooltip`, `ChartTooltipContent`, `ChartLegend`, `ChartLegendContent`, and `ChartStyle`, which wrap Recharts charts with per-chart color theming, a styled tooltip, and a styled legend.
Upstream source: <https://ui.shadcn.com/r/styles/new-york-v4/chart.json> (documented at <https://ui.shadcn.com/docs/components/chart>).
The upstream implementation is part of shadcn/ui and is distributed under the MIT license.

### CHART-1

When `ChartContainer` is rendered with a `config` object and a Recharts chart element as its child, the container shall render a `div` bearing `data-slot="chart"` whose base class list includes `flex aspect-video justify-center text-xs`, displaying the child chart resized to the container's measured width and height.
When the container's measured size changes, the embedded chart shall re-render at the new size.

### CHART-2

Where an `id` prop is provided, the container `div` shall carry the attribute `data-chart="chart-<id>"`.
Where no `id` prop is provided, the container `div` shall carry a generated `data-chart` value such that two containers mounted on the same page carry distinct `data-chart` values.

### CHART-3

Where at least one `config` entry defines a `color` or a `theme`, the container shall render a `<style>` element defining one CSS custom property `--color-<key>` per such entry, scoped to the selector `[data-chart=<chart id>]` of that container only.
Where an entry defines `theme`, the emitted rules shall set the entry's `light` value under the unprefixed selector and the entry's `dark` value under the `.dark`-prefixed selector.
Where an entry defines only `color`, the emitted rules shall set that value under both the unprefixed and the `.dark`-prefixed selectors.

### CHART-4

Where no `config` entry defines a `color` or a `theme`, the container shall render no `<style>` element.

### CHART-5

Where `ChartTooltipContent` is supplied as the content of `ChartTooltip` inside a `ChartContainer`, while the pointer hovers a data point in the plot area, the tooltip shall display a bordered, shadowed panel at least 8rem wide containing one row per active series.
While the tooltip is not active, or while its payload is empty, `ChartTooltipContent` shall render nothing.

### CHART-6

While the tooltip panel is visible, where `hideLabel` is false, the panel shall display a label resolved per the table below.

| Condition | Displayed label |
| --------- | --------------- |
| `labelKey` unset and the incoming `label` is a string | `config[label].label` when defined, otherwise the `label` string itself |
| Otherwise | the `label` of the config entry matched from the first payload item |

Where `labelFormatter` is provided, the panel shall display the output of `labelFormatter(<resolved label>, payload)` in the label position.
Where `hideLabel` is true, or where no `labelFormatter` is provided and the label resolves to no value, the panel shall display no label.
While the payload contains exactly one item and `indicator` is not `"dot"`, the label shall render inside the item row instead of above the row list.

### CHART-7

While the tooltip panel is visible, each row shall display before its text the first applicable of: the matched config entry's `icon` component; where `hideIndicator` is false, a color indicator in the item's series color styled per the `indicator` prop table below; otherwise no indicator.

| `indicator` | Visible indicator | Variant classes |
| ----------- | ----------------- | --------------- |
| `"dot"` (default) | small filled square | `h-2.5 w-2.5` |
| `"line"` | narrow filled bar | `w-1` |
| `"dashed"` | dashed outline with transparent fill | `w-0 border-[1.5px] border-dashed bg-transparent` |

### CHART-8

While the tooltip panel is visible, the panel shall exclude payload items whose `type` is `"none"`.
Each row shall display the series name from the matched config entry's `label`, falling back to the item's `name`.
Where an item's value is a number, the row shall display it formatted with the runtime locale's digit grouping (`toLocaleString()`, e.g. `1,234` in en-US) in tabular numerals; where the value is null or undefined, the row shall display no value.
Where a `formatter` prop is provided and the item has a defined value and a name, the row shall display the output of `formatter(value, name, item, index, item.payload)` in place of the default indicator, name, and value.

### CHART-9

Where `ChartLegendContent` is supplied as the content of `ChartLegend` inside a `ChartContainer`, while the legend payload is non-empty, the legend shall display a horizontally centered row of entries, one per payload item whose `type` is not `"none"`.
Each entry shall display the matched config entry's `icon` where one is defined and `hideIcon` is false, otherwise a small square swatch filled with the item's color, followed by the matched config entry's `label`.
Where `verticalAlign` is `"top"`, the legend shall carry bottom padding (`pb-3`); where `verticalAlign` is `"bottom"` (default), the legend shall carry top padding (`pt-3`).
While the legend payload is empty, `ChartLegendContent` shall render nothing.

### CHART-10

The chart parts shall attach no keyboard bindings, ARIA roles, ARIA states, or focus management of their own, per the table below; keyboard and screen-reader access to data points is delegated to the embedded Recharts chart (e.g. its `accessibilityLayer` input) and is outside this contract [[1]].

| Key | Outcome |
| --- | ------- |
| Any key | No chart-part-defined DOM, attribute, focus, or visibility change |

When any key is pressed while focus is on the container or its descendants, the chart parts shall cause no change to the DOM they render.

## References

[1]: https://ui.shadcn.com/docs/components/chart#accessibility "shadcn/ui Chart — Accessibility"
