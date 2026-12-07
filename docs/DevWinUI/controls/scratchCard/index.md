---
title: ScratchCard
---

`ScratchCard` hides its content under a cover that the user scratches away with the mouse, a finger or a pen. Anything you put inside the control is the hidden content. When enough of the cover is gone, the card reveals everything, optionally with a bounce and confetti. The cover can be a silver foil, a noisy texture, a pattern or your own image, and the card can also be revealed or reset from code.

## Property

The following are dependency properties and can be set in XAML or through bindings. Defaults are shown where useful.

### Content

| Property | Default | Description |
| --- | --- | --- |
| `RevealContent` | `null` | The content that is hidden under the cover. This is the content property, so it can be written directly inside the control in XAML. |
| `HintText` | `SCRATCH HERE` | The text shown on top of the cover until the user starts scratching. Set it to an empty string to hide it. |

### Cover

| Property | Default | Description |
| --- | --- | --- |
| `CoverBrush` | theme resource | The color of the cover. See the note below. The default style uses the theme resource `ScratchCardCoverBrush`. |
| `CoverStyle` | `Foil` | The look of the cover. See [ScratchCardCoverStyle](#scratchcardcoverstyle). |
| `CoverImageUri` | `null` | The address of an image to use as the cover, for example `ms-appx:///Assets/Cover.png`. The image is scaled to cover the whole card and is cropped in the middle, so its aspect ratio is kept. While an image is used, `CoverStyle` and `CoverBrush` no longer paint the cover. Set it back to `null` to use the style again. |

> [!NOTE]
> Only `SolidColorBrush` and gradient brushes can be used for `CoverBrush`. For a gradient, the average of its stops is used. With any other brush, or no brush, the `Foreground` of the control is used instead.

### Scratching

| Property | Default | Description |
| --- | --- | --- |
| `BrushSize` | `24` | The diameter of the scratch brush, in pixels. |
| `RevealThreshold` | `0.55` | The part of the card that has to be cleared before it is revealed, from `0` to `1`. It is only used when `AutoReveal` is `true`. |
| `AutoReveal` | `true` | Reveals the card as soon as `ScratchProgress` reaches `RevealThreshold`. Set it to `false` to reveal only with `Reveal()`. |
| `AllowKeyboardReveal` | `true` | Lets the user reveal the card with `Enter` or `Space` while the card has the focus. When it is `false` the card is not a tab stop. |

### Reveal effects

| Property | Default | Description |
| --- | --- | --- |
| `RevealEffect` | `None` | The animation that plays when the card is revealed. See [ScratchCardRevealEffects](#scratchcardrevealeffects). |
| `ConfettiCount` | `80` | The number of confetti pieces. |
| `ConfettiBrush` | theme resource | The colors of the confetti. The default style uses the theme resource `ScratchCardConfettiBrush`. |

### Read-only members

| Property | Description |
| --- | --- |
| `IsRevealed` | `true` once the card is revealed. It stays `true` until `Reset()` is called. |
| `ScratchProgress` | The part of the cover that is cleared, from `0` to `1`. It is `1` after `Reveal()`. |

Both can be used in bindings, for example to show a progress bar.

## Methods

|Name|Remark|
|-|-|
|Reset()|Puts the cover back, sets `IsRevealed` to `false` and `ScratchProgress` to `0`, and raises `CardReset`.|
|Reveal(bool animate = true)|Reveals the card now. With `false` there is no fade and no `RevealEffect`. It does nothing when the card is already revealed.|

## Events

| Event | Event data | When it is raised |
| --- | --- | --- |
| `ScratchStarted` | `object` | The first stroke on the card. |
| `ProgressChanged` | `double` | Whenever `ScratchProgress` changes: while the user scratches, with `1` after `Reveal()` and with `0` after `Reset()`. The value is the new progress, from `0` to `1`. It is raised often while scratching, so avoid heavy work in the handler. |
| `Revealed` | `object` | The card was revealed, either because the threshold was reached with `AutoReveal`, because of the keyboard, or because `Reveal()` was called. |
| `CardReset` | `object` | `Reset()` was called. |

All events use `TypedEventHandler<ScratchCard, ...>`, so the first parameter of a handler is the `ScratchCard` itself.

## Enums

### ScratchCardCoverStyle

|Name|Remark|
|-|-|
|Foil|A foil in the color of `CoverBrush`, with a soft diagonal sheen and a fine grain. This is the default.|
|Noise|A rough, grainy surface in the color of `CoverBrush`, with small specks.|
|Pattern|A patterned surface in the color of `CoverBrush`, with a gift box drawn in the middle.|

### ScratchCardRevealEffects

This is a `[Flags]` enum, so the values can be combined.

|Name|Remark|
|-|-|
|None|No effect. This is the default.|
|Bounce|The card shrinks a little and bounces back to its full size when it is revealed.|
|Confetti|Confetti bursts from the middle of the card and falls down when it is revealed.|
|BounceAndConfetti|Both effects. It is the same as `Bounce \| Confetti`.|

> [!NOTE]
> The effects only play when the card is revealed with animation. `Reveal(false)` skips them.

## Behavior

- **Scratching:** the mouse needs the left button. Touch and pen work as well. A stroke starts when the pointer is pressed on the card and ends when it is released, so you can scratch over several strokes.
- **Hint:** the hint is shown until the first stroke. It is hidden after that, and it never comes back until `Reset()`.
- **Revealing:** after the card is revealed, it can no longer be scratched. The cursor returns to normal and the card is no longer a tab stop.
- **Keyboard:** when the card itself has the focus, `Enter` or `Space` reveals it, unless `AllowKeyboardReveal` is `false`.
- **Resizing:** the cover is drawn for the current size of the card. When the card is resized, the cover is drawn again and the part that was already scratched is kept.
- **Disabled:** a disabled card cannot be scratched.

> [!WARNING]
> The hidden content is part of the visual tree even while it is covered. Do not put secrets in it that must not be readable by tools like screen readers or UI inspectors. For a real prize, set `RevealContent` after the user has revealed the card, or in the `Revealed` event.

## Accessibility

- The control is exposed with the class name `ScratchCard`.
- Its name is built from the state of the card: `Scratch card`, followed by `HintText`, and `Press Enter to reveal` when `AllowKeyboardReveal` is `true`. After the card is revealed the name is `Scratch card, revealed`. Set `AutomationProperties.Name` to use your own name.
- The keyboard reveal makes the card usable without a pointing device. Keep `AllowKeyboardReveal` on unless there is a reason not to.

## Customization

The colors can be overridden by redefining these theme resources. The control style is `DefaultScratchCardStyle`.

|Resource|Remark|
|-|-|
|ScratchCardCoverBrush|The default `CoverBrush`. It is `#FFC0C0C8` in the default and dark theme, and `#FFB8B8C2` in the light theme.|
|ScratchCardHintOnLightForeground|Color of the hint on a light cover.|
|ScratchCardHintOnDarkForeground|Color of the hint on a dark cover.|
|ScratchCardConfettiBrush|The default `ConfettiBrush`, a gradient.|

The hint switches between the two foregrounds by looking at the brightness of the cover (or of the cover image). In high contrast mode the cover and the hint use the system button colors and the confetti uses the system highlight colors.

The template needs these parts: `PART_RootGrid` (`Grid`), `PART_CoverImage` (`Image`) and `PART_ConfettiCanvas` (`Canvas`). It also uses `PART_ContentHost` (the content) and `PART_HintBlock` (the hint). The visual state groups are `CommonStates` (`Normal`, `Disabled`), `RevealStates` (`Covered`, `Revealed`), `RevealEffectStates` (`NoEffect`, `Bounce`), `HintStates` (`HintVisible`, `HintHidden`) and `HintToneStates` (`LightCover`, `DarkCover`).

## Example

```xml
<!-- Anything you put inside the card is the hidden content. -->
<dev:ScratchCard x:Name="Demo"
                 Width="420"
                 Height="260"
                 AllowKeyboardReveal="True"
                 AutoReveal="True"
                 BrushSize="24"
                 CoverBrush="Silver"
                 CoverStyle="Foil"
                 HintText="SCRATCH HERE"
                 RevealEffect="BounceAndConfetti"
                 RevealThreshold="0.55">
    <Grid Background="{ThemeResource AccentFillColorDefaultBrush}">
        <StackPanel HorizontalAlignment="Center"
                    VerticalAlignment="Center"
                    Spacing="2">
            <TextBlock HorizontalAlignment="Center"
                       FontSize="28"
                       FontWeight="SemiBold"
                       Text="YOU WIN!" />
            <TextBlock HorizontalAlignment="Center"
                       FontSize="72"
                       FontWeight="Bold"
                       Text="$100" />
        </StackPanel>
    </Grid>
</dev:ScratchCard>

<!-- IsRevealed and ScratchProgress (0 to 1) are bindable. -->
<ProgressBar Maximum="1"
             Minimum="0"
             Value="{x:Bind Demo.ScratchProgress, Mode=OneWay}" />
```

### Events

```xml
<dev:ScratchCard x:Name="EventCard"
                 Width="260"
                 Height="160"
                 CardReset="EventCard_CardReset"
                 CoverBrush="Goldenrod"
                 ProgressChanged="EventCard_ProgressChanged"
                 Revealed="EventCard_Revealed"
                 ScratchStarted="EventCard_ScratchStarted">
    <Grid Background="{ThemeResource SystemFillColorSuccessBackgroundBrush}">
        <TextBlock HorizontalAlignment="Center"
                   VerticalAlignment="Center"
                   FontSize="28"
                   FontWeight="Bold"
                   Text="WINNER" />
    </Grid>
</dev:ScratchCard>

<Button Click="EventCardReset_Click"
        Content="Reset" />
```

```csharp
private void EventCard_ScratchStarted(ScratchCard sender, object args)
{
    // The first stroke on the card.
}

private void EventCard_ProgressChanged(ScratchCard sender, double progress)
{
    // 0 to 1. Raised while scratching, so avoid heavy work here.
}

private void EventCard_Revealed(ScratchCard sender, object args)
{
    // The threshold was reached (with AutoReveal) or Reveal() was called.
}

private void EventCard_CardReset(ScratchCard sender, object args)
{
    // Reset() was called.
}

private void EventCardReset_Click(object sender, RoutedEventArgs e)
{
    EventCard.Reset();
}
```

### Set everything from code

```csharp
// Cover appearance
Demo.CoverStyle = ScratchCardCoverStyle.Noise;      // Foil, Noise or Pattern
Demo.CoverBrush = new SolidColorBrush(Colors.Goldenrod);
Demo.HintText = "SCRATCH HERE";

// Use an image as the cover instead of a style.
Demo.CoverImageUri = new Uri("ms-appx:///Assets/AppIcon.png");
Demo.CoverImageUri = null;                          // back to the style

// Scratching
Demo.BrushSize = 32;
Demo.RevealThreshold = 0.5;                         // part of the card to clear before it reveals
Demo.AutoReveal = true;                             // false: reveal only with Reveal()

// Reveal effects can be combined.
Demo.RevealEffect = ScratchCardRevealEffects.Bounce | ScratchCardRevealEffects.Confetti;
Demo.ConfettiCount = 120;

// Reveal now (pass false to skip the animation and effects) or start over.
Demo.Reveal();
Demo.Reveal(false);
Demo.Reset();
```

![ScratchCard](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/ScratchCard.gif)

# Demo
you can run [demo](https://github.com/Ghost1372/DevWinUI) and see this feature.
