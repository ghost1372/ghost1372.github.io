---
title: SunburstChartHierarchy
---

`SunburstChartHierarchy` draws a tree of `SunburstNode` items as a sunburst chart: concentric rings, where each ring is one level of the tree and the angle of a segment is its share of the total. It supports hover, selection, keyboard navigation, drill-down zoom, content in the center, several label modes, and animated updates.

## Data

The chart is filled with `SunburstNode` objects through `ItemsSource`. Each node can have child nodes, which are drawn in the next ring and share the angle of their parent.

### SunburstNode

`SunburstNode` implements `INotifyPropertyChanged`, so changing a property of a node updates the chart.

| Property | Default | Description |
| --- | --- | --- |
| `Label` | `""` | Text of the node. It is used for labels, tooltips and accessibility. |
| `Value` | `0` | The value of the node. It is only used when the node has no children with a value, see the note below. |
| `Fill` | `null` | Fill of the node. When it is `null`, the node uses the color of its parent. The children of a node also inherit its `Fill`. |
| `RadialScale` | `1` | Multiplies the thickness of the ring of this node, see [RingWeights](#ring-thickness). Values that are not finite or are not above `0` are treated as `1`. |
| `Tag` | `null` | Any object you want to keep with the node. The chart does not use it. |
| `Children` | an empty `ObservableCollection<SunburstNode>` | The child nodes. Use an `ObservableCollection` to let the chart see added and removed children. |

> [!NOTE]
> The size of a node is its total. If a node has children with a total above `0`, the total is the sum of the totals of the children and its own `Value` is ignored. Only a node without such children uses its `Value`. Nodes with a total of `0` (or a value that is negative or not finite) are not drawn.

> [!NOTE]
> Each `SunburstNode` instance should be used once in the tree. The chart identifies a node by its reference.

## Property

The following are dependency properties and can be set in XAML or through bindings. Defaults are shown where useful.

### Data and selection

| Property | Default | Description |
| --- | --- | --- |
| `ItemsSource` | `null` | The top level nodes, an `IEnumerable<SunburstNode>`. When it is an `ObservableCollection`, adding and removing items updates the chart. |
| `SelectedItem` | `null` | The selected node. It can be set from code. The selected segment gets a thicker outline. |
| `ZoomedItem` | `null` | The node the chart is zoomed into, or `null` for the full chart. See [Zoom](#zoom). |

### Layout

| Property | Default | Description |
| --- | --- | --- |
| `InnerRadius` | `40` | Radius of the empty center. It is limited to 90% of the radius of the chart. |
| `RingGap` | `2` | Space between the rings. |
| `SegmentSpacing` | `0.6` | Gap between neighbor segments, in degrees. It is limited to half of the angle of a segment. |
| `StartAngle` | `-90` | Angle where the first segment starts, in degrees. `-90` is the top, `0` is the right, and the segments go clockwise. |
| `RingWeights` | `null` | The relative thickness of each ring. See [Ring thickness](#ring-thickness). |

### Colors and segments

| Property | Default | Description |
| --- | --- | --- |
| `Palette` | `null` | A list of brushes for the top level nodes. When it is `null` or empty, the eight theme brushes `SunburstPalette1Brush` to `SunburstPalette8Brush` are used. Top level node number `i` uses the brush at `i % count`. |
| `LevelTintStep` | `0.16` | How much each deeper ring is mixed with the background color, from `0` to `1`. The total mix is limited to `0.6`. Set `0` to give every level the same color. |
| `SegmentStroke` | `SunburstSegmentStrokeBrush` | Stroke brush of the segments. |
| `SegmentStrokeThickness` | `0` | Stroke thickness of the segments. The stroke is only drawn when `SegmentStroke` is not `null`. |
| `OutlineFromLevel` | `-1` | From this level on (`0` is the first ring), segments are drawn as an outline in their own color instead of being filled. `-1` turns it off. The level counts from the top of the tree, also while the chart is zoomed. |

> [!NOTE]
> The level tint is only applied to a `SolidColorBrush`. Any other brush (for example a gradient) is used as it is. The text color of a label is also chosen from the brightness of a `SolidColorBrush`: dark text on light colors and light text on dark colors.

### Center

| Property | Default | Description |
| --- | --- | --- |
| `CenterContent` | `null` | Content shown in the center. A `string` is shown as centered, wrapped, semi-bold text. When it is `null` and the chart is zoomed, the label of the zoomed node is shown. The width is limited to 80% of the center. |
| `CenterBrush` | `SunburstTransparentBrush` | Fill of the center circle. |

### Labels

| Property | Default | Description |
| --- | --- | --- |
| `ShowLabels` | `true` | Shows the labels. |
| `LabelContent` | `Label` | What a label shows. See [SunburstLabelContent](#sunburstlabelcontent). |
| `LabelPlacement` | `Inside` | Where the labels are drawn. See [SunburstLabelPlacement](#sunburstlabelplacement). |
| `LabelFontSize` | `11` | Largest font size of a label. |
| `MinLabelFontSize` | `8` | Smallest font size of a label. |
| `OuterLabelMargin` | `80` | Space kept around the chart for outside labels. Only used when `LabelPlacement` is `OutsideLeaves`. It also limits the width of those labels. |

Labels are fitted automatically. A label starts at `LabelFontSize` and gets smaller, down to `MinLabelFontSize`, until it fits its segment. It is placed along the ring or along the radius, whichever fits better, and rotated to stay readable. If it still does not fit, it is trimmed with an ellipsis, and if there is almost no room left, it is not shown. Percentages are formatted with `P1` and values with `0.##`, using the current culture.

### Animation and interaction

| Property | Default | Description |
| --- | --- | --- |
| `IsAnimationEnabled` | `true` | Animates the chart when the data source or its items change, and when you zoom. |
| `AnimationDuration` | `500 ms` | Length of the animation. |
| `DrillDownEnabled` | `true` | Allows the user to zoom with double-click, `Enter`, `Esc` and `Back`. Calling `ZoomIn`, `ZoomOut` or setting `ZoomedItem` from code always works. |

> [!NOTE]
> Changing a value, a label or a layout property updates the chart without the animation.

### Read-only members

| Property | Description |
| --- | --- |
| `HoveredItem` | The node under the pointer, or `null`. It is a dependency property with a private setter, so you can bind to it with `Mode=OneWay`. |

## Methods

|Name|Remark|
|-|-|
|ZoomIn(SunburstNode node)|Zooms into the node. Returns `false` and does nothing when the node has no children with a value.|
|ZoomOut()|Zooms out one level and selects the node you zoomed out of. Returns `false` when the chart is not zoomed.|
|ResetZoom()|Returns to the full chart.|
|Refresh()|Draws the chart again right away. The chart already refreshes itself when the data or a property changes, so you usually do not need this.|

## Events

| Event | Event data | When it is raised |
| --- | --- | --- |
| `ItemInvoked` | `SunburstNode` | The user clicked a segment, or pressed `Space` or `Enter` on the selected node. The node is already `SelectedItem`. |

> [!NOTE]
> Moving the selection with the arrow keys changes `SelectedItem` but does not raise `ItemInvoked`.

## Zoom

Zooming shows only the children of one node, so you can look at a part of the chart in detail. The children get the full circle, and they use the color of the zoomed branch.

- Double-click a segment or press `Enter` on it to zoom into it.
- Click the center of the chart, or press `Esc` or `Back`, to zoom out one level.
- From code, use `ZoomIn`, `ZoomOut`, `ResetZoom`, or set `ZoomedItem`.

A node that is not in the tree, or that has no children with a value, is ignored and the full chart is shown.

## Ring thickness

Every ring has the same thickness by default. `RingWeights` is a list of numbers, one for each level, that sets how thick the ring of that level is compared to the others. When the tree is deeper than the list, the last number is used for the deeper levels. A number that is not finite or not above `0` counts as `1`.

`SunburstNode.RadialScale` changes the thickness of a single node. It is multiplied with the weight of its level, and the chart is scaled so that the thickest branch fits.

```xml
<dev:SunburstChartHierarchy ItemsSource="{x:Bind Data}" RingWeights="1,1,1.4" />
```

## Enums

### SunburstLabelContent

|Name|Remark|
|-|-|
|Label|The `Label` of the node. This is the default.|
|Percent|The share of the node in the whole chart, for example `12.5%`.|
|LabelAndPercent|The label and the share, for example `Docs (12.5%)`. Only the share is shown when the label is empty.|
|Value|The total of the node.|

### SunburstLabelPlacement

|Name|Remark|
|-|-|
|Inside|Every label is drawn inside its segment. This is the default.|
|OutsideLeaves|Labels of the last nodes of a branch (nodes without children) are drawn outside the chart, next to the segment. Other labels stay inside. Set `OuterLabelMargin` to give them room.|

## Keyboard

The chart is a tab stop. When it gets the focus and nothing is selected, the first top level node is selected.

| Key | Action |
| --- | --- |
| `Right` / `Left` | Select the next or previous node of the same level. It wraps around. |
| `Up` | Select the parent node. |
| `Down` | Select the first child. |
| `Home` / `End` | Select the first or last node of the same level. |
| `Space` | Invoke the selected node (raises `ItemInvoked`). |
| `Enter` | Zoom into the selected node. When it cannot be zoomed, or `DrillDownEnabled` is `false`, it is invoked instead. |
| `Esc` / `Back` | Zoom out one level. |

## Accessibility

- The control is exposed as a custom control with the type name `sunburst chart`.
- Its name is `Sunburst chart`, followed by the selected node, for example `Sunburst chart, selected Excel, 12, 11%`. Set `AutomationProperties.Name` to change the first part.
- Each segment has a name and a tooltip in the form `Label: value (percent)`.
- Changing the selection is announced to assistive technology.

## Customization

The control style is `DefaultSunburstChartHierarchyStyle`. The colors can be changed with the properties above, or for the whole app by redefining these theme resources.

|Resource|Remark|
|-|-|
|SunburstPalette1Brush ... SunburstPalette8Brush|The default palette (`#0078D4`, `#107C10`, `#F7630C`, `#881798`, `#DA3B01`, `#0099BC`, `#C239B3`, `#CA5010`). In high contrast, all of them use the system highlight color.|
|SunburstTintBrush|The color that deeper levels are mixed with (`SolidBackgroundFillColorBaseBrush`). It must be a `SolidColorBrush`.|
|SunburstLabelDarkBrush|Label color on light segments (`Black`).|
|SunburstLabelLightBrush|Label color on dark segments (`White`).|
|SunburstSegmentStrokeBrush|Default of `SegmentStroke` (`Transparent`).|
|SunburstSelectionStrokeBrush|Outline of the selected segment (`TextFillColorPrimaryBrush`).|
|SunburstForeground|Foreground of the control, used for labels that are not on a segment (`TextFillColorPrimaryBrush`).|
|SunburstLevelTintStep|Default of `LevelTintStep` (`0.16`).|
|SunburstSegmentStrokeThickness|Default of `SegmentStrokeThickness` (`0`).|
|SunburstTransparentBrush|Default of `CenterBrush`.|

High contrast uses system colors, no level tint, and a stroke thickness of `1.5`.

The segments are `SunburstSegment` controls, styled by `DefaultSunburstSegmentStyle`. The hovered segment is drawn with an opacity of `0.8`, and the selected one gets a stroke of `2`.

### Template parts

If you replace the control template, keep these parts so the control keeps working.

|Name|Type|Remark|
|-|-|-|
|PART_Canvas|Canvas|The segments and labels are drawn here.|
|PART_CenterHost|ContentPresenter|Shows `CenterContent`.|
|PART_CenterHole|Ellipse|The center circle. It is clickable (to zoom out) only in the `Zoomed` state.|
|PART_PaletteHost|Panel|Its `Border` children provide the default palette through their `Background`.|
|PART_TintSource|Border|Its `Background` is the tint color.|
|PART_LabelDarkSource|Border|Its `Background` is the label color on light segments.|
|PART_LabelLightSource|Border|Its `Background` is the label color on dark segments.|
|PART_OutlineFillSource|Border|Its `Background` is the fill of outlined segments.|

The visual state group is `ZoomStates` with the states `Overview` and `Zoomed`.

## Example

```xml
<dev:SunburstChartHierarchy Width="480"
                            Height="480"
                            CenterBrush="{ThemeResource CardBackgroundFillColorDefaultBrush}"
                            CenterContent="Product mix"
                            InnerRadius="60"
                            ItemInvoked="Chart_ItemInvoked"
                            ItemsSource="{x:Bind Data}"
                            RingWeights="1,1,1.4"
                            SegmentStroke="{ThemeResource SolidBackgroundFillColorBaseBrush}"
                            SegmentStrokeThickness="1" />
```

```csharp
public ObservableCollection<SunburstNode> Data { get; } = new()
{
    new SunburstNode
    {
        Label = "Apps",
        Children =
        {
            new SunburstNode { Label = "Office", Children = { new SunburstNode { Label = "Word", Value = 8 }, new SunburstNode { Label = "Excel", Value = 12, RadialScale = 1.5 }, new SunburstNode { Label = "PPT", Value = 5 } } },
            new SunburstNode { Label = "Dev", Children = { new SunburstNode { Label = "VS", Value = 20, RadialScale = 1.8 }, new SunburstNode { Label = "Code", Value = 15 } } }
        }
    },
    new SunburstNode
    {
        Label = "Media",
        Children =
        {
            new SunburstNode { Label = "Video", Children = { new SunburstNode { Label = "4K", Value = 18 }, new SunburstNode { Label = "HD", Value = 9 } } },
            new SunburstNode { Label = "Music", Value = 11 }
        }
    },
    new SunburstNode { Label = "Docs", Value = 14 }
};

private void Chart_ItemInvoked(object? sender, SunburstNode node)
{
    SelectionText.Text = $"Selected: {node.Label}";
}

private void ZoomOut_Click(object sender, RoutedEventArgs e)
{
    Chart.ZoomOut();
}
```

### Labels

```xml
<dev:SunburstChartHierarchy ItemsSource="{x:Bind Data}"
                            LabelContent="LabelAndPercent"
                            LabelFontSize="12"
                            LabelPlacement="OutsideLeaves"
                            OuterLabelMargin="110" />
```

### Custom colors

```csharp
Chart.Palette = new List<Brush>
{
    new SolidColorBrush(Colors.SteelBlue),
    new SolidColorBrush(Colors.SeaGreen),
    new SolidColorBrush(Colors.Goldenrod)
};
Chart.LevelTintStep = 0.2;
```

A single node can have its own color. Its children inherit it.

```csharp
Data[0].Fill = new SolidColorBrush(Colors.OrangeRed);
```

### Update the data

The chart follows the nodes, so you can change them directly.

```csharp
foreach (var node in Data[0].Children)
{
    node.Value = Random.Shared.Next(3, 25);
}

Data.Add(new SunburstNode { Label = "New", Value = 10 });
```

### Zoom and selection from code

```csharp
Chart.ZoomIn(Data[0]);
Chart.SelectedItem = Data[0].Children[0];

Chart.ZoomOut();
Chart.ResetZoom();
```

### Show the hovered item

```xml
<TextBlock Text="{x:Bind Chart.HoveredItem.Label, Mode=OneWay, FallbackValue='-'}" />
```

### Outline the outer rings

```xml
<dev:SunburstChartHierarchy ItemsSource="{x:Bind Data}" OutlineFromLevel="2" />
```

![SunburstChartHierarchy](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/SunburstChartHierarchy.gif)

# Demo
you can run [demo](https://github.com/Ghost1372/DevWinUI) and see this feature.
