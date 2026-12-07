---
title: AnalogClock
---

`AnalogClock` is a clock with an hour hand, a minute hand and an optional second hand. It can show the system time, a fixed time, the time for a UTC offset or the time in a time zone. It has numerals, ticks, an optional minute ring on the bezel, a label and up to three small info boxes for the date or time. Eight ready-made designs are included as styles.

The clock is drawn on a round face and scaled to fit the space it gets, so it keeps its round shape. Set `Width` and `Height` to the same value.

## Property

The following are dependency properties and can be set in XAML or through bindings. Defaults are shown where useful.

### Time

| Property | Default | Description |
| --- | --- | --- |
| `IsRunning` | `true` | When `true`, the clock shows the live time and updates itself. When `false`, it shows the fixed `Time`. |
| `Time` | `10:10:00` | The time of day to show when `IsRunning` is `false`. It is wrapped into one day, so `25:00:00` shows `01:00`. |
| `UtcOffsetHours` | `NaN` | Shows the time for this UTC offset in hours (for example `5.5`). `NaN` means the local time. |
| `TimeZoneId` | `""` | A Windows time zone id (for example `Eastern Standard Time`). Daylight saving time is taken into account. |

The live time is chosen in this order: `TimeZoneId`, then `UtcOffsetHours`, then the local time.

> [!NOTE]
> If `TimeZoneId` is empty or is not found on the machine, it is ignored and the next rule is used. `Time` is only used when `IsRunning` is `false`; the time zone and the offset are not applied to it.

> [!NOTE]
> The clock updates once per second, close to the start of each second. The timer runs only while the control is loaded, and stops when `IsRunning` is `false`.

### Second hand

| Property | Default | Description |
| --- | --- | --- |
| `ShowSecondHand` | `true` | Shows the second hand and its center cap. |
| `SmoothSecondHand` | `false` | Moves the hands continuously instead of one step per second. It is used only when `ShowSecondHand` is `true`. |

### Ticks and numerals

