---
title: Drawer
---

`Drawer` is a slide-in panel that hosts secondary content (navigation, filters, settings, details) beside your main content. The panel can slide in from any edge, dims the main content behind a scrim, can push the main content back with a subtle parallax effect, and closes with Escape or by tapping outside it.

## Property

The following are dependency properties and can be set in XAML or through bindings. Defaults are shown where useful.

| Property | Default | Description |
| --- | --- | --- |
| `MainContent` | `null` | The page content that the drawer opens over. This is the content property, so it can be written directly between the `<dev:Drawer>` tags. |
| `DrawerContent` | `null` | The content shown inside the sliding panel. |
| `IsOpen` | `false` | Opens or closes the drawer. Changing it plays the open or close animation. |
| `Placement` | `Left` | The edge the panel slides in from. See [DrawerPlacement](#drawerplacement). |
| `DrawerSize` | `320` | Width of the panel for `Left`, `Right`, `Start` and `End`, or height of the panel for `Top` and `Bottom`. The panel never grows larger than the `Drawer` control itself. |
| `IsModal` | `true` | When `true`, a scrim dims the main content, focus moves into the drawer and `Tab` stays inside it. When `false`, the drawer is shown without a scrim and the main content stays interactive. |
| `LightDismissEnabled` | `true` | Allows the drawer to be closed by pressing `Escape` or by tapping the scrim. |
| `AnimationDuration` | `320 ms` | Length of the open animation. The close animation is shorter. A zero or negative value skips the animation. |
| `IsParallaxEnabled` | `true` | When the drawer is open and modal, scales the main content down slightly and shifts it away from the panel. Has no effect when `IsModal` is `false`. |

> [!NOTE]
> `Background` and `BorderBrush` are applied to the drawer panel, so you can restyle the panel with the usual properties.

## Events

| Event | Event data | When it is raised |
| --- | --- | --- |
| `Opened` | `Drawer`, `object?` | The open animation has finished. |
| `Closed` | `Drawer`, `object?` | The close animation has finished and focus has been returned. |

> [!NOTE]
> With `AnimationDuration` set to zero, `Opened` and `Closed` are raised immediately after `IsOpen` changes.

> [!WARNING]
> If `IsOpen` is changed before the control has loaded (for example `IsOpen="True"` in XAML), the drawer is simply laid out in that state. No animation plays and `Opened` is not raised.

## Enums

### DrawerPlacement

|Name|Remark|
|-|-|
|Left|Slides in from the left edge.|
|Right|Slides in from the right edge.|
|Top|Slides in from the top edge.|
|Bottom|Slides in from the bottom edge.|
|Start|The leading edge: left for `LeftToRight`, right for `RightToLeft`.|
|End|The trailing edge: right for `LeftToRight`, left for `RightToLeft`.|

> [!NOTE]
> Use `Start` and `End` instead of `Left` and `Right` when your app supports right-to-left languages. The edge is resolved from the control's `FlowDirection`, and it updates automatically if `FlowDirection` changes.

## Focus and keyboard

- When a modal drawer opens, focus moves to the first focusable element inside the panel and `Tab` cycles within the panel.
- When the drawer closes, focus returns to the element that had it before the drawer opened.
- Pressing `Escape` closes the drawer when `LightDismissEnabled` is `true` and focus is inside the control.

## Customization

The scrim color can be overridden by redefining this theme resource. The scrim opacity while open is fixed.

|Resource|Remark|
|-|-|
|DrawerScrimBrush|Color of the scrim shown behind a modal drawer.|

## Example

```xml
<dev:Drawer x:Name="SampleDrawer"
            Placement="Start"
            DrawerSize="320"
            IsModal="True"
            Opened="SampleDrawer_Opened"
            Closed="SampleDrawer_Closed">
    <dev:Drawer.MainContent>
        <StackPanel Padding="24" Spacing="12">
            <TextBlock Style="{ThemeResource TitleTextBlockStyle}" Text="Main content" />
            <Button Click="Open_Click" Content="Open drawer" />
            <TextBlock x:Name="StatusText" Text="Closed" />
        </StackPanel>
    </dev:Drawer.MainContent>
    <dev:Drawer.DrawerContent>
        <StackPanel Padding="20" Spacing="12">
            <TextBlock Style="{ThemeResource SubtitleTextBlockStyle}" Text="Drawer content" />
            <TextBlock Text="Press Escape or tap the scrim to dismiss." TextWrapping="Wrap" />
            <Button Click="Close_Click" Content="Close" />
        </StackPanel>
    </dev:Drawer.DrawerContent>
</dev:Drawer>
```

```csharp
private void Open_Click(object sender, RoutedEventArgs e) => SampleDrawer.IsOpen = true;

private void Close_Click(object sender, RoutedEventArgs e) => SampleDrawer.IsOpen = false;

private void SampleDrawer_Opened(Drawer sender, object? args) => StatusText.Text = "Opened";

private void SampleDrawer_Closed(Drawer sender, object? args) => StatusText.Text = "Closed";
```

### Bottom drawer without a scrim

A non-modal drawer leaves the main content fully interactive, which suits tool panels and inspectors.

```xml
<dev:Drawer Placement="Bottom"
            DrawerSize="220"
            IsModal="False"
            IsOpen="{x:Bind ViewModel.IsPanelOpen, Mode=TwoWay}">
    <dev:Drawer.MainContent>
        <TextBlock Margin="24" Text="Main content" />
    </dev:Drawer.MainContent>
    <dev:Drawer.DrawerContent>
        <TextBlock Margin="20" Text="Details panel" />
    </dev:Drawer.DrawerContent>
</dev:Drawer>
```

> [!NOTE]
> `Drawer` fills the space given to it by its parent, and the panel is sized relative to the `Drawer` control, not the window. Place it where you want the drawer to be contained, for example around a page's content area.

![Drawer](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/Drawer.gif)

# Demo
you can run [demo](https://github.com/Ghost1372/DevWinUI) and see this feature.
