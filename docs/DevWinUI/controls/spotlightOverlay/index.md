---
title: SpotlightOverlay
---

`SpotlightOverlay` dims an area of your page and cuts a hole around one element, so the user's attention goes to that element. It can highlight a single element, or walk the user through a list of steps (a guided tour or onboarding), and it can show your own callout content next to the highlighted element. The cutout glides from one target to the next, and the overlay follows the target if it moves or changes size.

## Basic usage

The overlay stretches to fill the space given to it by its parent and stays hidden until it is opened. Place it as the **last child** of the layout panel you want to dim, so it is drawn above the other content. For a whole page or window, put it in the root panel.

```xml
<Grid>
    <StackPanel Padding="24" Spacing="12">
        <Button x:Name="SaveButton" Content="Save" />
        <Button Click="Highlight_Click" Content="Highlight Save" />
    </StackPanel>

    <dev:SpotlightOverlay x:Name="Spotlight" />
</Grid>
```

```csharp
private void Highlight_Click(object sender, RoutedEventArgs e) => Spotlight.Show(SaveButton);
```

> [!NOTE]
> The target must be loaded, visible and have a size, and it must be in the same visual tree as the overlay. If it is not, no cutout is drawn and the area is simply dimmed.

## Property

The following are dependency properties and can be set in XAML or through bindings. Defaults are shown where useful.

### Target and state

| Property | Default | Description |
| --- | --- | --- |
| `Target` | `null` | The element to highlight. Changing it while the overlay is open moves the cutout to the new element. During a tour it is set for you from the current step. |
| `IsOpen` | `false` | Opens or closes the overlay. You can also use `Show`, `Start` and `Close`. |

### Cutout

