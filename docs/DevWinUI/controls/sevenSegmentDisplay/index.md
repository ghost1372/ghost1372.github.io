---
title: SevenSegmentDisplay
---

`SevenSegmentDisplay` shows text on a row of seven-segment digits, with decimal points and colons, like a clock or a meter. It scales to the size you give it and can add a slant, a glow and a fade.

## Property

| Property | Default | Description |
| --- | --- | --- |
| `Text` | `""` | The text to show. It is aligned to the right. |
| `DigitCount` | `4` | Number of digits (at least `1`). |
| `DigitSpacing` | `8` | Space between digits, before scaling. |
| `OverflowMode` | `ClipLeft` | What to show when the text is too long. See [SevenSegmentDisplayOverflow](#sevensegmentdisplayoverflow). |
| `BlinkColons` | `false` | Blinks the colons every half second. |
| `OnBrush` | red | Color of lit segments. |
| `OffBrush` | faint | Color of unlit segments. |
| `Slant` | `0` | Italic angle in degrees, from `0` to `30`. |
| `GlowRadius` | `0` | Glow around lit segments. It needs a `SolidColorBrush` as `OnBrush`. |
| `FadeDuration` | `0` | Time a segment takes to fade on or off. |

`IsOverflowing` is a read-only property that is `true` when the text does not fit.

## Text

- `.` and `:` are shown on the digit before them, so they do not use a digit of their own. At the start of the text, or when repeated, they use a blank digit.
- Digits, space, `-`, `_`, `=`, `°`, brackets, `?` and many letters are supported.
- Characters that cannot be drawn with seven segments (for example `K`, `M`, `W` and `X`) are shown blank.

## Enums

### SevenSegmentDisplayOverflow

|Name|Remark|
|-|-|
|ClipLeft|Keeps the last characters. This is the default.|
|ClipRight|Keeps the first characters.|
|Dashes|Shows dashes on all digits.|
|Error|Shows `Err`. With fewer than 3 digits, shows dashes.|

## SevenSegmentDisplayDigit

A single digit that can be used on its own.

| Property | Default | Description |
| --- | --- | --- |
| `Value` | `-1` | `0` to `15` shows a hexadecimal digit, `16` shows a dash, other values are blank. |
| `Mask` | `-1` | Lights segments directly: a=1, b=2, c=4, d=8, e=16, f=32, g=64. When it is `0` or more, `Value` is ignored. |
| `ShowDecimalPoint` | `false` | Shows the decimal point. |
| `ShowColon` | `false` | Shows the colon. |

It also has `OnBrush`, `OffBrush`, `Slant`, `GlowRadius` and `FadeDuration`.

## Customization

The control styles are `DefaultSevenSegmentDisplayStyle` and `DefaultSevenSegmentDisplayDigitStyle`. These theme resources can be overridden: `SevenSegmentDisplayBackground`, `SevenSegmentDisplayBorderBrush`, `SevenSegmentDisplaySegmentOnBrush` and `SevenSegmentDisplaySegmentOffBrush`.

## Example

```xml
<dev:SevenSegmentDisplay Height="160"
                         DigitCount="6"
                         Text="12.3456" />

<dev:SevenSegmentDisplay Height="160"
                         FadeDuration="0:0:0.25"
                         GlowRadius="12"
                         OverflowMode="Dashes"
                         Slant="10"
                         Text="HELLO" />
```

### Clock

```xml
<dev:SevenSegmentDisplay x:Name="ClockDisplay"
                         Height="120"
                         BlinkColons="True"
                         DigitCount="6" />
```

```csharp
private readonly DispatcherTimer _timer = new() { Interval = TimeSpan.FromMilliseconds(250) };

public MainPage()
{
    InitializeComponent();

    _timer.Tick += (s, e) => ShowTime();
    Loaded += (s, e) => _timer.Start();
    Unloaded += (s, e) => _timer.Stop();
}

private void ShowTime()
{
    ClockDisplay.Text = DateTime.Now.ToString("HH:mm:ss", CultureInfo.InvariantCulture);
}
```

![SevenSegmentDisplay](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/SevenSegmentDisplay.gif)

# Demo
you can run [demo](https://github.com/Ghost1372/DevWinUI) and see this feature.
