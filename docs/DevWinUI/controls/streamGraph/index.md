---
title: StreamGraph
---

`StreamGraph` draws a stream graph (also called a streamgraph): a stacked area chart whose layers flow around a moving center line instead of resting on a flat bottom. Each layer is one series, and the thickness of a layer at a point in time shows its value. It is a good way to show how the parts of a whole change over time, for example listening by music genre, traffic by source, or the load of services.

It can show fixed data, or a live feed that scrolls as you push new values. Hovering shows a guide line with a tooltip, clicking a layer focuses it, and the layers are named by labels placed on the thickest part of each layer. Changes in the data are animated.

## Property

The following are dependency properties and can be set in XAML or through bindings. Defaults are shown where useful.

### Data

| Property | Default | Description |
| --- | --- | --- |
| `Series` | empty `ObservableCollection` | The layers, as an `IList<StreamGraphSeries>`. See [StreamGraphSeries](#streamgraphseries). |
| `XLabels` | `null` | The text for each point on the horizontal axis, for example the days or the times. The first label belongs to the first value. |
| `MaxPoints` | `0` | Turns on live mode when it is `3` or more. See [Live data](#live-data). |

If `Series` implements `INotifyCollectionChanged`, the graph is updated when layers are added or removed. The default `Series` is an empty `ObservableCollection<StreamGraphSeries>`. Setting `Values` of a series to a new array is not noticed. Call `Refresh()` after you change a series in place, for example after `series.Values = [...]` or after you edit its array.

### Layout

| Property | Default | Description |
| --- | --- | --- |
| `Baseline` | `Wiggle` | How the layers are positioned vertically. See [StreamGraphBaseline](#streamgraphbaseline). |
| `LayerOrder` | `InsideOut` | In which order the layers are stacked. See [StreamGraphOrder](#streamgraphorder). |
| `CurveType` | `Monotone` | The kind of curve through the points. See [StreamGraphCurve](#streamgraphcurve). |
| `Smoothness` | `1` | How round the curves are, from `0` (straight lines between the points) to `1` (full curve). Values outside the range are limited. |

### Color

| Property | Default | Description |
| --- | --- | --- |
| `Palette` | `StreamGraphDefaultPalette` | The colors of the layers, as a [StreamGraphPalette](#streamgraphpalette). Layer colors are taken in order, and start again at the first color after the last. |
| `GradientFill` | `true` | Fills each layer with a vertical gradient. When it is `false`, layers have a flat color. |
| `GradientHighlight` | `StreamGraphGradientHighlightBrush` | The color that is mixed into the top of the gradient (white). |
| `GradientShade` | `StreamGraphGradientShadeBrush` | The color that is mixed into the lower part of the gradient (black). |
| `GradientHighlightAmount` | `0.22` | How much of `GradientHighlight` is mixed in, from `0` to `1`. |
| `GradientShadeAmount` | `0.18` | How much of `GradientShade` is mixed in, from `0` to `1`. |
| `GradientBottomOpacity` | `0.5` | The opacity at the bottom of the gradient, from `0` to `1`. |
| `LayerStroke` | `StreamGraphLayerStrokeBrush` | The outline of each layer. |
| `LayerStrokeThickness` | `0.75` | The thickness of that outline. |
| `LabelLightForeground` | `StreamGraphLabelLightBrush` | The text color of layer labels on dark layers. |
| `LabelDarkForeground` | `StreamGraphLabelDarkBrush` | The text color of layer labels on light layers. |
| `HoverDimOpacity` | `0.4` | The opacity of the other layers while one layer is hovered or selected. |

### Axis and labels

| Property | Default | Description |
| --- | --- | --- |
| `ShowAxis` | `true` | Shows the labels of the horizontal axis. They need `XLabels`, or `FixedLabelFormatter` with `AxisMode` set to `Fixed`. |
| `ShowGrid` | `true` | Shows vertical grid lines at the axis labels. |
| `GridStroke` | `StreamGraphGridStrokeBrush` | The color of the grid lines. |
| `AxisFontSize` | `11` | The font size of the axis labels. |
| `ShowLayerLabels` | `true` | Writes the name of each layer on the layer, where it is thick enough to fit. |
| `AxisMode` | `Scrolling` | How the axis labels behave in live mode. See [StreamGraphAxisMode](#streamgraphaxismode). |
| `FixedLabelFormatter` | `null` | A `Func<double, string>` that makes axis labels for `Fixed` mode. This is a plain property, not a dependency property. |

### Tooltip

| Property | Default | Description |
| --- | --- | --- |
| `ValueFormat` | `0.##` | A .NET numeric format string for the value in the tooltip. |
| `ShareFormat` | `{0:P0} of total` | A format for the share line in the tooltip. `{0}` is the share of the layer as a fraction from `0` to `1`, so `P0` shows a percentage. |

### Live feed

| Property | Default | Description |
| --- | --- | --- |
| `ScrollDirection` | `RightToLeft` | Where new points enter in live mode. See [StreamGraphScrollDirection](#streamgraphscrolldirection). |
| `LiveLabelMode` | `Once` | How often a layer name is shown while the graph scrolls. See [StreamGraphLabelMode](#streamgraphlabelmode). |

### Animation

| Property | Default | Description |
| --- | --- | --- |
| `AnimationDuration` | `650 ms` | How long a change of the data or the layout takes to animate. |
| `AnimateIntro` | `true` | Lets the layers grow out from the center line when the graph is first shown. |

### Selection

| Property | Default | Description |
| --- | --- | --- |
| `SelectedSeries` | `null` | The layer that is in focus. The other layers are dimmed. Setting it to `null` clears the focus. |

> [!NOTE]
> The graph is drawn inside the control, so give it a `Height`. When the control is disabled, it is shown with the opacity `StreamGraphDisabledOpacity` (`0.4`) and it does not react to the pointer.

## StreamGraphSeries

`StreamGraphSeries` is one layer. It is not a control.

| Property | Default | Description |
| --- | --- | --- |
| `Name` | `""` | The name of the layer. It is used for the layer label and the tooltip. |
| `Values` | empty | The value of the layer at each point in time, as a `double[]`. |
| `Fill` | `null` | A brush that replaces the palette color of this layer. |

All series should have the same number of values. If they have different numbers, only the newest points, as many as the shortest series has, are drawn. Values that are negative or not numbers are drawn as `0`, because a layer cannot have a negative thickness. At least two points are needed to draw a layer.

## StreamGraphPalette

`StreamGraphPalette` is a named list of brushes. Its content property is `Brushes`, so brushes can be written directly inside it.

| Property | Description |
| --- | --- |
| `DisplayName` | The name of the palette. |
| `Brushes` | The brushes, as an `IList<Brush>`. |

These palettes are available as resources:

| Resource | Name |
| --- | --- |
| `StreamGraphVividPalette` | Vivid (the default) |
| `StreamGraphPastelPalette` | Pastel |
| `StreamGraphOceanPalette` | Ocean |
| `StreamGraphSunsetPalette` | Sunset |
| `StreamGraphAuroraPalette` | Aurora |
| `StreamGraphMonoPalette` | Mono |

In high contrast mode, `StreamGraphDefaultPalette` is a high contrast palette.

```xml
<dev:StreamGraph Palette="{StaticResource StreamGraphOceanPalette}" />
```

To make your own palette:

```xml
<dev:StreamGraphPalette x:Key="BrandPalette" DisplayName="Brand">
    <SolidColorBrush Color="#FF0F6CBD" />
    <SolidColorBrush Color="#FF107C10" />
    <SolidColorBrush Color="#FFCA5010" />
</dev:StreamGraphPalette>
```

## Methods

|Name|Remark|
|-|-|
|Push(IReadOnlyList\<double\> values, string? label = null)|Adds one new point to every layer. `values[i]` goes to `Series[i]`, and a missing value counts as `0`. When `label` is given, it is added to `XLabels`. In live mode the oldest point is dropped. Call it on the UI thread. Several calls in the same dispatcher turn are combined.|
|Push(params double[] values)|The same, without a label.|
|Refresh()|Draws the graph again. Call it after you change `Values` of a series in place.|
|GetSeriesFill(StreamGraphSeries series)|Returns the brush a layer is drawn with: its own `Fill`, or the palette color for its position in `Series`. Use it to build a legend.|

## Events

| Event | Event data | When it is raised |
| --- | --- | --- |
| `HoveredSeriesChanged` | `StreamGraphSeries?` | The pointer moved onto another layer. The event data is `null` when the pointer is not on a layer. |
| `SelectedSeriesChanged` | `StreamGraphSeries?` | `SelectedSeries` has changed, by a click or from code. |

## Enums

### StreamGraphBaseline

|Name|Remark|
|-|-|
|Zero|The layers sit on a flat bottom line. This is a normal stacked area chart.|
|Silhouette|The stack is centered around the middle of the graph, so the whole shape is symmetric.|
|Wiggle|The center line is moved to keep the slopes of the layers as small as possible, which gives a flowing look. This is the default.|

### StreamGraphOrder

|Name|Remark|
|-|-|
|None|The layers are stacked in the order of `Series`.|
|InsideOut|The layers that peak early are placed in the middle and the others are added to the top and the bottom, so the stack stays balanced. This is the default.|
|Descending|The layer with the largest total is first, and the others follow in order of their totals.|

### StreamGraphCurve

|Name|Remark|
|-|-|
|Monotone|The curve never overshoots between two points, so a layer does not bulge above its highest value. This is the default.|
|CatmullRom|A rounder curve through the points. It can overshoot a little.|

### StreamGraphAxisMode

|Name|Remark|
|-|-|
|Scrolling|The axis labels move with the data they belong to, and scroll out on the other side. This is the default.|
|Fixed|The axis labels stay at fixed places. Use it with `FixedLabelFormatter` to show how old the data under a label is, for example `now`, `-1s` and `-2s`.|

### StreamGraphScrollDirection

|Name|Remark|
|-|-|
|RightToLeft|New points enter on the right and the graph moves to the left. This is the default.|
|LeftToRight|New points enter on the left and the graph moves to the right.|

`ScrollDirection` only has an effect in live mode.

### StreamGraphLabelMode

|Name|Remark|
|-|-|
|Once|While the graph scrolls, the name of a layer is shown one time, and then it is not shown again. This is the default.|
|Repeat|The name of a layer is shown again every time there is room for it, as the graph scrolls.|

`LiveLabelMode` only has an effect in live mode. With fixed data, each layer gets one label on its thickest part.

## Live data

Set `MaxPoints` to `3` or more to turn on live mode. The graph then shows the newest `MaxPoints` points, and each call of `Push` adds a point on one side and removes the oldest point from the other side. The graph moves smoothly, and the speed adapts to how often you push.

```csharp
Graph.MaxPoints = 60;
Graph.Push(new double[] { 1.2, 0.8, 2.4 }, DateTime.Now.ToString("HH:mm:ss"));
```

Without live mode (`MaxPoints` is below `3`), `Push` keeps adding points and nothing is removed.

## Interaction

| Action | Result |
| --- | --- |
| Move the pointer over the graph | Shows a vertical guide line and a tooltip with the layer name, its value at that point (with the `XLabels` text, when there is one) and its share of the total. The other layers are dimmed. |
| Click a layer | Selects it, so it is shown in focus and the others are dimmed. |
| Click the selected layer again, or click outside the layers | Clears the selection. |

## Accessibility

- The graph is drawn on a canvas and does not have keyboard navigation. Offer the same information in another way, for example a legend (see the example below) or a table, and let the legend control `SelectedSeries`.
- Color is the only way to tell layers apart in the graph. Keep `ShowLayerLabels` on, and use a legend.
- In high contrast mode the palette, the outlines and the text use system colors.

## Customization

The colors can be overridden by redefining these theme resources. The control style is `DefaultStreamGraphStyle`.

|Resource|Remark|
|-|-|
|StreamGraphAxisForegroundBrush|The axis labels.|
|StreamGraphGridStrokeBrush|The grid lines.|
|StreamGraphGuideStrokeBrush|The vertical guide line.|
|StreamGraphTooltipBackgroundBrush, StreamGraphTooltipBorderBrush|The tooltip frame.|
|StreamGraphTooltipForegroundBrush, StreamGraphTooltipSecondaryForegroundBrush|The tooltip text.|
|StreamGraphLayerStrokeBrush, StreamGraphLayerStrokeThickness|The layer outline.|
|StreamGraphLabelLightBrush, StreamGraphLabelDarkBrush|The layer label colors.|
|StreamGraphGradientHighlightBrush, StreamGraphGradientShadeBrush|The gradient colors.|
|StreamGraphGradientHighlightAmount, StreamGraphGradientShadeAmount, StreamGraphGradientBottomOpacity, StreamGraphGradientFill|The gradient settings. They are the defaults of the properties with the same names.|
|StreamGraphDisabledOpacity|The opacity when the control is disabled.|
|StreamGraphDefaultPalette|The palette used when `Palette` is not set.|

The template needs these parts: `PART_AxisCanvas`, `PART_LayerCanvas` and `PART_OverlayCanvas` (all `Canvas`), `PART_Guide` (`Line`), `PART_Tooltip` (`Border`), `PART_TooltipDot` (`Ellipse`), and `PART_TooltipName`, `PART_TooltipValue` and `PART_TooltipShare` (all `TextBlock`). It uses the visual states `Normal` and `Disabled`, and `TooltipHidden` and `TooltipVisible`.

## Example

```xml
<dev:StreamGraph x:Name="Graph"
                 Height="440"
                 Baseline="Wiggle"
                 CurveType="Monotone"
                 GradientFill="True"
                 HoveredSeriesChanged="Graph_HoveredSeriesChanged"
                 LayerOrder="InsideOut"
                 SelectedSeriesChanged="Graph_SelectedSeriesChanged"
                 ShowAxis="True"
                 ShowGrid="True"
                 ShowLayerLabels="True"
                 Smoothness="0.5" />
```

```csharp
// One series per layer. Every Values array has the same length.
var series = new ObservableCollection<StreamGraphSeries>
{
    new() { Name = "Rock", Values = [1, 2, 4, 3, 2, 1] },
    new() { Name = "Jazz", Values = [2, 3, 2, 1, 2, 3] },
    new() { Name = "Pop",  Values = [1, 1, 2, 4, 5, 3] }
};

Graph.XLabels = ["Mon", "Tue", "Wed", "Thu", "Fri", "Sat"];
Graph.Series = series;

private void Graph_SelectedSeriesChanged(object? sender, StreamGraphSeries? series)
{
    StatusText.Text = series is null ? "No layer selected" : $"Selected: {series.Name}";
}
```

### Layout and animation

```csharp
Graph.Baseline = StreamGraphBaseline.Silhouette;
Graph.LayerOrder = StreamGraphOrder.Descending;
Graph.CurveType = StreamGraphCurve.CatmullRom;
Graph.Smoothness = 0.8;
Graph.AnimationDuration = TimeSpan.FromMilliseconds(650);
```

### Change the data

```csharp
// After editing a Values array in place
series[0].Values = [4, 3, 2, 1, 2, 3];
Graph.Refresh();

// Adding and removing layers is noticed by itself with an ObservableCollection
series.Add(new StreamGraphSeries { Name = "Blues", Values = [1, 1, 1, 2, 2, 1] });
```

### Live feed

```csharp
// Keep the last 60 points and push one value per layer
Graph.MaxPoints = 60;
Graph.Push(new double[] { 1.2, 0.8, 2.4 }, DateTime.Now.ToString("HH:mm:ss"));

// Fixed labels with the age of the data. agePoints is 0 for the newest point.
Graph.AxisMode = StreamGraphAxisMode.Fixed;
Graph.FixedLabelFormatter = agePoints => agePoints < 0.5 ? "now" : $"-{agePoints / 5:0.#}s";
```

### A legend that controls the graph

The legend below uses one chip for each layer, and the color of the chip is the color of the layer.

```xml
<dev:ChipGroup x:Name="Legend"
               DefaultSelectionStyle="Matching"
               IsWrapping="True"
               SelectionChanged="Legend_SelectionChanged"
               SelectionMode="Single" />
```

```csharp
// Legend: one tinted Chip per layer
foreach (var s in series)
{
    var fill = Graph.GetSeriesFill(s) as SolidColorBrush;
    Legend.Items.Add(new Chip { Text = s.Name, Tag = s, TintColor = fill?.Color ?? Colors.Transparent });
}

// Chip -> graph
private void Legend_SelectionChanged(object? sender, ChipSelectionChangedEventArgs e)
{
    Graph.SelectedSeries = (Legend.SelectedItem as Chip)?.Tag as StreamGraphSeries;
}

// Graph -> chip, and dim the other chips while one layer is in focus
private void Graph_SelectedSeriesChanged(object? sender, StreamGraphSeries? series)
{
    var selected = Legend.Items.OfType<Chip>().FirstOrDefault(c => ReferenceEquals(c.Tag, series));
    Legend.SelectedItem = selected;

    foreach (var chip in Legend.Items.OfType<Chip>())
    {
        chip.Opacity = series != null && !ReferenceEquals(chip, selected) ? 0.5 : 1;
    }
}
```

### Colors

```csharp
// Switch the palette (then tint your legend chips again)
Graph.Palette = (StreamGraphPalette)Application.Current.Resources["StreamGraphSunsetPalette"];

// One layer with its own color
series[1].Fill = new SolidColorBrush(Colors.Crimson);

// Flat layers
Graph.GradientFill = false;
```

![StreamGraph](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/StreamGraph.gif)

# Demo
you can run [demo](https://github.com/Ghost1372/DevWinUI) and see this feature.
