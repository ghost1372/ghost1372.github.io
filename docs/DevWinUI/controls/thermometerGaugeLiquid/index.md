---
title: ThermometerGaugeLiquid
---

`ThermometerGaugeLiquid` is a read-only gauge that looks like a thermometer. A glass tube with a bulb is filled with liquid up to the current `Value`. It has major and minor ticks with labels, three readout styles, an optional color scale that changes the liquid color with the value, and a smooth animation when the value changes.

The control is sized to fit the space it gets, and its default style sets a minimum size of `160 × 240`.

## Property

The following are dependency properties and can be set in XAML or through bindings. Defaults are shown where useful.

### Value

| Property | Default | Description |
| --- | --- | --- |
| `Minimum` | `0` | The value at the bottom of the scale. |
| `Maximum` | `100` | The value at the top of the scale. |
| `Value` | `0` | The current value. A value outside the range is clamped for drawing, and `NaN` is treated as `Minimum`. |
| `Unit` | `°C` | Text added after the value in the readout. |
| `Caption` | `""` | A title shown in the `Large` readout. It is also the default automation name. |
| `Description` | `""` | A second line shown under the caption in the `Large` readout. It is also the default help text. |

> [!NOTE]
> If `Minimum` and `Maximum` are not finite numbers or `Maximum` is not greater than `Minimum`, the range is invalid and the gauge is not drawn.

> [!NOTE]
> `Caption` and `Description` are part of the `Large` readout. They are not shown with the `Text` and `Callout` styles, or when `ShowReadout` is `false`.

### Animation

| Property | Default | Description |
| --- | --- | --- |
| `IsAnimated` | `true` | Animates the liquid to a new value. When it is `false`, the liquid jumps to the new value. |
| `AnimationDuration` | `400 ms` | How long the liquid needs to reach a new value. The liquid slows down as it gets close to the target. |

Only a change of `Value` is animated. Changes to the range, the ticks or the layout redraw the gauge at once.

### Ticks and labels

