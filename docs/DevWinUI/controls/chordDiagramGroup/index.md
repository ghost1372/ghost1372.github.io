---
title: ChordDiagramGroup
---

`ChordDiagramGroup` renders a chord diagram: groups are drawn as arcs around a circle, and the relationships between them are drawn as ribbons (or thin lines) across the middle. The size of each arc comes from the links that touch it. On top of that it can show an outer bar chart, heat-map rings, tick marks, labels, tooltips, selection, hover highlighting, rotation and PNG export.

## Data model

The diagram is driven by two collections, `Groups` and `Links`. If either collection implements `INotifyCollectionChanged` (for example `ObservableCollection<T>`), the diagram rebuilds automatically when items are added or removed.

### ChordGroup

|Property|Type|Remark|
|-|-|-|
|Id|string|Required and must be unique. Links refer to groups by this value. Groups with an empty or duplicate `Id` are ignored.|
|Label|string|Text shown on the diagram and in tooltips. Falls back to `Id` when empty.|
|Category|string|Optional. Used by `SortMode`, `ColorByCategory`, `HighlightedCategory` and `CategoryGap`. Groups with the same category are treated as belonging together.|
|Fill|`Brush?`|Optional. Overrides the color for this group's arc.|
|GapAfter|`double?`|Optional. Gap in degrees between this group and the next one. When set, it replaces the gap that `GroupPadding` and `CategoryGap` would produce.|
|BarValue|`double?`|Optional. Value drawn as a bar outside the arc when `ShowBars` is `true`. Non-positive values draw no bar.|
|RingValues|`IList<double?>?`|Optional. One value per ring. A `null` entry draws an empty cell. At most 8 rings are drawn.|

### ChordLink

|Property|Type|Remark|
|-|-|-|
|Source|string|`Id` of the source group.|
|Target|string|`Id` of the target group.|
|Value|double|Width of the ribbon where it meets the source arc. Must be greater than `0`.|
|TargetValue|`double?`|Optional. Width of the ribbon where it meets the target arc. Use it for asymmetric flows. When not set (or not greater than `0`), `Value` is used on both ends.|
|Fill|`Brush?`|Optional. Overrides the color of this link.|

> [!NOTE]
> A link is skipped when `Source` or `Target` does not match a group, when `Source` equals `Target`, or when `Value` is not a finite number greater than `0`.

> [!NOTE]
> The angular size of a group's arc is the sum of its link values (`Value` for links it starts, `TargetValue` for links that end at it). Every group is given at least 1% of the circle so it stays visible, and a group with no links still gets a small arc.

## Layout

