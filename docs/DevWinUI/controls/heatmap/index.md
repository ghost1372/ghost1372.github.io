---
title: Heatmap
---

`Heatmap` shows a table of numbers as a grid of colored cells, where the color of a cell tells how large its value is. It can also draw a calendar heatmap (one cell per day, one column per week, like the contribution graph of a code hosting site). It has row and column headers, a color legend, selection with the mouse and the keyboard, templated cell content, "no data" cells, and CSV and PNG export. The grid is virtualized, so very large tables stay fast.

## Property

The following are dependency properties and can be set in XAML or through bindings. Defaults are shown where useful.

### Data

| Property | Default | Description |
| --- | --- | --- |
| `ItemsSource` | `null` | The values. See [Data](#data-1) for the supported shapes. |
| `RowHeaders` | `null` | The labels of the rows, as any `IEnumerable`. Each item is converted with `ToString()`. |
| `ColumnHeaders` | `null` | The labels of the columns, in the same way. |
| `RowAxisTitle` | `""` | A title for the row axis. |
| `ColumnAxisTitle` | `""` | A title for the column axis. |
| `HeaderForeground` | `TextFillColorSecondaryBrush` | The color of the headers, the axis titles and the legend text. |
| `ColumnHeaderRotation` | `0` | Rotates the column headers, in degrees from `-90` to `90`. Use it when the headers are wider than the cells. |

### Cells

| Property | Default | Description |
| --- | --- | --- |
| `CellWidth` | `36` | Width of a cell. |
| `CellHeight` | `36` | Height of a cell. |
| `CellSpacing` | `2` | Space between cells. |
| `CellCornerRadius` | `4` | Corner radius of a cell. |
| `CellFontSize` | `11` | Font size of the value text in a cell. |
| `CellTemplate` | `null` | A `DataTemplate` for the content of a cell. Its data is a [HeatmapCellInfo](#heatmapcellinfo). When it is `null`, the formatted value is shown. |
| `ShowValues` | `true` | Shows the value in each cell. |
| `ValueFormat` | `0.##` | A .NET numeric format string, for example `0`, `N1` or `P0`. It is used for cells, the legend, tooltips and the automation names. |
| `ValueFormatter` | `null` | A `Func<double, string>` that formats a value. When it is set, it is used instead of `ValueFormat`. |
| `ColorTransitionDuration` | `0` | When it is above zero, a cell fades to its new color over this time when the data or the color settings change. |

### Value range

| Property | Default | Description |
| --- | --- | --- |
| `AutoRange` | `true` | Uses the smallest and the largest value in the data as the range of the color scale. |
| `Minimum` | `0` | The bottom of the range. Used only when `AutoRange` is `false`. |
| `Maximum` | `1` | The top of the range. Used only when `AutoRange` is `false`. |
| `LowerPercentile` | `0` | With `AutoRange`, the range starts at this percentile of the values (`0` to `100`). Values below it get the first color. Use it to ignore outliers. |
| `UpperPercentile` | `100` | With `AutoRange`, the range ends at this percentile of the values. Values above it get the last color. |
| `Midpoint` | `NaN` | A value that is shown with the middle color of the scale. See [Diverging data](#diverging-data). It is ignored when it is `NaN` or not inside the range. |
| `StepCount` | `0` | `0` gives a continuous scale. A value above `1` limits the colors to that many evenly spaced colors. |
| `Thresholds` | `null` | A list of values that split the data into groups. See [Thresholds](#thresholds). It replaces `StepCount` and `Midpoint`. |

### Read-only members

| Property | Description |
| --- | --- |
| `ActualMinimum` | The bottom of the range that is in use. This is a dependency property, so you can bind to it. |
| `ActualMaximum` | The top of the range that is in use. |

If all values are equal, the range is widened by `0.5` on each side so the scale can still be drawn.

### Color

| Property | Default | Description |
| --- | --- | --- |
| `ColorScale` | `HeatmapViridisScaleBrush` | The colors, as a `LinearGradientBrush` (its stops are the scale) or a `SolidColorBrush`. Other kinds of brush are not supported. See [Color scales](#color-scales). |
| `IsReversed` | `false` | Reverses the scale, so large values get the first color. |
| `ForegroundMode` | `Auto` | How the text color of a cell is chosen. See [HeatmapForegroundMode](#heatmapforegroundmode). |
| `LightCellForeground` | `HeatmapLightCellForegroundBrush` | The text color for dark cells (white). |
| `DarkCellForeground` | `HeatmapDarkCellForegroundBrush` | The text color for light cells (black). |

### No data

A cell has no data when its value is `double.NaN` (or infinity), when it is missing from a jagged table, or, in calendar mode, when a day has no value.

| Property | Default | Description |
| --- | --- | --- |
| `NoDataStyle` | `Solid` | How a no data cell looks. See [HeatmapNoDataStyle](#heatmapnodatastyle). |
| `NoDataText` | `""` | Text shown in no data cells (when `ShowValues` is `true`), for example `-`. |
| `NoDataBrush` | `null` | A brush for the background of no data cells. When it is set, `NoDataStyle` is ignored and cells are drawn solid. |
| `NoDataFallbackBrush` | `HeatmapNoDataBrush` | The background of no data cells when `NoDataBrush` is `null`. |
| `NoDataHatchBrush` | `HeatmapNoDataHatchBrush` | The color of the diagonal lines when `NoDataStyle` is `Hatched`. |

### Legend

| Property | Default | Description |
| --- | --- | --- |
| `ShowLegend` | `true` | Shows a color bar with values under the grid. |
| `LegendWidth` | `240` | Width of the color bar. |
| `LegendTickCount` | `2` | Number of labeled ticks, including the first and the last. Values below `2` are treated as `2`. With `Thresholds`, the ticks are placed at the thresholds instead. |

### Selection

| Property | Default | Description |
| --- | --- | --- |
| `IsSelectionEnabled` | `true` | Lets the user select a cell with the mouse or the keyboard. |
| `SelectedRow` | `-1` | The row of the selected cell. `-1` means none. |
| `SelectedColumn` | `-1` | The column of the selected cell. `-1` means none. |
| `SelectionBrush` | `HeatmapSelectionBrush` | The color of the border drawn around the selected cell. |

A selection that points to a cell that does not exist (for example outside the table, or a day outside the calendar range) is ignored. Set `SelectedRow` and `SelectedColumn` from code to select a cell.

### Calendar

| Property | Default | Description |
| --- | --- | --- |
| `DisplayMode` | `Grid` | `Grid` draws a normal table. `Calendar` draws a calendar. See [HeatmapDisplayMode](#heatmapdisplaymode). |
| `CalendarStart` | `null` | The first day. When it is `null`, it is one year before the end, plus one day. |
| `CalendarEnd` | `null` | The last day. When it is `null`, it is today. |
| `FirstDayOfWeek` | `Sunday` | The weekday of the first row. |

## Data

### Grid mode

`ItemsSource` accepts these shapes. Rows are the first dimension and columns the second.

| Shape | Remark |
| --- | --- |
| `double[,]` | A two-dimensional array. |
| A collection of collections, for example `List<double[]>` or `List<List<int>>` | Each inner collection is one row. Rows of different length are padded with no data cells. |
| A collection of numbers, for example `double[]` | A table with a single row. |

Values can be any numeric type, or any type that converts to a number. A value that is `null`, or cannot be converted, is a no data cell. Use `double.NaN` to mark a cell as having no data.

The heatmap does not watch the collection you give it. After you change values in place, set `ItemsSource` again, or call `Refresh()`.

### Calendar mode

With `DisplayMode="Calendar"`, rows are the 7 days of the week and columns are weeks. `ItemsSource` accepts:

| Shape | Remark |
| --- | --- |
| `Dictionary<DateTime, double>`, or any `IEnumerable<KeyValuePair<DateTime, double>>` | The value of each day. Only the date part is used. |
| `Dictionary<DateOnly, double>`, or any `IEnumerable<KeyValuePair<DateOnly, double>>` | The same, with `DateOnly`. |
| `IEnumerable<DateTime>`, `IEnumerable<DateTimeOffset>` or `IEnumerable<DateOnly>` | A list of events. The value of a day is the number of events on that day. |

Days that have no value are shown as no data cells. Values outside `CalendarStart` and `CalendarEnd` are ignored, and days outside that range are not drawn (the first and last week can be partly empty).

If you do not set `RowHeaders`, the rows get the abbreviated names of every second weekday, for example `Mon`, `Wed`, `Fri`. If you do not set `ColumnHeaders`, the week that contains the first day of a month gets the abbreviated month name. Names follow the current culture.

## HeatmapCellInfo

`HeatmapCellInfo` is the data of a `CellTemplate`. Use it with `x:DataType="dev:HeatmapCellInfo"`.

| Property | Description |
| --- | --- |
| `Row`, `Column` | The position of the cell. |
| `RowHeader`, `ColumnHeader` | The header texts of the cell (empty when there is no header). |
| `Date` | The day of the cell in calendar mode, otherwise `null`. |
| `Value` | The value, or `double.NaN` when there is no data. |
| `Text` | The formatted value, or `NoDataText` when there is no data. |
| `HasValue` | `true` when the cell has data. |
| `Intensity` | The position of the value on the color scale, from `0` to `1`. |
| `Background` | The brush of the cell background. |

## Color scales

Set `ColorScale` to one of these built-in scales, or to your own `LinearGradientBrush`. Use them as theme resources, for example `ColorScale="{ThemeResource HeatmapHeatScaleBrush}"`. The default scale is `HeatmapViridisScaleBrush`.

| Resource | Kind | Remark |
| --- | --- | --- |
| `HeatmapViridisScaleBrush` | Sequential | Purple to yellow. This is the default. |
| `HeatmapMagmaScaleBrush` | Sequential | Dark to light, through purple and orange. |
| `HeatmapPlasmaScaleBrush` | Sequential | Blue to yellow, through purple and orange. |
| `HeatmapInfernoScaleBrush` | Sequential | Dark to light, through purple and red. |
| `HeatmapTurboScaleBrush` | Sequential | A rainbow with more even brightness. |
| `HeatmapHeatScaleBrush` | Sequential | Pale yellow to dark red. |
| `HeatmapBluesScaleBrush` | Sequential | Light to dark blue. |
| `HeatmapGraysScaleBrush` | Sequential | Light to dark gray. |
| `HeatmapBlueWhiteRedScaleBrush` | Diverging | Blue, white in the middle, red. Use it with `Midpoint`. |
| `HeatmapRedYellowGreenScaleBrush` | Diverging | Red, yellow in the middle, green. |
| `HeatmapContributionScaleBrush` | Sequential | Dark to bright green, like a contribution graph. |

In high contrast mode, all of these scales are replaced by one high contrast scale.

### Diverging data

When the data goes both below and above a meaningful value, like correlation from `-1` to `1`, use a diverging scale and set `Midpoint` to that value. The color in the middle of the scale is then used for the midpoint, even if the midpoint is not in the middle of the range.

```xml
<dev:Heatmap AutoRange="False"
             ColorScale="{ThemeResource HeatmapBlueWhiteRedScaleBrush}"
             Maximum="1"
             Midpoint="0"
             Minimum="-0.5" />
```

### Thresholds

`Thresholds` turns the continuous scale into groups. With the thresholds `[20, 40, 60, 80]` there are 5 groups: below 20, 20 to 40, 40 to 60, 60 to 80, and 80 or more. A value that is equal to a threshold belongs to the group above it. The groups use evenly spaced colors from the scale, and the legend shows the same steps. Values that are not numbers are ignored, duplicates are removed and the list is sorted for you.

## Methods

|Name|Remark|
|-|-|
|Refresh()|Rebuilds the heatmap from the current data. Call it after you change the data in place.|
|ExportCsv(string separator = ",")|Returns the data as text. In grid mode, the first line holds the column headers (if there are any) and each row starts with its row header (if there are any). In calendar mode, the text has the lines `date,value` with dates as `yyyy-MM-dd`. No data cells are empty. Numbers are written with the invariant culture.|
|ExportPngAsync(IRandomAccessStream destination)|Draws the control, including headers and legend, as a PNG image into the stream. The heatmap must be loaded, otherwise an `InvalidOperationException` is thrown. Only what is rendered is exported, so a heatmap that is scrolled shows the part you see.|

## Events

| Event | Event data | When it is raised |
| --- | --- | --- |
| `CellInvoked` | `HeatmapCellEventArgs` | The user clicked or tapped a cell, or pressed `Enter` or `Space` on the selected cell. |
| `SelectionChanged` | `HeatmapCellEventArgs` | The selected cell has changed, by the user or by setting `SelectedRow` and `SelectedColumn`. |
| `CellPointerEntered` | `HeatmapCellEventArgs` | The pointer moved onto a cell. |

`HeatmapCellEventArgs` has these properties:

|Name|Remark|
|-|-|
|Row|The row of the cell.|
|Column|The column of the cell.|
|Value|The value of the cell. It is `double.NaN` when the cell has no data, so check it with `double.IsFinite`.|
|Date|The day of the cell in calendar mode, otherwise `null`.|

## Enums

### HeatmapDisplayMode

|Name|Remark|
|-|-|
|Grid|A normal table of rows and columns. This is the default.|
|Calendar|One cell per day, in 7 rows (the weekdays) and one column per week.|

### HeatmapForegroundMode

|Name|Remark|
|-|-|
|Auto|Each cell uses `LightCellForeground` or `DarkCellForeground`, whichever has more contrast with its color. This is the default.|
|Light|Always `LightCellForeground`.|
|Dark|Always `DarkCellForeground`.|
|Inherit|The cell does not set a text color, so it uses the one it inherits.|

### HeatmapNoDataStyle

|Name|Remark|
|-|-|
|Solid|No data cells are filled with one color. This is the default.|
|Hatched|No data cells are filled with diagonal lines.|

## Keyboard

The control is a tab stop. When nothing is selected, the first arrow key selects the first cell.

| Key | Result |
| --- | --- |
| Arrow keys | Moves the selection one cell. In calendar mode it does not move onto days outside the range. |
| `Home` / `End` | Moves to the first or the last column of the row. |
| `Enter` / `Space` | Raises `CellInvoked` for the selected cell. |

The view scrolls to keep the selected cell visible. Arrow keys and `Home` / `End` do nothing when `IsSelectionEnabled` is `false`.

## Accessibility

- Each cell has an automation name like `Mon, 14: 83` (row header, column header and value), or a full date like `Friday, March 6, 2026: 4` in calendar mode. Cells without data say `No data`.
- Cells show the same text as a tooltip when the pointer is on them.
- Set row and column headers, so the names are meaningful.
- Do not use color as the only way to show information. Keep `ShowValues` on, or provide the values in another way.

## Performance

Only the cells that are visible are created, and cells that scroll out of view are reused. A table with 2000 rows and 120 columns stays fast. The grid scrolls inside the control, so give the heatmap a size with `MaxWidth`, `MaxHeight`, `Width` or `Height` when the data is larger than the space.

## Customization

The colors can be overridden by redefining these theme resources. The control style is `DefaultHeatmapStyle`, and the cells use `DefaultHeatmapCellStyle`.

|Resource|Remark|
|-|-|
|HeatmapSelectionBrush|The border of the selected cell (white in dark theme, black in light theme).|
|HeatmapHoverBrush|The highlight of the cell under the pointer.|
|HeatmapNoDataBrush|The background of no data cells.|
|HeatmapNoDataHatchBrush|The lines of hatched no data cells.|
|HeatmapLightCellForegroundBrush|The text color for dark cells.|
|HeatmapDarkCellForegroundBrush|The text color for light cells.|
|Heatmap...ScaleBrush|The color scales listed in [Color scales](#color-scales).|

The template needs these parts: `PART_Scroll` (`ScrollViewer`), `PART_Cells`, `PART_RowHeaders`, `PART_ColumnHeaders` (all `Canvas`), `PART_LegendBar` (`Border`) and `PART_LegendTicks` (`Canvas`).

## Example

```xml
<dev:Heatmap x:Name="ActivityMap"
             CellInvoked="ActivityMap_CellInvoked"
             ColorScale="{ThemeResource HeatmapViridisScaleBrush}"
             ColumnAxisTitle="Hour"
             NoDataStyle="Hatched"
             NoDataText="-"
             RowAxisTitle="Day"
             ShowValues="True"
             StepCount="0"
             ValueFormat="0" />
```

```csharp
private static readonly string[] Days = ["Mon", "Tue", "Wed", "Thu", "Fri", "Sat", "Sun"];

ActivityMap.RowHeaders = Days;
ActivityMap.ColumnHeaders = Enumerable.Range(0, 24).Select(h => h.ToString("00")).ToArray();
ActivityMap.ItemsSource = BuildActivity();

// Rows x columns of doubles. Use double.NaN for "no data".
private static double[,] BuildActivity()
{
    var random = new Random(7);
    var data = new double[7, 24];

    for (var r = 0; r < 7; r++)
    {
        for (var c = 0; c < 24; c++)
        {
            var peak = Math.Exp(-Math.Pow((c - 14) / 5.0, 2)) * 70;
            data[r, c] = Math.Round(peak + random.NextDouble() * 30);
        }
    }

    data[3, 5] = double.NaN;
    return data;
}

private void ActivityMap_CellInvoked(Heatmap sender, HeatmapCellEventArgs e)
{
    var value = double.IsFinite(e.Value) ? e.Value.ToString("0.##") : "no data";
    SelectionText.Text = $"{Days[e.Row]} {e.Column:00}:00 - {value}";
}
```

### Steps, thresholds and outliers

```csharp
ActivityMap.StepCount = 5;                 // 5 colors instead of a continuous scale
ActivityMap.Thresholds = [20, 40, 60, 80]; // or choose the group limits yourself
ActivityMap.IsReversed = true;

// Ignore outliers: use the 2nd to the 98th percentile as the range
ActivityMap.LowerPercentile = 2;
ActivityMap.UpperPercentile = 98;

// Fade cells when the colors change
ActivityMap.ColorTransitionDuration = TimeSpan.FromMilliseconds(250);
```

### Calendar

```xml
<dev:Heatmap x:Name="CalendarMap"
             CellCornerRadius="2"
             CellHeight="13"
             CellInvoked="CalendarMap_CellInvoked"
             CellSpacing="3"
             CellWidth="13"
             ColorScale="{ThemeResource HeatmapContributionScaleBrush}"
             DisplayMode="Calendar"
             LegendWidth="140"
             ShowValues="False"
             ValueFormat="0" />
```

```csharp
// Calendar mode takes a dictionary of date -> value.
CalendarMap.Thresholds = [1, 4, 7, 10];
CalendarMap.ItemsSource = BuildContributions();

private static Dictionary<DateTime, double> BuildContributions()
{
    var random = new Random(3);
    var data = new Dictionary<DateTime, double>();
    var end = DateTime.Today;

    for (var day = end.AddYears(-1).AddDays(1); day <= end; day = day.AddDays(1))
    {
        if (random.NextDouble() < 0.35)
        {
            continue;
        }

        var weight = day.DayOfWeek is DayOfWeek.Saturday or DayOfWeek.Sunday ? 0.3 : 1d;
        data[day] = Math.Round(random.NextDouble() * random.NextDouble() * 14 * weight);
    }

    return data;
}

private void CalendarMap_CellInvoked(Heatmap sender, HeatmapCellEventArgs e)
{
    var value = double.IsFinite(e.Value) ? e.Value.ToString("0") : "no contributions";
    CalendarText.Text = $"{e.Date:D} - {value}";
}

// Optional range and first day of week
CalendarMap.CalendarStart = new DateTimeOffset(2026, 1, 1, 0, 0, 0, TimeSpan.Zero);
CalendarMap.CalendarEnd = new DateTimeOffset(2026, 12, 31, 0, 0, 0, TimeSpan.Zero);
CalendarMap.FirstDayOfWeek = DayOfWeek.Monday;
```

A list of events works as well. The number of events on each day becomes its value:

```csharp
List<DateTime> commits = GetCommitDates();
CalendarMap.ItemsSource = commits;
```

### Correlation matrix

```csharp
var names = "ABCDEFGH".Select(c => c.ToString()).ToArray();
CorrelationMap.RowHeaders = names;
CorrelationMap.ColumnHeaders = names;
CorrelationMap.ItemsSource = BuildCorrelation(names.Length);
```

Use it with the diverging example shown in [Diverging data](#diverging-data).

### Custom cell content

```xml
<dev:Heatmap x:Name="TemplateMap"
             CellHeight="56"
             CellWidth="72"
             ColorScale="{ThemeResource HeatmapPlasmaScaleBrush}"
             ShowLegend="False"
             ValueFormat="0">
    <dev:Heatmap.CellTemplate>
        <DataTemplate x:DataType="dev:HeatmapCellInfo">
            <StackPanel HorizontalAlignment="Center" VerticalAlignment="Center">
                <TextBlock HorizontalAlignment="Center"
                           FontSize="10"
                           Opacity="0.7"
                           Text="{x:Bind ColumnHeader}" />
                <TextBlock HorizontalAlignment="Center"
                           FontWeight="SemiBold"
                           Text="{x:Bind Text}" />
            </StackPanel>
        </DataTemplate>
    </dev:Heatmap.CellTemplate>
</dev:Heatmap>
```

### Large tables

```xml
<dev:Heatmap x:Name="LargeMap"
             MaxWidth="720"
             MaxHeight="320"
             HorizontalAlignment="Left"
             CellCornerRadius="1"
             CellHeight="14"
             CellSpacing="1"
             CellWidth="14"
             ColorScale="{ThemeResource HeatmapTurboScaleBrush}"
             ColumnHeaderRotation="-60"
             ShowLegend="False"
             ShowValues="False" />
```

```csharp
// The grid is virtualized, so 2000 x 120 cells stay fast.
LargeMap.RowHeaders = Enumerable.Range(1, 2000).Select(i => $"Row {i}").ToArray();
LargeMap.ColumnHeaders = Enumerable.Range(1, 120).Select(i => $"C{i}").ToArray();
LargeMap.ItemsSource = BuildLarge(2000, 120);
```

### Export

```csharp
// Copy the data as CSV
var package = new DataPackage();
package.SetText(ActivityMap.ExportCsv());
Clipboard.SetContent(package);

// Save an image
using var stream = new InMemoryRandomAccessStream();
await ActivityMap.ExportPngAsync(stream);
```

### Select from code

```csharp
ActivityMap.SelectedRow = 2;
ActivityMap.SelectedColumn = 14;

ActivityMap.SelectionChanged += (s, e) =>
{
    Status.Text = $"Row {e.Row}, column {e.Column}: {e.Value}";
};
```

![Heatmap](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/Heatmap.gif)
![Heatmap](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/Heatmap2.gif)

# Demo
you can run [demo](https://github.com/Ghost1372/DevWinUI) and see this feature.
