---
title: StoriesViewer
---

`StoriesViewer` is a full-size viewer for stories, in the style of the stories of social apps. It plays a list of pictures, videos or your own content one after the other, with a row of progress bars at the top. A story moves on by itself when its time is over, and the user can tap to go forward or back, press and hold to pause, swipe, or use the keyboard. The viewer is made for a tall, phone-like size, but it can have any size.

It has a header and a footer that you fill with your own content (for example a name, and a box to reply), a caption for each story, a close button, preloading of the next pictures, tracking of the stories that were seen, and events for everything that happens.

## Property

The following are dependency properties and can be set in XAML or through bindings. Defaults are shown where useful.

### Data

| Property | Default | Description |
| --- | --- | --- |
| `Items` | `null` | The stories, as an `IList<StoryItem>`. There is no default collection, so assign one. See [StoryItem](#storyitem). |
| `ItemsSource` | `null` | Another way to provide the stories: any collection of objects. When it is set, it is used instead of `Items`. See [Items and ItemsSource](#items-and-itemssource). |
| `ItemTemplate` | `null` | A `DataTemplate` for stories that have `Content` that is not a `UIElement`. |
| `SelectedIndex` | `0` | The index of the story that is shown. Setting it shows that story. |
| `ResumeAtFirstUnseen` | `false` | When the stories are set, starts at the first story that was not seen yet, instead of at `SelectedIndex`. |

If the collection implements `INotifyCollectionChanged` (for example `ObservableCollection<T>`), the viewer follows added and removed stories, and the progress bars are rebuilt.

### Playback

| Property | Default | Description |
| --- | --- | --- |
| `DefaultDuration` | `5 s` | How long a story is shown when it has no `Duration` of its own and is not a video. The shortest possible time is `100 ms`. |
| `AutoPlay` | `true` | Moves on to the next story when the time of a story is over. When it is `false`, stories only change when the user or your code asks for it, and videos do not play. |
| `IsPaused` | `false` | Pauses the timer and the video. You can set it from code, and `Space` toggles it. |
| `Loop` | `false` | After the last story, goes back to the first one. When it is `false`, the viewer raises `Completed` instead. |
| `IsMuted` | `false` | Mutes the sound of videos. |
| `PauseOnFocusLost` | `false` | Pauses while the window of the app is not the active window. |
| `PreloadCount` | `1` | How many of the next stories have their pictures loaded in advance. |
| `SkipFailedStories` | `false` | Moves on to the next story when a picture or video cannot be loaded. See [Failed stories](#failed-stories). |

A story is also paused while the user presses and holds the viewer, while a picture or video is loading, and while a `TextBox`, `PasswordBox` or `RichEditBox` in `FooterContent` has the focus.

### Gestures

| Property | Default | Description |
| --- | --- | --- |
| `BackTapFraction` | `0.3` | The width of the area on the left, as a fraction of the width, where a tap goes to the previous story. A tap anywhere else goes to the next story. |
| `HoldThreshold` | `250 ms` | How long the user must press before it counts as a hold. A shorter press is a tap. |
| `SwipeThreshold` | `60` | The distance in pixels of an up or down swipe. |
| `CloseOnSwipeDown` | `false` | Calls `Close()` after a swipe down. |

### Appearance

| Property | Default | Description |
| --- | --- | --- |
| `HeaderContent` | `null` | Content shown at the top, under the progress bars. |
| `FooterContent` | `null` | Content shown at the bottom, for example a reply box. |
| `ImageStretch` | `UniformToFill` | How pictures are stretched to the viewer. |
| `IsCloseButtonVisible` | `true` | Shows the close button in the top right corner. |
| `ProgressBrush` | `StoriesViewerProgressBrush` | The color of the filled part of the progress bars. |
| `TrackBrush` | `StoriesViewerTrackBrush` | The color of the progress bars behind it. |
| `SegmentHeight` | `3` | The height of a progress bar. |
| `SegmentSpacing` | `4` | The space between two progress bars. |
| `ChromePadding` | `12,12,12,16` | The space around the progress bars, the header and the footer. |

### Read-only members

These show the state of the viewer. Do not set them. They are updated by the control.

| Property | Description |
| --- | --- |
| `Progress` | How far the current story is, from `0` to `1`. This is a dependency property, so you can bind to it. |
| `IsHolding` | `true` while the user is holding the viewer. This is a dependency property, so you can bind to it. |
| `ItemCount` | The number of stories. This is a plain property, not a dependency property. |
| `CurrentItem` | The story that is shown, or `null`. This is a plain property, not a dependency property. |

## StoryItem

`StoryItem` is one story. It is not a control, and it implements `INotifyPropertyChanged` for `IsSeen`.

| Property | Default | Description |
| --- | --- | --- |
| `Id` | `null` | A value for your own use. The viewer does not use it. |
| `Title` | `null` | A value for your own use, for example the name of the story. The viewer does not show it. |
| `Content` | `null` | Your own content for the story. A `UIElement` is shown directly. Any other object is shown with `ItemTemplate`. |
| `Image` | `null` | A picture, as an `ImageSource`. |
| `ImageUri` | `null` | The address of a picture. It is used when `Image` is `null`. |
| `MediaUri` | `null` | The address of a video. |
| `Caption` | `null` | A text shown at the bottom of the story. |
| `Duration` | `null` | How long the story is shown. When it is `null`, a video plays to its end, and anything else uses `DefaultDuration`. |
| `Tag` | `null` | Any object you want to attach to the story. |
| `IsSeen` | `false` | `true` after the story was shown. The viewer sets it, and you can set it yourself, for example to restore what was seen before. |
| `LoadState` | `None` | The state of the picture. See [StoryLoadState](#storyloadstate). Read-only. |
| `LoadError` | `null` | The error text when the picture failed to load. Read-only. |

The viewer uses the first of these that a story has: `Content`, then `MediaUri`, then `Image` or `ImageUri`. A story with none of them shows nothing.

> [!NOTE]
> `LoadState` and `LoadError` are only known once the viewer has tried to show a picture. A `Content` or a `MediaUri` story does not have a `LoadState`.

### Items and ItemsSource

`ItemsSource` takes any collection. A `StoryItem` in it is used as it is. Any other object is wrapped in a new `StoryItem` whose `Content` and `Tag` are that object, and it is shown with `ItemTemplate`. `null` items are skipped. This lets you bind to a list of your own view models:

```xml
<dev:StoriesViewer ItemsSource="{x:Bind ViewModel.Stories}" ItemTemplate="{StaticResource StoryTemplate}" />
```

The wrapper is a plain `StoryItem` with no `Duration`, so wrapped stories all use `DefaultDuration`. If you need a different time for each story, or a caption, a picture or a video, use `StoryItem` objects.

## Methods

|Name|Remark|
|-|-|
|Next()|Goes to the next story. At the last story it goes to the first (with `Loop`), or raises `Completed`.|
|Previous()|Goes to the previous story. At the first story, it starts the story again and raises `ReachedStart`.|
|GoTo(int index)|Goes to a story. The index is limited to the existing stories.|
|Restart()|Goes to the first story and starts it again.|
|RestartCurrent()|Starts the current story again from the beginning.|
|GoToFirstUnseen()|Goes to the first story with `IsSeen` set to `false`. Returns `false` if all stories were seen.|
|Preload(int count)|Loads the pictures of the next `count` stories. It is called automatically with `PreloadCount`.|
|Pause()|Sets `IsPaused` to `true`.|
|Resume()|Sets `IsPaused` to `false`.|
|Close()|Pauses the viewer and raises `Closed`. The viewer does not hide itself. Do that in your `Closed` handler.|

## Events

| Event | Event data | When it is raised |
| --- | --- | --- |
| `StoryChanging` | `StoryChangingEventArgs` | Before the viewer moves to another story, from a tap, a key, the timer or a method. Set `Cancel` to `true` to stop it. |
| `SelectionChanged` | `StoriesSelectionChangedEventArgs` | The story that is shown has changed. |
| `StoryChanged` | `int` | A story was shown. The event data is its index. It is also raised when the same story is started again. |
| `Completed` | `EventArgs` | The last story is over, and `Loop` is `false`. |
| `ReachedStart` | `EventArgs` | The user went back from the first story. |
| `ProgressChanged` | `double` | The progress of the current story has changed. The event data is the new `Progress`. |
| `HoldStarted` | `EventArgs` | The user began to hold the viewer. |
| `HoldEnded` | `EventArgs` | The user stopped holding the viewer. |
| `SwipedUp` | `EventArgs` | The user swiped up. |
| `SwipedDown` | `EventArgs` | The user swiped down. |
| `StoryFailed` | `StoryFailedEventArgs` | A picture or a video could not be loaded. |
| `Closed` | `EventArgs` | The close button was pressed, `Esc` was pressed, `CloseOnSwipeDown` closed it, or `Close()` was called. |

`StoryChangingEventArgs` has these properties:

|Name|Remark|
|-|-|
|CurrentIndex, CurrentItem|The story that is shown now.|
|NewIndex, NewItem|The story the viewer wants to go to.|
|IsAutomatic|`true` when the timer asked for the change, and `false` when the user or your code did.|
|Cancel|Set it to `true` to stay on the current story.|

`StoriesSelectionChangedEventArgs` has `OldIndex`, `NewIndex`, `OldItem` and `NewItem`. When there are no stories, `NewIndex` is `-1` and `NewItem` is `null`.

`StoryFailedEventArgs` has `Index`, `Item` and `Message`.

> [!NOTE]
> `StoryChanging` is raised when the viewer navigates by itself, and by `Next`, `Previous` and `GoTo`. It is not raised when you set `SelectedIndex` yourself. Setting `SelectedIndex` shows the story directly.

> [!TIP]
> When the timer wants to move on and you cancel it (`IsAutomatic` is `true`), the story stays on the screen with a full progress bar. This is useful when you want the user to do something first, such as accepting a message. Call `Next()` when you are ready.

## Enums

### StoryLoadState

|Name|Remark|
|-|-|
|None|The picture has not been loaded yet.|
|Loading|The picture is loading. The timer waits.|
|Opened|The picture is loaded.|
|Failed|The picture could not be loaded. See `LoadError`.|

## Failed stories

While a picture or a video is loading, the timer of the story waits. If it takes longer than 8 seconds, the story counts as failed. When a story fails, `StoryFailed` is raised. If `SkipFailedStories` is `true`, the viewer then goes to the next story, and it stops doing this after as many failures in a row as there are stories, so it does not loop forever.

## Interaction

| Action | Result |
| --- | --- |
| Tap on the left part (`BackTapFraction`) | Goes to the previous story. |
| Tap on the rest of the viewer | Goes to the next story. |
| Press and hold | Pauses the story. `HoldStarted` and `HoldEnded` are raised and `IsHolding` is `true`. |
| Swipe up or down | Raises `SwipedUp` or `SwipedDown`. The swipe must be longer than `SwipeThreshold` and more vertical than horizontal. A swipe down also closes the viewer with `CloseOnSwipeDown`. |
| Close button | Calls `Close()`. |

A tap is a press that is shorter than `HoldThreshold` and moves less than 12 pixels. With a mouse, only the left button is used.

## Keyboard

The keys work when the viewer has the focus, which it gets when the user clicks it. Keys are left alone when the focus is inside the header or the footer, so typing in a reply box does not change the story.

| Key | Result |
| --- | --- |
| `Right` | Next story. |
| `Left` | Previous story. |
| `Space` | Pauses or resumes. |
| `Esc` | Closes the viewer. |

## Accessibility

- The viewer reacts to keys as described above, so it can be used without a pointer.
- Stories change by themselves. Give the user a way to pause (`Space`, or press and hold), and think about `AutoPlay="False"` for users who need more time.
- Set `AutomationProperties.Name` on your own content and on the footer controls. The viewer does not describe the stories for assistive technology, and it does not use `Title` or `Id` for that.
- Do not put important information only in the pictures. Use `Caption` as well.

## Customization

The colors can be overridden by redefining these theme resources. The control style is `DefaultStoriesViewerStyle`.

|Resource|Remark|
|-|-|
|StoriesViewerBackground|The background behind the stories (black).|
|StoriesViewerForeground|The text color (white).|
|StoriesViewerProgressBrush|The filled part of the progress bars.|
|StoriesViewerTrackBrush|The progress bars behind it.|
|StoriesViewerTopScrimBrush, StoriesViewerBottomScrimBrush|The dark gradients behind the header and behind the caption and footer, so white text can be read on any picture. In high contrast they are transparent.|
|StoriesViewerCloseButtonForeground, StoriesViewerCloseButtonForegroundPointerOver|The color of the close button.|
|StoriesViewerCloseButtonBackgroundPointerOver, StoriesViewerCloseButtonBackgroundPressed|The background of the close button.|

The close button uses the style `StoriesViewerCloseButtonStyle`. The template needs these parts: `PART_Image` (`Image`), `PART_Media` (`MediaPlayerElement`), `PART_Custom` (`ContentPresenter`), `PART_Gesture` (`Grid`), `PART_SegmentHost` (`Grid`), `PART_Caption` (`TextBlock`), `PART_Footer` (`ContentPresenter`) and `PART_CloseButton` (`Button`).

## Example

```xml
<Page.Resources>
    <LinearGradientBrush x:Key="SunriseBrush" StartPoint="0,0" EndPoint="1,1">
        <GradientStop Offset="0" Color="#FFFF7E5F" />
        <GradientStop Offset="1" Color="#FFFEB47B" />
    </LinearGradientBrush>

    <DataTemplate x:Key="StoryTemplate" x:DataType="views:SampleStory">
        <Grid Background="{x:Bind Background}">
            <StackPanel HorizontalAlignment="Center" VerticalAlignment="Center" Spacing="12">
                <TextBlock HorizontalAlignment="Center" FontSize="96" Text="{x:Bind Emoji}" />
                <TextBlock FontSize="32"
                           FontWeight="Bold"
                           Foreground="White"
                           Text="{x:Bind Title}"
                           TextAlignment="Center" />
            </StackPanel>
        </Grid>
    </DataTemplate>
</Page.Resources>

<dev:StoriesViewer x:Name="Viewer"
                   Width="360"
                   Height="640"
                   BackTapFraction="0.3"
                   CloseOnSwipeDown="True"
                   Closed="Viewer_Closed"
                   Completed="Viewer_Completed"
                   DefaultDuration="0:0:5"
                   HoldThreshold="0:0:0.25"
                   ItemTemplate="{StaticResource StoryTemplate}"
                   PauseOnFocusLost="True"
                   PreloadCount="2"
                   SelectionChanged="Viewer_SelectionChanged"
                   SkipFailedStories="True"
                   StoryChanging="Viewer_StoryChanging">
    <dev:StoriesViewer.HeaderContent>
        <Grid ColumnSpacing="10">
            <Grid.ColumnDefinitions>
                <ColumnDefinition Width="Auto" />
                <ColumnDefinition Width="*" />
            </Grid.ColumnDefinitions>

            <PersonPicture Width="34" Height="34" DisplayName="Jane Doe" />

            <StackPanel Grid.Column="1" VerticalAlignment="Center">
                <TextBlock FontWeight="SemiBold" Foreground="White" Text="jane.doe" />
                <TextBlock FontSize="12" Foreground="White" Opacity="0.75" Text="2h ago" />
            </StackPanel>
        </Grid>
    </dev:StoriesViewer.HeaderContent>

    <dev:StoriesViewer.FooterContent>
        <TextBox PlaceholderText="Send message" />
    </dev:StoriesViewer.FooterContent>
</dev:StoriesViewer>
```

```csharp
public sealed partial class SampleStory
{
    public string Emoji { get; init; } = string.Empty;
    public string Title { get; init; } = string.Empty;
    public Brush? Background { get; init; }
}

Viewer.Items = new ObservableCollection<StoryItem>
{
    Make("🌅", "Good morning", "SunriseBrush", "First light over the bay.", 4),
    Make("☕", "Coffee break", "CoffeeBrush", "Flat white, no sugar.", 5),
    Make("🌙", "Good night", "NightBrush", "See you tomorrow.", 5)
};

private StoryItem Make(string emoji, string title, string brushKey, string caption, double seconds)
{
    return new StoryItem
    {
        Id = title,
        Title = title,
        Content = new SampleStory
        {
            Emoji = emoji,
            Title = title,
            Background = (Brush)Resources[brushKey]
        },
        Caption = caption,
        Duration = TimeSpan.FromSeconds(seconds)
    };
}

private void Viewer_SelectionChanged(object? sender, StoriesSelectionChangedEventArgs e)
{
    Status.Text = e.NewIndex < 0
        ? "No stories"
        : $"Story {e.NewIndex + 1} of {Viewer.ItemCount}  ({e.NewItem?.Title})";
}

private void Viewer_Completed(object? sender, EventArgs e)
{
    Status.Text = "Finished";
}

private void Viewer_Closed(object? sender, EventArgs e)
{
    Status.Text = "Closed";
}
```

### Pictures and videos

```csharp
Viewer.Items = new ObservableCollection<StoryItem>
{
    new() { ImageUri = new Uri("https://example.com/photo1.jpg"), Caption = "Day one", Duration = TimeSpan.FromSeconds(4) },
    new() { ImageUri = new Uri("https://example.com/photo2.jpg"), Caption = "Day two" },

    // A video plays to its end, unless you set a Duration
    new() { MediaUri = new Uri("https://example.com/clip.mp4"), Caption = "The trip" }
};

Viewer.IsMuted = true;
Viewer.ImageStretch = Stretch.UniformToFill;
```

### Block or allow changes

```csharp
// Set Cancel to true to block a change from a tap, a key or the timer.
private void Viewer_StoryChanging(object? sender, StoryChangingEventArgs e)
{
    if (e.IsAutomatic && MustReadFirst)
    {
        e.Cancel = true;
    }
}
```

### Remember what was seen

```csharp
// Start at the first story that was not seen
Viewer.ResumeAtFirstUnseen = true;
Viewer.Items = LoadStories();   // IsSeen can be set when you load the stories

// Or jump there later
if (!Viewer.GoToFirstUnseen())
{
    Status.Text = "You have seen everything";
}
```

### Control it from code

```csharp
Viewer.Pause();
Viewer.Resume();
Viewer.Next();
Viewer.Previous();
Viewer.GoTo(2);
Viewer.Restart();
Viewer.RestartCurrent();

// Show your own progress next to the viewer
Viewer.ProgressChanged += (s, progress) => MyProgressBar.Value = progress;
```

![StoriesViewer](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/StoriesViewer.gif)

# Demo
you can run [demo](https://github.com/Ghost1372/DevWinUI) and see this feature.
