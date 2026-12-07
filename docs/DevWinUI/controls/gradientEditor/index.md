---
title: GradientEditor
---

`GradientEditor` is an interactive editor for linear gradients. It shows the gradient as a bar with a draggable handle for every color stop. The user can click the bar to add a stop, drag a stop to move it, drag it away from the bar or right-click it to remove it, and click it to change its color in a built-in color picker (with alpha). The angle of the gradient and the smoothness of the color blending can be set, and the result is available as a ready to use `LinearGradientBrush`.

## Property

The following are dependency properties and can be set in XAML or through bindings. Defaults are shown where useful.

### Gradient

| Property | Default | Description |
| --- | --- | --- |
| `Stops` | two stops | The color stops, as an `ObservableCollection<GradientEditorStop>`. The default gradient goes from `#FF5F6D` at `0` to `#FFC371` at `1`. See [GradientEditorStop](#gradienteditorstop). |
| `SelectedStop` | first stop | The stop that is selected. There is always a selected stop while the editor has stops. If the selected stop is removed, the nearest one is selected. |
| `Angle` | `90` | The direction of the gradient in degrees, from `0` to `360`. `0` runs from the bottom to the top, `90` from the left to the right, `180` from the top to the bottom and `270` from the right to the left. Values outside the range are wrapped, so `-90` becomes `270`. |
| `Gradient` | the editor's brush | The result as a `LinearGradientBrush`. See [Gradient and GradientStops](#gradient-and-gradientstops). |
| `GradientStops` | the editor's stops | The result as a `GradientStopCollection`. See [Gradient and GradientStops](#gradient-and-gradientstops). |
| `SmoothInterpolation` | `true` | Blends the colors along a smooth curve through the stops. When it is `false`, colors are blended in straight lines between stops. |
| `GradientChangedCommand` | `null` | A command that runs when the gradient changes. The parameter is the current `LinearGradientBrush`. It only runs when its `CanExecute` returns `true`. |

### Editing

| Property | Default | Description |
| --- | --- | --- |
| `IsAddStopsEnabled` | `true` | Lets the user add a stop by clicking the bar. Existing stops can still be moved and removed. |
| `ShowColorPickerOnClick` | `true` | Opens the color picker when the user clicks a stop. Clicking means pressing and releasing without moving. |
| `MinStops` | `2` | The least number of stops. Removing is refused when the editor has this many stops or fewer. A value below `1` is treated as `1`. |
| `MaxStops` | `int.MaxValue` | The most number of stops. Adding is refused when the editor has this many stops. |
| `SnapStep` | `0` | When it is above `0`, offsets snap to multiples of this value while the user adds or drags a stop. For example, `0.05` snaps to every 5 %. Holding `Shift` while dragging turns the snapping off. |

### Appearance

| Property | Default | Description |
| --- | --- | --- |
| `BarHeight` | `28` | Height of the gradient bar. |
| `BarCornerRadius` | `4` | Corner radius of the gradient bar. |
| `HandleSize` | `16` | Size of the stop handles. |
| `HandleStyle` | `null` | A style for the handles. Its `TargetType` must be `GradientEditorHandle`. See [Customization](#customization). |
| `ColorizeHandles` | `false` | Fills each handle with the color of its stop. |
| `ShowCaption` | `true` | Shows a text under the bar that describes the gradient. |
| `CaptionFormat` | `Linear, {0:0.##}°` | The text of the caption. `{0}` is the angle. If it is `null`, only the angle is shown. |

> [!NOTE]
> A checkerboard is drawn behind the bar so that transparent colors can be seen. The control has a minimum width of `160`. When the control is disabled, the user cannot change anything.

## Gradient and GradientStops

`Gradient` and `GradientStops` are the output of the editor. They always hold the editor's own objects, which are updated in place when anything changes, so you can bind them to the `Fill` of a shape:

```xml
<Rectangle Fill="{x:Bind Editor.Gradient, Mode=OneWay}" />
```

You can also use them to load a gradient. If you set `Gradient` to a `LinearGradientBrush`, or `GradientStops` to a `GradientStopCollection`, the stops are copied into the editor (sorted by offset) and the property keeps pointing to the editor's own object. Setting `Gradient` also copies the angle from the start and end points of the brush. Setting `GradientStops` leaves the angle as it is. An empty collection is ignored.

When `SmoothInterpolation` is `true`, the brush contains 11 extra stops between every two stops to draw the curve, so the number of stops in `Gradient` is larger than in `Stops`. Use `Stops` to read what the user chose.

## GradientEditorStop

`GradientEditorStop` is one color stop. It is not a control. It implements `INotifyPropertyChanged`, so changing a stop that is already in `Stops` updates the editor.

| Property | Default | Description |
| --- | --- | --- |
| `Offset` | `0` | The position of the stop, from `0` to `1`. Values outside the range are limited. `NaN` is ignored. |
| `Color` | white | The color of the stop, including alpha. |

It has two constructors: `GradientEditorStop()` and `GradientEditorStop(double offset, Color color)`.

## Methods

|Name|Remark|
|-|-|
|AddStop(double offset)|Adds a stop at the offset, using the color the gradient has at that position, and selects it. Returns `null` if `MaxStops` is reached or the offset is `NaN`.|
|AddStop(double offset, Color color)|Adds a stop with a color and selects it. Returns `null` in the same cases.|
|RemoveStop(GradientEditorStop? stop)|Removes a stop. Returns `false` if the stop is not in the editor or if the editor has `MinStops` stops or fewer.|
|RemoveSelectedStop()|Removes `SelectedStop`, with the same rules.|
|Reverse()|Mirrors the gradient by changing every offset to `1 - offset`.|
|DistributeEvenly()|Spaces the stops evenly from `0` to `1`, keeping their order. It needs at least two stops.|
|CreateBrush()|Returns a new `LinearGradientBrush` with the current stops and angle. The brush is a copy, and it is not updated later.|
|UpdateBrush(LinearGradientBrush brush)|Writes the current stops and angle into a brush you already have.|
|SampleColor(double offset)|Returns the color of the gradient at an offset, from `0` to `1`. With `SmoothInterpolation`, it follows the smooth curve.|
|ShowColorPicker(GradientEditorStop? stop)|Selects the stop and opens the color picker next to its handle.|

`Reverse` and `DistributeEvenly` change all stops at once and raise `GradientChanged` only one time.

## Events

| Event | Event data | When it is raised |
| --- | --- | --- |
| `GradientChanged` | `EventArgs` | Anything that changes the result: a stop was added, removed or moved, a color changed, `Angle` or `SmoothInterpolation` changed, or `Stops` was replaced. |
| `SelectedStopChanged` | `SelectedStopChangedEventArgs` | The selected stop has changed. |
| `StopAdded` | `GradientStopEventArgs` | A stop was added to `Stops`, by the user or from code. |
| `StopRemoved` | `GradientStopEventArgs` | A stop was removed from `Stops`, by the user or from code. |
| `StopInvoked` | `GradientStopEventArgs` | The user double-tapped a stop. |
| `StopDragStarted` | `GradientStopEventArgs` | The user pressed a stop, or pressed the bar to add a new stop, and so started a drag. |
| `StopDragCompleted` | `StopDragEventArgs` | The drag has ended. |

`GradientStopEventArgs` has a `Stop` property.

`SelectedStopChangedEventArgs` has these properties:

|Name|Remark|
|-|-|
|OldStop|The stop that was selected before, or `null`.|
|NewStop|The stop that is selected now, or `null`.|

`StopDragEventArgs` has these properties:

|Name|Remark|
|-|-|
|Stop|The stop that was dragged.|
|StartOffset|The offset when the drag started.|
|EndOffset|The offset when the drag ended.|
|WasRemoved|`true` if the stop was dragged away and removed.|

> [!NOTE]
> `GradientChanged` is raised a lot while the user drags a stop. For work that is expensive, wait for `StopDragCompleted`.

## Interaction

| Action | Result |
| --- | --- |
| Click the bar | Adds a stop there (if `IsAddStopsEnabled`), selects it, and lets the user drag it right away. |
| Drag a stop sideways | Moves the stop. It snaps to `SnapStep` unless `Shift` is held. |
| Drag a stop up or down, far from the bar | The stop is shown faded. When the pointer is released, the stop is removed. This only works when the editor has more than `MinStops` stops. Move the stop back to the bar to keep it. |
| Right-click a stop | Removes the stop, if the editor has more than `MinStops` stops. |
| Click a stop | Selects it and opens the color picker (if `ShowColorPickerOnClick`). |
| Double-tap a stop | Selects it and raises `StopInvoked`. |

## Keyboard

The control is a tab stop. These keys act on the selected stop.

| Key | Result |
| --- | --- |
| `Left` / `Right` | Moves the stop by `SnapStep`, or by `0.01` when `SnapStep` is `0`. Hold `Shift` for 10 times that. In right-to-left layouts the directions are swapped. |
| `Ctrl` + `Left` / `Right` | Selects the previous or next stop. |
| `Home` / `End` | Moves the stop to offset `0` or `1`. |
| `Delete` / `Backspace` | Removes the stop, if the editor has more than `MinStops` stops. |

## Accessibility

- The control is exposed as a custom control with the type name `gradient editor`.
- It is a tab stop and can be used with the keyboard only, as described above.
- Set `AutomationProperties.Name` to tell assistive technology what the gradient is for.

## Customization

The colors can be overridden by redefining these theme resources. The control style is `DefaultGradientEditorStyle`, and the handles use `DefaultGradientEditorHandleStyle`.

|Resource|Remark|
|-|-|
|GradientEditorCheckerLightBrush / GradientEditorCheckerDarkBrush|The two colors of the checkerboard behind the bar.|
|GradientEditorBarStrokeBrush|The outline of the bar (`ControlStrongStrokeColorDefaultBrush`).|
|GradientEditorHandleBackground|The fill of a handle (`SolidBackgroundFillColorBaseBrush`).|
|GradientEditorHandleBorderBrush|The border of a handle (`TextFillColorPrimaryBrush`).|
|GradientEditorHandleBorderBrushPointerOver|The border while the pointer is over a handle (`AccentFillColorSecondaryBrush`).|
|GradientEditorHandleBorderBrushPressed|The border while a handle is dragged (`AccentFillColorTertiaryBrush`).|
|GradientEditorHandleBorderBrushSelected|The border of the selected handle (`AccentFillColorDefaultBrush`).|
|GradientEditorDisabledOpacity|The opacity when the control is disabled (`0.5`).|
|GradientEditorHandleRemovingOpacity|The opacity of a handle that will be removed when released (`0.3`).|

To restyle the handles, set `HandleStyle` to a style for `GradientEditorHandle`. The handle has the properties `IsSelected`, `IsDragging` and `IsRemoving`, and these visual state groups: `Normal`, `PointerOver`, `Pressed` and `Disabled`; `Selected` and `Unselected`; `Keep` and `Removing`.

The template needs these parts: `PART_Track`, `PART_CheckerHost`, `PART_Checker` (`Path`), `PART_Bar` (`Rectangle`), `PART_HandleCanvas` (`Canvas`) and `PART_Caption` (`TextBlock`).

## Example

```xml
<StackPanel MaxWidth="420" Spacing="16">
    <Rectangle Height="120"
               Fill="{x:Bind Editor.Gradient, Mode=OneWay}"
               RadiusX="8"
               RadiusY="8" />

    <dev:GradientEditor x:Name="Editor"
                        GradientChanged="Editor_GradientChanged"
                        SelectedStopChanged="Editor_SelectedStopChanged"
                        StopAdded="Editor_StopAdded"
                        StopDragCompleted="Editor_StopDragCompleted"
                        StopInvoked="Editor_StopInvoked"
                        StopRemoved="Editor_StopRemoved" />

    <Slider Header="Angle"
            Maximum="360"
            Minimum="0"
            Value="{x:Bind Editor.Angle, Mode=TwoWay}" />

    <ToggleSwitch Header="Show label"
                  IsOn="{x:Bind Editor.ShowCaption, Mode=TwoWay}" />
</StackPanel>
```

```csharp
private void Editor_StopAdded(object? sender, GradientStopEventArgs e)
{
    StatusText.Text = $"Added stop at {e.Stop.Offset:P0}";
}

private void Editor_StopRemoved(object? sender, GradientStopEventArgs e)
{
    StatusText.Text = $"Removed stop at {e.Stop.Offset:P0}";
}

private void Editor_StopInvoked(object? sender, GradientStopEventArgs e)
{
    StatusText.Text = $"Double-tapped stop at {e.Stop.Offset:P0}";
}

private void Editor_StopDragCompleted(object? sender, StopDragEventArgs e)
{
    StatusText.Text = e.WasRemoved
        ? "Stop dragged away and removed"
        : $"Stop moved {e.StartOffset:P0} to {e.EndOffset:P0}";
}
```

### Start from your own gradient

Set `GradientStops` in XAML to load the stops. With `SmoothInterpolation` off, the colors are blended in straight lines.

```xml
<dev:GradientEditor x:Name="DeclarativeEditor"
                    IsAddStopsEnabled="True"
                    SmoothInterpolation="False">
    <dev:GradientEditor.GradientStops>
        <GradientStopCollection>
            <GradientStop Offset="0" Color="#FF0000" />
            <GradientStop Offset="0.3" Color="#00FF00" />
            <GradientStop Offset="0.66" Color="#0000FF" />
            <GradientStop Offset="1" Color="#FF0000" />
        </GradientStopCollection>
    </dev:GradientEditor.GradientStops>
</dev:GradientEditor>
```

From code you can also load a whole brush, which sets the angle too:

```csharp
Editor.Gradient = new LinearGradientBrush
{
    StartPoint = new Point(0, 0),
    EndPoint = new Point(1, 1),
    GradientStops =
    {
        new GradientStop { Offset = 0, Color = Colors.Orange },
        new GradientStop { Offset = 1, Color = Colors.Purple }
    }
};
// Editor.Angle is now 135
```

### Limits and snapping

```xml
<dev:GradientEditor MaxStops="5"
                    MinStops="2"
                    SnapStep="0.05"
                    ColorizeHandles="True"
                    ShowColorPickerOnClick="False" />
```

### Edit from code

```csharp
// Edit the selected stop
if (Editor.SelectedStop != null)
{
    Editor.SelectedStop.Offset = 0.5;
    Editor.SelectedStop.Color = Colors.Teal;
}

// Helpers
Editor.AddStop(0.5);
Editor.AddStop(0.8, Colors.Gold);
Editor.Reverse();
Editor.DistributeEvenly();
Editor.RemoveSelectedStop();

Color middle = Editor.SampleColor(0.5);
```

### Use the result as a brush

```csharp
// A copy that does not change when the editor changes
var brush = Editor.CreateBrush();
MyBorder.Background = brush;

// Or keep your own brush up to date
Editor.GradientChanged += (s, e) => Editor.UpdateBrush(myBrush);
```

### Run a command

```xml
<dev:GradientEditor GradientChangedCommand="{x:Bind ViewModel.GradientChangedCommand}" />
```

The command receives the current `LinearGradientBrush` as its parameter.

![GradientEditor](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/GradientEditor.gif)

# Demo
you can run [demo](https://github.com/Ghost1372/DevWinUI) and see this feature.
