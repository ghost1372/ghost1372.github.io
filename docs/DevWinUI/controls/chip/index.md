---
title: Chip
---

`Chip` is a compact element for tags, filters, status and actions. `ChipGroup` hosts a set of chips and adds selection, input, reordering, overflow and shared defaults.

A `ChipGroup` can hold static `Chip` children or be bound to a collection with `ItemsSource`.

# Chip

## Attributes

| Name | Type | Default |
|-|-|-|
|Text|string|Empty|
|Icon|IconElement|null|
|IconSource|IconSource|null|
|Badge|string|Empty|
|Kind|ChipKind|Standard|
|Size|ChipSize|Medium|
|Shape|ChipShape|Auto|
|IsSelected|bool|false|
|IsClickEnabled|bool|false|
|Command|ICommand|null|
|CommandParameter|object|null|
|IsRemovable|bool|false|
|RemoveCommand|ICommand|null|
|RemoveCommandParameter|object|null|
|RemoveButtonAutomationNameFormat|string|Remove {0}|
|IsEditable|bool|false|
|MaxTextWidth|double|PositiveInfinity|
|TintColor|Color|Transparent|
|Progress|double|NaN (no progress)|
|FadeBrush|Brush|null|
|StackedBrush|Brush|null|
|StackedLayerBrush|Brush|null|
|StackedBackLayerBrush|Brush|null|
|SelectionStyle|ChipSelectionStyle|Accent|
|IsSelectedIconVisible|bool|true|
|SelectedIconSource|IconSource|null|
|SelectedBackground|Brush|null|
|SelectedBorderBrush|Brush|null|
|SelectedForeground|Brush|null|
|Status|ChipStatus|None|
|IsStatusPulsing|bool|false|
|StatusDescription|string|Empty|
|AvatarSource|ImageSource|null|
|AvatarDisplayName|string|Empty|
|IsEditing (read-only)|bool|false|

## Methods

| Name | Description |
|-|-|
|BeginEdit()|Starts inline editing of the text.|
|CommitEdit()|Applies the edited text.|
|CancelEdit()|Discards the edit.|

## Events

| Name | Description |
|-|-|
|Click|Raised when the chip is clicked (set `IsClickEnabled` or `Command`).|
|RemoveRequested|Raised when the remove button is pressed (requires `IsRemovable`).|
|EditCommitting|Raised before an edit is applied. Set `NewText` to change it, or `Cancel` to reject it.|

## Enums

| Enum | Values |
|-|-|
|ChipKind|Standard, Accent, Stacked, Solid, Light, Fade, Success, Warning, Critical, Info, Outline, Dashed|
|ChipSize|Medium, Small, Large|
|ChipShape|Auto, Rounded, Pill, Square|
|ChipSelectionStyle|Accent, Matching, Soft, Outline|
|ChipStatus|None, Neutral, Success, Warning, Critical, Info, Auto|

# ChipGroup

`ChipGroup` is an `ItemsControl`.

## Attributes

| Name | Type | Default |
|-|-|-|
|SelectionMode|ChipSelectionMode|None|
|SelectedItem|object|null|
|IsWrapping|bool|true|
|MaxRows|int|0 (no limit)|
|Orientation|Orientation|Horizontal|
|AreChipsStretched|bool|false|
|ChipSpacing|double|6|
|AreAnimationsEnabled|bool|true|
|AppearAnimation|ChipAnimation|Scale|
|IsInputEnabled|bool|false|
|InputPlaceholderText|string|Empty|
|Suggestions|object|null|
|AllowDuplicates|bool|false|
|SubmitOnLostFocus|bool|false|
|RemoveOnRequest|bool|false|
|CanReorderChips|bool|false|
|AllowChipTransfer|bool|false|
|OverflowAutomationNameFormat|string|Show {0} more|
|OverflowBrush|Brush|null|
|OverflowForeground|Brush|null|
|OverflowLayerBrush|Brush|null|
|OverflowBackLayerBrush|Brush|null|
|DefaultKind|ChipKind|Standard|
|DefaultSize|ChipSize|Medium|
|DefaultShape|ChipShape|Auto|
|DefaultSelectionStyle|ChipSelectionStyle|Accent|
|DefaultIsRemovable|bool|false|
|DefaultIsEditable|bool|false|
|DefaultIsSelectedIconVisible|bool|true|
|DefaultSelectedIconSource|IconSource|null|
|SelectedItems (read-only)|IList&lt;object&gt;||