| Property | Default | Description |
| --- | --- | --- |
| `ShowHourTicks` | `true` | Shows the 12 long ticks. |
| `ShowMinuteTicks` | `true` | Shows the 48 short ticks between the hour ticks. |
| `NumeralStyle` | `English` | Which numerals are drawn. See [AnalogClockNumeralStyle](#analogclocknumeralstyle). |
| `NumeralPlacement` | `Inside` | Where the numerals are drawn. See [AnalogClockNumeralPlacement](#analogclocknumeralplacement). |
| `NumeralFontWeight` | `SemiBold` | Font weight of the numerals. |
| `RotateNumerals` | `false` | Rotates each numeral so it points away from the center. It also applies to the numerals of the minute ring. |

> [!NOTE]
> With `NumeralPlacement` set to `Outside` and a `NumeralStyle` other than `None`, the ticks and the hands are made shorter so the numerals fit outside of them. With `Inside`, the numerals are moved closer to the edge when `ShowHourTicks` is `false`.

### Bezel

| Property | Default | Description |
| --- | --- | --- |
| `BezelThickness` | `6` | Thickness of the ring around the face. The value is limited to `2` to `30`. |
| `ShowMinuteNumerals` | `false` | Draws a minute ring on the bezel: numbers `5` to `60` every five minutes and a small mark for every other minute. The minimum bezel thickness is then `16`. |
| `BezelTextBrush` | style | Color of the minute ring. |

### Hands

| Property | Default | Description |
| --- | --- | --- |
| `HandStyle` | `Rounded` | The shape of the hands. See [AnalogClockHandStyle](#analogclockhandstyle). |
| `ShowGlare` | `false` | Shows a glass highlight over the face. |

### Label and info boxes

| Property | Default | Description |
| --- | --- | --- |
| `Label` | `""` | A short text on the face, for example a city name. It is hidden when it is empty. It is also part of the automation name. |
| `LabelPlacement` | `Top` | Where the label is. See [AnalogClockLabelPlacement](#analogclocklabelplacement). |
| `LeftInfoFormat` | `""` | Date and time format of the left box. The box is hidden when the format is empty. |
| `RightInfoFormat` | `""` | Date and time format of the right box. The box is hidden when the format is empty. |
| `BottomInfoFormat` | `""` | Date and time format of the bottom box. The box is hidden when the format is empty. |
| `ShowInfoBorders` | `true` | Draws a border around the info boxes. |
| `InfoUpperCase` | `true` | Shows the text of the info boxes in upper case. |

The three formats are standard or custom .NET date and time format strings, used with the current culture. A format with one character is a standard format (for example `d`). Longer formats are custom formats (for example `MMM`, `ddd d` or `h:mm tt`). If a format is not valid, the box is empty. The text shows the same time as the hands, so it follows `TimeZoneId` and `UtcOffsetHours`.

### Brushes

These brushes are `null` in the property itself. The default style sets them from theme resources, see [Customization](#customization).

| Property | Description |
| --- | --- |
| `FaceBrush` | Fill of the face. |
| `RimBrush` | Fill of the bezel ring. |
| `TickBrush` | Color of the ticks, the numerals and the label. |
| `HandBrush` | Color of the hour and minute hands and the center cap. |
| `SecondHandBrush` | Color of the second hand and its cap. |
| `BezelTextBrush` | Color of the minute ring. |
| `InfoBrush` | Color of the text and the border of the info boxes. |
| `GlareBrush` | Fill of the glare. It is only visible when `ShowGlare` is `true`. |

## Methods

The control has no public methods.

## Events

The control has no events of its own.

## Enums

### AnalogClockNumeralStyle

|Name|Remark|
|-|-|
|None|No numerals.|
|Quarters|Only `12`, `3`, `6` and `9`.|
|English|All 12 numbers (`1` to `12`). This is the default.|
|Persian|All 12 numbers with Persian digits.|
|Roman|All 12 numbers as Roman numerals (`I` to `XII`).|
|Even|Only the even numbers (`2`, `4`, `6`, `8`, `10`, `12`).|

### AnalogClockNumeralPlacement

|Name|Remark|
|-|-|
|Inside|The numerals are drawn inside the ticks. This is the default.|
|Outside|The numerals are drawn outside the ticks. The ticks and the hands are shorter.|

### AnalogClockHandStyle

|Name|Remark|
|-|-|
|Rounded|Simple hands with rounded ends. This is the default.|
|Tapered|Hands that get thinner toward the tip.|

### AnalogClockLabelPlacement

|Name|Remark|
|-|-|
|Top|The label is above the center. This is the default.|
|Bottom|The label is below the center.|

## Accessibility

- The control is exposed with the control type `Custom` and the localized control type `clock`.
- Its name is `AutomationProperties.Name` when you set it. Otherwise the name is the current time in the short time format of the current culture, with `Label` in front of it when the label is not empty (for example `LONDON, 10:10 AM`).
- The time is read when the name is requested, so it is always up to date.
- The parts drawn inside the clock are hidden from assistive technology.
- The control is not a tab stop and does not react to the pointer.

## Customization

The default style is `DefaultAnalogClockStyle`, and it is also the implicit style of `AnalogClock`. The colors can be changed with the properties above, or for the whole app by redefining these theme resources. Dark, light and high contrast have their own values.

|Resource|Remark|
|-|-|
|AnalogClockFaceBrush|Default of `FaceBrush`.|
|AnalogClockRimBrush|Default of `RimBrush`.|
|AnalogClockTickBrush|Default of `TickBrush`.|
|AnalogClockHandBrush|Default of `HandBrush`.|
|AnalogClockSecondHandBrush|Default of `SecondHandBrush`.|
|AnalogClockBezelTextBrush|Default of `BezelTextBrush`.|
|AnalogClockInfoBrush|Default of `InfoBrush`.|
|AnalogClockGlareBrush|Default of `GlareBrush`. A soft white gradient, and transparent in high contrast.|

### Ready-made designs

Each design is a style based on `DefaultAnalogClockStyle`. Use it with `Style="{StaticResource OceanAnalogClockStyle}"` or from code.

|Style|Remark|
|-|-|
|ClassicAnalogClockStyle|Light face with a dark rim and a red second hand. Label `WINUI`.|
|DarkAnalogClockStyle|Dark face with an orange second hand. Label `WINUI`.|
|OceanAnalogClockStyle|Light blue face with a dark blue rim and a teal second hand. Label `WINUI`.|
|GoldAnalogClockStyle|Cream face with a gold rim and a dark red second hand. Label `WINUI`.|
|WallAnalogClockStyle|Black bezel (`BezelThickness` `10`), numerals outside, tapered hands, normal numeral weight and glare. Label `WINUI`.|
|BlueRingAnalogClockStyle|Blue bezel (`BezelThickness` `16`) with a minute ring, `Even` numerals, tapered hands and bold numerals. Label `STYLE 7`, right box `dd` and bottom box `yyyy`.|
|KidsAnalogClockStyle|Dark face with a light rim, a minute ring (`BezelThickness` `18`) with rotated numerals and light weight, and no ticks.|
|CalendarAnalogClockStyle|Light face, tapered hands and normal numeral weight (`BezelThickness` `10`). Label `WINUI`, left box `MMM`, right box `ddd d` and bottom box `h:mm tt`.|

Each design has its own theme resources named `AnalogClock{Design}FaceBrush`, `AnalogClock{Design}RimBrush`, `AnalogClock{Design}TickBrush`, `AnalogClock{Design}HandBrush` and `AnalogClock{Design}SecondBrush`, where `{Design}` is `Classic`, `Dark`, `Ocean`, `Gold`, `Wall`, `BlueRing`, `Kids` or `Calendar`. `BlueRing` and `Kids` also have `AnalogClock{Design}BezelTextBrush`. The tick brush of a design is also used as its `InfoBrush`.

> [!NOTE]
> A design is a style, so the properties it sets (such as `NumeralStyle` or `Label`) are style values. A value that you set on the control directly wins over the style.

### Template parts

If you replace the control template, keep these parts so the control keeps working.

|Name|Type|Remark|
|-|-|-|
|PART_BezelMarks|Canvas|Holds the minute ring numerals and marks.|
|PART_Dial|Canvas|The face. Its `RenderTransform` must be a `ScaleTransform` centered on the face, it is used to make room for the bezel.|
|PART_FaceMarks|Canvas|Holds the ticks and the numerals.|
|PART_HourHand|Canvas|Holds the hour hand. Its `RenderTransform` must be a `RotateTransform`.|
|PART_MinuteHand|Canvas|Holds the minute hand. Its `RenderTransform` must be a `RotateTransform`.|
|PART_SecondHand|Canvas|Holds the second hand. Its `RenderTransform` must be a `RotateTransform`.|
|PART_HourShape|Polygon|The shape of the hour hand.|
|PART_MinuteShape|Polygon|The shape of the minute hand.|
|PART_SecondShape|Polygon|The shape of the second hand.|
|PART_LeftInfoText|TextBlock|The text of the left info box.|
|PART_RightInfoText|TextBlock|The text of the right info box.|
|PART_BottomInfoText|TextBlock|The text of the bottom info box.|

The template is drawn in a `200 × 200` coordinate space, and the hands are centered at `100,100`.

The visual state groups are:

|Group|States|
|-|-|
|CommonStates|`Normal`, `Disabled`|
|SecondHandStates|`SecondHandVisible`, `SecondHandHidden`|
|GlareStates|`GlareVisible`, `GlareHidden`|
|LabelStates|`LabelVisible`, `LabelHidden`|
|LabelPlacementStates|`LabelTop`, `LabelBottom`|
|HandStyleStates|`RoundedHands`, `TaperedHands`|
|LeftInfoStates|`LeftInfoVisible`, `LeftInfoHidden`|
|RightInfoStates|`RightInfoVisible`, `RightInfoHidden`|
|BottomInfoStates|`BottomInfoVisible`, `BottomInfoHidden`|
|InfoBorderStates|`InfoBordersVisible`, `InfoBordersHidden`|

In the default template, the `Disabled` state sets the opacity to `0.5`.

## Example

```xml
<dev:AnalogClock x:Name="MainClock"
                 Width="340"
                 Height="340"
                 BezelThickness="6"
                 BottomInfoFormat="h:mm tt"
                 HandStyle="Rounded"
                 IsRunning="True"
                 Label="WINUI"
                 LabelPlacement="Top"
                 LeftInfoFormat="MMM"
                 NumeralPlacement="Inside"
                 NumeralStyle="English"
                 RightInfoFormat="ddd d"
                 ShowGlare="False"
                 ShowHourTicks="True"
                 ShowInfoBorders="True"
                 ShowMinuteTicks="True"
                 ShowSecondHand="True"
                 SmoothSecondHand="False" />
```

```csharp
// Ready-made designs are styles: Classic, Dark, Ocean, Gold, Wall,
// BlueRing, Kids and Calendar.
MainClock.Style = (Style)Application.Current.Resources["OceanAnalogClockStyle"];

// Numerals, hands and ticks
MainClock.NumeralStyle = AnalogClockNumeralStyle.Roman;
MainClock.NumeralPlacement = AnalogClockNumeralPlacement.Outside;
MainClock.HandStyle = AnalogClockHandStyle.Tapered;
MainClock.SmoothSecondHand = true;
MainClock.ShowMinuteTicks = false;
MainClock.RotateNumerals = true;

// Label and info boxes use standard date and time format strings
MainClock.Label = "LONDON";
MainClock.LabelPlacement = AnalogClockLabelPlacement.Bottom;
MainClock.LeftInfoFormat = "MMM";
MainClock.RightInfoFormat = "ddd d";
MainClock.BottomInfoFormat = "h:mm tt";
```

### Show a fixed time

```csharp
MainClock.IsRunning = false;
MainClock.Time = new TimeSpan(10, 10, 0);
```

### UTC offset

```csharp
// Show the time for a fixed UTC offset
MainClock.UtcOffsetHours = 5.5;

// double.NaN = local time
MainClock.UtcOffsetHours = double.NaN;
```

### A ready-made design

```xml
<dev:AnalogClock Width="200"
                 Height="200"
                 Style="{StaticResource GoldAnalogClockStyle}" />
```

### World clocks

Set `TimeZoneId` to a Windows time zone id. Daylight saving time is taken into account.

```xml
<StackPanel Orientation="Horizontal"
            Spacing="16">
    <dev:AnalogClock Width="150"
                     Height="150"
                     Label="SINGAPORE"
                     NumeralStyle="Quarters"
                     ShowMinuteTicks="False"
                     TimeZoneId="Singapore Standard Time" />

    <dev:AnalogClock Width="150"
                     Height="150"
                     BezelThickness="10"
                     HandStyle="Tapered"
                     Label="LONDON"
                     NumeralPlacement="Outside"
                     NumeralStyle="English"
                     SmoothSecondHand="True"
                     TimeZoneId="GMT Standard Time" />

    <dev:AnalogClock Width="150"
                     Height="150"
                     Label="NEW YORK"
                     NumeralStyle="None"
                     RightInfoFormat="ddd d"
                     ShowSecondHand="False"
                     TimeZoneId="Eastern Standard Time" />

    <dev:AnalogClock Width="150"
                     Height="150"
                     BezelThickness="8"
                     Label="TEHRAN"
                     NumeralStyle="Persian"
                     ShowMinuteTicks="False"
                     TimeZoneId="Iran Standard Time" />
</StackPanel>
```

To see the time zone ids on the machine:

```csharp
foreach (var zone in TimeZoneInfo.GetSystemTimeZones())
{
    Debug.WriteLine($"{zone.Id}  ({zone.DisplayName})");
}

var tokyo = new AnalogClock
{
    Width = 150,
    Height = 150,
    Label = "TOKYO",
    TimeZoneId = "Tokyo Standard Time"
};
```

![AnalogClock](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/AnalogClock.gif)
![AnalogClock](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/AnalogClock2.gif)

# Demo
you can run [demo](https://github.com/Ghost1372/DevWinUI) and see this feature.
