---
title: BackToTop
---

`BackToTop` is a floating button that scrolls to the top or bottom of a scrollable element. It shows the scroll progress as a ring, and can mark sections, scrub, return to the previous position, show a badge for new content and show the remaining reading time.

Place it over the scrollable element (for example in the same `Grid`) and set `Target` or `TargetElement`.

## Property

### Target and scrolling

| Property | Default | Description |
| --- | --- | --- |
| `Target` | `null` | A `ScrollViewer`, a `ScrollView`, or an element that contains one (such as a `ListView`). |
| `TargetElement` | `null` | Works like `Target`. It is used when `Target` is `null`. |
| `Orientation` | `Vertical` | The scroll direction that is followed. |
| `Edge` | `Top` | Where the button scrolls. `Bottom` means the end. |
| `TargetOffset` | `0` | Distance kept from the edge or section. |
| `ScrollAnimated` | `true` | Animates the scroll. |
| `MaxAnimationDistance` | `3000` | A longer animated scroll jumps first and animates only this distance. `0` turns this off. |
| `Command` / `CommandParameter` | `null` | Runs on click, before scrolling. The button is disabled when it cannot execute. |
| `FocusTarget` | `null` | Receives focus when the button hides while it has keyboard focus. The scrolled element is used when it is `null`. |

### Visibility

