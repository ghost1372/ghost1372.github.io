---
title: TreemapChart
---

`TreemapChart` shows a tree of numbers as nested rectangles, where the area of each tile is its value. It can open a group by click (drill-down) with a breadcrumb bar, color the tiles by group or by a second number, select, highlight and filter tiles, and animate changes. `TreemapChartLegend` and `TreemapChartColorLegend` are the legends that go with it.

The data is a tree of `TreemapChartItem`. Set `ItemsSource`, or add items to `Items`.

## TreemapChartItem

An item with `Children` is a group, and its value is the sum of its children. An item without children is a leaf and uses `Value`. Values that are not positive, or not finite, count as `0`.

`TreemapChartItem` raises `PropertyChanged`, so the chart updates when an item changes.

| Property | Default | Description |
| --- | --- | --- |
| `Label` | `null` | Text of the tile. |
| `Value` | `0` | Size of a leaf tile. |
| `ColorValue` | `null` | The number that sets the color when `ColorMode` is `Metric`. |
| `Group` | `null` | A key that gives all leaves with the same key the same color, and links them to a legend entry. |
| `Fill` | `null` | A brush for this tile. It replaces the palette color. |
| `Icon` | `null` | An `IconSource` for your `ItemTemplate`. |
| `Tag` | `null` | Any data you want to keep with the item. |
| `Children` | empty | The child items. It is the content property, so you can nest items in XAML. |
| `HasChildren` | | Read-only. `true` when there are children. |
| `TotalValue` | | Read-only. The value of a leaf, or the sum of the children of a group. |

Constructors: `TreemapChartItem()`, `TreemapChartItem(label, value, group = null, colorValue = null)` and `TreemapChartItem(label, children)`.

## Property

### Data