| Property | Default | Description |
| --- | --- | --- |
| `ArcThickness` | `16` | Thickness of the group arcs in pixels. Limited to between `4` and 40% of the diagram radius. |
| `GroupPadding` | `3` | Gap in degrees between neighboring groups. |
| `CategoryGap` | `8` | Extra gap in degrees added where neighboring groups have different categories. |
| `StartAngle` | `-90` | Angle in degrees where the first group starts. `-90` is the top of the circle. |
| `SortMode` | `None` | How groups are ordered around the circle. See [ChordSortMode](#chordsortmode). |

> [!NOTE]
> The sum of all gaps is capped at 180 degrees. If the gaps add up to more, they are scaled down proportionally.

## Links

| Property | Default | Description |
| --- | --- | --- |
| `LinkStyle` | `Ribbon` | Draw links as filled ribbons or as thin lines. See [ChordLinkStyle](#chordlinkstyle). |
| `RibbonColorMode` | `Gradient` | How ribbons are colored. See [ChordRibbonColorMode](#chordribboncolormode). |
| `RibbonOpacity` | `0.6` | Opacity of ribbons when nothing is highlighted. |
| `RibbonGap` | `2` | Space in pixels between the inner edge of the arcs and the ends of the ribbons. |
| `LinkCurvature` | `1` | How strongly links bend toward the center, from `0` (straight) to `1`. Values are clamped to this range. |
| `LinkLineThickness` | `1.5` | Line thickness in pixels when `LinkStyle` is `Line`. |

## Colors

| Property | Default | Description |
| --- | --- | --- |
| `ColorByCategory` | `false` | When `true`, groups with the same category share a palette color instead of each getting its own. |
| `HighlightedCategory` | `null` | Highlights every group in this category (case-insensitive) and dims the rest. Only applies while nothing is hovered, focused or selected. |
| `PaletteBrush1` ... `PaletteBrush8` | theme | The palette used for group colors. Group *n* uses brush *n*, and the palette repeats after 8 groups (or 8 categories with `ColorByCategory`). A group's own `Fill` always wins. |

## Labels

| Property | Default | Description |
| --- | --- | --- |
| `ShowLabels` | `true` | Shows a label for each group. |
| `LabelOrientation` | `Horizontal` | How labels are rotated. See [ChordLabelOrientation](#chordlabelorientation). |

## Ticks

Tick marks run along the outside of each arc and are numbered in link-value units, which makes the arc sizes readable as a scale.

| Property | Default | Description |
| --- | --- | --- |
| `ShowTicks` | `false` | Shows tick marks and tick labels. |
| `TickInterval` | `0` | Distance between major ticks in link-value units. `0` chooses a readable interval automatically. |
| `MinorTickCount` | `4` | Number of minor ticks between major ticks, from `0` to `9`. |

> [!NOTE]
> If the interval would produce more than 2000 ticks, ticks are not drawn.

## Bars

When groups have a `BarValue`, a bar chart is drawn outside the arcs.

| Property | Default | Description |
| --- | --- | --- |
| `ShowBars` | `true` | Shows the bars. Nothing is drawn when no group has a positive `BarValue`. |
| `BarMaxHeight` | `40` | Height in pixels of the tallest bar. |
| `BarMaximum` | `0` | The `BarValue` that fills the full `BarMaxHeight`. `0` uses the largest `BarValue` found. |

## Rings

When groups have `RingValues`, concentric heat-map rings are drawn around the arcs. Ring `k` shows the *k*-th value of every group, which is useful for showing several measures per group at once.

| Property | Default | Description |
| --- | --- | --- |
| `ShowRings` | `true` | Shows the rings. |
| `RingThickness` | `10` | Thickness of each ring in pixels. |
| `RingGap` | `2` | Space in pixels between rings. |
| `RingMinimum` | `0` | Value mapped to `RingLowBrush`. |
| `RingMaximum` | `0` | Value mapped to `RingHighBrush`. |
| `RingLowBrush` | theme | Color for the minimum value. |
| `RingMidBrush` | theme | Color for the midpoint between minimum and maximum. |
| `RingHighBrush` | theme | Color for the maximum value. |
| `RingEmptyBrush` | theme | Color for a `null` ring value. |

> [!NOTE]
> When `RingMaximum` is not greater than `RingMinimum`, the scale is chosen automatically and is symmetric around zero, from minus to plus the largest absolute ring value. Set both properties to use a fixed scale.

> [!NOTE]
> Ring colors are blended from solid colors. Use `SolidColorBrush` for `RingLowBrush`, `RingMidBrush` and `RingHighBrush`. For other brush types only the first gradient stop is used, or no color at all.

## Interaction

| Property | Default | Description |
| --- | --- | --- |
| `SelectionMode` | `Single` | Whether groups and links can be selected. See [ChordSelectionMode](#chordselectionmode). |
| `SelectedGroup` | `null` | The selected group (the first one when several are selected). Setting it selects that group. |
| `SelectedLink` | `null` | The selected link (the first one when several are selected). Setting it selects that link. |
| `ShowToolTips` | `true` | Shows a tooltip with the name and value when hovering a group, link, bar or ring cell. |
| `ValueFormat` | `0.##` | .NET numeric format string used for values in tooltips and tick labels. |

Hovering a group or link highlights it and dims everything it is not connected to. Tapping a group or link toggles its selection and raises `GroupInvoked` or `LinkInvoked`.

The diagram is focusable. Use `Left` / `Up` and `Right` / `Down` to move between groups, `Home` and `End` to jump to the first or last group, `Enter` or `Space` to select the focused group, and `Escape` to clear the selection.

> [!NOTE]
> With `Single`, selecting a group or a link replaces the previous selection, so only one item in total is selected. With `Multiple`, any number of groups and links can be selected, and tapping a selected item deselects it.

## Events

| Event | Event data | When it is raised |
| --- | --- | --- |
| `GroupInvoked` | `ChordGroup` | A group arc is tapped, or the focused group is activated with `Enter` / `Space`. |
| `LinkInvoked` | `ChordLink` | A link is tapped. |
| `GroupHovered` | `ChordGroup?` | The pointer enters a group arc, or leaves it (the value is `null`). |
| `LinkHovered` | `ChordLink?` | The pointer enters a link, or leaves it (the value is `null`). |
| `SelectionChanged` | `ChordSelectionChangedEventArgs` | The selection changes, from the user or from code. |

### ChordSelectionChangedEventArgs

|Property|Remark|
|-|-|
|SelectedGroups|All groups that are selected now.|
|SelectedLinks|All links that are selected now.|
|AddedGroups|Groups that became selected by this change.|
|RemovedGroups|Groups that were deselected by this change.|
|AddedLinks|Links that became selected by this change.|
|RemovedLinks|Links that were deselected by this change.|

## Methods

|Name|Remark|
|-|-|
|SelectGroup(string id)|Selects a group. Returns `false` if the id is unknown or `SelectionMode` is `None`. With `Single`, it replaces the current selection.|
|DeselectGroup(string id)|Deselects a group. Returns `false` if it was not selected.|
|SelectLink(ChordLink link)|Selects a link that is part of `Links`. Returns `false` if the link is unknown or `SelectionMode` is `None`.|
|DeselectLink(ChordLink link)|Deselects a link. Returns `false` if it was not selected.|
|SelectAll()|Selects every group. Only works when `SelectionMode` is `Multiple`.|
|ClearSelection()|Clears the selection.|
|IsGroupSelected(string id)|Returns whether a group is selected.|
|IsLinkSelected(ChordLink link)|Returns whether a link is selected.|
|SelectedGroups / SelectedLinks|Properties that return the current selection as read-only lists.|
|Rotate(double degrees)|Rotates the diagram by adding the given degrees to `StartAngle`.|
|ResetRotation()|Sets `StartAngle` back to `-90`.|
|GetGroupTotal(string id)|Returns the total value of a group (the sum of its link values), or `0` if the id is unknown.|
|GetGroupBrush(string id)|Returns the brush a group is drawn with, or `null` if the id is unknown.|
|GetLinks(string id)|Returns the links that start or end at a group.|
|Refresh()|Rebuilds the diagram. Call it after changing a `ChordGroup` or `ChordLink` object in place, because those classes do not notify the control.|
|ExportToPngAsync(IRandomAccessStream stream)|Renders the diagram to a PNG and writes it to the stream. Throws `InvalidOperationException` if the diagram has not been rendered yet.|

> [!WARNING]
> `ChordGroup` and `ChordLink` do not raise change notifications. After editing the properties of an existing group or link, call `Refresh()`. Adding or removing items is detected automatically when the collection is observable.

## Enums

### ChordSortMode

|Name|Remark|
|-|-|
|None|Keeps the order of `Groups`.|
|ValueDescending|Largest group total first.|
|ValueAscending|Smallest group total first.|
|LabelAscending|Alphabetical by label (or `Id` when there is no label).|
|Category|Groups with the same category are placed together, in order of first appearance.|

### ChordLinkStyle

|Name|Remark|
|-|-|
|Ribbon|Links are drawn as filled ribbons whose widths reflect `Value` and `TargetValue`.|
|Line|Links are drawn as thin curves between the middle of each end.|

### ChordRibbonColorMode

|Name|Remark|
|-|-|
|Gradient|Blends from the source group's color to the target group's color.|
|Source|Uses the source group's color.|
|Target|Uses the target group's color.|

### ChordLabelOrientation

|Name|Remark|
|-|-|
|Horizontal|Labels stay upright and are placed beside their arc.|
|Radial|Labels run along the radius, pointing away from the center.|
|Tangential|Labels follow the circle, running along the arc.|

### ChordSelectionMode

|Name|Remark|
|-|-|
|None|Selection is disabled.|
|Single|At most one group or link is selected.|
|Multiple|Any number of groups and links can be selected.|

## Customization

The default colors come from these theme resources. Redefine them to restyle every `ChordDiagramGroup` in your app.

|Resource|Remark|
|-|-|
|ChordDiagramPalette1Brush ... ChordDiagramPalette8Brush|The 8 palette colors used for groups.|
|ChordDiagramRingLowBrush|Ring color for the minimum value.|
|ChordDiagramRingMidBrush|Ring color for the midpoint.|
|ChordDiagramRingHighBrush|Ring color for the maximum value.|
|ChordDiagramRingEmptyBrush|Ring color for missing (`null`) values.|
|ChordDiagramDisabledOpacity|Opacity used when the control is disabled.|

Label and tick text use the control's `Foreground`, `FontSize` (`12` by default) and `FontFamily`. The control has a minimum size of 280 by 280.

## Example

```xml
<dev:ChordDiagramGroup x:Name="Chord"
                       Height="560"
                       MaxWidth="760"
                       SelectionMode="Single"
                       ShowTicks="True"
                       ColorByCategory="True"
                       SortMode="Category"
                       GroupHovered="Chord_GroupHovered"
                       LinkHovered="Chord_LinkHovered"
                       SelectionChanged="Chord_SelectionChanged" />
```

```csharp
public MainPage()
{
    InitializeComponent();

    Chord.Groups = new List<ChordGroup>
    {
        new() { Id = "design", Label = "Design", Category = "Product", BarValue = 42, RingValues = new double?[] { 1.2, 0.6, -0.4 } },
        new() { Id = "eng", Label = "Engineering", Category = "Product", BarValue = 88, RingValues = new double?[] { 0.8, -0.9, 1.4 } },
        new() { Id = "mkt", Label = "Marketing", Category = "Business", BarValue = 35, RingValues = new double?[] { -1.1, 0.2, 0.5 } },
        new() { Id = "sales", Label = "Sales", Category = "Business", BarValue = 64, RingValues = new double?[] { 0.3, 1.0, -1.3 } },
        new() { Id = "support", Label = "Support", Category = "Operations", BarValue = 51, RingValues = new double?[] { -0.6, -0.2, 0.9 } },
        new() { Id = "legal", Label = "Legal", Category = "Operations", BarValue = 18, RingValues = new double?[] { null, -1.5, 0.0 } }
    };

    Chord.Links = new List<ChordLink>
    {
        // Value is the width at the source end, TargetValue the width at the target end.
        new() { Source = "design", Target = "eng", Value = 30, TargetValue = 20 },
        new() { Source = "design", Target = "mkt", Value = 18 },
        new() { Source = "eng", Target = "support", Value = 24 },
        new() { Source = "eng", Target = "sales", Value = 10 },
        new() { Source = "mkt", Target = "sales", Value = 28 },
        new() { Source = "sales", Target = "support", Value = 16 },
        new() { Source = "sales", Target = "legal", Value = 12 },
        new() { Source = "support", Target = "legal", Value = 6 },
        new() { Source = "mkt", Target = "legal", Value = 8 }
    };
}

private void Chord_GroupHovered(object? sender, ChordGroup? group)
{
    HoverText.Text = group == null ? string.Empty : $"{group.Label}: {Chord.GetGroupTotal(group.Id):0.##}";
}

private void Chord_LinkHovered(object? sender, ChordLink? link)
{
    HoverText.Text = link == null ? string.Empty : $"{link.Source} ↔ {link.Target}: {link.Value:0.##}";
}

private void Chord_SelectionChanged(object? sender, ChordSelectionChangedEventArgs e)
{
    SelectionText.Text = string.Join(", ", e.SelectedGroups.Select(g => g.Label));
}
```

### Selection and rotation from code

```csharp
Chord.SelectionMode = ChordSelectionMode.Multiple;

Chord.SelectGroup("eng");
Chord.SelectGroup("sales");
Chord.SelectAll();
Chord.ClearSelection();

Chord.Rotate(15);       // turn clockwise by 15 degrees
Chord.ResetRotation();  // back to the top
```

### Export to PNG

```csharp
using var stream = new InMemoryRandomAccessStream();
await Chord.ExportToPngAsync(stream);

// For example, copy the stream to a file you picked.
using var input = stream.GetInputStreamAt(0).AsStreamForRead();
using var output = File.Create(path);
await input.CopyToAsync(output);
```

![ChordDiagramGroup](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/ChordDiagramGroup.gif)

# Demo
you can run [demo](https://github.com/Ghost1372/DevWinUI) and see this feature.
