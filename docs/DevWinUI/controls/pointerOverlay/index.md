---
title: PointerOverlay
---

`PointerOverlay` darkens an area and leaves a clear shape, like a spotlight, around the mouse pointer. The shape follows the pointer and fades in and out. Use it to draw attention to what is under the pointer, for a tutorial, a presentation or a focus mode.

The overlay is drawn in its own transparent window above the app. It does not take input, so clicks and keyboard still reach the controls below it.

## Property

| Property | Default | Description |
| --- | --- | --- |
| `IsOpen` | `false` | Starts and stops following the pointer. |
| `TrackingScope` | `App` | See [PointerOverlayTrackingScope](#pointeroverlaytrackingscope). |
| `CutoutShape` | `Circle` | Shape of the clear area. See [PointerOverlayShape](#pointeroverlayshape). |
| `CutoutSize` | `200,200` | Size of the clear area, in device independent pixels. It is a `Windows.Foundation.Size`. |
| `CutoutCornerRadius` | `8` | Corner radius of the clear area. Only `RoundedRectangle` uses it. |
| `OverlayBrush` | theme | Color of the dark area. |
| `OutlineBrush` | theme | Color of the outline around the clear area. |
| `OutlineThickness` | `2` | Thickness of the outline. |

## Placement

For `App`, place the control over the content that should be dimmed, for example in the same `Grid`. The overlay covers only the area of the control, and it is shown while the pointer is inside that area. A control that fills the page dims the whole window.

> [!NOTE]
> The control has no content and cannot be clicked. It stretches by default, so it does not need a size.

## Enums

### PointerOverlayTrackingScope

|Name|Remark|
|-|-|
|App|Dims only the area of the control, and only above the app window. This is the default.|
|Screen|Dims the whole desktop, on all monitors, and stays above other windows.|

### PointerOverlayShape

|Name|Remark|
|-|-|
|RoundedRectangle|A rectangle with corners from `CutoutCornerRadius`.|
|Rectangle|A rectangle with sharp corners.|
|Circle|A circle. This is the default.|
|Ellipse|An ellipse that fills `CutoutSize`.|
|Diamond|A diamond.|
|Hexagon|A hexagon.|
|Star|A star with five points.|

## Customization

The control style is `DefaultPointerOverlayStyle`. These theme resources can be overridden: `PointerOverlayBackground` and `PointerOverlayOutline`. In high contrast the colors come from the system.

## Example

```xml
<!-- Place the overlay on top of the content it should dim -->
<Grid>
    <StackPanel Spacing="12">
        <TextBlock Text="Spotlight demo" />
        <Button Content="Standard" />
    </StackPanel>

    <dev:PointerOverlay CutoutShape="Circle"
                        CutoutSize="200,200"
                        IsOpen="True"
                        OutlineThickness="2"
                        TrackingScope="App" />
</Grid>
```

### Shape and colors

```xml
<dev:PointerOverlay CutoutShape="Star"
                    CutoutSize="160,160"
                    IsOpen="True"
                    OutlineBrush="Orange"
                    OutlineThickness="3"
                    OverlayBrush="#CC0B1E3F" />
```

### Whole screen

`Screen` dims the whole desktop and is click-through.

```xml
<ToggleSwitch x:Name="ScreenSwitch" Header="Follow pointer on the whole screen" />

<dev:PointerOverlay CutoutShape="Rectangle"
                    CutoutSize="320,200"
                    IsOpen="{x:Bind ScreenSwitch.IsOn, Mode=OneWay}"
                    TrackingScope="Screen" />
```

### From code

```csharp
// Start and stop following the pointer
Pointer.IsOpen = true;
Pointer.IsOpen = false;

// Shape and size of the clear area
Pointer.CutoutShape = PointerOverlayShape.Star;
Pointer.CutoutSize = new Size(240, 240);   // Windows.Foundation.Size
Pointer.CutoutCornerRadius = 12;           // used by RoundedRectangle

// App dims the area of this control, Screen dims the whole desktop
Pointer.TrackingScope = PointerOverlayTrackingScope.Screen;

// Colors. Leave them null to use the theme
Pointer.OverlayBrush = new SolidColorBrush(Microsoft.UI.Colors.Black) { Opacity = 0.6 };
Pointer.OutlineBrush = new SolidColorBrush(Microsoft.UI.Colors.Orange);
Pointer.OutlineThickness = 3;

// Fill a ComboBox from the enums
ShapeComboBox.ItemsSource = Enum.GetValues<PointerOverlayShape>();
ScopeComboBox.ItemsSource = Enum.GetValues<PointerOverlayTrackingScope>();
```

![PointerOverlay](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/PointerOverlay.gif)

# Demo
you can run [demo](https://github.com/Ghost1372/DevWinUI) and see this feature.
