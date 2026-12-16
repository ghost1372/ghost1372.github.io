---
title: CollectionView
---

`CollectionView<T>` is a read-only, observable view over a list. It filters, searches and sorts the items without changing the source. It derives from `ObservableCollection<T>`, so you can bind it directly to `ItemsSource`.

## Quick start

```csharp
var view = new CollectionView<Product>(products)
{
    SearchDelay = TimeSpan.FromMilliseconds(200),
    IsLive = true,
};

view.AddSearchField(p => p.Name, nameof(Product.Name))
    .AddSearchField(p => p.Category, nameof(Product.Category))
    .ObserveProperty(nameof(Product.IsInStock));

view.SortDescriptions.Add(
    CollectionViewSortDescription.Create<Product, string>(p => p.Name, name: nameof(Product.Name)));

view.Filter = p => p.IsInStock;

ProductList.ItemsSource = view;
```

## Source

`Source` accepts any `IReadOnlyList<T>`. You can pass it to the constructor or set it later.

If the source implements `INotifyCollectionChanged` (such as `ObservableCollection<T>`), the view follows its changes. Otherwise, call `Refresh()` after changing it.

The view itself cannot be edited. Calling `Add`, `Insert`, `Remove`, `Move`, `Clear` or the indexer setter on it throws `NotSupportedException`. Change the source instead.

## Filtering

`Filter` is a predicate applied before the search. Set it to `null` to remove it.

```csharp
view.Filter = p => p.Price < 100;
```

If the predicate depends on state outside the items, call `Refresh()` when that state changes.

## Searching

Add one or more search fields, then set `SearchText`.

```csharp
view.AddSearchField(p => p.Name);
view.SearchText = "wireless mouse";
```

- The text is split on whitespace into tokens.
- An item matches when **every** token is found in **at least one** search field.
- Matching is `OrdinalIgnoreCase` by default. Change it with `SearchComparison`.
- With no search fields, the search text has no effect.
- `SearchDelay` debounces typing. Zero or less applies the change immediately, as does creating the view on a thread without a `DispatcherQueue`.

## Sorting

The first entry in `SortDescriptions` is the primary sort. Later entries break ties. Items that are still equal keep their source order.

```csharp
var byCategory = CollectionViewSortDescription.Create<Product, string>(p => p.Category);
var byPrice = CollectionViewSortDescription.Create<Product, decimal>(
    p => p.Price, ListSortDirection.Descending);

view.SortDescriptions.Add(byCategory);
view.SortDescriptions.Add(byPrice);

byPrice.Direction = ListSortDirection.Ascending; // refreshes the view
```

`Create` takes these arguments:

| Argument | Description |
|---|---|
| `key` | Selects the value to sort by. |
| `direction` | `Ascending` (default) or `Descending`. |
| `comparer` | Optional. Defaults to `Comparer<TKey>.Default`. |
| `name` | Optional property name, used for live updates. |

## Live updates

With `IsLive = true`, the view re-evaluates when an item raises `PropertyChanged` for an observed property. Items must implement `INotifyPropertyChanged`.

A property is observed when it is:

- registered with `ObserveProperty`,
- passed as `propertyName` to `AddSearchField`, or
- used as the `name` of a sort description.

A `PropertyChanged` event with a null or empty property name always triggers a refresh. Changes are batched through the `DispatcherQueue` when one is available.

Turning `IsLive` on does not refresh by itself. Call `Refresh()` if items may have changed while it was off.

## Batching changes

Each change to the filter, sorting or search setup refreshes the view. Use `DeferRefresh()` to refresh once after several changes.

```csharp
using (view.DeferRefresh())
{
    view.SortDescriptions.Clear();
    view.SortDescriptions.Add(byCategory);
    view.Filter = p => p.IsInStock;
}
```

## Change notifications

Adding or removing a single source item normally raises a matching `Add` or `Remove`. Other changes to the visible items raise `Reset`, which can affect selection and scroll position in list controls.

## Cleanup

Call `Dispose()` when you no longer need the view. It unsubscribes from the source and its items and stops the search timer. This matters when the source lives longer than the page.

## API reference

### Properties

| Property | Description |
|---|---|
| `Source` | The list being viewed. |
| `SortDescriptions` | Ordered sort levels. |
| `Filter` | Predicate applied before the search. |
| `SearchText` | Whitespace-separated search tokens. |
| `SearchComparison` | How search text is compared. |
| `SearchDelay` | Debounce delay for `SearchText`. |
| `IsLive` | Enables updates on item property changes. |

### Methods

| Method | Description |
|---|---|
| `AddSearchField(selector, propertyName)` | Adds a searchable field. `propertyName` is optional. |
| `ClearSearchFields()` | Removes all search fields. |
| `ObserveProperty(propertyName)` | Observes a property for live updates. |
| `ClearObservedProperties()` | Clears properties registered for observation. Sort names still apply. |
| `DeferRefresh()` | Suspends refreshes until the scope is disposed. |
| `Refresh()` | Re-evaluates the view. |
| `Dispose()` | Releases subscriptions and the timer. |


![CollectionView](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/CollectionView.gif)

# Demo
you can run [demo](https://github.com/Ghost1372/DevWinUI) and see this feature.