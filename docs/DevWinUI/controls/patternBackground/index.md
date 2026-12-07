---
title: PatternBackground
---

`PatternBackground` is a lightweight, Win2D-drawn pattern for the background of a page, a card or a hero section. It has 23 pattern kinds (dots, grids, lines, hexagons, waves, glyphs, your own path and more), a fade mask that hides the pattern toward the edges or the center, a halftone effect, a two-color gradient, and optional animation: drifting, pulsing and following the pointer.

The control is not interactive. Its default style sets `IsHitTestVisible="False"` and `IsTabStop="False"`, and hides it from assistive technology, so put it behind your content in the same `Grid`.

## Usage

Put the control first in a `Grid` and the content after it. The control stretches to fill the `Grid`.

```xml
<Grid Height="300">
    <dev:PatternBackground Pattern="Dots"
                           Spacing="18"
                           FadeMask="Radial"
                           FadeStart="0.15" />

    <TextBlock HorizontalAlignment="Center"
               VerticalAlignment="Center"
               Text="Build something great" />
</Grid>
```

## Property

The following are dependency properties and can be set in XAML or through bindings. Defaults are shown where useful. Every change redraws the pattern.

### Pattern

| Property | Default | Description |
| --- | --- | --- |
| `Pattern` | `Dots` | The kind of pattern. See [PatternBackgroundKind](#patternbackgroundkind). |
| `Spacing` | `24` | The size of one cell of the pattern, in pixels. Values below `4` are treated as `4`. |
| `OffsetX` | `0` | Moves the pattern horizontally, in pixels. |
| `OffsetY` | `0` | Moves the pattern vertically, in pixels. |
| `Seed` | `0` | Changes the random placement of the `Stipple` and `PlusSigns` patterns. The same seed always gives the same result. |

### Shape

| Property | Default | Description |
| --- | --- | --- |
| `DotRadius` | `1.5` | Size of the shapes of the dot based patterns. It is the radius of `Dots`, `StaggeredDots` and `Stipple`, and is multiplied for other patterns: the arm of `Crosses` and `PlusSigns` is twice the value, and the radius of `Rings` is three times the value (limited to fit the cell). |
| `LineThickness` | `1` | Thickness of the lines of the stroked patterns, such as `Grid`, the line patterns, `Hexagons`, `Waves`, `Crosses`, `Rings` and `Zigzag`. It is rounded to whole device pixels, with a minimum of one pixel. |
| `DashLength` | `8` | Length of one dash in `DashedLines`. The gap is `0.6` times the dash. |
| `Glyph` | `✦` | The text that `Glyph` draws in each cell. Can be a character, an emoji or a few letters. |
| `GlyphSize` | `14` | Font size of the glyph. Values below `4` are treated as `4`. |
| `TilePathData` | a four-point star | Path data of the tile that `CustomPath` draws, in the same mini-language as a XAML `Path`. It should be centered on `0,0`. |
| `TileSize` | `14` | Size of the `CustomPath` tile, in pixels. Values below `2` are treated as `2`. |
| `TileFilled` | `true` | Fills the `CustomPath` tile. When it is `false`, only the outline is drawn, using `LineThickness`. |

> [!NOTE]
> The glyph uses `FontFamily` and `FontWeight` of the control. When `FontFamily` is not set, `Segoe UI` is used.

### Colors

| Property | Default | Description |
| --- | --- | --- |
| `PatternBrush` | `PatternBackgroundPatternBrush` | The color of the pattern. When `PatternBrushEnd` is set, this is the start color of the gradient. |
| `PatternBrushEnd` | `null` | The end color of the gradient. See [Gradient](#gradient). |
| `Background` | `PatternBackgroundBackground` | The color behind the pattern. |

> [!NOTE]
> `PatternBrush` and `PatternBrushEnd` must be a `SolidColorBrush`. Any other brush is not drawn. When a brush has an `Opacity`, it is applied to the color. If the pattern is not visible, check that the brush is a solid color with an alpha above `0`.

### Fade

The fade hides the pattern gradually. It is measured by a distance that depends on [FadeMask](#patternbackgroundfademask) and goes from `0` to `1`. The pattern is fully visible up to `FadeStart` and fully hidden from `FadeEnd`, with [FadeCurve](#patternbackgroundfadecurve) shaping the change between the two.

| Property | Default | Description |
| --- | --- | --- |
| `FadeMask` | `Radial` | The direction of the fade. See [PatternBackgroundFadeMask](#patternbackgroundfademask). |
| `FadeCurve` | `Smoothstep` | How the opacity changes between `FadeStart` and `FadeEnd`. See [PatternBackgroundFadeCurve](#patternbackgroundfadecurve). |
| `FadeStart` | `0.3` | The distance where the fade starts. |
| `FadeEnd` | `1` | The distance where the pattern is fully hidden. It is always kept above `FadeStart`. |
| `FadeCenterX` | `0.5` | Horizontal center of the `Radial` and `InverseRadial` masks, from `0` (left) to `1` (right). |
| `FadeCenterY` | `0.5` | Vertical center of the `Radial` and `InverseRadial` masks, from `0` (top) to `1` (bottom). |

For the radial masks, the distance is `0` at the center and `1` at the farthest edge of the control. Because it is measured against each side separately, the fade has the shape of the control, so a wide control gets an ellipse.

> [!NOTE]
> With `FadeMask="None"` the pattern is not faded. `FadeStart`, `FadeEnd` and `FadeCurve` are then only used by the gradient and the halftone effect.

### Halftone

| Property | Default | Description |
| --- | --- | --- |
| `Halftone` | `false` | Instead of becoming transparent, the shapes become smaller as the fade goes on, like a halftone print. It needs a `FadeMask` other than `None`. |

Halftone works with the patterns that draw separate shapes: `Dots`, `StaggeredDots`, `Crosses`, `Rings`, `Stipple`, `PlusSigns`, `Glyph` and `CustomPath`. Other patterns ignore it and fade as usual. Shapes that would be smaller than a tiny size are not drawn.

### Gradient

When `PatternBrushEnd` is set, the pattern is drawn with a gradient of two colors. The color depends on the same distance and curve as the fade: it is `PatternBrush` where the pattern is fully visible, and moves to `PatternBrushEnd` as the fade goes on.

```xml
<dev:PatternBackground FadeMask="Radial"
                       FadeStart="0.2"
                       Pattern="Dots"
                       PatternBrush="#D03B82F6"
                       PatternBrushEnd="#D0A855F7" />
```

### Animation

| Property | Default | Description |
| --- | --- | --- |
| `DriftX` | `0` | Moves the pattern horizontally, in pixels per second. A negative value moves it the other way. |
| `DriftY` | `0` | Moves the pattern vertically, in pixels per second. |
| `PulseMode` | `None` | What the pulse changes. See [PatternBackgroundPulse](#patternbackgroundpulse). |
| `PulsePeriod` | `4` | Seconds for one full pulse. Values below `0.2` are treated as `0.2`. |
| `PulseAmount` | `0.3` | How strong the pulse is, from `0` to `1`. |
| `PauseWhenHidden` | `true` | Stops the animation while the control is out of the visible area or the window is hidden, so it does not use the CPU and GPU for nothing. |

The animation runs only when `DriftX`, `DriftY` or `PulseMode` is set, or while the pointer light is moving. Nothing is drawn per frame otherwise.

With `Opacity`, the opacity of the pattern goes down by up to `PulseAmount` and back. With `FadeRadius`, `FadeStart` and `FadeEnd` grow and shrink together, by up to half of `PulseAmount` in each direction. `Both` does the two at the same time.

### Pointer

| Property | Default | Description |
| --- | --- | --- |
| `FollowPointer` | `false` | Moves the center of the fade to the pointer, like a flashlight. The center moves smoothly, and when the pointer leaves it goes back to `FadeCenterX` and `FadeCenterY`. |
| `PointerSource` | `null` | The element whose pointer events are used. When it is `null`, the parent of the control is used. |

> [!NOTE]
> The control itself does not receive pointer input, so `FollowPointer` listens to its parent. Make sure the parent can be hit, for example by setting `Background="Transparent"` on the `Grid`, or set `PointerSource` to another element.

> [!NOTE]
> `FollowPointer` moves the center of the fade, so use it with `Radial` or `InverseRadial` and a `FadeMask` other than `None`.

## Methods

|Name|Remark|
|-|-|
|Redraw()|Draws the pattern again. It is called for you when a property changes, the theme changes or the size changes.|

## Enums

### PatternBackgroundKind

|Name|Remark|
|-|-|
|Dots|Round dots in a square grid. This is the default.|
|Grid|Horizontal and vertical lines.|
|HorizontalLines|Horizontal lines.|
|VerticalLines|Vertical lines.|
|DiagonalLines|Lines that go from the bottom left to the top right.|
|BackDiagonalLines|Lines that go from the top left to the bottom right.|
|DiagonalGrid|Crossed diagonal lines.|
|Crosses|Small plus signs in a grid. The size follows `DotRadius`.|
|Checkerboard|Filled squares in a checkerboard order.|
|StaggeredDots|Dots in rows that are shifted by half a cell.|
|Hexagons|A honeycomb of hexagon outlines.|
|Triangles|Lines that form a grid of equilateral triangles.|
|Bricks|Brick rows with shifted joints.|
|Waves|Wavy horizontal lines.|
|Rings|Circle outlines in a grid.|
|Stipple|Randomly placed dots. Use `Seed` to change the placement.|
|DashedLines|Horizontal dashed lines. The dash follows `DashLength`.|
|Zigzag|Horizontal rows of zigzag lines.|
|Chevrons|Small chevrons that point up, in a grid.|
|ConcentricSquares|Squares inside squares.|
|PlusSigns|Plus signs with a random placement, changed by `Seed`.|
|Glyph|The text of `Glyph` repeated in a grid.|
|CustomPath|The path of `TilePathData` repeated in a grid.|

### PatternBackgroundFadeMask

|Name|Remark|
|-|-|
|None|No fade. The pattern is drawn with the same strength everywhere.|
|Radial|Fully visible near the center, and fades toward the edges. The center is `FadeCenterX` and `FadeCenterY`. This is the default.|
|InverseRadial|The opposite of `Radial`: hidden near the center and visible toward the edges.|
|Edges|Visible in the middle and fades toward all four edges.|
|TopToBottom|Visible at the top and fades toward the bottom.|
|BottomToTop|Visible at the bottom and fades toward the top.|
|LeftToRight|Visible on the left and fades toward the right.|
|RightToLeft|Visible on the right and fades toward the left.|

### PatternBackgroundFadeCurve

|Name|Remark|
|-|-|
|Smoothstep|A soft start and end. This is the default.|
|Linear|A constant change.|
|EaseIn|Starts slowly and gets faster.|
|EaseOut|Starts fast and gets slower.|
|EaseInOut|Slow at the start and the end, fast in the middle.|
|Step|No fade between the two. The pattern is visible up to the middle of the range and hidden after it.|

### PatternBackgroundPulse

|Name|Remark|
|-|-|
|None|No pulse. This is the default.|
|Opacity|The opacity of the pattern breathes.|
|FadeRadius|The visible area of the fade grows and shrinks.|
|Both|Opacity and fade radius together.|

## Accessibility

The control is a decoration. It is not a tab stop, it does not take pointer input and it has `AutomationProperties.AccessibilityView` set to `Raw`, so screen readers skip it.

## Customization

The control style is `DefaultPatternBackgroundStyle`. The colors can be changed with the properties above, or for the whole app by redefining these theme resources.

|Resource|Remark|
|-|-|
|PatternBackgroundBackground|Default of `Background`. Near black (`#0F1115`) in the dark theme and near white (`#FAFAFA`) in the light theme.|
|PatternBackgroundPatternBrush|Default of `PatternBrush`. A semi-transparent gray-blue in the dark theme and semi-transparent black in the light theme.|
|PatternBackgroundBorderBrush|Default of `BorderBrush`. Transparent, and the window text color in high contrast.|

In high contrast, the background is the system window color and the pattern is the system window text color.

The control also supports `Padding`, `CornerRadius`, `BorderBrush` and `BorderThickness` (`0` by default). The background and border are drawn around the pattern, and `Padding` keeps the pattern away from the edges.

### Template parts

If you replace the control template, keep this part so the control keeps working.

|Name|Type|Remark|
|-|-|-|
|PART_RootGrid|Grid|The control adds the Win2D canvas that draws the pattern to this grid.|

## Example

```xml
<Grid Height="340"
      Background="Transparent">
    <dev:PatternBackground x:Name="Demo"
                           DotRadius="1.5"
                           FadeCurve="Smoothstep"
                           FadeEnd="1"
                           FadeMask="Radial"
                           FadeStart="0.3"
                           Pattern="Dots"
                           Spacing="24" />

    <TextBlock HorizontalAlignment="Center"
               VerticalAlignment="Center"
               IsHitTestVisible="False"
               Style="{StaticResource TitleLargeTextBlockStyle}"
               Text="PatternBackground" />
</Grid>
```

```csharp
// Change the pattern and the fade at runtime.
Demo.Pattern = PatternBackgroundKind.Hexagons;
Demo.FadeMask = PatternBackgroundFadeMask.Edges;
Demo.FadeCurve = PatternBackgroundFadeCurve.EaseInOut;
Demo.Spacing = 28;
```

### Colors and gradient

```csharp
Demo.PatternBrush = new SolidColorBrush(Color.FromArgb(0xD0, 0x3B, 0x82, 0xF6));
Demo.PatternBrushEnd = new SolidColorBrush(Color.FromArgb(0xD0, 0xA8, 0x55, 0xF7));
```

### Patterns

```xml
<dev:PatternBackground FadeMask="Edges"
                       Pattern="Grid"
                       Spacing="24" />

<dev:PatternBackground FadeMask="TopToBottom"
                       Pattern="DiagonalLines"
                       Spacing="12" />

<dev:PatternBackground DashLength="10"
                       FadeMask="TopToBottom"
                       Pattern="DashedLines"
                       Spacing="14" />
```

### Halftone

The shapes become smaller toward the edge of the fade.

```xml
<dev:PatternBackground DotRadius="6"
                       FadeMask="Radial"
                       FadeStart="0"
                       Halftone="True"
                       Pattern="StaggeredDots"
                       Spacing="14" />
```

### Glyph

```xml
<dev:PatternBackground FadeMask="Radial"
                       Glyph="&#x2726;"
                       GlyphSize="14"
                       Pattern="Glyph"
                       Spacing="26" />
```

### Custom path

The path data is centered on `0,0`, and `TileSize` sets its size.

```xml
<dev:PatternBackground FadeMask="Radial"
                       FadeStart="0"
                       Halftone="True"
                       Pattern="CustomPath"
                       Spacing="26"
                       TileSize="20" />
```

```csharp
Demo.Pattern = PatternBackgroundKind.CustomPath;
Demo.TilePathData = "M0,-5 L1.5,-1.5 L5,0 L1.5,1.5 L0,5 L-1.5,1.5 L-5,0 L-1.5,-1.5 Z";
Demo.TileSize = 20;
Demo.TileFilled = true;
```

### Drift

The pattern moves by `DriftX` and `DriftY` pixels per second.

```xml
<dev:PatternBackground DriftX="30"
                       DriftY="12"
                       FadeCenterY="0"
                       FadeMask="Radial"
                       FadeStart="0.1"
                       Pattern="Dots"
                       Spacing="14" />
```

### Pulse

```xml
<dev:PatternBackground DotRadius="2"
                       FadeMask="Radial"
                       FadeStart="0.1"
                       Pattern="Dots"
                       PulseAmount="0.5"
                       PulseMode="Both"
                       PulsePeriod="4"
                       Spacing="14" />
```

### Follow the pointer

The center of the fade follows the mouse over the parent `Grid`.

```xml
<Grid Background="Transparent">
    <dev:PatternBackground DotRadius="3.5"
                           FadeEnd="0.6"
                           FadeMask="Radial"
                           FadeStart="0"
                           FollowPointer="True"
                           Halftone="True"
                           Pattern="Dots"
                           Spacing="14" />
</Grid>
```

To use another element for the pointer:

```csharp
Demo.FollowPointer = true;
Demo.PointerSource = DemoHost;
```

### Hero section

```xml
<Grid Height="300"
      CornerRadius="{StaticResource OverlayCornerRadius}">
    <dev:PatternBackground DotRadius="1.5"
                           FadeMask="Radial"
                           FadeStart="0.15"
                           Pattern="Dots"
                           PulseMode="Opacity"
                           PulsePeriod="6"
                           Spacing="18" />

    <StackPanel MaxWidth="420"
                HorizontalAlignment="Center"
                VerticalAlignment="Center"
                Spacing="12">
        <TextBlock HorizontalAlignment="Center"
                   Style="{StaticResource TitleTextBlockStyle}"
                   Text="Build something great" />
        <Button HorizontalAlignment="Center"
                Content="Get started"
                Style="{StaticResource AccentButtonStyle}" />
    </StackPanel>
</Grid>
```

![PatternBackground](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/Win2d/PatternBackground.gif)

# Demo
you can run [demo](https://github.com/Ghost1372/DevWinUI) and see this feature.
