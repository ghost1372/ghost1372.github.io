---
title: MultiSelectComboBox
---

`MultiSelectComboBox` is a drop-down for picking several items. Selected items are shown as chips, with a search box, select all, clear, optional item counts, an optional apply button and hierarchical (parent/child) items.

# Attributes

## Data

| Name | Type | Description |
|-|-|-|
|ItemsSource|object|The items to choose from.|
|DisplayMemberSelector|Func&lt;object, string?&gt;|Returns the text to show for an item. Without it, `ToString()` is used.|
|ChildrenSelector|Func&lt;object, IEnumerable?&gt;|Returns the children of an item, or null for a leaf. Enables hierarchical items.|
|CountSelector|Func&lt;object, object?&gt;|Returns a number shown beside each item, such as `logistics (109)`.|
|SelectedItems (read-only)|IReadOnlyList&lt;object&gt;|The selected leaf items.|
|IsDropDownOpen (read-only)|bool|Whether the drop-down is open.|

> [!NOTE]
> `DisplayMemberSelector`, `ChildrenSelector` and `CountSelector` are code-only properties. Set them in code before or after `ItemsSource`; the list reloads either way.

## Appearance and behavior

| Name | Type | Default |
|-|-|-|
|Header|string|Empty|
|Description|string|Empty|
|PlaceholderText|string|Select items…|
|MaxVisibleChips|int|2|
|OverflowStyle|MultiSelectComboBoxOverflowStyle|Summary|
|SelectionVisual|MultiSelectComboBoxVisual|CheckBox|
|WrapChips|bool|false|
|IsCompact|bool|false|
|ShowSearchBox|bool|true|
|ShowSelectAll|bool|true|
|ShowClearButton|bool|true|
|ShowChipRemoveButtons|bool|true|
|ShowApplyButton|bool|false|

`MultiSelectComboBoxOverflowStyle` values: `Summary`, `Stacked`, `Solid`, `Light`, `Fade`. They decide how the chips beyond `MaxVisibleChips` are shown.

`MultiSelectComboBoxVisual` values: `CheckBox`, `Highlight`.

With `ShowApplyButton="True"`, changes made while the drop-down is open stay pending until the user presses Apply, which raises `Applied`.

## Text and localization

Every label can be replaced. Format strings use `{0}`, `{1}` placeholders.

| Name | Default |
|-|-|
|SearchPlaceholderText|Search…|
|SearchBoxAutomationName|Search items|
|SelectAllText|Select all|
|SelectAllResultsText|Select all results|
|SelectAllFormat|{0} ({1})|
|ClearAllText|Clear all|
|ClearButtonAutomationName|Clear selection|
|NoMatchesText|No matches|
|NoItemsText|No items|
|ApplyButtonText|Apply|
|CountFormat|{0} of {1} selected|
|CompactPlaceholderFormat|{0} ({1})|
|SummaryChipFormat|{0} selected|
|OverflowChipFormat|+{0}|
|RemoveChipFormat|Remove {0}|
|ItemCountFormat|{0} ({1})|
|ExpandItemFormat|Expand {0}|
|CollapseItemFormat|Collapse {0}|
|SelectedItemFormat|{0}, selected|
|PartlySelectedItemFormat|{0}, partly selected|
|UnselectedItemFormat|{0}, not selected|
|SelectedItemsSeparator|Separator used by `GetSelectedText()`|
|SelectionAutomationFormat|{0}: {1}|

# Methods

| Name | Description |
|-|-|
|SelectItems(IEnumerable&lt;object&gt;)|Replaces the selection with the given items. Selecting a parent selects all its leaves.|
|SelectItem(object)|Adds an item. Returns whether the selection changed.|
|DeselectItem(object)|Removes an item. Returns whether the selection changed.|
|ToggleItem(object)|Toggles an item.|
|IsSelected(object)|Whether the item (or all leaves of a parent) is selected.|
|SelectAll()|Selects everything.|
|ClearSelection()|Clears the selection.|
|InvertSelection()|Selects what is not selected and deselects the rest.|
|GetSelectedText(string? separator = null)|The selected items' text joined by `separator`, or `SelectedItemsSeparator` when null.|
|ExpandAll() / CollapseAll()|Expands or collapses all parents.|
|SetItemExpanded(object, bool)|Expands or collapses one parent.|
|OpenDropDown() / CloseDropDown()|Opens or closes the drop-down from code.|
|RefreshItems()|Reloads the list, for example after the underlying data changed.|

# Events

| Name | Event args | Description |
|-|-|-|
|SelectionChanged|SelectionChangedEventArgs|The selection changed.|
|DropDownOpened||The drop-down opened.|
|DropDownClosed||The drop-down closed.|
|SearchTextChanged|string|The text in the search box changed.|
|Applied||The Apply button was pressed.|
|ChipRemoving|MultiSelectComboBoxChipRemovingEventArgs (`Text`, `Items`, `Cancel`)|A chip's remove button was pressed. Set `Cancel` to keep the items. For a summary or overflow chip, `Items` holds every item it represents.|
|ItemExpandedChanged|MultiSelectComboBoxItemExpandedEventArgs (`Item`, `IsExpanded`)|A parent item was expanded or collapsed.|

