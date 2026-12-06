---
title: BatteryIndicator
---

`BatteryIndicator` draws a battery that shows a charge level from `0` to `100`. It can be shown as a continuous bar or as separate segments, horizontally or vertically, with an optional charging bolt and percentage text. The fill color follows the level (low, medium or good) and the changes are animated.

## Property

The following are dependency properties and can be set in XAML or through bindings. Defaults are shown where useful.

| Property | Default | Description |
| --- | --- | --- |
| `Level` | `100` | The charge level from `0` to `100`. Values outside that range are clamped, and `NaN` is treated as `0`. |
| `LowThreshold` | `20` | A level less than or equal to this value is `Low`. |
| `MediumThreshold` | `50` | A level greater than `LowThreshold` and less than or equal to this value is `Medium`. Anything above it is `Good`. |
| `IsCharging` | `false` | Shows the charging bolt and, together with `GreenWhenCharging`, the "good" color. |
| `GreenWhenCharging` | `true` | While `IsCharging` is `true`, always use `GoodBrush`, whatever the level is. Set it to `false` to keep the level colors while charging. |
| `ShowPercentage` | `false` | Shows the level as text (for example `72%`) next to the battery. |
| `DisplayMode` | `Bar` | `Bar` fills the battery smoothly, `Segments` fills it in separate blocks. See [BatteryDisplayMode](#batterydisplaymode). |
| `SegmentCount` | `5` | Number of segments in `Segments` mode. Values below `1` are treated as `1`. |
| `BoltPosition` | `Beside` | Where the charging bolt is drawn. See [BatteryBoltPosition](#batteryboltposition). |
| `Orientation` | `Horizontal` | `Horizontal` or `Vertical`. A vertical battery fills from the bottom up. |
| `LowBrush` | `BatteryIndicatorLowBrush` | Fill brush for the `Low` state. |
| `MediumBrush` | `BatteryIndicatorMediumBrush` | Fill brush for the `Medium` state. |
| `GoodBrush` | `BatteryIndicatorGoodBrush` | Fill brush for the `Good` state, and while charging if `GreenWhenCharging` is `true`. |

### Read-only members

| Property | Description |
| --- | --- |
| `State` | The current [BatteryState](#batterystate), calculated from `Level`, `LowThreshold` and `MediumThreshold`. This is a plain property, not a dependency property. |

> [!NOTE]
> The usual control properties are used by the template: `BorderBrush` colors the outline, the tip of the battery and the empty part of the segments, `BorderThickness`, `CornerRadius` and `Padding` shape the body, `Background` fills the body, and `Foreground` colors the percentage text and the center and top bolts. The defaults are `BorderThickness` `2`, `CornerRadius` `7` and `Padding` `2`.

> [!NOTE]
> The size of the battery body is fixed in the default template: `56 × 26` pixels, or `26 × 56` when `Orientation` is `Vertical`. To use another size, override the control template.

## Events

| Event | Event data | When it is raised |
| --- | --- | --- |
| `LevelChanged` | `BatteryLevelChangedEventArgs` (`OldLevel`, `NewLevel`) | The level has changed. Both values are the clamped levels, from `0` to `100`. |
| `StateChanged` | `BatteryStateChangedEventArgs` (`OldState`, `NewState`) | The state has changed, because the level or one of the thresholds changed. |
| `IsChargingChanged` | `bool` | `IsCharging` has changed. The event data is the new value. |

> [!NOTE]
> The events are only raised while the control is loaded. Changes you make before it is loaded do not raise them.

## Enums

### BatteryState

|Name|Remark|
|-|-|
|Low|The level is less than or equal to `LowThreshold`.|
|Medium|The level is above `LowThreshold` and less than or equal to `MediumThreshold`.|
|Good|The level is above `MediumThreshold`.|

### BatteryDisplayMode

|Name|Remark|
|-|-|
|Bar|A single bar that grows and shrinks smoothly with the level.|
|Segments|`SegmentCount` blocks. A segment is lit as soon as the level reaches any part of it, so a level of `12` with 5 segments lights one segment, and `100` lights all of them. Empty segments are drawn faded with `BorderBrush`.|

### BatteryBoltPosition

|Name|Remark|
|-|-|
|Beside|The bolt is shown next to the battery (before the percentage text), in the fill color. This is the default.|
|Center|The bolt is drawn in the middle of the battery body.|
|Top|The bolt is drawn on the edge of the battery body: on the top edge for a horizontal battery, and on the right edge for a vertical one.|

## Animation

When the level, the state color or the charging state changes while the control is loaded, the change is animated: the bar grows or shrinks in 350 ms, segments fade in or out in 250 ms, and the color blends to the new brush in 350 ms. Changing `Orientation`, `DisplayMode` or `SegmentCount` redraws the battery without animation.

## Accessibility

- The control is exposed as a progress bar with a read-only range value from `0` to `100`, and value changes are reported to assistive technology.
- Its name is `Battery`, or `Battery, charging` while `IsCharging` is `true`, unless you set `AutomationProperties.Name`.
- The control is not a tab stop.

## Customization

The fill colors can be changed with the brush properties, or for the whole app by redefining these theme resources. The control style is `DefaultBatteryIndicatorStyle`.

|Resource|Remark|
|-|-|
|BatteryIndicatorLowBrush|Fill color for `Low` (`#E83B3B`).|
|BatteryIndicatorMediumBrush|Fill color for `Medium` (`#F5A623`).|
|BatteryIndicatorGoodBrush|Fill color for `Good` and for charging (`#2EB872`). In high contrast, all three use the system highlight color.|

If a brush is a `SolidColorBrush`, the color is animated when it changes. Any other kind of brush (for example a gradient) is used as it is, without color animation.

## Example

```xml
<dev:BatteryIndicator x:Name="Battery"
                      IsChargingChanged="Battery_IsChargingChanged"
                      Level="72"
                      LevelChanged="Battery_LevelChanged"
                      ShowPercentage="True"
                      StateChanged="Battery_StateChanged" />
```

```csharp
private void Battery_LevelChanged(BatteryIndicator sender, BatteryLevelChangedEventArgs e)
{
    Log($"Level {e.OldLevel:0} -> {e.NewLevel:0}");
}

private void Battery_StateChanged(BatteryIndicator sender, BatteryStateChangedEventArgs e)
{
    Log($"State {e.OldState} -> {e.NewState}");
}

private void Battery_IsChargingChanged(BatteryIndicator sender, bool isCharging)
{
    Log($"Charging: {isCharging}");
}
```

### Segments

```xml
<dev:BatteryIndicator DisplayMode="Segments"
                      Level="60"
                      SegmentCount="4"
                      ShowPercentage="True" />
```

### Charging bolt

```xml
<!-- BoltPosition: Beside, Center or Top -->
<dev:BatteryIndicator BoltPosition="Beside" IsCharging="True" Level="40" ShowPercentage="True" />
<dev:BatteryIndicator BoltPosition="Center" IsCharging="True" Level="40" ShowPercentage="True" />
<dev:BatteryIndicator BoltPosition="Top" IsCharging="True" Level="40" ShowPercentage="True" />

<!-- Keep the level colors while charging -->
<dev:BatteryIndicator GreenWhenCharging="False" IsCharging="True" Level="15" />
```

### Custom thresholds and orientation

```xml
<!-- Default: LowThreshold 20, MediumThreshold 50 -->
<dev:BatteryIndicator Level="25" ShowPercentage="True" />

<!-- 25 is now "Medium" -->
<dev:BatteryIndicator Level="25"
                      LowThreshold="10"
                      MediumThreshold="60"
                      ShowPercentage="True" />

<dev:BatteryIndicator Level="65" Orientation="Vertical" />
```

### Set everything from code

```csharp
Battery.Level = 72;
Battery.IsCharging = true;
Battery.GreenWhenCharging = false;
Battery.ShowPercentage = true;
Battery.DisplayMode = BatteryDisplayMode.Segments;
Battery.Orientation = Orientation.Vertical;
Battery.BoltPosition = BatteryBoltPosition.Center;
```

![BatteryIndicator](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/BatteryIndicator.gif)

# Demo
you can run [demo](https://github.com/Ghost1372/DevWinUI) and see this feature.