| Property | Default | Description |
| --- | --- | --- |
| `CutoutShape` | `RoundedRectangle` | Shape of the cutout. See [SpotlightOverlayShape](#spotlightoverlayshape). |
| `CutoutPadding` | `8` | Space between the target and the edge of the cutout. |
| `CutoutCornerRadius` | `8` | Corner radius of the cutout. It is only used by the `RoundedRectangle` shape. |
| `IsTargetInteractive` | `true` | When `true`, the user can click and use the highlighted element. When `false`, the cutout is covered and pressing it raises `TargetPressed` instead. |

### Appearance

| Property | Default | Description |
| --- | --- | --- |
| `OverlayBrush` | `SpotlightOverlayBackground` | Brush of the dimmed area. |
| `OutlineBrush` | `SpotlightOverlayOutline` | Brush of the outline and the animation effects around the cutout. |
| `OutlineThickness` | `2` | Thickness of the outline around the cutout. |

### Animation

| Property | Default | Description |
| --- | --- | --- |
| `TargetAnimation` | `None` | Animation played around the cutout. See [SpotlightOverlayAnimation](#spotlightoverlayanimation). |
| `AnimationLayer` | `Extra` | Which part of the cutout the animation is applied to. See [SpotlightOverlayAnimationLayer](#spotlightoverlayanimationlayer). |
| `AnimationDuration` | `350 ms` | Length of the movement of the cutout (and of the callout) when the target changes. A zero or negative value skips the movement and the fade in and out. |
| `BringTargetIntoView` | `true` | Scrolls the target into view when it becomes the highlighted element. |

### Interaction

| Property | Default | Description |
| --- | --- | --- |
| `IsLightDismissEnabled` | `true` | Closes the overlay when the dimmed area is pressed. |
| `CloseOnEscape` | `true` | Closes the overlay when <kbd>Escape</kbd> is pressed. |
| `NavigateWithArrowKeys` | `true` | During a tour, <kbd>Right</kbd> goes to the next step and <kbd>Left</kbd> goes to the previous one. The arrow keys are left alone while a `TextBox` has focus. |

### Callout

| Property | Default | Description |
| --- | --- | --- |
| `CalloutContent` | `null` | Any content (a text, a panel, a card ...) shown next to the cutout. With no content, no callout is shown. When there is no target, the callout is centered. |
| `CalloutPlacement` | `Auto` | Side of the target where the callout is shown. See [SpotlightOverlayPlacement](#spotlightoverlayplacement). |
| `CalloutGap` | `12` | Space between the cutout and the callout. |
| `CalloutMaxWidth` | `360` | Maximum width of the callout. It is also limited to the width of the overlay. |

> [!NOTE]
> The overlay does not draw any text, buttons or arrows for you. What the callout shows, including the title, message and the Back/Next buttons of a tour, is entirely up to the `CalloutContent` you provide. The callout always stays inside the overlay.

### Read-only members

These are plain properties, not dependency properties.

| Property | Description |
| --- | --- |
| `Steps` | The list of [SpotlightOverlayStep](#spotlightoverlaystep) of a tour. Add your steps to it. |
| `StepIndex` | Zero-based index of the current step, or `-1` when no tour is running. |
| `StepCount` | Number of steps in `Steps`. |
| `CurrentStep` | The current `SpotlightOverlayStep`, or `null` when no tour is running. |
| `CanGoBack` | `true` when a tour is running and the current step is not the first one. |
| `IsLastStep` | `true` when a tour is running and the current step is the last one. |

## Methods

|Name|Remark|
|-|-|
|Show(FrameworkElement target, object? callout = null)|Highlights a single element and opens the overlay. Any running tour state is cleared. If `callout` is not `null`, it replaces `CalloutContent`.|
|Start(int index = 0)|Starts the tour at the given step (the index is clamped to the valid range) and opens the overlay. Does nothing if `Steps` is empty.|
|Next()|Goes to the next step. On the last step, it raises `Finished` and closes the overlay. Does nothing when the overlay is closed or no tour is running.|
|Previous()|Goes to the previous step. Does nothing on the first step.|
|GoTo(int index)|Goes to the given step while the overlay is open. An index outside the list is ignored.|
|Close()|Closes the overlay.|
|Refresh()|Redraws the cutout with the current look settings. The look properties (cutout padding, radius and shape, callout settings, `IsTargetInteractive`) already do this when they change, and the overlay follows the target by itself, so you rarely need to call it.|

## Events

| Event | Event data | When it is raised |
| --- | --- | --- |
| `Opened` | `EventArgs` | The overlay has been opened. |
| `Closed` | `EventArgs` | The overlay has finished closing (after the fade-out). At this point `CurrentStep` is `null`, `StepIndex` is `-1`, and focus has been returned to the element that had it before the overlay opened. |
| `StepChanged` | `EventArgs` | A tour step has been applied, including the first one when you call `Start`. Use it to update your callout. |
| `Finished` | `EventArgs` | `Next` was called on the last step. `Closed` follows. |
| `DimmedClicked` | `EventArgs` | The dimmed area was pressed. |
| `Dismissed` | `EventArgs` | The overlay was closed because the dimmed area was pressed and `IsLightDismissEnabled` is `true`. |
| `TargetPressed` | `EventArgs` | The highlighted area was pressed while `IsTargetInteractive` is `false`. |

> [!NOTE]
> When the overlay opens, focus moves to the first focusable element of the callout and `Tab` cycles inside the overlay. When it closes, focus returns to where it was.

## SpotlightOverlayStep

One step of a tour. Only `Target` is required. The optional members override the matching setting of the overlay for this step; when they are `null`, the overlay's own value is used.

| Member | Default | Description |
| --- | --- | --- |
| `Target` | `null` | The element to highlight in this step. |
| `Title` | `""` | A title for your callout. The overlay does not draw it, read it in `StepChanged`. |
| `Message` | `""` | A message for your callout. The overlay does not draw it, read it in `StepChanged`. |
| `Shape` | `null` | Overrides `CutoutShape`. |
| `Padding` | `null` | Overrides `CutoutPadding`. |
| `CornerRadius` | `null` | Overrides `CutoutCornerRadius`. |
| `Placement` | `null` | Overrides `CalloutPlacement`. |
| `Tag` | `null` | Any data you want to attach to the step. |

A step can be created with `new SpotlightOverlayStep()` or with `new SpotlightOverlayStep(target, title, message)`.

## Enums

### SpotlightOverlayShape

|Name|Remark|
|-|-|
|RoundedRectangle|A rectangle with rounded corners (see `CutoutCornerRadius`).|
|Rectangle|A rectangle with square corners.|
|Circle|A circle. It is sized to the longer side of the target (plus padding) and centered on it.|
|Ellipse|An ellipse that fits the target (plus padding).|
|Diamond|A diamond whose four points touch the middle of each side of the target's padded bounds.|
|Hexagon|A hexagon with a point at the top and at the bottom, drawn inside the target's padded bounds.|
|Star|A five-point star drawn inside the target's padded bounds.|

> [!NOTE]
> `CutoutCornerRadius` is only used by `RoundedRectangle`. `Rectangle` always has square corners, and the other shapes ignore it.

> [!TIP]
> `Diamond`, `Hexagon` and `Star` are drawn inside the padded bounds of the target, so the corners of a rectangular target can fall outside the cutout and stay dimmed. Increase `CutoutPadding` (or `Padding` on a step) if the target is clipped.

### SpotlightOverlayAnimation

|Name|Remark|
|-|-|
|None|No animation.|
|Pulse|The outline (or the halo around it) grows thicker and thinner.|
|Ripple|Rings around the cutout light up one after another, from the inside out, and fade away.|
|Flash|The outline (or the halo) blinks.|
|Glow|A soft glow fades in and out.|
|MarchingAnts|A dashed outline that moves around the cutout.|
|Breathe|The outline (or the halo) slowly fades in and out.|

### SpotlightOverlayAnimationLayer

|Name|Remark|
|-|-|
|Extra|The animation is drawn on extra shapes around the cutout, such as a halo or ripple rings. This is the default.|
|MainBorder|The animation is applied to the outline of the cutout itself.|
|Both|Both layers are animated.|

### SpotlightOverlayPlacement

The overlay tries the side you asked for first and, if the callout does not fit there, tries the other sides in turn, so the callout stays inside the overlay.

|Name|Remark|
|-|-|
|Auto|Tries Bottom, then Top, Right and Left.|
|Bottom|Below the target. Same order as `Auto`.|
|Top|Above the target. Then Bottom, Right and Left.|
|Right|To the right of the target. Then Left, Bottom and Top.|
|Left|To the left of the target. Then Right, Bottom and Top.|

## Customization

The colors can be overridden by redefining these theme resources. The control style is `DefaultSpotlightOverlayStyle`.

|Resource|Remark|
|-|-|
|SpotlightOverlayBackground|Brush of the dimmed area. Black with 70% opacity in the dark theme and 50% in the light theme.|
|SpotlightOverlayOutline|Brush of the outline and the animation effects (the system accent color).|
|SpotlightOverlayBlockerBrush|Brush that covers the cutout while `IsTargetInteractive` is `false`. It is transparent by default.|

## Example

A guided tour with a callout. The callout content is yours, and `StepChanged` is where it is updated.

```xml
<Grid>
    <Grid Padding="24" ColumnSpacing="12">
        <Grid.ColumnDefinitions>
            <ColumnDefinition Width="*" />
            <ColumnDefinition Width="Auto" />
            <ColumnDefinition Width="Auto" />
        </Grid.ColumnDefinitions>

        <AutoSuggestBox x:Name="SearchBox" PlaceholderText="Search" />
        <Button x:Name="NewButton" Grid.Column="1" Content="New" />
        <PersonPicture x:Name="Avatar" Grid.Column="2" Width="40" Height="40" />
    </Grid>

    <dev:SpotlightOverlay x:Name="Spotlight"
                          CutoutCornerRadius="10"
                          DimmedClicked="Spotlight_DimmedClicked"
                          StepChanged="Spotlight_StepChanged"
                          TargetAnimation="Pulse">
        <dev:SpotlightOverlay.CalloutContent>
            <Border Padding="16"
                    Background="{ThemeResource SolidBackgroundFillColorBaseBrush}"
                    BorderBrush="{ThemeResource CardStrokeColorDefaultBrush}"
                    BorderThickness="1"
                    CornerRadius="8">
                <StackPanel Spacing="8">
                    <TextBlock x:Name="StepTitle" Style="{ThemeResource SubtitleTextBlockStyle}" />
                    <TextBlock x:Name="StepText" TextWrapping="Wrap" />
                    <TextBlock x:Name="StepCounter" Foreground="{ThemeResource TextFillColorSecondaryBrush}" />
                    <StackPanel Orientation="Horizontal" Spacing="8">
                        <Button x:Name="BackButton" Click="Back_Click" Content="Back" />
                        <Button x:Name="NextButton" Click="Next_Click" Content="Next" Style="{StaticResource AccentButtonStyle}" />
                    </StackPanel>
                </StackPanel>
            </Border>
        </dev:SpotlightOverlay.CalloutContent>
    </dev:SpotlightOverlay>
</Grid>
```

```csharp
public MainPage()
{
    InitializeComponent();

    Spotlight.Steps.AddRange(new[]
    {
        new SpotlightOverlayStep(SearchBox, "Search", "Find anything in one place."),
        new SpotlightOverlayStep(NewButton, "New", "Create something new from here."),
        new SpotlightOverlayStep(Avatar, "Your profile", "Account and settings live here.")
        {
            Shape = SpotlightOverlayShape.Circle,
            Padding = new Thickness(6)
        }
    });
}

private void StartTour_Click(object sender, RoutedEventArgs e) => Spotlight.Start();

private void Spotlight_StepChanged(object? sender, EventArgs e)
{
    if (Spotlight.CurrentStep is not { } step)
    {
        return;
    }

    StepTitle.Text = step.Title;
    StepText.Text = step.Message;
    StepCounter.Text = $"{Spotlight.StepIndex + 1} / {Spotlight.StepCount}";
    BackButton.IsEnabled = Spotlight.CanGoBack;
    NextButton.Content = Spotlight.IsLastStep ? "Done" : "Next";
}

private void Next_Click(object sender, RoutedEventArgs e) => Spotlight.Next();

private void Back_Click(object sender, RoutedEventArgs e) => Spotlight.Previous();

private void Spotlight_DimmedClicked(object? sender, EventArgs e) => Spotlight.Close();
```

### Highlight one element without a tour

`Show` highlights a single element. Pass `null` as the callout (or set `CalloutContent` to `null`) to show only the cutout.

```csharp
Spotlight.CalloutContent = null;
Spotlight.Show(SearchBox);
```

### Block the highlighted element

With `IsTargetInteractive` set to `false` the user cannot use the highlighted element, and pressing it raises `TargetPressed`.

```xml
<dev:SpotlightOverlay x:Name="Spotlight"
                      IsTargetInteractive="False"
                      IsLightDismissEnabled="False"
                      TargetPressed="Spotlight_TargetPressed" />
```

![SpotlightOverlay](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/SpotlightOverlay.gif)

# Demo
you can run [demo](https://github.com/Ghost1372/DevWinUI) and see this feature.