# Example

```xml
<dev:MultiSelectComboBox x:Name="CountryBox"
                         Header="Countries"
                         MaxVisibleChips="2"
                         OverflowStyle="Summary"
                         PlaceholderText="Pick countries…"
                         SelectionChanged="CountryBox_SelectionChanged"
                         SelectionVisual="CheckBox"
                         ShowSearchBox="True"
                         ShowSelectAll="True" />
```

```cs
public record Country(string Name, string Code);

private readonly List<Country> _countries =
[
    new("Germany", "DE"),
    new("Japan", "JP"),
    new("Brazil", "BR"),
    new("Canada", "CA"),
];

public MainPage()
{
    InitializeComponent();

    // The box shows plain text for strings. For your own types,
    // tell it which text to display.
    CountryBox.DisplayMemberSelector = o => ((Country)o).Name;
    CountryBox.ItemsSource = _countries;

    // Pre-select items by passing the objects themselves.
    CountryBox.SelectItems(_countries.Take(2));
}

private void CountryBox_SelectionChanged(object sender, SelectionChangedEventArgs e)
{
    // SelectedItems holds the selected objects.
    var names = CountryBox.SelectedItems.Cast<Country>().Select(c => c.Name).ToList();
    CountryResult.Text = names.Count == 0
        ? "Nothing selected"
        : $"Selected: {string.Join(", ", names)}";
}

// Other ways to change the selection from code.
// CountryBox.SelectAll();
// CountryBox.ClearSelection();
// CountryBox.InvertSelection();
// CountryBox.ToggleItem(_countries[0]);
```

## Hierarchy

Selecting a parent selects all of its leaves.

```xml
<dev:MultiSelectComboBox x:Name="ProductBox"
                         Description="You can choose as many as you want"
                         Header="Choose a product"
                         MaxVisibleChips="3"
                         PlaceholderText="Pick products…"
                         ShowSearchBox="False" />
```

```cs
public record Product(string Name, IReadOnlyList<Product>? Children = null);

var products = new List<Product>
{
    new("Compass"),
    new("Atlas", [new("Vector Search"), new("Atlas CLI")]),
    new("Relational Migrator"),
};

ProductBox.DisplayMemberSelector = o => ((Product)o).Name;

// Return the children of an item, or null for a leaf.
ProductBox.ChildrenSelector = o => ((Product)o).Children;

ProductBox.ItemsSource = products;
ProductBox.SelectItems(products.Take(2));

// Expand or collapse parents from code.
// ProductBox.ExpandAll();
// ProductBox.CollapseAll();
// ProductBox.SetItemExpanded(products[1], true);
```

## Chips and overflow

Up to `MaxVisibleChips` chips are shown. The rest fold into one chip styled by `OverflowStyle`.

```xml
<dev:MultiSelectComboBox x:Name="ChipLimitBox"
                         Header="Countries (chips up to 2, then summary chip)"
                         MaxVisibleChips="2"
                         PlaceholderText="Pick countries…" />

<dev:MultiSelectComboBox OverflowStyle="Stacked" MaxVisibleChips="2" />
<dev:MultiSelectComboBox OverflowStyle="Solid" MaxVisibleChips="2" />
<dev:MultiSelectComboBox OverflowStyle="Light" MaxVisibleChips="2" />
<dev:MultiSelectComboBox OverflowStyle="Fade" MaxVisibleChips="2" />
```

## Counts and apply button

```xml
<dev:MultiSelectComboBox x:Name="TopicBox"
                         Applied="TopicBox_Applied"
                         Header="Topics"
                         ShowApplyButton="True" />
```

```cs
public record Topic(string Name, int Count);

TopicBox.DisplayMemberSelector = o => ((Topic)o).Name;

// The number is shown beside each item, such as "logistics (109)".
TopicBox.CountSelector = o => ((Topic)o).Count;

TopicBox.ItemsSource = new List<Topic>
{
    new("green building", 70),
    new("industry 4.0", 15),
    new("logistics", 109),
    new("nutrition", 4),
};

// Applied is raised when the user presses the apply button.
private void TopicBox_Applied(object? sender, EventArgs e)
{
    ApplyResult.Text = TopicBox.SelectedItems.Count == 0
        ? "Applied: all topics"
        : $"Applied: {TopicBox.GetSelectedText(", ")}";
}
```

![MultiSelectComboBox](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/MultiSelectComboBox.gif)

# Demo
you can run [demo](https://github.com/Ghost1372/DevWinUI) and see this feature.
