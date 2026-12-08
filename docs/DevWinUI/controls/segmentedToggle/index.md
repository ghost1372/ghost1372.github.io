---
title: SegmentedToggle
---

`SegmentedToggle` is a single-select segmented control with an animated selection indicator. Use it to switch between a few related views or modes. It is an `ItemsControl`, so you can add `SegmentedToggleItem` children or bind `ItemsSource`.

# SegmentedToggle

## Attributes

| Name | Type | Default |
|-|-|-|
|SelectedIndex|int|-1|
|SelectedItem|object|null|
|SelectedValue|object|null|
|SelectedValuePath|string|Empty|
|Command|ICommand|null|
|CommandParameter|object|null|
|Orientation|Orientation|Horizontal|
|Kind|SegmentedToggleKind|Fill|
|BackgroundStyle|SegmentedToggleBackgroundStyle|Soft|
|IconPlacement|SegmentedToggleIconPlacement|Left|
|IndicatorPlacement|SegmentedToggleIndicatorPlacement|Bottom|
|IndicatorSize|SegmentedToggleIndicatorSize|Small|
|ShowSelectionIndicator|bool|true|
|ShowUnderlineTrack|bool|true|
|IsCompact|bool|false|
|SelectionIndicatorBrush|Brush|Accent brush (from the default style)|
|AnimationKind|SegmentedToggleAnimationKind|Elastic|
|IsSpotlightEnabled|bool|false|
|IsDragSelectionEnabled|bool|false|

## Events

| Name | Description |
|-|-|
|SelectionChanged|Raised when the selected item changes. Uses `SelectionChangedEventHandler`.|

## Enums

| Enum | Values |
|-|-|
|SegmentedToggleKind|Standard, Fill, Underline|
|SegmentedToggleBackgroundStyle|Soft, Outlined|
|SegmentedToggleIconPlacement|Left, Top|
|SegmentedToggleIndicatorPlacement|Bottom, Top, Left, Right|
|SegmentedToggleIndicatorSize|Large, Small|
|SegmentedToggleAnimationKind|None, Slide, Elastic, Bounce, Pulse, Fade|

- `BackgroundStyle` applies to the `Fill` and `Standard` kinds.
- `IndicatorPlacement` and `IndicatorSize` apply to the underline (`Underline` kind) and the accent bar (`Standard` kind). Use `Bottom` or `Top` when horizontal, `Left` or `Right` when vertical.
- `ShowSelectionIndicator="False"` hides the fill, underline or accent bar. The `Standard` kind keeps its raised background.
- `ShowUnderlineTrack` applies to the `Underline` kind in both orientations.

| AnimationKind | Behavior |
|-|-|
|None|The indicator jumps to the new item.|
|Slide|Plain slide.|
|Elastic|Stretches when jumping two or more items, otherwise slides.|
|Bounce|Overshoots and settles with a spring.|
|Pulse|Slides and briefly scales up.|
|Fade|Fades in at the new item.|

## Keyboard

Left and Right (horizontal) or Up and Down (vertical) move the selection. Home and End select the first and last enabled item.

# SegmentedToggleItem

## Attributes

| Name | Type | Default |
|-|-|-|
|Content|object|null|
|Icon|IconSource|null|
|SelectedIcon|IconSource|null|
|Badge|object|null|
|IsSelected|bool|false|

`Badge` accepts a number (count badge), `True` or a negative number (a plain dot), or `null`, `0` or `False` (no badge). Numeric and boolean strings work too.

# Example

```xml
<dev:SegmentedToggle x:Name="MainToggle"
                     AutomationProperties.Name="View"
                     SelectedIndex="0">
    <dev:SegmentedToggleItem Content="Home">
        <dev:SegmentedToggleItem.Icon>
            <FontIconSource FontSize="16" Glyph="&#xE80F;" />
        </dev:SegmentedToggleItem.Icon>
    </dev:SegmentedToggleItem>
    <dev:SegmentedToggleItem Content="Search">
        <dev:SegmentedToggleItem.Icon>
            <FontIconSource FontSize="16" Glyph="&#xE721;" />
        </dev:SegmentedToggleItem.Icon>
    </dev:SegmentedToggleItem>
    <dev:SegmentedToggleItem Badge="3" Content="Inbox">
        <dev:SegmentedToggleItem.Icon>
            <FontIconSource FontSize="16" Glyph="&#xE715;" />
        </dev:SegmentedToggleItem.Icon>
    </dev:SegmentedToggleItem>
</dev:SegmentedToggle>
```

## Selection

```xml
<dev:SegmentedToggle x:Name="ModeToggle"
                     AutomationProperties.Name="Mode"
                     SelectedIndex="2"
                     SelectionChanged="ModeToggle_SelectionChanged">
    <dev:SegmentedToggleItem Content="Off" />
    <dev:SegmentedToggleItem Content="Auto" />
    <dev:SegmentedToggleItem Content="On" />
</dev:SegmentedToggle>
```

```cs
private void ModeToggle_SelectionChanged(object sender, SelectionChangedEventArgs e)
{
    // SelectedItem is the SegmentedToggleItem, SelectedIndex is its position
    string selected = (ModeToggle.SelectedItem as ContentControl)?.Content?.ToString() ?? "None";
    ModeStatus.Text = $"Selected: {selected} (index {ModeToggle.SelectedIndex})";
}
```

