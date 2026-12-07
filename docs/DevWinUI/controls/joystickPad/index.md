---
title: JoystickPad
---

`JoystickPad` is a virtual joystick. A round base holds a thumb that you drag with the pointer or move with the keyboard. The control gives you live `X`, `Y`, `Magnitude` and `Angle` values. It has an analog mode and two snapping modes (four-way and eight-way), a dead zone, and a spring animation that brings the thumb back to the center.

The control is always a square. It uses the smaller side of the space it gets, and when the space is not limited it uses `160`. Its default style sets a minimum size of `96 × 96`.

## Property

The following are dependency properties and can be set in XAML or through bindings. Defaults are shown where useful.

### Behavior

| Property | Default | Description |
| --- | --- | --- |
| `Mode` | `Analog` | How the position of the thumb is turned into `X` and `Y`. See [JoystickPadMode](#joystickpadmode). |
| `DeadZone` | `0.1` | The part of the travel, from `0` to `0.9`, where the output stays `0`. Values outside this range are clamped. |
| `ReturnToCenter` | `true` | The thumb springs back to the center when you let go. When it is `false`, the thumb stays where you leave it. |

> [!NOTE]
> The output is not `0` right after the dead zone. The distance outside the dead zone is scaled back to the range from `0` to `1`, so the value grows smoothly from `0`.

### Spring

| Property | Default | Description |
| --- | --- | --- |
| `SpringStiffness` | `200` | How strong the spring pulls the thumb to the center. A higher value is faster. Values below `1` are treated as `1`. |
| `SpringDamping` | `12` | How fast the movement of the spring is slowed down. A lower value is bouncier. Values below `0` are treated as `0`. |

The spring runs while the thumb is not at the center, and it stops when the thumb is at the center and no longer moving.

### Appearance

| Property | Default | Description |
| --- | --- | --- |
| `ThumbSizeRatio` | `0.4` | Size of the thumb compared to the size of the base, from `0.1` to `0.8`. Values outside this range are clamped. |
| `ThumbBrush` | `null` | The fill of the thumb. The default style sets it to `JoystickPadThumbBackground`. |
| `ShowAxes` | `true` | Shows the horizontal and vertical lines on the base. |
| `ShowDeadZoneRing` | `true` | Shows a dashed ring that marks the dead zone. The ring is hidden when `DeadZone` is `0`. |

### Read-only members

These properties can be read and bound, but they can only be set by the control.

| Property | Default | Description |
| --- | --- | --- |
| `X` | `0` | Horizontal output, from `-1` (left) to `1` (right). |
| `Y` | `0` | Vertical output, from `-1` (down) to `1` (up). `Y` is positive when the stick is pushed up. |
| `Magnitude` | `0` | How far the stick is pushed, from `0` to `1`. In `FourWay` and `EightWay` mode it is `1` outside the dead zone. |
| `Angle` | `0` | Direction in degrees, from `0` to less than `360`. `0` is right and `90` is up. It is `0` when `Magnitude` is `0`. |
| `IsActive` | `false` | `true` while the user holds the thumb with the pointer or presses a movement key. |

## Methods

|Name|Remark|
|-|-|
|Recenter(bool animate = true)|Moves the thumb back to the center. With `true` the thumb springs back, even when `ReturnToCenter` is `false`. With `false` the thumb jumps to the center. It does nothing while the user is dragging the thumb.|

## Events

| Event | Event data | When it is raised |
| --- | --- | --- |
| `ValueChanged` | `Vector2` (`X`, `Y`) | The output has changed. It is raised only when `X` or `Y` is different from before, so a move inside the dead zone does not raise it. When it is raised, `X`, `Y`, `Magnitude` and `Angle` are already updated. The handler type is `TypedEventHandler<JoystickPad, Vector2>`. |
| `InteractionStarted` | `EventArgs` | `IsActive` became `true`: the user pressed the pad with the pointer or pressed a movement key. The handler type is `EventHandler`. |
| `InteractionEnded` | `EventArgs` | `IsActive` became `false`: the user released the pointer and all movement keys. With `ReturnToCenter`, the thumb springs back after this. The handler type is `EventHandler`. |

> [!NOTE]
> `Vector2` is `System.Numerics.Vector2`. Add `using System.Numerics;` to your code file.

## Enums

### JoystickPadMode

|Name|Remark|
|-|-|
|Analog|`X` and `Y` follow the thumb freely. `Magnitude` goes from `0` to `1`. This is the default.|
|FourWay|Outside the dead zone, the direction snaps to up, down, left or right. `Magnitude` is `1`.|
|EightWay|Outside the dead zone, the direction snaps to one of eight directions: the four above and the diagonals. `Magnitude` is `1`.|

In `FourWay` and `EightWay` mode, `X` and `Y` are a unit vector (for example `0.707107, 0.707107` for the up-right diagonal). The thumb itself still follows the pointer. Only the output is snapped.

## Interaction

- Press with the left mouse button inside the round base and drag to move the thumb. Touch and pen also work. A press outside the circle is ignored.
- The thumb cannot leave the base. When the pointer goes further, the thumb stays at the edge.
- The pointer is captured while dragging, so the thumb keeps following when the pointer leaves the control.
- The mouse cursor over the control is a hand.

## Accessibility

- The control is a tab stop. It shows a focus color on the base ring when it has keyboard focus. The control has no automation peer of its own.
- Its default automation name is `Joystick` and its help text is `Use the arrow keys or W, A, S, D to move, Home to recenter.` Set `AutomationProperties.Name` or `AutomationProperties.HelpText` to change them.
- When the pad is disabled, the pointer and keys are ignored and the thumb goes back to the center if `ReturnToCenter` is `true`.

### Keyboard

| Key | Action |
| --- | --- |
| `Left` or `A` | Pushes the stick to the left. |
| `Right` or `D` | Pushes the stick to the right. |
| `Up` or `W` | Pushes the stick up. |
| `Down` or `S` | Pushes the stick down. |
| `Home` | Releases all keys and calls `Recenter()`. |

The stick is pushed to the edge while a key is held, and several keys can be held together. A diagonal is scaled so that it has the same length as a straight push. When all keys are released, the thumb springs back if `ReturnToCenter` is `true`. When the control loses focus, the held keys are released.

## Customization

The control style is `DefaultJoystickPadStyle`. The colors can be changed with the properties above, or for the whole app by redefining these theme resources. The `Default`, `Light` and `HighContrast` theme dictionaries all define them.

|Resource|Remark|
|-|-|
|JoystickPadBaseBackground|Fill of the base.|
|JoystickPadBaseBackgroundDisabled|Fill of the base when disabled.|
|JoystickPadBaseBorderBrush|Outline of the base.|
|JoystickPadBaseBorderBrushFocused|Outline of the base when the control has keyboard focus.|
|JoystickPadBaseBorderBrushDisabled|Outline of the base when disabled.|
|JoystickPadAxisBrush|Color of the axis lines.|
|JoystickPadAxisBrushDisabled|Color of the axis lines when disabled.|
|JoystickPadDeadZoneBrush|Color of the dead zone ring.|
|JoystickPadDeadZoneBrushDisabled|Color of the dead zone ring when disabled.|
|JoystickPadThumbBackground|Default of `ThumbBrush`.|
|JoystickPadThumbBackgroundDisabled|Fill of the thumb when disabled.|
|JoystickPadThumbBorderBrush|Outline of the thumb.|
|JoystickPadThumbBorderBrushDisabled|Outline of the thumb when disabled.|

> [!NOTE]
> When the control is disabled, the thumb uses `JoystickPadThumbBackgroundDisabled` and not `ThumbBrush`.

The thumb outline is `1` thick. It is `2` thick when the pointer is over the base and `3` thick while the pad is active.

### Template parts

If you replace the control template, keep these parts so the control keeps working.

|Name|Type|Remark|
|-|-|-|
|PART_Root|FrameworkElement|Receives the pointer input. Its smaller side is the diameter of the base.|
|PART_Container|FrameworkElement|Gets the width and height of the base.|
|PART_Axes|UIElement|Holds the axis lines. Shown or hidden with `ShowAxes`.|
|PART_DeadZoneRing|FrameworkElement|The ring of the dead zone. Its size follows `DeadZone`, and it is shown or hidden with `ShowDeadZoneRing`.|
|PART_Thumb|FrameworkElement|The thumb. Its size follows `ThumbSizeRatio`.|
|PART_ThumbTransform|TranslateTransform|Moves the thumb. It must be the `RenderTransform` of the thumb.|

The visual state groups are `CommonStates` (`Normal`, `PointerOver`, `Active`, `Disabled`) and `FocusStates` (`Unfocused`, `Focused`).

## Example

```xml
<dev:JoystickPad x:Name="Pad"
                 Width="220"
                 Height="220"
                 DeadZone="0.1"
                 Mode="Analog"
                 ReturnToCenter="True"
                 ShowAxes="True"
                 ShowDeadZoneRing="True"
                 SpringDamping="12"
                 SpringStiffness="200"
                 ThumbSizeRatio="0.4" />

<!-- Live values are available as bindable properties: X, Y, Magnitude, Angle, IsActive -->
<TextBlock>
    <Run Text="X " />
    <Run Text="{x:Bind Pad.X, Mode=OneWay}" />
    <Run Text=" Y " />
    <Run Text="{x:Bind Pad.Y, Mode=OneWay}" />
</TextBlock>
```

Use the stick to move something every frame. `Y` is positive when the stick is pushed up, so it is subtracted for screen coordinates.

```csharp
private const double Speed = 180;
private long _last = Stopwatch.GetTimestamp();
private double _x = 160;
private double _y = 110;

private void OnRendering(object? sender, object e)
{
    var now = Stopwatch.GetTimestamp();
    var dt = Math.Min((now - _last) / (double)Stopwatch.Frequency, 0.05);
    _last = now;

    _x = Math.Clamp(_x + Pad.X * Speed * dt, 10, Arena.Width - 10);
    _y = Math.Clamp(_y - Pad.Y * Speed * dt, 10, Arena.Height - 10);

    Canvas.SetLeft(Dot, _x - 10);
    Canvas.SetTop(Dot, _y - 10);
}

// Subscribe while the page is loaded.
Loaded += (s, e) => CompositionTarget.Rendering += OnRendering;
Unloaded += (s, e) => CompositionTarget.Rendering -= OnRendering;
```

### Change the behavior from code

```csharp
Pad.Mode = JoystickPadMode.EightWay;
Pad.DeadZone = 0.15;
Pad.ReturnToCenter = false;
Pad.ThumbBrush = new SolidColorBrush(Colors.SeaGreen);

// Put the thumb back in the middle (pass false to skip the animation).
Pad.Recenter();
```

### Four-way and eight-way

`FourWay` snaps to up, down, left and right. `EightWay` adds the diagonals.

```xml
<dev:JoystickPad x:Name="FourWayPad"
                 Width="160"
                 Height="160"
                 Mode="FourWay"
                 ValueChanged="FourWayPad_ValueChanged" />

<dev:JoystickPad x:Name="EightWayPad"
                 Width="160"
                 Height="160"
                 Mode="EightWay"
                 ValueChanged="EightWayPad_ValueChanged" />
```

```csharp
private static string Direction(Vector2 value)
{
    const float threshold = 0.3f;

    var vertical = value.Y > threshold ? "Up" : value.Y < -threshold ? "Down" : "";
    var horizontal = value.X > threshold ? "Right" : value.X < -threshold ? "Left" : "";
    var text = $"{vertical} {horizontal}".Trim();

    return text.Length == 0 ? "Center" : text;
}

private void FourWayPad_ValueChanged(JoystickPad sender, Vector2 value)
{
    FourWayText.Text = Direction(value);
}

private void EightWayPad_ValueChanged(JoystickPad sender, Vector2 value)
{
    EightWayText.Text = Direction(value);
}
```

### Events

```xml
<dev:JoystickPad x:Name="EventPad"
                 Width="180"
                 Height="180"
                 InteractionEnded="EventPad_InteractionEnded"
                 InteractionStarted="EventPad_InteractionStarted"
                 ValueChanged="EventPad_ValueChanged" />

<Button Click="Recenter_Click"
        Content="Recenter" />
```

```csharp
private void EventPad_InteractionStarted(object? sender, EventArgs e)
{
    // The user touched or pressed the pad.
}

private void EventPad_InteractionEnded(object? sender, EventArgs e)
{
    // The user let go. With ReturnToCenter the thumb now springs back.
}

private void EventPad_ValueChanged(JoystickPad sender, Vector2 value)
{
    // value.X and value.Y are between -1 and 1.
    Debug.WriteLine($"{value.X:0.00}, {value.Y:0.00}");
}

private void Recenter_Click(object sender, RoutedEventArgs e)
{
    EventPad.Recenter();
}
```

### Two sticks

Both sticks can share one handler. Read the `X` and `Y` of each pad directly.

```xml
<Grid ColumnDefinitions="Auto,*,Auto"
      ColumnSpacing="24">
    <dev:JoystickPad x:Name="MovePad"
                     Width="170"
                     Height="170"
                     ValueChanged="DualPad_ValueChanged" />

    <TextBlock x:Name="DualText"
               Grid.Column="1"
               HorizontalAlignment="Center"
               VerticalAlignment="Center" />

    <dev:JoystickPad x:Name="LookPad"
                     Grid.Column="2"
                     Width="170"
                     Height="170"
                     ThumbBrush="{ThemeResource SystemFillColorCautionBrush}"
                     ValueChanged="DualPad_ValueChanged" />
</Grid>
```

```csharp
private void DualPad_ValueChanged(JoystickPad sender, Vector2 value)
{
    DualText.Text = $"Move: {MovePad.X:0.00}, {MovePad.Y:0.00}   Look: {LookPad.X:0.00}, {LookPad.Y:0.00}";
}
```

### Spring feel

A higher stiffness is faster, and a lower damping is bouncier. Without `ReturnToCenter`, the thumb stays where you leave it.

```xml
<dev:JoystickPad Width="150"
                 Height="150"
                 SpringDamping="20"
                 SpringStiffness="400" />

<dev:JoystickPad Width="150"
                 Height="150"
                 SpringDamping="4"
                 SpringStiffness="120" />

<dev:JoystickPad Width="150"
                 Height="150"
                 ReturnToCenter="False"
                 ShowAxes="False"
                 ThumbSizeRatio="0.3" />
```

![JoystickPad](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/JoystickPad.gif)

# Demo
you can run [demo](https://github.com/Ghost1372/DevWinUI) and see this feature.