| Property | Default | Description |
| --- | --- | --- |
| `ShowTicks` | `true` | Shows the ticks and the labels. |
| `ShowMinorTicks` | `true` | Shows the small ticks between the major ticks. |
| `ShowLabels` | `true` | Shows a number at each major tick. Labels are not shown with `Inside` ticks. |
| `MajorTickInterval` | `20` | The distance between major ticks, starting from `Minimum`. A value that is not above `0` hides all the ticks. |
| `MinorTicksPerInterval` | `4` | Number of minor ticks between two major ticks, from `0` to `20`. |
| `TickPlacement` | `Right` | Where the ticks are drawn. See [ThermometerTickPlacement](#thermometertickplacement). |
| `TickLabelFormat` | `0.##` | Number format of the tick labels. |

The control keeps the labels readable: when major ticks are too close, some of the labels are skipped. When the interval would give more than `200` major ticks, the interval is made larger.

### Frame and liquid

| Property | Default | Description |
| --- | --- | --- |
| `ShowFrame` | `true` | Shows the outline of the glass. |
| `FrameThickness` | `2` | Thickness of the outline. |
| `IsLiquidTopRounded` | `false` | Draws the top of the liquid as a half circle, which matches the round top of the tube. |

### Readout

| Property | Default | Description |
| --- | --- | --- |
| `ShowReadout` | `true` | Shows the current value as text. |
| `ReadoutStyle` | `Text` | How the value is shown. See [ThermometerReadoutStyle](#thermometerreadoutstyle). |
| `ReadoutPlacement` | `Left` | The side of the tube where the readout is. See [ThermometerSide](#thermometerside). |
| `ReadoutFormat` | `0.#` | Number format of the readout. The `Unit` is added after it. |
| `ReadoutFontSize` | `12` | Font size of the `Text` and `Callout` readouts. |
| `LargeReadoutFontSize` | `44` | Font size of the value in the `Large` readout. |
| `ShowMarker` | `true` | Shows a line at the liquid level that connects it to the readout. It needs `ShowReadout` and is not used by the `Large` readout. |
| `ColorizeReadout` | `false` | Colors the readout text with the current liquid color. Only works when a color scale is active and `ReadoutForeground` is not set. |

The readout follows the animation, so the text counts to the new value together with the liquid. If the readout is on the same side as the ticks, it is placed after them.

### Colors

| Property | Default | Description |
| --- | --- | --- |
| `ColorMode` | `Fixed` | How the liquid color is chosen. See [ThermometerColorMode](#thermometercolormode). |
| `ColorPreset` | `Custom` | The color scale to use. See [ThermometerColorPreset](#thermometercolorpreset). |
| `ColorScaleBrush` | `ThermometerHeatScaleBrush` | A gradient brush that defines the colors of the scale. Used only when `ColorPreset` is `Custom`. |
| `IsColorGradient` | `true` | When a color scale is active, the top of the liquid is more transparent than the bottom, which gives it a soft gradient. The strength is the resource `ThermometerGradientTopOpacity`. |
| `LiquidBrush` | `ThermometerLiquidBrush` | The brush of the liquid when `ColorMode` is `Fixed`. |
| `TrackBrush` | `ThermometerTrackBrush` | Fill of the empty tube. |
| `FrameBrush` | `ThermometerFrameBrush` | Outline of the glass. |
| `TickBrush` | `ThermometerTickBrush` | Color of the ticks, the tick labels and the description. |
| `MarkerBrush` | `ThermometerMarkerBrush` | Color of the marker and the callout when no color scale is active. With a color scale, the current liquid color is used. |
| `ReadoutForeground` | `null` | Text color of the readout. When it is `null`, `Foreground` is used (or the liquid color with `ColorizeReadout`), and `CalloutForeground` for the callout. |
| `ReadoutBackground` | `null` | Background of the callout and its arrow. When it is `null`, the marker color is used. |
| `CalloutForeground` | `ThermometerCalloutForegroundBrush` | Text color inside the callout. |

The usual `Foreground`, `FontFamily`, `FontSize` and `FontWeight` are used for the readout and the tick labels. `FontSize` is `11` by default.

### Color scale

A color scale is a `GradientBrush`. The value is turned into a position from `0` (at `Minimum`) to `1` (at `Maximum`), and the color comes from the gradient stop at that position. A position before the first stop uses the first stop.

With a preset other than `Custom`, the scale is taken from a theme resource, so you can change a preset for the whole app.

| ColorPreset | Resource | Colors (offset) |
| --- | --- | --- |
| `Battery` | `ThermometerBatteryScaleBrush` | red (0), amber (0.2), green (0.5). The last color is kept up to `Maximum`. |
| `Traffic` | `ThermometerTrafficScaleBrush` | green (0), amber (0.6), red (0.85). |
| `Heat` | `ThermometerHeatScaleBrush` | blue (0), green (0.4), yellow (0.65), red (1). |
| `Cold` | `ThermometerColdScaleBrush` | light blue (0), blue (0.5), violet (1). |
| `Rainbow` | `ThermometerRainbowScaleBrush` | violet (0), blue (0.25), green (0.5), yellow (0.75), red (1). |

### Read-only members

| Property | Description |
| --- | --- |
| `CurrentLiquidBrush` | The brush that the liquid uses now: the color of the current band when a color scale is active, otherwise `LiquidBrush`. This is a plain property, not a dependency property. |
| `DisplayedValue` | The value that is drawn right now. During an animation it moves from the old value to the new one, and it is always limited to the range. This is a plain property, not a dependency property. |

## Methods

|Name|Remark|
|-|-|
|SetLevel(double value, bool animate)|Sets `Value`. When `animate` is `false`, the liquid jumps to the value even if `IsAnimated` is `true`.|
|Refresh()|Draws the layout and the colors again.|

## Events

| Event | Event data | When it is raised |
| --- | --- | --- |
| `ValueChanged` | `ThermometerGaugeValueChangedEventArgs` (`OldValue`, `NewValue`) | `Value` has changed. The values are the ones that were set, without being limited to the range. It is raised right away, not when the animation ends. |
| `AnimationCompleted` | `object?` | The liquid has reached the target value after an animation. It is not raised when the liquid jumps to the value. |
| `ColorBandChanged` | `ThermometerColorBandChangedEventArgs` (`BandIndex`, `Brush`) | The value has moved to another color band. Only raised when `ColorMode` is `Stepped`. `BandIndex` is the index of the gradient stop (ordered by offset) and `Brush` is a `SolidColorBrush` of its color. |

## Enums

### ThermometerTickPlacement

|Name|Remark|
|-|-|
|Right|Ticks and labels on the right of the tube. This is the default.|
|Left|Ticks and labels on the left of the tube.|
|Both|Ticks and labels on both sides.|
|Inside|Ticks are drawn on the tube itself, without labels.|

### ThermometerSide

|Name|Remark|
|-|-|
|Left|The readout is on the left of the tube. This is the default.|
|Right|The readout is on the right of the tube.|

### ThermometerReadoutStyle

|Name|Remark|
|-|-|
|Text|The value as small text next to the liquid level. This is the default.|
|Callout|The value in a small box with an arrow that points to the liquid level.|
|Large|A big value beside the tube, with `Caption` and `Description` under it. The marker is not used.|

### ThermometerColorMode

|Name|Remark|
|-|-|
|Fixed|The liquid always uses `LiquidBrush`. The color scale is not used.|
|Stepped|The liquid has the color of the gradient stop that the value has passed. The color changes in steps, and `ColorBandChanged` is raised.|
|Smooth|The color is blended between two neighbor gradient stops, so it changes smoothly with the value.|

### ThermometerColorPreset

|Name|Remark|
|-|-|
|Custom|Use `ColorScaleBrush`.|
|Battery|Red, amber, then green. Made for a charge level.|
|Traffic|Green, amber, then red. Made for a load or a risk level.|
|Heat|Blue, green, yellow, then red. Made for a temperature.|
|Cold|Light blue to violet.|
|Rainbow|Violet, blue, green, yellow, then red.|

## Accessibility

- The control is exposed as a progress bar with a read-only range value (`Minimum`, `Maximum` and `Value`), and changes of the value are reported to assistive technology.
- Its name is the value of `Caption`, unless you set `AutomationProperties.Name`. Its help text is the value of `Description`, unless you set `AutomationProperties.HelpText`.
- The texts drawn inside the gauge are hidden from assistive technology, so set a name that describes what the gauge measures.
- The control is not a tab stop. Setting the value through automation is not supported.

## Customization

The control style is `DefaultThermometerGaugeLiquidStyle`. The colors can be changed with the properties above, or for the whole app by redefining these theme resources.

|Resource|Remark|
|-|-|
|ThermometerForegroundBrush|Foreground of the readout and the labels (white in the dark theme, near black in the light theme).|
|ThermometerTickBrush|Default of `TickBrush`.|
|ThermometerFrameBrush|Default of `FrameBrush`.|
|ThermometerTrackBrush|Default of `TrackBrush`.|
|ThermometerGlossBrush|The highlight lines on the glass. It is transparent in high contrast.|
|ThermometerMarkerBrush|Default of `MarkerBrush`.|
|ThermometerCalloutForegroundBrush|Default of `CalloutForeground`.|
|ThermometerLiquidBrush|Default of `LiquidBrush`, a red gradient. In high contrast it is the system highlight color.|
|ThermometerBatteryScaleBrush, ThermometerTrafficScaleBrush, ThermometerHeatScaleBrush, ThermometerColdScaleBrush, ThermometerRainbowScaleBrush|The color scales of the presets. Redefine one to change a preset in the whole app.|
|ThermometerGradientTopOpacity|Opacity of the top color of the liquid when `IsColorGradient` is `true` (`0.72`, and `1` in high contrast).|
|ThermometerDisabledOpacity|Opacity of the gauge when it is disabled (`0.4`).|

### Template parts

If you replace the control template, keep these parts so the control keeps working.

|Name|Type|Remark|
|-|-|-|
|PART_Canvas|Canvas|The gauge is drawn on this canvas, and its size is used for the layout.|
|PART_Track|Path|The empty tube.|
|PART_Liquid|Path|The liquid.|
|PART_Frame|Path|The outline of the glass.|
|PART_Gloss|Line|A highlight line on the tube.|
|PART_Shine|Ellipse|A highlight on the bulb.|
|PART_MajorTicks|Path|The major ticks.|
|PART_MinorTicks|Path|The minor ticks.|
|PART_Labels|Canvas|The tick labels.|
|PART_Marker|Line|The marker at the liquid level.|
|PART_CalloutArrow|Polygon|The arrow of the callout.|
|PART_CalloutBody|Border|The box of the callout.|
|PART_CalloutText|TextBlock|The text of the callout.|
|PART_ValueText|TextBlock|The text of the `Text` readout.|
|PART_LargeHost|Grid|Holds the `Large` readout, the caption and the description.|
|PART_LargeValueText|TextBlock|The value of the `Large` readout.|
|PART_ColorScaleProbe|Rectangle|Used to read the color scale of a preset. Its `Fill` is set by the `ColorScaleStates` visual states.|
|PART_GradientProbe|Rectangle|Used to read the value of `ThermometerGradientTopOpacity`.|

The visual state groups are `CommonStates`, `LayoutStates`, `FrameStates`, `ReadoutStates`, `MarkerStates`, `CaptionStates`, `DescriptionStates` and `ColorScaleStates`.

## Example

```xml
<dev:ThermometerGaugeLiquid Height="400"
                            MaxWidth="360"
                            AnimationCompleted="Gauge_AnimationCompleted"
                            AutomationProperties.Name="Temperature"
                            Caption="Temperature"
                            Description="Temperature is an important factor in many aspects of our lives"
                            MajorTickInterval="10"
                            Maximum="50"
                            Minimum="-20"
                            MinorTicksPerInterval="4"
                            Unit="°C"
                            ValueChanged="Gauge_ValueChanged"
                            Value="22" />
```

```csharp
private void Gauge_ValueChanged(ThermometerGaugeLiquid sender, ThermometerGaugeValueChangedEventArgs args)
{
    ShowStatus("Target", args.NewValue);
}

private void Gauge_AnimationCompleted(ThermometerGaugeLiquid sender, object? args)
{
    ShowStatus("Settled at", sender.DisplayedValue);
}

private void SetMinimum_Click(object sender, RoutedEventArgs e)
{
    Gauge.Value = Gauge.Minimum;
}

private void ShowStatus(string label, double value)
{
    StatusText.Text = $"{label}: {value:0.#}{Gauge.Unit}";
}
```

### Readout styles

```xml
<dev:ThermometerGaugeLiquid ReadoutStyle="Text" Value="35" />

<dev:ThermometerGaugeLiquid ReadoutPlacement="Right" ReadoutStyle="Callout" Value="35" />

<dev:ThermometerGaugeLiquid Caption="Temperature"
                            Description="Living room"
                            LargeReadoutFontSize="48"
                            ReadoutStyle="Large"
                            Value="35" />
```

### Color scale

The color follows the value. Use `Smooth` for a continuous change or `Stepped` for color bands.

```xml
<dev:ThermometerGaugeLiquid ColorMode="Smooth"
                            ColorPreset="Battery"
                            ColorizeReadout="True"
                            Unit="%"
                            Value="68" />
```

A custom scale:

```xml
<dev:ThermometerGaugeLiquid ColorMode="Stepped" ColorPreset="Custom" Value="68">
    <dev:ThermometerGaugeLiquid.ColorScaleBrush>
        <LinearGradientBrush StartPoint="0,0" EndPoint="0,1">
            <GradientStop Offset="0" Color="#5FD39A" />
            <GradientStop Offset="0.5" Color="#FFC15C" />
            <GradientStop Offset="0.8" Color="#FF7B80" />
        </LinearGradientBrush>
    </dev:ThermometerGaugeLiquid.ColorScaleBrush>
</dev:ThermometerGaugeLiquid>
```

```csharp
Gauge.ColorBandChanged += (sender, args) =>
{
    StatusText.Text = $"Band {args.BandIndex}";
    Indicator.Fill = args.Brush;
};
```

### Ticks

```xml
<dev:ThermometerGaugeLiquid MajorTickInterval="25"
                            MinorTicksPerInterval="4"
                            TickLabelFormat="0"
                            TickPlacement="Both" />

<dev:ThermometerGaugeLiquid TickPlacement="Inside" ShowLabels="False" />
```

### Set the value without animation

```csharp
Gauge.SetLevel(40, animate: false);
```

### A different frame and liquid

```xml
<dev:ThermometerGaugeLiquid FrameBrush="DodgerBlue"
                            FrameThickness="3"
                            IsLiquidTopRounded="True"
                            LiquidBrush="DodgerBlue"
                            ShowMarker="False"
                            TrackBrush="#1A1E90FF" />
```

![ThermometerGaugeLiquid](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/ThermometerGaugeLiquid.gif)

# Demo
you can run [demo](https://github.com/Ghost1372/DevWinUI) and see this feature.
