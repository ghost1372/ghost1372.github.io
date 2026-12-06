---
title: TypingIndicator
---

`TypingIndicator` is the animated "someone is typing…" indicator used in chat apps. A row of dots plays an animation inside an optional speech bubble, with an optional text label next to them. The animation, the shape of the dots and of the bubble, the speed and the number of repeats can all be changed.

## Property

The following are dependency properties and can be set in XAML or through bindings. Defaults are shown where useful.

### Animation

| Property | Default | Description |
| --- | --- | --- |
| `IsActive` | `true` | Runs the animation. When it is `false` the animation stops. See also `HideWhenInactive`. |
| `AnimationKind` | `Bounce` | The animation played by the dots. See [TypingIndicatorAnimation](#typingindicatoranimation). |
| `CycleDuration` | `1100 ms` | Length of one animation cycle. Values below `200 ms` are treated as `200 ms`. |
| `StaggerDelay` | `150 ms` | Delay between the start of one dot and the start of the next, which gives the wave effect. |
| `BounceHeight` | `6` | How far a dot moves, in pixels, for `Bounce`, `Wave` (up and down) and `Swing` (left and right). |
| `RepeatCount` | `0` | Number of cycles to play. `0` repeats forever. With a positive number, the animation stops after that many cycles, `IsActive` becomes `false` and `Completed` is raised. |
| `RespectSystemAnimations` | `true` | Does not animate when animations are turned off in Windows settings. Set it to `false` to always animate. |
| `HideWhenInactive` | `false` | Collapses the whole control while `IsActive` is `false`. |

### Dots

| Property | Default | Description |
| --- | --- | --- |
| `DotCount` | `3` | Number of dots, from `1` to `12`. Values outside that range are limited. |
| `DotSize` | `8` | Width and height of a dot. Values below `1` are treated as `1`. |
| `DotSpacing` | `5` | Space between the dots. |
| `DotShape` | `Circle` | Shape of the dots. See [TypingDotShape](#typingdotshape). |
| `DotBrush` | `TypingIndicatorDotBrush` | Fill brush of the dots. |

### Bubble

| Property | Default | Description |
| --- | --- | --- |
| `ShowBubble` | `true` | Shows the bubble behind the dots and the text. When it is `false` the bubble and its padding are removed. |
| `BubbleShape` | `TailBottomLeft` | Shape of the bubble. See [TypingBubbleShape](#typingbubbleshape). |
| `BubbleRadius` | `18` | Corner radius of the rounded corners of the bubble. |
| `TailRadius` | `4` | Corner radius of the "tail" corner of the bubble. It is also the corner radius of every corner for the `Rectangle` shape. |
| `BubblePadding` | `16,14,16,14` | Space between the edge of the bubble and its content. |

### Text

| Property | Default | Description |
| --- | --- | --- |
| `Text` | `""` | A label shown next to the dots, for example `Alex is typing`. The label is only shown when the text is not empty. |
| `ShowText` | `true` | Allows the text to be shown. Set it to `false` to hide the text but keep the value of `Text`. |
| `TextPlacement` | `Right` | Shows the text on the `Right` or the `Left` of the dots. |
| `TextBrush` | `TypingIndicatorTextBrush` | Foreground brush of the text. |
| `TextFontSize` | `12` | Font size of the text. |

### Read-only members

| Property | Description |
| --- | --- |
| `IsAnimating` | `true` while the animation is really running. It can be `false` while `IsActive` is `true`, for example when the control is not loaded yet or when the system has animations turned off and `RespectSystemAnimations` is `true`. |

> [!NOTE]
> The usual control properties are used by the bubble: `Background`, `BorderBrush` and `BorderThickness` (default `1`). Changing `DotCount`, `DotSize`, `DotShape`, `BounceHeight`, `CycleDuration`, `StaggerDelay`, `AnimationKind` or `RepeatCount` rebuilds the dots and starts the animation again from the beginning.

## Methods

|Name|Remark|
|-|-|
|Start()|Sets `IsActive` to `true`.|
|Stop()|Sets `IsActive` to `false`.|
|Restart()|Starts the animation again from the beginning. It only starts it again while `IsActive` is `true`.|
|Play(int cycles)|Plays the animation for the given number of cycles (at least `1`) and then stops. It sets `RepeatCount`, and starts the animation or restarts it if it is already running. `Completed` is raised when it ends.|

> [!WARNING]
> `Play` changes `RepeatCount` and the new value stays. To return to an endless animation afterwards, set `RepeatCount` back to `0` and call `Start`.

## Events

| Event | Event data | When it is raised |
| --- | --- | --- |
| `IsActiveChanged` | `bool` | `IsActive` has changed. The event data is the new value. |
| `Completed` | `object?` | An animation with a `RepeatCount` above `0` (or started with `Play`) has played all its cycles. `IsActive` is already `false` when the event is raised. |

## Enums

### TypingIndicatorAnimation

|Name|Remark|
|-|-|
|Bounce|Each dot jumps up and comes back down, one after the other. This is the default.|
|Fade|Each dot fades down to a low opacity and back.|
|Wave|Each dot moves smoothly up, back to the middle, down and back again.|
|Pulse|Each dot grows to 1.6 times its size and shrinks back.|
|Blink|Each dot blinks: it drops to a very low opacity for a moment and comes back.|
|Swing|Like `Wave`, but moving left and right.|
|Spin|Each dot makes a full turn. This is easiest to see with `Square`, `Diamond`, `Triangle` or `Star` dots.|
|Flip|Each dot flattens vertically and opens up again.|

### TypingDotShape

|Name|Remark|
|-|-|
|Circle|A circle.|
|Square|A square.|
|RoundedSquare|A square with rounded corners.|
|Diamond|A diamond.|
|Triangle|A triangle pointing up.|
|Star|A five-point star.|

### TypingBubbleShape

|Name|Remark|
|-|-|
|TailBottomLeft|Rounded, with a small corner at the bottom left. This is the default.|
|TailBottomRight|Rounded, with a small corner at the bottom right.|
|TailTopLeft|Rounded, with a small corner at the top left.|
|TailTopRight|Rounded, with a small corner at the top right.|
|Rounded|All four corners use `BubbleRadius`.|
|Pill|Fully rounded ends.|
|Rectangle|All four corners use `TailRadius`.|

### TypingTextPlacement

|Name|Remark|
|-|-|
|Right|The text is shown to the right of the dots.|
|Left|The text is shown to the left of the dots.|

## Accessibility

- The control is exposed as a custom control with the type name `typing indicator`.
- Its name is the value of `Text`, or `Typing` when there is no text, unless you set `AutomationProperties.Name`.
- The control is not a tab stop. The animation stops when the control is unloaded.

## Customization

The colors can be overridden by redefining these theme resources. The control style is `DefaultTypingIndicatorStyle`.

|Resource|Remark|
|-|-|
|TypingIndicatorBackground|Background of the bubble (`CardBackgroundFillColorSecondaryBrush`).|
|TypingIndicatorBorderBrush|Border of the bubble (`CardStrokeColorDefaultBrush`).|
|TypingIndicatorDotBrush|Color of the dots (`TextFillColorSecondaryBrush`).|
|TypingIndicatorTextBrush|Color of the text (`TextFillColorSecondaryBrush`).|

## Example

```xml
<dev:TypingIndicator AnimationKind="Bounce"
                     BubbleShape="TailBottomLeft"
                     CycleDuration="0:0:1.1"
                     DotCount="3"
                     DotShape="Circle"
                     DotSize="8"
                     DotSpacing="5"
                     ShowBubble="True"
                     Text="Alex is typing"
                     TextPlacement="Right" />
```

### Without bubble or text

```xml
<dev:TypingIndicator AnimationKind="Wave"
                     DotCount="5"
                     ShowBubble="False"
                     ShowText="False" />
```

### Other animations and shapes

```xml
<dev:TypingIndicator AnimationKind="Spin" BubbleShape="Pill" DotShape="Star" DotSize="10" />
<dev:TypingIndicator AnimationKind="Pulse" BubbleShape="TailTopRight" DotShape="Diamond" />
<dev:TypingIndicator AnimationKind="Flip" BubbleShape="Rectangle" DotShape="RoundedSquare" />
```

### Show it only while someone is typing

With `HideWhenInactive`, the control takes no space while `IsActive` is `false`, so you can bind `IsActive` to your own state.

```xml
<dev:TypingIndicator HideWhenInactive="True"
                     IsActive="{x:Bind ViewModel.IsOtherUserTyping, Mode=OneWay}"
                     Text="Alex is typing" />
```

### Play a limited number of cycles

```xml
<dev:TypingIndicator x:Name="Indicator"
                     Completed="Indicator_Completed"
                     IsActiveChanged="Indicator_IsActiveChanged"
                     Text="Alex is typing" />
```

```csharp
private void Play_Click(object sender, RoutedEventArgs e)
{
    Indicator.Play(3);
}

private void Restart_Click(object sender, RoutedEventArgs e)
{
    // go back to an endless animation
    Indicator.RepeatCount = 0;
    Indicator.Start();
    Indicator.Restart();
}

private void Indicator_IsActiveChanged(TypingIndicator sender, bool isActive)
{
    StatusText.Text = isActive ? "Typing…" : "Stopped";
}

private void Indicator_Completed(TypingIndicator sender, object? args)
{
    StatusText.Text = "Finished playing";
}
```

![TypingIndicator](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/TypingIndicator.gif)

# Demo
you can run [demo](https://github.com/Ghost1372/DevWinUI) and see this feature.
