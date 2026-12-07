---
title: Sparkline
---

`Sparkline` is a small chart that shows the shape of a series of numbers in a little space. It can draw a line, area, columns, steps, win/loss bars or dots, and can color itself by trend, mark the first, last, lowest and highest points, show a target line, a range band and a previous period, and react to hover, keyboard and selection. Large series are reduced automatically.

Give it a `Height` and a series in `Values`.

## Property

### Data

| Property | Default | Description |
| --- | --- | --- |
| `Values` | `null` | The numbers to draw. Any `IEnumerable<double>`. Use an `ObservableCollection<double>` to update the chart live. Values that are not finite (`NaN`, infinity) are skipped. |
| `Labels` | `null` | One text for each value. It is shown in the value label and in `PointInvoked`. |
| `PreviousValues` | `null` | A second series, drawn as a dashed line for comparison (for example the previous period). |
| `Minimum` / `Maximum` | `NaN` | Fixed limits of the vertical scale. `NaN` uses the data. |

### Chart

| Property | Default | Description |
| --- | --- | --- |
| `ChartType` | `Line` | See [SparklineChartType](#sparklinecharttype). |
| `StrokeThickness` | `2` | Thickness of the line. For `Dots` it sets the size of the dots. |
| `IsSmooth` | `false` | Draws a smooth curve instead of straight segments. |
| `ColumnSpacing` | `2` | Space between columns. |
| `ColumnCornerRadius` | `2` | Corner radius of columns. |
| `BaselineValue` | `0` | The value that columns grow from. It also decides which columns are negative. |
| `ShowBaseline` | `false` | Shows a line at `BaselineValue`. |
| `IsEntranceAnimationEnabled` | `true` | Reveals the chart with an animation when it is shown. |

### Markers

| Property | Default | Description |
| --- | --- | --- |
| `ShowLastMarker` | `false` | Marks the last point. |
| `ShowMinMarker` | `false` | Marks the lowest point. |
| `ShowMaxMarker` | `false` | Marks the highest point. |
| `MarkerSize` | `8` | Size of the markers. |

### Trend

| Property | Default | Description |
| --- | --- | --- |
| `TrendColoring` | `Normal` | See [SparklineTrendColoring](#sparklinetrendcoloring). It does not apply to `Column` and `WinLoss`. |
| `TrendThreshold` | `0` | A change of this size or less, from the first value to the last, is `Flat`. |
| `Trend` | `None` | Read-only. The current trend: [SparklineTrend](#sparklinetrend). |

### Reference

| Property | Default | Description |
| --- | --- | --- |
| `TargetValue` | `NaN` | Draws a target line at this value. `NaN` hides it. |
| `RangeMinimum` / `RangeMaximum` | `NaN` | Draws a shaded band between the two values. `NaN` hides it. |
| `PreviousStrokeThickness` | `1.5` | Thickness of the previous series. |
| `BaselineDashArray` | `null` | Dash pattern of the baseline. |
| `TargetDashArray` | `null` | Dash pattern of the target line. |
| `PreviousDashArray` | `null` | Dash pattern of the previous series. |

### Interaction

| Property | Default | Description |
| --- | --- | --- |
| `IsInteractive` | `true` | Turns hover, keyboard and selection on or off. Set it to `false` for tiny inline charts. |
| `ShowCursorLine` | `true` | Shows a vertical line at the hovered point. |
| `ShowHoverMarker` | `true` | Shows a marker on the hovered point. |
| `ShowValueLabel` | `true` | Shows a label with the hovered value. |
| `ShowPointerOverBackground` | `true` | Shades the chart while the pointer is over it. |
| `ValueFormat` | `0.##` | Format of the value in the value label. A [custom numeric format string](https://learn.microsoft.com/dotnet/standard/base-types/custom-numeric-format-strings), for example `$0.0'k'` or `'Win';'Loss';'Draw'`. |
| `IsSelectionEnabled` | `true` | Clicking a point selects it. |
| `HoverIndex` | `-1` | Index of the hovered point. You can set it from code. `-1` is none. |
| `SelectedIndex` | `-1` | Index of the selected point. `-1` clears the selection. |
| `HoverValue` | `null` | Read-only. Value of the hovered point. |
| `HoverPreviousValue` | `null` | Read-only. Value of `PreviousValues` at the hovered point. |
| `SelectedValue` | `null` | Read-only. Value of the selected point. |

### Large data

| Property | Default | Description |
| --- | --- | --- |
| `IsDownsamplingEnabled` | `true` | Reduces a long series to what fits the width, keeping the shape and the lowest and highest points. |
| `MaxPoints` | `0` | The most points to draw. `0` chooses it from the width. |
| `RenderedPointCount` | `0` | Read-only. How many points were drawn. It is `0` when downsampling is off or not needed. |

### Brushes

`Foreground` is the color of the line, the columns and the dots. These properties replace the other colors, and `null` uses the theme:

`AreaBrush`, `NegativeBrush`, `BaselineBrush`, `TargetBrush`, `RangeBrush`, `PreviousBrush`, `LastPointBrush`, `MinPointBrush`, `MaxPointBrush`, `CursorBrush`, `SelectionBrush` and `ColumnHighlightBrush`.

## Interaction

- Hover with the pointer, or press <kbd>Left</kbd> and <kbd>Right</kbd> when the control has focus. <kbd>Home</kbd> and <kbd>End</kbd> go to the first and last point.
- Click, or press <kbd>Enter</kbd> or <kbd>Space</kbd>, to select the hovered point and raise `PointInvoked`.
- <kbd>Esc</kbd> clears the selection first, and then the hover.

## Methods

|Name|Remark|
|-|-|
|PlayEntranceAnimation()|Plays the entrance animation again. It does nothing when `IsEntranceAnimationEnabled` is `false`.|

## Events

| Event | Event data | When it is raised |
| --- | --- | --- |
| `PointInvoked` | `SparklinePointInvokedEventArgs` (`Index`, `Value`, `Label`) | A point was clicked, or <kbd>Enter</kbd> or <kbd>Space</kbd> was pressed on the hovered point. `Label` comes from `Labels`. |

## Enums

### SparklineChartType

|Name|Remark|
|-|-|
|Line|A line. This is the default.|
|Area|A line with a filled area below it.|
|Column|One column for each value. Negative values use `NegativeBrush`.|
|Step|A line that moves in steps.|
|WinLoss|Bars of the same size: up for values above `BaselineValue`, down for values below it. A value equal to `BaselineValue` has no bar.|
|Dots|Only a dot for each value.|

### SparklineTrendColoring

|Name|Remark|
|-|-|
|None|Uses `Foreground` only.|
|Normal|Rising is green, falling is red and flat is gray. This is the default.|
|Inverted|Rising is red and falling is green. Use it when lower is better, for example latency or churn.|

### SparklineTrend

|Name|Remark|
|-|-|
|None|There are fewer than two values.|
|Up|The last value is higher than the first by more than `TrendThreshold`.|
|Down|The last value is lower than the first by more than `TrendThreshold`.|
|Flat|The change is `TrendThreshold` or less.|

## Customization

The control style is `DefaultSparklineStyle`. These theme resources can be overridden:

`SparklineBackground`, `SparklineBackgroundPointerOver`, `SparklineBorderBrush`, `SparklineBorderBrushPointerOver`, `SparklineForeground`, `SparklineForegroundDisabled`, `SparklineAreaBrush`, `SparklineAreaBrushDisabled`, `SparklineTrendUpBrush`, `SparklineTrendDownBrush`, `SparklineTrendFlatBrush`, `SparklineTrendUpAreaBrush`, `SparklineTrendDownAreaBrush`, `SparklineTrendFlatAreaBrush`, `SparklineNegativeBrush`, `SparklineBaselineBrush`, `SparklineTargetBrush`, `SparklineRangeBrush`, `SparklinePreviousBrush`, `SparklineLastPointBrush`, `SparklineMinPointBrush`, `SparklineMaxPointBrush`, `SparklineCursorBrush`, `SparklineMarkerStrokeBrush`, `SparklineSelectionBrush`, `SparklineColumnHighlightBrush`, `SparklineValueLabelBackground`, `SparklineValueLabelBorderBrush` and `SparklineValueLabelForeground`.

## Example

```xml
<dev:Sparkline Height="64"
               ChartType="Line"
               IsSmooth="True"
               Labels="{x:Bind Months}"
               ShowLastMarker="True"
               ValueFormat="$0.0'k'"
               Values="{x:Bind Revenue}" />
```

```csharp
public string[] Months { get; } = ["Jan", "Feb", "Mar", "Apr", "May", "Jun", "Jul", "Aug", "Sep", "Oct", "Nov", "Dec"];
public double[] Revenue { get; } = [12, 15, 14, 18, 22, 20, 26, 29, 27, 33, 38, 41];
```

### Chart types

```xml
<!-- Area chart with the lowest and highest points marked -->
<dev:Sparkline Height="64"
               ChartType="Area"
               IsSmooth="True"
               ShowMaxMarker="True"
               ShowMinMarker="True"
               Values="{x:Bind Traffic}" />

<!-- Columns. Negative values use NegativeBrush -->
<dev:Sparkline Height="64"
               ChartType="Column"
               ColumnCornerRadius="3"
               ShowBaseline="True"
               ValueFormat="+$#,0;-$#,0;$0"
               Values="{x:Bind Profit}" />

<!-- Win / Loss / Draw. The values are 1, -1 and 0 -->
<dev:Sparkline Height="48"
               ChartType="WinLoss"
               ValueFormat="'Win';'Loss';'Draw'"
               Values="{x:Bind Matches}" />

<!-- Steps -->
<dev:Sparkline Height="64"
               ChartType="Step"
               ValueFormat="0' servers'"
               Values="{x:Bind Servers}" />
```

### Trend coloring

When a falling value is good, invert the colors.

```xml
<dev:Sparkline Height="64"
               IsSmooth="True"
               ShowLastMarker="True"
               TrendColoring="Inverted"
               ValueFormat="0.0'%'"
               Values="{x:Bind Churn}" />
```

### Target, range and previous period

```xml
<!-- Target line -->
<dev:Sparkline Height="64"
               TargetDashArray="4 3"
               TargetValue="45"
               TrendColoring="Inverted"
               ValueFormat="0' ms'"
               Values="{x:Bind Latency}" />

<!-- Shaded range band -->
<dev:Sparkline Height="64"
               ChartType="Area"
               RangeMaximum="24"
               RangeMinimum="18"
               TrendColoring="None"
               ValueFormat="0' °C'"
               Values="{x:Bind Temperature}" />

<!-- Dashed previous period. The hover label shows both values -->
<dev:Sparkline Height="64"
               IsSmooth="True"
               PreviousValues="{x:Bind RevenueLastYear}"
               ShowLastMarker="True"
               Values="{x:Bind Revenue}" />
```

### Inline in a row

```xml
<Grid ColumnSpacing="16">
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="80" />
        <ColumnDefinition Width="120" />
        <ColumnDefinition Width="Auto" />
    </Grid.ColumnDefinitions>
    <TextBlock VerticalAlignment="Center" Text="CPU" />
    <dev:Sparkline Grid.Column="1"
                   Height="28"
                   IsInteractive="False"
                   IsSmooth="True"
                   Values="{x:Bind Cpu}" />
    <TextBlock Grid.Column="2" VerticalAlignment="Center" Text="38%" />
</Grid>
```

### Reading the selected point

```xml
<dev:Sparkline x:Name="RevenueSparkline"
               Height="64"
               Labels="{x:Bind Months}"
               PointInvoked="RevenueSparkline_PointInvoked"
               Values="{x:Bind Revenue}" />
<TextBlock x:Name="RevenueStatus" Text="Click a point to inspect it." />
```

```csharp
private void RevenueSparkline_PointInvoked(Sparkline sender, SparklinePointInvokedEventArgs args)
{
    // args.Index, args.Value and args.Label (from Labels)
    RevenueStatus.Text = $"{args.Label}: ${args.Value:0.0}k";
}

// Hover, selection and trend can also be read from code or bound
double? hover = RevenueSparkline.HoverValue;
int selectedIndex = RevenueSparkline.SelectedIndex;
SparklineTrend trend = RevenueSparkline.Trend;

// Select a point from code. -1 clears the selection
RevenueSparkline.SelectedIndex = 3;
RevenueSparkline.SelectedIndex = -1;
```

### Live data

`Values` follows an `ObservableCollection<double>`. Turn the entrance animation off so that each update is not animated.

```xml
<dev:Sparkline Height="96"
               IsEntranceAnimationEnabled="False"
               ShowLastMarker="True"
               TargetDashArray="4 3"
               TargetValue="{x:Bind GoldPreviousClose}"
               ValueFormat="#,##0.00"
               Values="{x:Bind GoldPrices}" />
```

```csharp
private const int GoldWindow = 300;

private readonly Random _random = new();
private readonly DispatcherQueueTimer _goldTimer;
private double _goldPrice = 2351.40;

public ObservableCollection<double> GoldPrices { get; } = new();
public double GoldPreviousClose { get; } = 2345.10;

// In the constructor: 20 updates per second
_goldTimer = DispatcherQueue.GetForCurrentThread().CreateTimer();
_goldTimer.Interval = TimeSpan.FromMilliseconds(50);
_goldTimer.Tick += GoldTimer_Tick;
_goldTimer.Start();

private void GoldTimer_Tick(DispatcherQueueTimer sender, object args)
{
    _goldPrice += (_random.NextDouble() - 0.5) * 0.8;
    GoldPrices.Add(Math.Round(_goldPrice, 2));

    // Keep a sliding window
    if (GoldPrices.Count > GoldWindow)
    {
        GoldPrices.RemoveAt(0);
    }
}

// Stop the timer when the page is unloaded
_goldTimer.Stop();
```

### Large data

A long series is reduced to what fits the width, so even 50,000 values draw quickly. The lowest and highest points are kept.

```xml
<dev:Sparkline x:Name="LargeSparkline"
               Height="96"
               IsDownsamplingEnabled="True"
               ShowMaxMarker="True"
               ShowMinMarker="True"
               TrendColoring="None"
               Values="{x:Bind LargeSeries}" />

<!-- Limit the points that are drawn. 0 chooses it from the width -->
<dev:Sparkline MaxPoints="500"
               Values="{x:Bind LargeSeries}" />
```

```csharp
// How many points were drawn
int drawn = LargeSparkline.RenderedPointCount;

// Draw every point
LargeSparkline.IsDownsamplingEnabled = false;
```

![Sparkline](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/Sparkline.gif)

# Demo
you can run [demo](https://github.com/Ghost1372/DevWinUI) and see this feature.