| Property | Default | Description |
| --- | --- | --- |
| `AutoHiding` | `true` | Shows the button only when needed. |
| `ShowThreshold` | `200` | Distance from the edge at which the button appears. |
| `HideHysteresis` | `40` | The button hides this much below `ShowThreshold`, to avoid flickering. |
| `ShowOnlyWhenScrollingUp` | `false` | Shows it only while scrolling towards the edge. |
| `IdleMode` | `None` | See [BackToTopIdleMode](#backtotopidlemode). |
| `IdleTimeout` | 3 seconds | Time without activity before the button is idle. |

### Appearance

| Property | Default | Description |
| --- | --- | --- |
| `Icon` / `ReturnIcon` | `null` | `IconSource` that replaces the arrow, normally and while returning. |
| `ShowPercentage` | `false` | Shows the percentage instead of the arrow. |
| `ExpandMode` | `OnHover` | See [BackToTopExpandMode](#backtotopexpandmode). |
| `ExpandedContent` / `ExpandedContentTemplate` | `null` | Replaces the text of the expanded button. |
| `ShowTicks` | `true` | Shows ticks on the ring. |
| `TickSize` | `Large` | `Large` or `Small`. |
| `TickCount` | `0` | Number of evenly spaced ticks when there are no sections. |
| `EnableTickPulse` | `true` | Pulses when a tick is passed. |
| `RingBrush`, `TrackBrush`, `TickBrush`, `ButtonBackground` | theme | Colors. |

### Features

| Property | Default | Description |
| --- | --- | --- |
| `EnableScrubbing` | `true` | Drag around the ring to scroll. |
| `SnapToTicks` | `true` | Scrubbing snaps to visible ticks. |
| `EnableReturnToPosition` | `true` | After a jump, the button can take the user back. |
| `ReturnTimeout` | 6 seconds | How long returning is offered after arriving. Zero or less keeps it until the user scrolls. |
| `EnableKeyboardShortcut` | `false` | `Ctrl+Home` (or `Ctrl+End` for `Bottom`) on the target. Ignored while typing in a text box. |
| `BadgeCount` | `0` | Number shown as a badge. |
| `ResumeKey` | `null` | Remembers the scroll position under this key while the app runs. |
| `AutoDetectSections` | `true` | Finds elements that have `BackToTop.SectionTitle`. |
| `Sections` | empty | Sections added by you. |
| `ShowReadingTime` | `false` | Shows the remaining reading time instead of the percentage. |
| `WordsPerMinute` | `230` | Reading speed. |
| `WordCount` | `0` | Number of words. With `0`, the words of the text blocks in the content are counted. |
| `EnableAnnouncements` | `true` | Announces progress, returning and new content to screen readers. |

### Read-only state

`Progress` (`0` to `1`), `IsShown`, `IsReturning` and `CurrentSection`.

### Texts

These can be changed for localization: `BackToTopText`, `GoToBottomText`, `BackToStartText`, `GoToEndText`, `ReturnToolTipText`, `ToolTipText`, `TopShortcutText`, `BottomShortcutText`, `ShortcutToolTipFormat`, `BadgeNameFormat`, `SectionStatusFormat`, `ReadingTimeFormat`, `ReadingTimeLessThanMinuteText`, `ProgressAnnouncementFormat` and `NewContentAnnouncementFormat`.

## Sections

Set the attached property `BackToTop.SectionTitle` on elements inside the scrolled content, or add `BackToTopSection` items to `Sections`. Sections become ticks on the ring and items in the right-click menu of the button.

| BackToTopSection property | Description |
| --- | --- |
| `Title` | Name of the section. |
| `Element` | The element where the section starts. |
| `Offset` | Scroll offset, used when `Element` is not set. |

> [!NOTE]
> Auto detection does not find elements that are collapsed, not realized (virtualized) or inside a nested `ScrollViewer`.

## Methods

|Name|Remark|
|-|-|
|ScrollToEdge(bool? animated)|Does the same as a click.|
|ScrollToSection(section, bool? animated)|Scrolls to a section. Does not run `Command` or raise `Invoking`.|
|NotifyNewContent(int count)|Call it when content arrives at the `Edge`. If the user is away, it raises the badge and returns `true`.|
|Refresh()|Finds the target and sections again.|
|TryGetResumeOffset(key, out offset)|Static. Reads a remembered position.|
|SetResumeOffset(key, offset)|Static. Sets a position, for example one loaded from your settings.|
|ClearResumeOffset(key)|Static. Forgets a position.|

## Events

| Event | Event data | When it is raised |
| --- | --- | --- |
| `Invoking` | `BackToTopInvokingEventArgs` (`Edge`, `IsReturn`, `Cancel`) | Before the click action. |
| `Invoked` | `EventArgs` | The button was invoked. |
| `ScrollCompleted` | `EventArgs` | The scroll reached its destination. |
| `IsShownChanged` | `bool` | The button was shown or hidden. |
| `CurrentSectionChanged` | `BackToTopSection?` | Another section became current. |

## Enums

### BackToTopScrollEdge

`Top` (default) and `Bottom`.

### BackToTopExpandMode

|Name|Remark|
|-|-|
|OnHover|Expands on pointer over or keyboard focus. This is the default.|
|Always|Always expanded while shown.|
|Hidden|Never expands.|

### BackToTopIdleMode

|Name|Remark|
|-|-|
|None|Does nothing. This is the default.|
|Dim|Fades the button.|
|Hide|Hides the button.|

### BackToTopTickSize

`Large` (default) and `Small`.

## Customization

The control style is `DefaultBackToTopStyle`. These theme resources can be overridden: `BackToTopBackground`, `BackToTopRingBrush`, `BackToTopTrackBrush`, `BackToTopTickBrush`, `BackToTopStatusForeground`, `BackToTopIdleOpacity` and `BackToTopExpandedWidth`.

## Example

```xml
<Grid>
    <ScrollViewer x:Name="MainScroll">
        <StackPanel Spacing="12">
            <TextBlock dev:BackToTop.SectionTitle="Chapter 1" Text="Chapter 1" />
            <!-- content -->
            <TextBlock dev:BackToTop.SectionTitle="Chapter 2" Text="Chapter 2" />
            <!-- content -->
        </StackPanel>
    </ScrollViewer>

    <dev:BackToTop Margin="0,0,32,24"
                   HorizontalAlignment="Right"
                   VerticalAlignment="Bottom"
                   ShowReadingTime="True"
                   Target="{x:Bind MainScroll}" />
</Grid>
```

### Chat list with a badge

```xml
<dev:BackToTop x:Name="ChatBackToTop"
               HorizontalAlignment="Right"
               VerticalAlignment="Bottom"
               Edge="Bottom"
               ShowThreshold="120"
               TargetElement="{x:Bind ChatList}" />
```

```csharp
private void ReceiveMessage(string message)
{
    bool isAway = ChatBackToTop.NotifyNewContent();
    ChatMessages.Add(message);

    // At the bottom, follow the new message.
    if (!isAway)
    {
        DispatcherQueue.TryEnqueue(DispatcherQueuePriority.Low, () => ChatList.ScrollIntoView(message));
    }
}
```

![BackToTop](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/BackToTop.gif)

# Demo
you can run [demo](https://github.com/Ghost1372/DevWinUI) and see this feature.