| Property | Default | Description |
| --- | --- | --- |
| `ItemsSource` | `null` | The top-level items. When it is `null`, `Items` is used. Only `TreemapChartItem` elements are used. An `ObservableCollection` is followed. |
| `Items` | empty | The top-level items, when you do not use `ItemsSource`. |
| `SortMode` | `ByValue` | See [TreemapChartSortMode](#treemapchartsortmode). |
| `IsLoading` | `false` | Shows a loading state. |
| `EmptyContent` | `No data to display` | Content shown when there is nothing to draw. |
| `EmptyContentTemplate` | `null` | Template of `EmptyContent`. |
| `IsEmpty` | | Read-only. `true` when there is nothing to draw. |

### Layout

| Property | Default | Description |
| --- | --- | --- |
| `LayoutMode` | `Squarified` | See [TreemapChartLayoutMode](#treemapchartlayoutmode). |
| `TileSpacing` | `2` | Space between tiles. |
| `ItemCornerRadius` | `8` | Corner radius of the tiles. |
| `MaxVisibleDepth` | `2` | How many levels are shown at the same time. |
| `ShowGroupHeaders` | `true` | Shows a header with the name on each group. |
| `GroupHeaderHeight` | `28` | Height of the group headers. |
| `GroupPadding` | `4` | Space inside a group. |

### Drill-down

| Property | Default | Description |
| --- | --- | --- |
| `IsDrillDownEnabled` | `true` | Clicking a group opens it. Hold <kbd>Ctrl</kbd> to select it instead. |
| `ShowBreadcrumb` | `true` | Shows the path of the opened groups above the chart. |
| `RootLabel` | `Root` | Name of the first item in the breadcrumb bar. |
| `CurrentRoot` | `null` | Read-only. The opened group. `null` is the top. |

### Text

| Property | Default | Description |
| --- | --- | --- |
| `ShowValues` | `true` | Shows the value on the tiles. |
| `ValueFormat` | `N0` | Format of the values. |
| `ShowPercent` | `false` | Shows the share of the whole. |
| `PercentFormat` | `P1` | Format of the share. |
| `ShowColorValues` | `true` | Shows `ColorValue` on the tiles when `ColorMode` is `Metric`. |
| `ColorValueFormat` | `+0.##;-0.##;0` | Format of `ColorValue`. |
| `ItemTemplate` | `null` | A `DataTemplate` for the content of a tile. Its data is the `TreemapChartItem`. |
| `ToolTipTemplate` | `null` | A `DataTemplate` for the tooltip. Its data is a [TreemapChartToolTipInfo](#treemapcharttooltipinfo). |

### Color

| Property | Default | Description |
| --- | --- | --- |
| `ColorMode` | `Palette` | See [TreemapChartColorMode](#treemapchartcolormode). |
| `PaletteMode` | `Default` | See [TreemapChartPaletteMode](#treemapchartpalettemode). |
| `Palette` | `null` | A `TreemapChartPalette` or a list of brushes. It is used when `PaletteMode` is `Custom`. |
| `ColorScale` | `Diverging` | See [TreemapChartColorScale](#treemapchartcolorscale). Used when `ColorMode` is `Metric`. |
| `ColorMinimum` | `NaN` | Lowest `ColorValue` of the scale. `NaN` uses the data. |
| `ColorMaximum` | `NaN` | Highest `ColorValue` of the scale. `NaN` uses the data. |
| `ColorMidpoint` | `0` | The value in the middle of a diverging scale. |
| `EffectiveColorMinimum` | | Read-only. The lowest value that is used. |
| `EffectiveColorMaximum` | | Read-only. The highest value that is used. |

### Selection and highlight

| Property | Default | Description |
| --- | --- | --- |
| `SelectionMode` | `Single` | See [TreemapChartSelectionMode](#treemapchartselectionmode). |
| `SelectedItem` | `null` | The selected item. |
| `SelectedItems` | empty | The selected items. |
| `HighlightPredicate` | `null` | A `Predicate<TreemapChartItem>`. Tiles for which it returns `false` are dimmed. `null` clears it. |
| `HighlightedGroup` | `null` | Dims the tiles that are not in this group. It is a group key, or an item. |
| `HighlightedMetricStep` | `0` | Dims the tiles that are not in this step of the color scale. `0` is none. The color legend sets it. |
| `HiddenGroups` | empty | The group keys that are hidden. |
| `ItemContextFlyout` | `null` | A flyout shown when the user right-clicks a tile. |
| `LegendEntries` | | Read-only. The entries of the legend: `Key`, `Label`, `Fill`, `Value`, `IsVisible` and `PaletteIndex`. |

### Animation

| Property | Default | Description |
| --- | --- | --- |
| `LayoutAnimationDuration` | 350 ms | Time that tiles take to move to a new layout. |
| `IsEntranceAnimationEnabled` | `true` | Tiles appear one after another. |
| `EntranceStagger` | 20 ms | Delay between the tiles of the entrance animation. |

## Using the chart

- Click a group to open it, and use the breadcrumb bar or <kbd>Backspace</kbd> to go back.
- Click a leaf, or <kbd>Ctrl</kbd>+click a group, to select it.
- The arrow keys move the focus between tiles, and <kbd>Enter</kbd> or <kbd>Space</kbd> clicks the focused tile.
- A tooltip shows the value, the share of the whole and the share of the group.

## Methods

|Name|Remark|
|-|-|
|DrillInto(item)|Opens a group. Returns `false` when the item has no children or is not in the chart.|
|DrillUp()|Goes up one level. Returns `false` at the top.|
|DrillToRoot()|Goes to the top.|
|IsGroupVisible(key)|`true` when the group is not in `HiddenGroups`.|
|SetGroupVisibility(key, isVisible)|Hides or shows a group.|
|ShowAllGroups()|Shows all hidden groups.|

## Events

| Event | Event data | When it is raised |
| --- | --- | --- |
| `ItemClick` | `TreemapChartItemClickEventArgs` (`Item`) | A tile was clicked. For a group with drill-down, it is raised before the group opens. |
| `ItemDoubleTapped` | `TreemapChartItemClickEventArgs` (`Item`) | A tile was double-clicked. |
| `SelectionChanged` | `TreemapChartSelectionChangedEventArgs` (`AddedItems`, `RemovedItems`) | The selection changed. |
| `Navigated` | `TreemapChartNavigatedEventArgs` (`Root`) | A group was opened, or the chart went up. `Root` is `null` at the top. |
| `ItemContextRequested` | `TreemapChartItemContextRequestedEventArgs` (`Item`, `Position`, `Flyout`, `Handled`) | The user right-clicked a tile. Change `Flyout`, or set `Handled` to show nothing. |
| `LegendEntriesChanged` | `EventArgs` | `LegendEntries` changed. |

## Enums

### TreemapChartLayoutMode

|Name|Remark|
|-|-|
|Squarified|Makes tiles as square as possible. This is the default.|
|SliceAndDice|Splits one direction after the other.|
|Strip|Lays out tiles in strips.|
|Binary|Splits the items in two halves again and again.|

### TreemapChartSortMode

|Name|Remark|
|-|-|
|ByValue|Largest first. This is the default.|
|ByLabel|By the name.|
|None|The order of the items.|

### TreemapChartColorMode

|Name|Remark|
|-|-|
|Palette|Each group has a color from the palette. This is the default.|
|Metric|The color comes from `ColorValue`, on the scale of `ColorScale`.|

### TreemapChartColorScale

|Name|Remark|
|-|-|
|Diverging|Two colors that meet at `ColorMidpoint`, for values above and below it. This is the default.|
|Sequential|One color that goes from the lowest to the highest value.|

### TreemapChartPaletteMode

|Name|Remark|
|-|-|
|Default|The built-in palette. This is the default.|
|Accent|Shades of the system accent color.|
|Custom|The brushes in `Palette`.|

### TreemapChartSelectionMode

|Name|Remark|
|-|-|
|None|Tiles cannot be selected.|
|Single|One tile at a time. This is the default.|
|Multiple|Many tiles.|

## TreemapChartToolTipInfo

The data of `ToolTipTemplate`.

| Property | Description |
| --- | --- |
| `Item` | The `TreemapChartItem`. |
| `Label` | Name of the tile. |
| `Value` / `ValueText` | The value, and the value as text. |
| `Percent` / `PercentText` | Share of the whole. `NaN` when it is not known. |
| `GroupLabel` | Name of the group of the tile. |
| `GroupPercent` / `GroupPercentText` | Share of the group. |
| `ColorValue` / `ColorValueText` | The color value, and the value as text. |
| `IsGroup` | `true` for a group tile. |

## TreemapChartLegend

A list of the groups with their colors. Hovering an entry highlights the group, and clicking it hides or shows the group.

| Property | Default | Description |
| --- | --- | --- |
| `Chart` | `null` | The `TreemapChart` that it follows. |
| `Header` | `null` | Title of the legend. |
| `Orientation` | `Vertical` | Direction of the entries. |
| `IsHighlightEnabled` | `true` | Hovering an entry highlights its group. |
| `IsToggleEnabled` | `true` | Clicking an entry hides or shows its group. |
| `ShowValues` | `false` | Shows the total of each group. |

## TreemapChartColorLegend

A color bar for `ColorMode="Metric"`. Hovering a step highlights its tiles. When `Chart` is set, the limits and the scale come from the chart.

| Property | Default | Description |
| --- | --- | --- |
| `Chart` | `null` | The `TreemapChart` that it follows. |
| `Header` | `null` | Title of the legend. |
| `ColorScale` | `Diverging` | The scale to show. It follows `Chart`. |
| `Minimum` / `Maximum` | `0` | The limits to show. They follow `Chart`. |
| `ValueFormat` | `+0.##;-0.##;0` | Format of the limits. |
| `Orientation` | `Vertical` | Direction of the bar. |
| `IsHighlightEnabled` | `true` | Hovering a step highlights its tiles. |
| `MinimumText` / `MaximumText` | | Read-only. The limits as text. |

## Customization

The styles are `DefaultTreemapChartStyle`, `DefaultTreemapChartTileStyle`, `DefaultTreemapChartLegendStyle`, `DefaultTreemapChartLegendItemStyle`, `DefaultTreemapChartColorLegendStyle` and `DefaultTreemapChartToolTipContentStyle`. These theme resources can be overridden:

- Chart: `TreemapChartBackground`, `TreemapChartBorderBrush` and `TreemapChartPlaceholderForeground`.
- Tile colors: `TreemapTilePalette1Brush` to `TreemapTilePalette8Brush` (default palette) and `TreemapTileAccentPalette1Brush` to `TreemapTileAccentPalette6Brush` (accent palette).
- Metric colors: `TreemapMetricDiverging1Brush` to `TreemapMetricDiverging7Brush` and `TreemapMetricSequential1Brush` to `TreemapMetricSequential7Brush`.
- Tile states: `TreemapTileForeground`, `TreemapTileForegroundPointerOver`, `TreemapTileForegroundPressed`, `TreemapTileForegroundDisabled`, `TreemapTileOverlayPointerOver`, `TreemapTileOverlayPressed`, `TreemapTileSelectedBorderBrush`, `TreemapTileFocusBorderBrush`, `TreemapTileGlossBrush` and `TreemapTileStrokeBrush`.
- Groups: `TreemapTileGroupScrimBrush`, `TreemapTileGroupHeaderBrush` and `TreemapTileGroupOutlineBrush`.
- Legend: `TreemapLegendItemBackground`, `TreemapLegendItemBackgroundPointerOver`, `TreemapLegendItemBackgroundPressed`, `TreemapLegendItemForeground`, `TreemapLegendItemForegroundPointerOver` and `TreemapLegendItemForegroundUnchecked`.

## Example

```xml
<Grid ColumnSpacing="16">
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="*" />
        <ColumnDefinition Width="200" />
    </Grid.ColumnDefinitions>

    <dev:TreemapChart x:Name="Chart"
                      Height="420"
                      ItemsSource="{x:Bind Items}"
                      MaxVisibleDepth="2"
                      ShowValues="True" />

    <!-- Group colors -->
    <dev:TreemapChartLegend Grid.Column="1"
                            VerticalAlignment="Top"
                            Chart="{x:Bind Chart}"
                            Header="Sectors"
                            ShowValues="True" />
</Grid>
```

```csharp
// A group is an item with children. A leaf has a Value and, optionally,
// a Group key and a ColorValue that is used when ColorMode is Metric.
public ObservableCollection<TreemapChartItem> Items { get; } =
[
    new TreemapChartItem("Technology",
    [
        new TreemapChartItem("Software",
        [
            new TreemapChartItem("Cloud", 210, colorValue: 3.1),
            new TreemapChartItem("Enterprise", 140, colorValue: 1.2),
            new TreemapChartItem("Gaming", 70, colorValue: -0.8),
        ]),
        new TreemapChartItem("Hardware", 260, colorValue: 0.9),
        new TreemapChartItem("Semiconductors", 180, colorValue: 4.2),
    ]),
    new TreemapChartItem("Energy",
    [
        new TreemapChartItem("Oil & Gas", 200, colorValue: -3.4),
        new TreemapChartItem("Renewables", 120, colorValue: 2.7),
    ]),

    // Leaves without a parent can share a group key
    new TreemapChartItem("Airlines", 40, "Transport", -1.8),
    new TreemapChartItem("Shipping", 55, "Transport", 0.6),
];

// Items raise PropertyChanged, so the chart updates when a value changes
private void Randomize(TreemapChartItem item)
{
    if (item.HasChildren)
    {
        foreach (var child in item.Children)
        {
            Randomize(child);
        }

        return;
    }

    item.Value = Math.Max(10, item.Value * (0.7 + Random.Shared.NextDouble() * 0.6));
    item.ColorValue = Math.Round((Random.Shared.NextDouble() - 0.5) * 8, 1);
}
```

### Color by a number

Set `ColorMode="Metric"` and give each leaf a `ColorValue`, for example the change in percent. `TreemapChartColorLegend` shows the scale.

```xml
<!-- The scale is centered on zero -->
<dev:TreemapChart x:Name="DivergingChart"
                  Height="360"
                  ColorMode="Metric"
                  ColorScale="Diverging"
                  ItemsSource="{x:Bind Items}" />

<dev:TreemapChartColorLegend Chart="{x:Bind DivergingChart}"
                             Header="Change %" />

<!-- The scale goes from the lowest to the highest ColorValue -->
<dev:TreemapChart Height="360"
                  ColorMode="Metric"
                  ColorScale="Sequential"
                  ItemsSource="{x:Bind Items}" />
```

### Palette

```xml
<!-- Shades of the system accent color -->
<dev:TreemapChart Height="360"
                  ItemsSource="{x:Bind Items}"
                  PaletteMode="Accent" />
```

For your own colors, make a `TreemapChartPalette` for each theme, and set `PaletteMode="Custom"`.

```xml
<Page.Resources>
    <ResourceDictionary>
        <ResourceDictionary.ThemeDictionaries>
            <ResourceDictionary x:Key="Default">
                <dev:TreemapChartPalette x:Key="SamplePalette">
                    <SolidColorBrush Color="#3E6A97" />
                    <SolidColorBrush Color="#C46A1A" />
                    <SolidColorBrush Color="#B9474A" />
                    <SolidColorBrush Color="#3F8782" />
                    <SolidColorBrush Color="#4A8A41" />
                </dev:TreemapChartPalette>
            </ResourceDictionary>

            <ResourceDictionary x:Key="Light">
                <dev:TreemapChartPalette x:Key="SamplePalette">
                    <SolidColorBrush Color="#4E79A7" />
                    <SolidColorBrush Color="#D9771A" />
                    <SolidColorBrush Color="#C9474A" />
                    <SolidColorBrush Color="#4F9893" />
                    <SolidColorBrush Color="#59A14F" />
                </dev:TreemapChartPalette>
            </ResourceDictionary>

            <!-- High contrast needs a single system color -->
            <ResourceDictionary x:Key="HighContrast">
                <dev:TreemapChartPalette x:Key="SamplePalette">
                    <SolidColorBrush Color="{ThemeResource SystemColorButtonFaceColor}" />
                </dev:TreemapChartPalette>
            </ResourceDictionary>
        </ResourceDictionary.ThemeDictionaries>
    </ResourceDictionary>
</Page.Resources>

<dev:TreemapChart Height="360"
                  ItemsSource="{x:Bind Items}"
                  Palette="{ThemeResource SamplePalette}"
                  PaletteMode="Custom" />
```

### Selection, highlight and context menu

```xml
<dev:TreemapChart x:Name="Chart"
                  Height="380"
                  IsDrillDownEnabled="True"
                  ItemClick="Chart_ItemClick"
                  ItemDoubleTapped="Chart_ItemDoubleTapped"
                  ItemsSource="{x:Bind Items}"
                  SelectionChanged="Chart_SelectionChanged"
                  SelectionMode="Single"
                  ShowBreadcrumb="True">
    <dev:TreemapChart.ItemContextFlyout>
        <MenuFlyout>
            <MenuFlyoutItem Click="OpenMenuItem_Click" Text="Open" />
            <MenuFlyoutItem Click="HighlightMenuItem_Click" Text="Highlight this group" />
            <MenuFlyoutItem Click="ClearHighlightMenuItem_Click" Text="Clear highlight" />
        </MenuFlyout>
    </dev:TreemapChart.ItemContextFlyout>
</dev:TreemapChart>

<dev:TreemapChartLegend Chart="{x:Bind Chart}" Header="Sectors" ShowValues="True" />
<TextBlock x:Name="SelectionText" Text="Nothing selected" />
```

```csharp
private void Chart_ItemClick(object? sender, TreemapChartItemClickEventArgs e)
{
    // With drill-down on, clicking a group opens it
    if (e.Item is TreemapChartItem clicked && Chart.IsDrillDownEnabled && clicked.HasChildren)
    {
        SelectionText.Text = $"Opened: {clicked.Label} ({clicked.TotalValue:N0})";
    }
}

private void Chart_ItemDoubleTapped(object? sender, TreemapChartItemClickEventArgs e)
{
    SelectionText.Text = $"Double-tapped: {e.Item?.Label}";
}

private void Chart_SelectionChanged(object? sender, TreemapChartSelectionChangedEventArgs e)
{
    SelectionText.Text = Chart.SelectedItems.Count switch
    {
        0 => "Nothing selected",
        1 => $"Selected: {Chart.SelectedItems[0].Label} ({Chart.SelectedItems[0].TotalValue:N0})",
        _ => $"Selected {Chart.SelectedItems.Count} items"
    };
}

// Tiles that do not match the predicate are dimmed. null clears it
private void Highlight_TextChanged(object sender, TextChangedEventArgs e)
{
    var text = ((TextBox)sender).Text;

    Chart.HighlightPredicate = string.IsNullOrWhiteSpace(text)
        ? null
        : item => item.Label?.Contains(text, StringComparison.CurrentCultureIgnoreCase) == true;
}

private void OpenMenuItem_Click(object sender, RoutedEventArgs e)
{
    if (Chart.SelectedItem is TreemapChartItem item)
    {
        Chart.DrillInto(item);
    }
}

private void HighlightMenuItem_Click(object sender, RoutedEventArgs e)
{
    Chart.HighlightedGroup = Chart.SelectedItem;
}

private void ClearHighlightMenuItem_Click(object sender, RoutedEventArgs e)
{
    Chart.HighlightedGroup = null;
}

private void ShowAllGroups_Click(object sender, RoutedEventArgs e)
{
    Chart.ShowAllGroups();
}
```

### Icons in tiles

`Icon` is an `IconSource`, and an `ItemTemplate` decides where it is shown.

```xml
<Page.Resources>
    <DataTemplate x:Key="IconTileTemplate" x:DataType="dev:TreemapChartItem">
        <Grid RowSpacing="6">
            <Grid.RowDefinitions>
                <RowDefinition Height="Auto" />
                <RowDefinition Height="Auto" />
            </Grid.RowDefinitions>
            <IconSourceElement Width="20"
                               Height="20"
                               HorizontalAlignment="Left"
                               IconSource="{x:Bind Icon, Mode=OneWay}" />
            <TextBlock Grid.Row="1"
                       FontWeight="SemiBold"
                       MaxLines="2"
                       Text="{x:Bind Label, Mode=OneWay}"
                       TextTrimming="CharacterEllipsis"
                       TextWrapping="Wrap" />
        </Grid>
    </DataTemplate>
</Page.Resources>

<dev:TreemapChart Height="360"
                  ItemTemplate="{StaticResource IconTileTemplate}"
                  ItemsSource="{x:Bind Items}" />
```

```csharp
// Give the group and every child the same icon
private static void ApplyIcon(TreemapChartItem item, string glyph)
{
    item.Icon = new FontIconSource { Glyph = glyph };

    foreach (var child in item.Children)
    {
        ApplyIcon(child, glyph);
    }
}
```

![TreemapChart](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/TreemapChart.gif)
![TreemapChart](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/TreemapChart2.gif)

# Demo
you can run [demo](https://github.com/Ghost1372/DevWinUI) and see this feature.
