---
title: BottomSheet
---

`BottomSheet` is a draggable, spring-animated sheet that slides over your content and rests at one of several snap points. Despite the name, it can dock to any edge: bottom, top, left or right. It supports a drag handle, a header, scroll hand-off between the sheet content and the sheet itself, an optional scrim, and full keyboard control.

`BottomSheet` is an overlay. Place it in the same `Grid` as the content it covers, after that content, so it draws on top.

## Content

| Property | Default | Description |
| --- | --- | --- |
| `SheetContent` | `null` | The body of the sheet. This is the content property, so it can be written directly between the `<dev:BottomSheet>` tags. |
| `HeaderContent` | `null` | Content shown between the handle and the body. It also works as a drag source. |

## Edge and snap points

A sheet rests at one of its *snap points*. Snap points are sorted from smallest to largest, and `SnapIndex` refers to that sorted order.

| Property | Default | Description |
| --- | --- | --- |
| `Edge` | `Bottom` | The edge the sheet is docked to. See [BottomSheetEdge](#bottomsheetedge). |
| `SnapPoints` | `0.25, 0.5, 0.9` | The sizes the sheet can rest at, measured along the sheet's axis (height for `Bottom` and `Top`, width for `Left` and `Right`). How the numbers are read depends on `SnapUnit`. |
| `SnapUnit` | `Ratio` | How `SnapPoints` values are interpreted. See [BottomSheetSnapUnit](#bottomsheetsnapunit). |
| `SnapIndex` | `0` | The snap point the sheet is currently at. `-1` means the sheet is hidden. Values past the last snap point are clamped to the last one. |
| `IsHideable` | `false` | When `true`, the user can hide the sheet completely by dragging it below the lowest snap point, pressing `Escape`, or tapping the scrim. When `false`, those actions stop at the lowest snap point instead. |

> [!NOTE]
> Values that are not finite or are smaller than 1 pixel are dropped, values larger than the available size are clamped to it, and duplicates are merged. Because of this, the number of snap points can be smaller than the number of values you set. `SnapCount` tells you how many are in use.

> [!NOTE]
> `SnapIndex` defaults to `0`, so the sheet starts visible at its lowest snap point. To start hidden, set `SnapIndex="-1"`.

## Dragging and scrolling

| Property | Default | Description |
| --- | --- | --- |
| `IsDraggable` | `true` | Allows the user to resize the sheet by dragging or by using the keyboard on the handle. |
| `DragFromContent` | `true` | Allows dragging from the sheet body as well as from the handle and header. |
| `ScrollHandoff` | `true` | When the sheet is fully expanded and its content is scrolled to the edge, dragging further hands the gesture to the sheet so it can shrink instead of the content over-scrolling. |
| `LockContentScroll` | `true` | While the sheet is not fully expanded, vertical scrolling in `SheetContent` is disabled so dragging resizes the sheet. Scrolling is enabled again once the sheet is expanded. |

> [!NOTE]
> `LockContentScroll` works by setting `ScrollViewer.VerticalScrollMode` on `SheetContent`, so use a `ScrollViewer` or a scrolling control such as `ListView` as the content. It does not apply to `Left` and `Right` sheets.

## Spring animation

The sheet moves with a damped spring rather than a fixed-duration animation.

| Property | Default | Description |
| --- | --- | --- |
| `SpringStiffness` | `420` | How strongly the sheet is pulled toward its target. Higher values feel snappier. Clamped to `1`-`10000`. |
| `SpringDamping` | `0.85` | Damping ratio. Below `1` the sheet overshoots slightly and settles. `1` or more settles without overshoot. Clamped to `0.1`-`1.5`. |

## Handle

| Property | Default | Description |
| --- | --- | --- |
| `HandleVisible` | `true` | Shows or hides the drag grip. The handle still works for dragging and keyboard input when the grip is hidden. |
| `HandleBrush` | theme | Color of the grip. |
| `HandleWidth` | `36` | Length of the grip. |
| `HandleHeight` | `4` | Thickness of the grip. |
| `HandleCornerRadius` | `2` | Corner radius of the grip. |

## Sheet appearance

| Property | Default | Description |
| --- | --- | --- |
| `SheetBackground` | theme | Background of the sheet. |
| `SheetBorderBrush` | theme | Border color of the sheet. |
| `SheetCornerRadius` | `16` | Radius of the two corners on the side facing away from the docked edge. |
| `MaxSheetWidth` | `∞` | Maximum width of a `Bottom` or `Top` sheet. Useful to keep the sheet from stretching across a wide window. |
| `MaxSheetHeight` | `∞` | Maximum height of a `Left` or `Right` sheet. |

## Scrim

The scrim fades in as the sheet is dragged above its lowest snap point. At the lowest snap point the scrim is not shown, so the content behind a collapsed sheet stays interactive.

| Property | Default | Description |
| --- | --- | --- |
| `ShowScrim` | `true` | Shows a dimming layer behind the sheet as it expands. |
| `ScrimBrush` | theme | Color of the scrim. |
| `ScrimOpacity` | `0.45` | Opacity of the scrim when the sheet is fully expanded. |
| `DismissOnScrimTap` | `true` | Tapping the scrim closes the sheet. See [TryClose](#tryclose). |

## State

These read-only properties describe the current state of the sheet.

|Name|Remark|
|-|-|
|IsOpen|`true` when the sheet is visible (`SnapIndex` is `0` or greater).|
|IsExpanded|`true` when the sheet is at its largest snap point.|
|IsDragging|`true` while the user is dragging the sheet.|
|SnapCount|The number of snap points currently in use.|
|CurrentHeight|The visible size of the sheet along its axis: height for `Bottom` and `Top`, width for `Left` and `Right`.|
|CurrentRatio|`CurrentHeight` as a fraction of the available size. It can briefly go slightly above `1` while the sheet is dragged past its largest snap point.|
|ExpansionProgress|How far the sheet is between its lowest and largest snap point, from `0` to `1`.|

## Methods

|Name|Remark|
|-|-|
|SnapTo(int index)|Moves the sheet to a snap point. `-1` hides it. Out-of-range values are clamped.|
|SnapToAsync(int index)|Same as `SnapTo`, and returns a `Task` that completes when the sheet has settled.|
|Expand / ExpandAsync|Moves to the largest snap point.|
|Collapse / CollapseAsync|Moves to the lowest snap point.|
|Hide / HideAsync|Hides the sheet (`SnapIndex` becomes `-1`).|
|Show / ShowAsync|Shows the sheet again at the last snap point it was visible at, or the lowest one.|
|Toggle|Collapses the sheet if it is expanded, otherwise expands it.|
|CycleSnap|Moves to the next snap point, wrapping around to the first.|
|TryClose|Closes the sheet the way a user gesture would. Returns `false` if closing was cancelled.|
|NearestSnapIndex(double size)|Returns the index of the snap point closest to the given size, or `-1` if there are none.|
|Refresh|Recalculates the snap points. Call it if the layout changed in a way the control cannot detect.|

> [!NOTE]
> The `Async` methods also complete if the control is unloaded before the sheet settles, so awaiting them will not hang.

### TryClose

`TryClose` is what `Escape`, a scrim tap and a drag below the lowest snap point all use.

- When `IsHideable` is `false`, it collapses the sheet to the lowest snap point and returns `true`. `Closing` is not raised.
- When `IsHideable` is `true`, it raises `Closing`. If the handler sets `Cancel = true`, nothing happens and `TryClose` returns `false`. Otherwise the sheet is hidden.

> [!NOTE]
> Calling `Hide()` or `SnapTo(-1)` from code always hides the sheet, regardless of `IsHideable`, and does not raise `Closing`.

## Events

| Event | Event data | When it is raised |
| --- | --- | --- |
| `SnapIndexChanged` | `int` | `SnapIndex` changes, from code or from a user gesture. The value is the new index. |
| `SnapSettled` | `int` | The sheet has finished moving and come to rest. The value is the current index. |
| `SheetHeightChanged` | `double` | The visible size of the sheet changes, including while it is being dragged or animated. |
| `Opened` | `EventArgs` | The sheet has settled in a visible state after being hidden. Also raised when a sheet is first laid out at a visible snap point. |
| `Dismissed` | `EventArgs` | The sheet has settled in the hidden state after being visible. |
| `DragStarted` | `EventArgs` | The user starts dragging the sheet. |
| `DragCompleted` | `EventArgs` | The user stops dragging the sheet. |
| `ScrimTapped` | `EventArgs` | The scrim is tapped, whether or not `DismissOnScrimTap` is set. |
| `Closing` | `SheetClosingEventArgs` | The user is about to hide a hideable sheet. Set `Cancel = true` to keep it open. |

> [!NOTE]
> If a hide gesture is cancelled in `Closing` after the user dragged the sheet below the lowest snap point, the sheet returns to the lowest snap point.

## Enums

### BottomSheetEdge

|Name|Remark|
|-|-|
|Bottom|Docked to the bottom edge and grows upward.|
|Top|Docked to the top edge and grows downward.|
|Left|Docked to the left edge and grows to the right.|
|Right|Docked to the right edge and grows to the left.|

### BottomSheetSnapUnit

|Name|Remark|
|-|-|
|Ratio|Each value is a fraction of the available size, for example `0.5` for half.|
|Pixels|Each value is an absolute size in pixels.|
|Mixed|Values of `1` or less are treated as ratios, and values greater than `1` as pixels.|

## Keyboard

The handle is focusable. The arrow keys depend on `Edge`: "grow" is the direction that makes the sheet bigger (for a `Bottom` sheet, `Up` grows and `Down` shrinks).

|Key|Action|
|-|-|
|Grow arrow|Moves to the next larger snap point.|
|Shrink arrow|Moves to the next smaller snap point. At the lowest snap point, behaves like `TryClose`.|
|Home|Collapses to the lowest snap point.|
|End|Expands to the largest snap point.|
|Enter / Space|Cycles through the snap points.|
|Escape|Calls `TryClose`.|

Tapping the handle also cycles through the snap points.

## Customization

The default colors come from these theme resources. Redefine them to restyle every `BottomSheet` in your app.

|Resource|Remark|
|-|-|
|BottomSheetBackgroundBrush|Background of the sheet.|
|BottomSheetBorderBrush|Border of the sheet.|
|BottomSheetForegroundBrush|Foreground (text) color inside the sheet.|
|BottomSheetHandleBrush|Color of the grip.|
|BottomSheetScrimBrush|Color of the scrim.|

The grip is drawn by `BottomSheetHandle`, a control used inside the default template. If you write a custom template, give it the part names `PART_Root`, `PART_Scrim`, `PART_Sheet`, `PART_Handle`, `PART_Header` and `PART_Body`.

## Example

```xml
<Grid>
    <TextBlock Margin="24" Text="Page content behind the sheet." />

    <dev:BottomSheet x:Name="Sheet"
                     SnapPoints="0.25,0.5,0.9"
                     SnapIndex="1"
                     IsHideable="True">
        <dev:BottomSheet.HeaderContent>
            <TextBlock Margin="16,4,16,8"
                       Style="{ThemeResource BodyStrongTextBlockStyle}"
                       Text="Bottom sheet" />
        </dev:BottomSheet.HeaderContent>

        <ScrollViewer>
            <TextBlock Margin="16,0,16,16"
                       Text="Sheet content goes here."
                       TextWrapping="Wrap" />
        </ScrollViewer>
    </dev:BottomSheet>
</Grid>
```

```csharp
private void Show_Click(object sender, RoutedEventArgs e) => Sheet.Show();

private void Hide_Click(object sender, RoutedEventArgs e) => Sheet.Hide();

private void Expand_Click(object sender, RoutedEventArgs e) => Sheet.Expand();

private void Collapse_Click(object sender, RoutedEventArgs e) => Sheet.Collapse();
```

### Side sheet with pixel snap points

```xml
<Grid>
    <TextBlock Margin="24" Text="A sheet can also dock to the left, right or top edge." />

    <dev:BottomSheet Edge="Right"
                     IsHideable="True"
                     SnapIndex="0"
                     SnapPoints="240,360"
                     SnapUnit="Pixels">
        <dev:BottomSheet.HeaderContent>
            <TextBlock Margin="16,4,16,8"
                       Style="{ThemeResource BodyStrongTextBlockStyle}"
                       Text="Side sheet" />
        </dev:BottomSheet.HeaderContent>
        <TextBlock Margin="16,0,16,16" Text="Side sheet content goes here." TextWrapping="Wrap" />
    </dev:BottomSheet>
</Grid>
```

### Waiting for the sheet and confirming a close

```csharp
// Expand the sheet and wait until it has finished moving.
await Sheet.ExpandAsync();

// Stop the user from hiding the sheet while there is unsaved work.
Sheet.Closing += (s, e) =>
{
    if (HasUnsavedChanges)
    {
        e.Cancel = true;
    }
};

// React to the sheet coming to rest.
Sheet.SnapSettled += (s, index) => Debug.WriteLine($"Sheet settled at snap point {index}");
```

> [!WARNING]
> `Closing` is only raised for a sheet with `IsHideable="True"`. A sheet that is not hideable never fully closes from user gestures, so there is nothing to cancel.

![BottomSheet](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/BottomSheet.gif)

# Demo
you can run [demo](https://github.com/Ghost1372/DevWinUI) and see this feature.