`ChipSelectionMode` values: `None`, `Single`, `Multiple`. `ChipAnimation` values: `None`, `Fade`, `Scale`, `Pop`, `SlideUp`, `SlideIn`.

The `Default*` properties apply to every chip in the group. A value set directly on a chip wins over the group default.

## Events

| Name | Event args | Description |
|-|-|-|
|SelectionChanged|ChipSelectionChangedEventArgs (`AddedItems`, `RemovedItems`)|Selection changed.|
|ChipClick|ChipClickEventArgs (`Chip`, `Item`)|A clickable chip was clicked.|
|ChipRemoveRequested|ChipRemoveRequestedEventArgs (`Chip`, `Item`)|Removal of a chip was requested. The group removes the item only when `RemoveOnRequest` is `true`.|
|ChipEditCommitting|ChipEditCommittingEventArgs (`Chip`, `Item`, `OldText`, `NewText`, `Cancel`, `Handled`)|An inline edit is about to be applied.|
|ChipSubmitted|ChipSubmittedEventArgs (`Text`, `Item`, `Cancel`, `Handled`)|Text was submitted from the input box. Set `Item` to add a custom object instead of the text.|
|ChipMoving|ChipMovingEventArgs (`Item`, `Source`, `Target`, `OldIndex`, `NewIndex`, `Cancel`, `Handled`)|A chip is being reordered or moved to another group.|

> [!NOTE]
> For a bound group, `Item` is the data item. For static chips it is the `Chip` itself.

# Examples

## Kinds

```xml
<dev:ChipGroup>
    <dev:Chip Text="Standard" />
    <dev:Chip Kind="Accent" Text="3 selected" />
    <dev:Chip Kind="Stacked" Text="+4" />
    <dev:Chip Kind="Solid" Text="Solid" />
    <dev:Chip Kind="Light" Text="Light" />
    <dev:Chip Kind="Fade" Text="Fade" />
</dev:ChipGroup>
```

## Selection

```xml
<!-- Single selection with static chips -->
<dev:ChipGroup SelectionChanged="Filters_SelectionChanged" SelectionMode="Single">
    <dev:Chip IsSelected="True" Text="All" />
    <dev:Chip Text="Unread" />
    <dev:Chip Text="Flagged" />
</dev:ChipGroup>

<!-- Multiple selection with a bound collection -->
<dev:ChipGroup ItemsSource="{x:Bind Topics}"
               SelectionChanged="Filters_SelectionChanged"
               SelectionMode="Multiple" />
```

```cs
private void Filters_SelectionChanged(object? sender, ChipSelectionChangedEventArgs e)
{
    // Static chips are their own items. Bound groups report the data item.
    if (sender is ChipGroup group)
    {
        var names = group.SelectedItems.Select(item => item is Chip chip ? chip.Text : item.ToString());
        SelectionText.Text = $"Selected: {string.Join(", ", names)}";
    }
}

// Clear the selection
group.SelectedItems.Clear();
```

## Removable chips

```xml
<dev:ChipGroup ChipRemoveRequested="Tags_ChipRemoveRequested" ItemsSource="{x:Bind Tags}">
    <dev:ChipGroup.ItemTemplate>
        <DataTemplate x:DataType="x:String">
            <dev:Chip IsRemovable="True" Text="{x:Bind}" />
        </DataTemplate>
    </dev:ChipGroup.ItemTemplate>
</dev:ChipGroup>
```

```cs
public ObservableCollection<string> Tags { get; } = ["WinUI", "XAML", "C#", "Fluent"];

private void Tags_ChipRemoveRequested(object? sender, ChipRemoveRequestedEventArgs e)
{
    // e.Item is the data item for bound groups, or the Chip itself for static chips.
    if (e.Item is string tag)
    {
        Tags.Remove(tag);
    }
}
```

With `RemoveOnRequest` the group removes the item itself, so no event handler is needed. `ChipRemoveRequested` is still raised, but don't remove the item there.

```xml
<dev:ChipGroup DefaultIsRemovable="True"
               ItemsSource="{x:Bind Tags}"
               RemoveOnRequest="True" />
```

## Input with suggestions