## Icons

`Icon` is shown normally and `SelectedIcon` replaces it while the item is selected.

```xml
<dev:SegmentedToggle AutomationProperties.Name="Collection" SelectedIndex="0">
    <dev:SegmentedToggleItem Content="Favorites">
        <dev:SegmentedToggleItem.Icon>
            <FontIconSource FontSize="16" Glyph="&#xE734;" />
        </dev:SegmentedToggleItem.Icon>
        <dev:SegmentedToggleItem.SelectedIcon>
            <FontIconSource FontSize="16" Glyph="&#xE735;" />
        </dev:SegmentedToggleItem.SelectedIcon>
    </dev:SegmentedToggleItem>
</dev:SegmentedToggle>
```

## Badges

```xml
<!-- Badge accepts a number or True (a plain dot) -->
<dev:SegmentedToggle AutomationProperties.Name="Mailbox" SelectedIndex="0">
    <dev:SegmentedToggleItem x:Name="InboxItem" Badge="3" Content="Inbox" />
    <dev:SegmentedToggleItem Content="Sent" />
    <dev:SegmentedToggleItem Badge="True" Content="Drafts" />
    <dev:SegmentedToggleItem Badge="128" Content="Spam" />
</dev:SegmentedToggle>
```

```cs
// A number shows a count badge
InboxItem.Badge = 4;

// null removes the badge
InboxItem.Badge = null;

// true shows a plain dot without a number
InboxItem.Badge = true;
```

## Kinds and background styles

```xml
<dev:SegmentedToggle Kind="Fill" SelectedIndex="0">...</dev:SegmentedToggle>
<dev:SegmentedToggle Kind="Standard" BackgroundStyle="Outlined" SelectedIndex="0">...</dev:SegmentedToggle>
<dev:SegmentedToggle Kind="Underline" SelectedIndex="0">...</dev:SegmentedToggle>
```

## Indicator

```xml
<dev:SegmentedToggle Kind="Underline" IndicatorSize="Large" SelectedIndex="0">...</dev:SegmentedToggle>
<dev:SegmentedToggle Kind="Standard" IndicatorPlacement="Top" SelectedIndex="0">...</dev:SegmentedToggle>
<dev:SegmentedToggle Kind="Underline" ShowUnderlineTrack="False" SelectedIndex="0">...</dev:SegmentedToggle>
```

## Animation

```xml
<dev:SegmentedToggle AnimationKind="Bounce" SelectedIndex="0">...</dev:SegmentedToggle>
```

## Vertical rail

```xml
<dev:SegmentedToggle Kind="Underline"
                     Orientation="Vertical"
                     SelectedIndex="0">
    <dev:SegmentedToggleItem Content="Home" />
    <dev:SegmentedToggleItem Content="Search" />
    <dev:SegmentedToggleItem Badge="3" Content="Inbox" />
    <dev:SegmentedToggleItem Content="Settings" />
</dev:SegmentedToggle>
```

## Binding

```xml
<!-- ItemsSource: plain strings become the labels -->
<dev:SegmentedToggle ItemsSource="{x:Bind Sizes}" SelectedIndex="1" />

<!-- SelectedValuePath picks the property used as the value, Command runs on every change -->
<dev:SegmentedToggle x:Name="ViewToggle"
                     Command="{x:Bind ViewChangedCommand}"
                     ItemsSource="{x:Bind Views}"
                     SelectedValue="list"
                     SelectedValuePath="Key" />

<!-- Two controls stay in sync through a TwoWay SelectedValue binding -->
<dev:SegmentedToggle Kind="Underline"
                     IsCompact="True"
                     ItemsSource="{x:Bind Views}"
                     SelectedValue="{x:Bind ViewToggle.SelectedValue, Mode=TwoWay}"
                     SelectedValuePath="Key" />
```

```cs
public IReadOnlyList<string> Sizes { get; } = ["Small", "Medium", "Large"];

public IReadOnlyList<ViewOption> Views { get; } =
[
    new ViewOption("List", "list"),
    new ViewOption("Grid", "grid"),
    new ViewOption("Details", "details")
];

public IDelegateCommand ViewChangedCommand { get; }

public MainPage()
{
    // The command receives the selected value as its parameter
    ViewChangedCommand = DelegateCommand.Create(OnViewChanged);

    InitializeComponent();
}

// Select an item by its value instead of its index
ViewToggle.SelectedValue = "grid";

// null clears the selection
ViewToggle.SelectedValue = null;

[WinRT.GeneratedBindableCustomProperty]
public sealed partial class ViewOption
{
    public ViewOption(string name, string key)
    {
        Name = name;
        Key = key;
    }

    public string Name { get; }

    // SelectedValuePath="Key"
    public string Key { get; }

    // The label shown in the toggle
    public override string ToString() => Name;
}
```

![SegmentedToggle](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/SegmentedToggle.gif)

# Demo
you can run [demo](https://github.com/Ghost1372/DevWinUI) and see this feature.