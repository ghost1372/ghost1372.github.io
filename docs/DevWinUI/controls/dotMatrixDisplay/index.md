---
title: DotMatrixDisplay
---

`DotMatrixDisplay` is an LED board that is 8 dots high. It shows text with colors and icons, a queue of messages, or a bitmap, with several animations and LED looks.

The height follows the width: the control keeps the ratio of `Columns` x 8 dots.

## Property

### Content

| Property | Default | Description |
| --- | --- | --- |
| `Text` | `""` | The text to show. |
| `IsMarkupEnabled` | `true` | Reads color and icon tags. See [Markup](#markup). |
| `Messages` | empty | A queue of strings that are shown one after another. When it is not empty, `Text` is ignored. This is a read-only collection property, not a dependency property. |
| `BitmapSource` | `null` | A `Uri` of an image (app package or file). It is scaled to 8 pixels high and shown instead of text. |
| `BitmapThreshold` | `0.35` | Pixels darker than this (`0` to `1`) stay off. |
| `UseBitmapColors` | `true` | Uses the colors of the image instead of `OnBrush`. |

### Animation

| Property | Default | Description |
| --- | --- | --- |
| `Animation` | `Scroll` | See [DotMatrixDisplayAnimation](#dotmatrixdisplayanimation). |
| `IsScrolling` | `true` | Plays the animation. When `false`, the start of the content is shown still. |
| `Speed` | `12` | Animation steps (columns when scrolling) per second. |
| `Direction` | `RightToLeft` | Scroll direction. In `VerticalSlide`, `RightToLeft` slides up and `LeftToRight` slides down. |
| `Loop` | `true` | Repeats. When `false`, the board is blank after the animation ends. |
| `Gap` | `0` | Extra empty steps between repeats (`Scroll`, `Typewriter`, `VerticalSlide`). |
| `HoldTime` | `1.5` | Seconds the content stays still (all animations except `Scroll`). |
| `StaticAlignment` | `Left` | Alignment of content that is narrower than the board, when it is not moving sideways. |

### Interaction

| Property | Default | Description |
| --- | --- | --- |
| `PauseOnPointerOver` | `false` | Pauses while the pointer is over the board. |
| `IsInteractive` | `false` | A click or tap pauses and resumes, and dragging moves the content. |

### Look

| Property | Default | Description |
| --- | --- | --- |
| `Columns` | `40` | Number of dot columns, from `1` to `512`. |
| `LedShape` | `Circle` | See [DotMatrixDisplayLedShape](#dotmatrixdisplayledshape). |
| `OnBrush` | amber | Color of lit LEDs. Use a `SolidColorBrush`. |
| `OffBrush` | faint gray | Color of unlit LEDs. Use a `SolidColorBrush`. |
| `IsGlowEnabled` | `true` | Draws a glow around lit LEDs. |
| `Brightness` | `1` | From `0` to `1`. |
| `Afterglow` | `0` | Seconds an LED takes to fade out. |
| `EdgeFade` | `0` | Number of columns that fade at each edge. |
| `IsInverted` | `false` | Swaps lit and unlit LEDs. |

## Markup

|Tag|Remark|
|-|-|
|{red} {green} {blue} {cyan} {yellow} {amber} {orange} {magenta} {white}|Sets the color of the following text.|
|{#RRGGBB}|Sets a custom color.|
|{/}|Goes back to `OnBrush`.|
|{icon:name}|Shows an icon: `heart`, `star`, `smile`, `sad`, `up`, `down`, `left`, `right`, `check`, `cross`, `bell`, `bolt`.|

The font covers ASCII and many accented Latin letters and symbols. Other characters are shown as `?`.

> [!TIP]
> In XAML, a value that starts with `{` must be escaped with `{}`, for example `Text="{}{red}Alert"`.

## Methods

|Name|Remark|
|-|-|
|Restart()|Starts the current content again.|
|SetBitmap(byte[])|Shows raw columns instead of text. One byte per column, bit 0 is the top row.|
|ClearBitmap()|Removes the bitmap and goes back to text.|
|RegisterIcon(string name, params string[] rows)|Static. Adds an icon for `{icon:name}`. Each string is a row (at most 8) and `#` is a lit LED. Register it before setting the text.|

## Events

| Event | Event data | When it is raised |
| --- | --- | --- |
| `MessageChanged` | `int` | The next item of `Messages` is shown. The data is its index. |
| `LoopCompleted` | `EventArgs` | The content, or the whole queue, has played once. |
| `ScrollCompleted` | `EventArgs` | The animation ended while `Loop` is `false`. |

## Enums

### DotMatrixDisplayAnimation

|Name|Remark|
|-|-|
|Scroll|The content moves across the board. This is the default.|
|Typewriter|The content appears column by column.|
|Blink|The content blinks, split into pages at word breaks when it is too wide.|
|VerticalSlide|Pages slide in, hold and slide out vertically.|
|PingPong|The content moves back and forth.|

### DotMatrixDisplayScrollDirection

|Name|Remark|
|-|-|
|RightToLeft|Default.|
|LeftToRight|Moves the other way.|

### DotMatrixDisplayLedShape

|Name|Remark|
|-|-|
|Circle|Default.|
|Square|Square dots.|
|RoundedSquare|Square dots with rounded corners.|

## Customization

The control style is `DefaultDotMatrixDisplayStyle`. These theme resources can be overridden:

- `DotMatrixDisplayScrollingBackground`
- `DotMatrixDisplayScrollingBorderBrush` (also `PointerOver`, `Pressed`)
- `DotMatrixDisplayScrollingOnBrush`, `DotMatrixDisplayScrollingOffBrush`

## Example

```xml
<dev:DotMatrixDisplay Columns="48"
                      Speed="14"
                      Text="{}{icon:heart} {green}Hello{/} from {cyan}WinUI 3{/}" />
```

### Message queue

```xml
<dev:DotMatrixDisplay x:Name="Board"
                      Animation="Typewriter"
                      Columns="48"
                      MessageChanged="Board_MessageChanged" />
```

```csharp
Board.Messages.Add("{icon:check} {green}Build passed{/}");
Board.Messages.Add("{icon:cross} {red}Deploy failed{/}");

private void Board_MessageChanged(object? sender, int index)
{
    StatusText.Text = $"Message {index + 1} of {Board.Messages.Count}";
}
```

### Custom icon

```csharp
DotMatrixDisplay.RegisterIcon("box",
    "#####",
    "#...#",
    "#...#",
    "#...#",
    "#####");

Board.Text = "{icon:box} Package";
```

![DotMatrixDisplay](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/Win2d/DotMatrixDisplay.gif)

# Demo
you can run [demo](https://github.com/Ghost1372/DevWinUI) and see this feature.
