---
title: SignalStrength
---

`SignalStrength` shows the strength of a connection (Wi-Fi, cellular and so on) as a set of bars that grow taller from left to right. The bars up to the current level are drawn fully and the others are faded. It can color the bars by signal quality and show an offline state.

## Property

The following are dependency properties and can be set in XAML or through bindings. Defaults are shown where useful.

| Property | Default | Description |
| --- | --- | --- |
| `Level` | `4` | Number of active bars. The value is limited to the range from `0` to `BarCount`. |
| `BarCount` | `4` | Total number of bars. Values below `1` are treated as `1`. |
| `InactiveOpacity` | `0.28` | Opacity of the bars that are not active. |
| `BarSpacing` | `2` | Space between the bars. Negative values are treated as `0`. |
| `IsOffline` | `false` | Shows the offline state: all bars are drawn as inactive and a small offline icon (a cross) is shown in the top-left corner. |
| `ColorByLevel` | `false` | Colors the bars according to `Quality` instead of using `Foreground`. It has no effect while `IsOffline` is `true`. |
| `WeakThreshold` | `0.25` | A `Level / BarCount` ratio less than or equal to this value is `Weak`. |
| `FairThreshold` | `0.5` | A ratio above `WeakThreshold` and less than or equal to this value is `Fair`. A higher ratio is `Good`. |
| `IsAnimated` | `true` | Fades the bars (180 ms) and blends their color (250 ms) when the level or the color changes. |

### Read-only members

| Property | Description |
| --- | --- |
| `Quality` | The current [SignalQuality](#signalquality). It is calculated from `Level`, `BarCount`, `IsOffline` and the thresholds, even when `ColorByLevel` is `false`. It is a dependency property, but it can only be set by the control. |

> [!NOTE]
> The usual control properties are used by the template: `Foreground` is the color of the bars (the default is the primary text color) when `ColorByLevel` is `false`, `Padding` and `Background` apply to the area behind the bars. The default size comes from the style: `Width` `28` and `Height` `20`. Set `Width` and `Height` to make the control larger or smaller; the bars scale to fit.

## Events

| Event | Event data | When it is raised |
| --- | --- | --- |
| `LevelChanged` | `SignalLevelChangedEventArgs` (`OldLevel`, `NewLevel`) | The effective level (after limiting it to `0`..`BarCount`) has changed. |
| `QualityChanged` | `SignalQualityChangedEventArgs` (`OldQuality`, `NewQuality`) | `Quality` has changed. |
| `IsOfflineChanged` | `bool` | `IsOffline` has changed. The event data is the new value. |

> [!NOTE]
> The events are only raised after the control template has been applied. Values you set before the control is created in the visual tree do not raise them.

## Quality

`Quality` is calculated like this:

1. If `IsOffline` is `true` or the effective level is `0`, the quality is `None`.
2. Otherwise the ratio `Level / BarCount` is compared with `WeakThreshold` and `FairThreshold`.

With the default thresholds and `BarCount="4"`, level `1` (ratio `0.25`) is `Weak`, level `2` (`0.5`) is `Fair`, and levels `3` and `4` are `Good`.

## Enums

### SignalQuality

|Name|Remark|
|-|-|
|None|No signal, or the control is offline.|
|Weak|The ratio is at or below `WeakThreshold`. Drawn with the critical (red) color when `ColorByLevel` is `true`.|
|Fair|The ratio is at or below `FairThreshold`. Drawn with the caution (yellow) color when `ColorByLevel` is `true`.|
|Good|The ratio is above `FairThreshold`. Drawn with the success (green) color when `ColorByLevel` is `true`.|

## Accessibility

- The control is exposed to UI Automation as an image.
- Its name is `Signal strength N of M bars`, or `Signal strength offline`, unless you set `AutomationProperties.Name`.
- The control is not a tab stop.

## Customization

The colors can be overridden by redefining these theme resources. The control style is `DefaultSignalStrengthStyle`.

|Resource|Remark|
|-|-|
|SignalStrengthForeground|Default color of the bars (`TextFillColorPrimaryBrush`).|
|SignalStrengthNoneBrush|Color used for `None` when `ColorByLevel` is `true` (critical color).|
|SignalStrengthWeakBrush|Color used for `Weak` (critical color).|
|SignalStrengthFairBrush|Color used for `Fair` (caution color).|
|SignalStrengthGoodBrush|Color used for `Good` (success color).|
|SignalStrengthOfflineIconBrush|Color of the offline icon (critical color).|

In high contrast, the quality brushes all use the system highlight color and the offline icon uses the window text color.

## Example

```xml
<dev:SignalStrength Width="56"
                    Height="40"
                    BarCount="4"
                    BarSpacing="2"
                    InactiveOpacity="0.28"
                    IsAnimated="True"
                    Level="3" />
```

### All levels

```xml
<StackPanel Orientation="Horizontal" Spacing="20">
    <dev:SignalStrength Level="0" />
    <dev:SignalStrength Level="1" />
    <dev:SignalStrength Level="2" />
    <dev:SignalStrength Level="3" />
    <dev:SignalStrength Level="4" />
</StackPanel>
```

### Color by quality

```xml
<StackPanel Orientation="Horizontal" Spacing="20">
    <dev:SignalStrength ColorByLevel="True" Level="1" />
    <dev:SignalStrength ColorByLevel="True" Level="2" />
    <dev:SignalStrength ColorByLevel="True" Level="3" />
    <dev:SignalStrength ColorByLevel="True" Level="4" />
</StackPanel>
```

### More bars and custom thresholds

With 8 bars, level `5` is a ratio of `0.625`. The thresholds below make that `Fair` instead of `Good`.

```xml
<dev:SignalStrength Width="72"
                    Height="36"
                    BarCount="8"
                    BarSpacing="4"
                    ColorByLevel="True"
                    FairThreshold="0.75"
                    Level="5"
                    WeakThreshold="0.4" />

<dev:SignalStrength Width="44"
                    Height="32"
                    BarCount="5"
                    Foreground="{ThemeResource SystemFillColorSuccessBrush}"
                    Level="4" />
```

### Offline

```xml
<dev:SignalStrength Width="44" Height="32" IsOffline="True" Level="3" />
```

### Handle the events

```xml
<dev:SignalStrength IsOfflineChanged="OnOfflineChanged"
                    LevelChanged="OnLevelChanged"
                    QualityChanged="OnQualityChanged" />
```

```csharp
private void OnLevelChanged(SignalStrength sender, SignalLevelChangedEventArgs e)
{
    Log($"Level {e.OldLevel} -> {e.NewLevel}");
}

private void OnQualityChanged(SignalStrength sender, SignalQualityChangedEventArgs e)
{
    Log($"Quality {e.OldQuality} -> {e.NewQuality}");
}

private void OnOfflineChanged(SignalStrength sender, bool isOffline)
{
    Log($"Offline: {isOffline}");
}
```

![SignalStrength](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/SignalStrength.gif)

# Demo
you can run [demo](https://github.com/Ghost1372/DevWinUI) and see this feature.
