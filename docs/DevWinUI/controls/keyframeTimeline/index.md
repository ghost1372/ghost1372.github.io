---
title: KeyframeTimeline
---

`KeyframeTimeline` is an animation timeline editor. It has tracks and track groups, keyframes with easing, a playhead with playback, a work area, snapping, zoom, multi-selection and copy and paste. All times are in seconds.

## Property

### Time and playback

| Property | Default | Description |
| --- | --- | --- |
| `Duration` | `10` | Length of the timeline. The minimum is `0.1`. |
| `Position` | `0` | Time of the playhead. |
| `IsPlaying` | `false` | Plays the work area. |
| `IsLooping` | `false` | Repeats the work area. |
| `PlaybackRate` | `1` | Speed of playback. A negative value plays backwards. |
| `FollowPlayhead` | `true` | Scrolls to keep the playhead visible. |
| `WorkAreaStart` | `0` | Start of the played range. |
| `WorkAreaEnd` | `10` | End of the played range. |

### Ruler and snapping

| Property | Default | Description |
| --- | --- | --- |
| `TimeFormat` | `Seconds` | See [KeyframeTimelineTimeFormat](#keyframetimelinetimeformat). |
| `FramesPerSecond` | `30` | Used by `Timecode` and `Frames`, from `1` to `1000`. |
| `PixelsPerSecond` | `100` | Zoom, from `20` to `600`. |
| `SnapInterval` | `0.1` | Snap step in `Seconds` format. The other formats snap to one frame. |
| `SnapToKeyframes` | `true` | Snaps to other keyframes. |
| `SnapToPlayhead` | `true` | Snaps dragged keyframes to the playhead. |
| `SnapThreshold` | `8` | Snap distance in pixels. |
| `DefaultEasing` | `Linear` | Easing of keyframes added by the control. |

### Layout and colors

| Property | Default | Description |
| --- | --- | --- |
| `TrackHeight` | `40` | Height of a track row (at least `24`). |
| `GroupHeight` | `32` | Height of a group row (at least `24`). |
| `RulerHeight` | `32` | Height of the ruler (at least `24`). |
| `HeaderWidth` | `220` | Width of the track names (at least `100`). |

The brushes are `RulerBackground`, `AlternateRowBackground`, `DividerBrush`, `TickBrush`, `PlayheadBrush`, `SelectionFillBrush`, `SelectionStrokeBrush`, `SnapGuideBrush`, `SpanBrush`, `WorkAreaBrush` and `WorkAreaShadeBrush`.

### Other members

| Property | Description |
| --- | --- |
| `Tracks` | The collection of [KeyframeTimelineTrack](#keyframetimelinetrack). |
| `SelectedKeyframe` | The primary selected keyframe. It can be set. |
| `SelectedKeyframes` | All selected keyframes (read-only). |
| `EffectiveSnapInterval` | The snap step in use. |
| `CanPaste` | `true` when there is something that can be pasted. |

## KeyframeTimelineTrack

Create it with `new KeyframeTimelineTrack(name)`.

| Property | Default | Description |
| --- | --- | --- |
| `Name` | | Name shown in the header. |
| `Keyframes` | empty | The keyframes of the track. |
| `Group` | `null` | Tracks with the same group instance are shown under it. |
| `DefaultValue` | `0` | Value of an empty or muted track. |
| `IsVisible` | `true` | A hidden track cannot be edited on the timeline. |
| `IsLocked` | `false` | Prevents editing with pointer and keyboard. |
| `IsMuted` | `false` | `Evaluate` returns `DefaultValue`. |
| `Tag` | `null` | Your own data. |

`Evaluate(time)` returns the value of the track at a time. `GetKeyframeAt(time, tolerance)` returns a keyframe or `null`.

## KeyframeTimelineKeyframe

| Property | Description |
| --- | --- |
| `Time` | Time of the keyframe. |
| `Value` | Value at that time. |
| `Easing` | How the value moves from this keyframe to the next one. |
| `ControlPoint1`, `ControlPoint2` | Bézier control points for `CubicBezier`. X is limited to `0` to `1`. Defaults are `(0.42, 0)` and `(0.58, 1)`. |
| `IsSelected` | Read-only. |
| `Tag` | Your own data. |

## KeyframeTimelineTrackGroup

Create it with `new KeyframeTimelineTrackGroup(name)`. It has `Name`, `IsExpanded` (default `true`) and `Tag`. A collapsed group shows a summary row.

## Methods

|Name|Remark|
|-|-|
|Play() / Pause()|Starts or pauses playback.|
|Stop()|Stops and moves the playhead to `WorkAreaStart`.|
|AddKeyframe(track, time)|Adds a keyframe with the current value of the curve. The time is snapped. An existing keyframe at that time is returned.|
|AddKeyframe(track, time, value)|The same, with a value.|
|RemoveKeyframe(keyframe)|Removes one keyframe.|
|RemoveKeyframes(keyframes)|Removes several keyframes and returns the count.|
|RemoveSelectedKeyframe() / RemoveSelectedKeyframes()|Removes the selection. Returns `bool` / the count.|
|FindTrack(keyframe)|Returns the track of a keyframe.|
|SelectAll() / ClearSelection()|Changes the selection.|
|CopySelectedKeyframes()|Copies the selection inside this control (not the system clipboard).|
|PasteKeyframes() / PasteKeyframes(time)|Pastes at the playhead or at a time, on the original tracks.|
|DuplicateSelectedKeyframes()|Copies the selection to the next free place after it.|
|SetSelectedKeyframesEasing(easing)|Sets the easing of the selection.|
|ZoomToFit()|Fits the duration into the view.|
|ResetWorkArea()|Sets the work area to the whole duration.|

## Events

| Event | Event data | When it is raised |
| --- | --- | --- |
| `PositionChanged` | `double` | The playhead moved. |
| `WorkAreaChanged` | `EventArgs` | The work area changed. |
| `SelectedKeyframeChanged` | `KeyframeTimelineKeyframe?` | The primary selection changed. |
| `SelectionChanged` | `EventArgs` | The selection changed. |
| `KeyframeMoving` | `KeyframeTimelineMovingEventArgs` | Before a keyframe moves. Set `Cancel`, or change `NewTime` to limit the move. |
| `KeyframeMoved` / `KeyframesMoved` | moved args | A move finished, per keyframe / once for all (`Moves`). |
| `KeyframeAdded` / `KeyframesAdded` | added args | Keyframes were added by the control, per keyframe / once (`Items`). |
| `KeyframeRemoved` / `KeyframesRemoved` | removed args | Keyframes were removed by the control, per keyframe / once (`Items`). |
| `KeyframesEasingChanged` | `KeyframeTimelineEasingChangedEventArgs` | Easing was changed by the control (`Changes` has the old and new values). |

> [!NOTE]
> Changing `Keyframes` or a keyframe directly in code does not raise the added, removed, moved or easing events.

## Enums

### KeyframeTimelineEasing

|Name|Remark|
|-|-|
|Linear|Constant speed.|
|Hold|Keeps the value until the next keyframe.|
|EaseIn|Starts slowly.|
|EaseOut|Ends slowly.|
|EaseInOut|Starts and ends slowly.|
|CubicBezier|Uses the two control points.|

### KeyframeTimelineTimeFormat

|Name|Remark|
|-|-|
|Seconds|Default.|
|Timecode|Timecode based on `FramesPerSecond`.|
|Frames|Frame numbers.|

## Mouse

- Drag on the ruler to move the playhead. Drag the work area markers to change the work area.
- Double-click a track to add a keyframe.
- Drag keyframes to move them. Hold `Shift` or `Alt` while dragging to turn snapping off. A move onto another keyframe of the same track is not applied.
- Drag on empty space to select with a rectangle. `Ctrl`+click toggles a keyframe and `Shift`+click selects a range.
- Right-click a keyframe for delete, duplicate, copy, paste and easing.
- `Ctrl`+mouse wheel zooms.

## Keyboard

|Key|Action|
|-|-|
|Space|Play or pause.|
|Left / Right|Move the playhead by one snap step.|
|Ctrl + Left / Right|Select the previous or next keyframe of the track.|
|Alt + Left / Right|Move the selection by one step (with Shift, ten steps).|
|Up / Down|Select the nearest keyframe on another track.|
|Tab / Shift + Tab|Select the next or previous keyframe in time.|
|Home / End|Go to the start or the end.|
|I / O|Set the work area start or end at the playhead.|
|Ctrl + A / C / V / D|Select all, copy, paste, duplicate.|
|Delete|Remove the selection.|
|Esc|Clear the selection.|
|Shift + F10 or Menu|Open the keyframe menu.|

## Accessibility

The timeline supports the selection and range value patterns (the range value is the playhead). Keyframes are selectable items and group headers can be expanded and collapsed.

## Customization

The control style is `DefaultKeyframeTimelineStyle`. Theme resources start with `KeyframeTimeline` (for example `KeyframeTimelinePlayheadBrush`) and `TimelineKeyframeThumb` (for example `TimelineKeyframeThumbBackgroundSelected`).

## Example

```xml
<dev:KeyframeTimeline x:Name="Timeline"
                      DefaultEasing="EaseInOut"
                      Duration="12"
                      IsLooping="True"
                      PositionChanged="Timeline_PositionChanged" />
```

```csharp
private readonly KeyframeTimelineTrack _offset = new("Offset X");

public MainPage()
{
    InitializeComponent();

    _offset.Group = new KeyframeTimelineTrackGroup("Transform");
    _offset.Keyframes.Add(new KeyframeTimelineKeyframe(0, 0, KeyframeTimelineEasing.EaseInOut));
    _offset.Keyframes.Add(new KeyframeTimelineKeyframe(3, 420, KeyframeTimelineEasing.Hold));
    _offset.Keyframes.Add(new KeyframeTimelineKeyframe(10, 0));

    Timeline.Tracks.Add(_offset);
}

private void Timeline_PositionChanged(KeyframeTimeline sender, double position)
{
    // PreviewTransform is a CompositeTransform on your own element.
    PreviewTransform.TranslateX = _offset.Evaluate(position);
}
```

![KeyframeTimeline](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/KeyframeTimeline.gif)

# Demo
you can run [demo](https://github.com/Ghost1372/DevWinUI) and see this feature.