```xml
<dev:ChipGroup ChipRemoveRequested="InputTags_ChipRemoveRequested"
               InputPlaceholderText="Add a tag"
               IsInputEnabled="True"
               ItemsSource="{x:Bind InputTags}"
               Suggestions="{x:Bind SuggestedTags}">
    <dev:ChipGroup.ItemTemplate>
        <DataTemplate x:DataType="x:String">
            <dev:Chip IsRemovable="True" Text="{x:Bind}" />
        </DataTemplate>
    </dev:ChipGroup.ItemTemplate>
</dev:ChipGroup>
```

```cs
public ObservableCollection<string> InputTags { get; } = ["WinUI", "XAML"];

public string[] SuggestedTags { get; } = ["Accessibility", "Animation", "Composition", "Fluent", "Performance"];

// Allow the same tag twice
group.AllowDuplicates = true;
```

## Submit on lost focus

Text is submitted when you press Enter or type a comma. Set `SubmitOnLostFocus` to also submit leftover text when the input box loses focus. `ChipSubmitted` and the duplicate check still apply.

```xml
<dev:ChipGroup InputPlaceholderText="Add an email address"
               IsInputEnabled="True"
               ItemsSource="{x:Bind Emails}"
               RemoveOnRequest="True"
               DefaultIsRemovable="True"
               SubmitOnLostFocus="True" />
```

```cs
public ObservableCollection<string> Emails { get; } = [];
```

## Reorder and move between groups

Both groups must be bound to an `ObservableCollection` so chips can move between them.

```xml
<dev:ChipGroup AllowChipTransfer="True"
               CanReorderChips="True"
               ItemsSource="{x:Bind Backlog}" />

<dev:ChipGroup AllowChipTransfer="True"
               CanReorderChips="True"
               ItemsSource="{x:Bind Done}" />
```

```cs
public ObservableCollection<string> Backlog { get; } = ["Research", "Prototype", "Review"];

public ObservableCollection<string> Done { get; } = ["Setup"];
```

## Overflow

Limit the group to a number of rows. Chips that do not fit are folded into an overflow chip.

```xml
<dev:ChipGroup AppearAnimation="Scale"
               ItemsSource="{x:Bind ManyTags}"
               MaxRows="1"
               SelectionMode="Multiple" />
```

## Inline editing

```xml
<dev:ChipGroup DefaultIsEditable="True" ItemsSource="{x:Bind EditableTags}" />
```

```cs
// Make a single chip editable
chip.IsEditable = true;
```

## Status dot

```xml
<dev:ChipGroup>
    <dev:Chip IsStatusPulsing="True" Status="Success" StatusDescription="Online" Text="Live" />
    <dev:Chip Status="Warning" StatusDescription="Degraded" Text="Build" />
    <dev:Chip Status="Critical" StatusDescription="Offline" Text="Server" />
    <dev:Chip Status="Neutral" StatusDescription="Idle" Text="Idle" />
</dev:ChipGroup>
```

## Progress

```xml
<dev:ChipGroup>
    <dev:Chip Progress="{x:Bind ProgressSlider.Value, Mode=OneWay}"
              StatusDescription="Uploading"
              Text="report.pdf" />
    <dev:Chip Progress="{x:Bind ProgressSlider.Value, Mode=OneWay}"
              Shape="Pill"
              Text="photos.zip"
              TintColor="#10893E" />
</dev:ChipGroup>
```

## Clickable chips

```xml
<dev:ChipGroup ChipClick="Actions_ChipClick">
    <dev:Chip IsClickEnabled="True" Text="Open" />
    <dev:Chip IsClickEnabled="True" Text="Share" />
</dev:ChipGroup>
```

## Group defaults

```xml
<dev:ChipGroup ChipRemoveRequested="ChipGroup_ChipRemoveRequested"
               ChipSpacing="10"
               DefaultIsRemovable="True"
               DefaultKind="Outline"
               DefaultShape="Pill"
               DefaultSize="Medium">
    <!-- Inherits everything from the group -->
    <dev:Chip Text="Inherits" />
    <!-- Overrides the kind -->
    <dev:Chip Kind="Accent" Text="Own kind" />
    <!-- Overrides the removable state -->
    <dev:Chip IsRemovable="False" Text="Not removable" />
</dev:ChipGroup>
```

![Chip](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/Chip.gif)
![Chip](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/Chip2.gif)
![Chip](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/Chip3.gif)
![Chip](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/Chip4.gif)
![Chip](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/Chip5.gif)
![Chip](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/Chip6.gif)
![Chip](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/Chip7.gif)

# Demo
you can run [demo](https://github.com/Ghost1372/DevWinUI) and see this feature.
