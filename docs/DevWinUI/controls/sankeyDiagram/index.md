---
title: SankeyDiagram
---

`SankeyDiagram` draws a Sankey diagram: boxes (nodes) joined by ribbons (flows) whose width shows how much moves from one node to the next. It is useful for budgets, energy and traffic flows, funnels, and anything else where you want to see where a quantity comes from and where it goes.

The control lays the diagram out for you. You give it nodes and flows, and it finds the columns, orders the nodes, sizes everything to the available space and animates the result. It supports selection and highlighting of whole paths, a legend, flow labels, drag to rearrange, cycles (flows that go backwards), keyboard navigation and several color palettes.

## Property

The following are dependency properties and can be set in XAML or through bindings. Defaults are shown where useful.

### Data

| Property | Default | Description |
| --- | --- | --- |
| `Nodes` | empty | The nodes, as an `ObservableCollection<SankeyNode>`. See [SankeyNode](#sankeynode). This is a plain property, not a dependency property. |
| `Links` | empty | The flows, as an `ObservableCollection<SankeyLink>`. See [SankeyLink](#sankeylink). This is a plain property, not a dependency property. |
| `NodesSource` | `null` | Your own collection of nodes. When it is set, it is used instead of `Nodes`. |
| `LinksSource` | `null` | Your own collection of flows. When it is set, it is used instead of `Links`. |

The diagram is redrawn when items are added or removed from `Nodes` and `Links`, and from `NodesSource` and `LinksSource` when they implement `INotifyCollectionChanged`. Changing a property of an item that is already in the collection is not noticed. Call [Refresh](#methods) after you edit a node, a flow or the palette in place.

### Layout

| Property | Default | Description |
| --- | --- | --- |
| `NodeWidth` | `16` | The width of the node boxes. |
| `NodePadding` | `14` | The vertical space between nodes in the same column. It is reduced automatically when the diagram would not fit. |
| `ColumnAlignment` | `Justify` | Where nodes without a fixed `Column` are placed. See [SankeyColumnAlignment](#sankeycolumnalignment). |
| `NodeArrangement` | `Center` | How nodes are placed vertically inside a column. See [SankeyNodeArrangement](#sankeynodearrangement). |
| `OptimizeNodeOrder` | `false` | Reorders the nodes inside each column to reduce crossing flows. |
| `ShowEmptyNodes` | `false` | Shows nodes that have no flow. By default they are hidden. |
| `AllowNodeDragging` | `false` | Lets the user drag a node up and down. Use [ResetLayout](#methods) to undo. |

### Nodes

| Property | Default | Description |
| --- | --- | --- |
| `NodeShape` | `Rectangle` | The shape of the nodes. See [SankeyNodeShape](#sankeynodeshape). |
| `NodeCornerRadius` | `2` | Corner radius of the nodes. |
| `NodeStroke` | `null` | Outline brush of the nodes. When it is `null`, `SankeyDiagramNodeStrokeBrush` is used. |
| `NodeStrokeThickness` | `1` | Outline thickness of the nodes. |

### Flows

| Property | Default | Description |
| --- | --- | --- |
| `LinkColorMode` | `Gradient` | How a flow is colored. See [SankeyLinkColorMode](#sankeylinkcolormode). |
| `LinkOpacity` | `0.45` | Opacity of the flows. |
| `LinkCurvature` | `0.5` | How curved the flows are. |
| `LinkGap` | `0` | Horizontal space between a node and the flows that start or end at it. |
| `ShowLinkLabels` | `false` | Shows the value of each flow on the flow. |
| `LinkLabelFormat` | `null` | The number format of the flow labels. When it is `null`, `ValueFormat` is used. |
| `LinkLabelPosition` | `0.5` | Where along the flow the label sits, from `0` (start) to `1` (end). |
| `ShowFlowShimmer` | `true` | Shows a moving highlight over the flows. |
| `FlowShimmerBrush` | `SankeyDiagramFlowShimmerBrush` | The color of the shimmer. |

### Labels and text

| Property | Default | Description |
| --- | --- | --- |
| `ShowLabels` | `true` | Shows the name of each node. |
| `LabelPlacement` | `Auto` | Where node labels are drawn. A node can override it with its own `LabelPlacement`. See [SankeyLabelPlacement](#sankeylabelplacement). |
| `ShowValues` | `true` | Adds the value of the node after its label. |
| `ShowValuesInNodes` | `false` | Draws the value inside the node box. |
| `ValueFormat` | `0.##` | A .NET numeric format string used for all values, for example `N0`, `C0` or `0.0`. An invalid format falls back to `0.##`. |
| `LabelFormat` | `null` | A composite format that replaces the whole label. See [LabelFormat](#labelformat). |
| `HideOverlappingLabels` | `true` | Hides a label that would overlap another one. |
| `LabelFontSize` | `12` | Font size of the labels. |
| `LabelFontWeight` | `Normal` | Font weight of the labels. |
| `LabelForeground` | `null` | Color of the labels. When it is `null`, `Foreground` is used. |
| `LabelBackground` | `null` | Background behind the labels. |
| `LightForegroundBrush` | `SankeyDiagramLightForegroundBrush` | Text color used on dark colors, for text that is drawn on top of a node or a flow. |
| `DarkForegroundBrush` | `SankeyDiagramDarkForegroundBrush` | Text color used on light colors, for text that is drawn on top of a node or a flow. |
| `Title` | `null` | A title shown above the diagram. It is also the automation name, unless you set `AutomationProperties.Name`. |
| `ShowLegend` | `false` | Shows a legend. See [Legend](#legend). |
| `RichTooltips` | `true` | Shows a tooltip with details when the pointer is on a node or a flow. |

#### LabelFormat

`LabelFormat` is passed to `string.Format` with three arguments:

|Argument|Remark|
|-|-|
|`{0}`|The name of the node (its `Label`, or its `Id` when there is no label).|
|`{1}`|The value of the node. Use the usual numeric formats, for example `{1:N0}`.|
|`{2}`|The share of the node in its column, as a fraction from `0` to `1`. Use `{2:P0}` to show a percentage.|

For example `LabelFormat="{}{0} ({2:P0})"` shows `Housing (37 %)`. When `LabelFormat` is set, it replaces the label completely, so `ShowValues` has no effect. If the format is invalid, only the name is shown. In XAML, start the value with `{}` so it is not read as a markup extension.

### Colors

| Property | Default | Description |
| --- | --- | --- |
| `PalettePreset` | `Default` | One of the built-in color sets. See [SankeyPalettePreset](#sankeypalettepreset). |
| `Palette` | `null` | Your own list of colors. When it has at least one color, it is used instead of `PalettePreset`. |

A node uses its own `Color` if it has one. Otherwise it takes the next color of the palette, in the order of the nodes, and goes back to the first color after the last one. Nodes with the same `Group` share one color. A flow without its own `Color` is colored by `LinkColorMode`.

### Selection

| Property | Default | Description |
| --- | --- | --- |
| `SelectionMode` | `Single` | How many items can be selected, and how. See [SankeySelectionMode](#sankeyselectionmode). |
| `SelectionHighlight` | `Union` | How several selected items are combined. See [SankeySelectionHighlight](#sankeyselectionhighlight). |
| `LockHighlightOnSelection` | `true` | While something is selected, hovering other items does not change the highlight. |
| `SelectedNode` | `null` | The selected node. Setting it replaces the selection with that node. |
| `SelectedLink` | `null` | The selected flow. Setting it replaces the selection with that flow. |
| `SelectionBrush` | `SankeyDiagramSelectionBrush` | The outline drawn around selected items. It is transparent by default, so selection is shown by highlighting the path only. |
| `FocusBrush` | `SankeyDiagramFocusBrush` | The color of the focus rectangle shown when navigating with the keyboard. |

### Animation

| Property | Default | Description |
| --- | --- | --- |
| `AnimationsEnabled` | `true` | Animates changes to the data and the layout, and plays the entrance. |
| `AnimationDuration` | `400` | Duration in milliseconds of the animation when the data or layout changes. |
| `EntranceDuration` | `900` | Duration in milliseconds of the left-to-right reveal when the diagram is first shown. |

### Read-only members

| Property | Description |
| --- | --- |
| `SelectedNodes` | The selected nodes. |
| `SelectedLinks` | The selected flows. |
| `SelectedLegendEntries` | The names of the selected legend entries. |

All three are `ReadOnlyObservableCollection`s and are plain properties, not dependency properties.

## SankeyNode

| Property | Default | Description |
| --- | --- | --- |
| `Id` | `""` | A unique name for the node. Flows refer to it. Nodes with an empty or duplicate `Id` are ignored. |
| `Label` | `null` | The text of the node. When it is `null`, `Id` is shown. |
| `Color` | transparent | The color of the node. A transparent color (alpha `0`) means: take the color from the palette. |
| `Column` | `null` | Forces the node into this column, counted from `0`. When it is `null`, the column is calculated from the flows. Values are limited to `0` to `100`. |
| `Group` | `null` | Nodes with the same group share a color and one legend entry. |
| `LabelPlacement` | `null` | Overrides `SankeyDiagram.LabelPlacement` for this node. |

## SankeyLink

| Property | Default | Description |
| --- | --- | --- |
| `Source` | `""` | The `Id` of the node the flow starts at. |
| `Target` | `""` | The `Id` of the node the flow ends at. |
| `Value` | `0` | The size of the flow. It must be a number greater than `0`. |
| `Color` | transparent | The color of the flow. A transparent color means: use `LinkColorMode`. |

`SankeyLink` also has a constructor `SankeyLink(string source, string target, double value)`.

> [!NOTE]
> A flow is ignored if its `Value` is not a finite number greater than `0`, if the source or the target is not found in the nodes, or if it connects a node to itself. A node is as tall as the larger of its incoming and outgoing flow, so the flows do not need to add up. A node that has no valid flow is hidden, unless `ShowEmptyNodes` is `true`.

> [!TIP]
> A flow that goes back to the same column or to an earlier one, for example `Savings` flowing back into `Income`, is drawn as a loop below the diagram. You do not need to do anything special to use cycles.

## Methods

|Name|Remark|
|-|-|
|Select(SankeyNode node)|Selects a node. With `Single` mode it replaces the selection, otherwise it is added.|
|Select(SankeyLink link)|Selects a flow. With `Single` mode it replaces the selection, otherwise it is added.|
|SelectLegendEntry(string entry)|Selects a legend entry by its name.|
|Deselect(SankeyNode node)|Removes a node from the selection.|
|Deselect(SankeyLink link)|Removes a flow from the selection.|
|DeselectLegendEntry(string entry)|Removes a legend entry from the selection.|
|SelectAll()|Selects every node that is drawn. It does nothing with `Single` mode.|
|ClearSelection()|Clears all selected nodes, flows and legend entries.|
|GetNodeTotal(SankeyNode node)|Returns the total of a node, the larger of its incoming and outgoing flow. Returns `0` for an unknown node.|
|GetNodeTotal(string id)|The same, with the `Id` of the node.|
|GetSelectionTotal()|Adds up the totals of the selected nodes (including the nodes of selected legend entries, each counted once) and the values of the selected flows.|
|Refresh()|Redraws the diagram now. Call it after editing a node, a flow or the palette in place.|
|ResetLayout()|Puts nodes that were dragged back where the layout placed them.|
|PlayEntrance()|Plays the left-to-right entrance animation again.|

## Events

| Event | Event data | When it is raised |
| --- | --- | --- |
| `NodeInvoked` | `SankeyNode` | The user clicked a node, or pressed `Enter` or `Space` on the focused node. |
| `LinkInvoked` | `SankeyLink` | The user clicked a flow. |
| `SelectedNodeChanged` | `SankeyNode?` | `SelectedNode` has changed. |
| `SelectedLinkChanged` | `SankeyLink?` | `SelectedLink` has changed. |
| `SelectionChanged` | `SankeySelectionChangedEventArgs` | The selection has changed. |
| `NodeHovered` | `SankeyNode?` | The pointer moved onto a node, or off it. The event data is `null` when it left. |
| `LinkHovered` | `SankeyLink?` | The pointer moved onto a flow, or off it. The event data is `null` when it left. |
| `NodeRightTapped` | `SankeyNodeRightTappedEventArgs` | The user right-clicked a node. |
| `LinkRightTapped` | `SankeyLinkRightTappedEventArgs` | The user right-clicked a flow. |

`SankeySelectionChangedEventArgs` has these properties:

|Name|Remark|
|-|-|
|AddedNodes / RemovedNodes|The nodes that were added to or removed from the selection.|
|AddedLinks / RemovedLinks|The flows that were added to or removed from the selection.|
|AddedLegendEntries / RemovedLegendEntries|The legend entries (their names) that were added or removed.|

`SankeyNodeRightTappedEventArgs` has `Node` and `Position`. `SankeyLinkRightTappedEventArgs` has `Link` and `Position`. Use them to show your own context menu.

## Enums

### SankeyColumnAlignment

|Name|Remark|
|-|-|
|Justify|Nodes with no outgoing flow are moved to the last column, so all the ends line up on the right. This is the default.|
|Left|Every node is placed as far left as its incoming flows allow.|
|Right|Nodes are moved to the right, as close as possible to the nodes they flow into.|

### SankeyNodeArrangement

|Name|Remark|
|-|-|
|Center|The nodes of a column are stacked and centered vertically. This is the default.|
|Top|The nodes of a column are stacked at the top.|
|Bottom|The nodes of a column are stacked at the bottom.|
|Justify|The nodes of a column are spread over the full height, with equal space between them.|
|Relaxed|The nodes are moved vertically toward the nodes they are connected to, which makes the flows straighter.|

### SankeyNodeShape

|Name|Remark|
|-|-|
|Rectangle|A plain box. This is the default.|
|Arrow|An arrow-shaped node instead of a plain box.|

### SankeyLinkColorMode

|Name|Remark|
|-|-|
|Gradient|Each flow blends from the color of its source node to the color of its target node. This is the default.|
|Source|Each flow uses the color of its source node.|
|Target|Each flow uses the color of its target node.|

### SankeyLabelPlacement

|Name|Remark|
|-|-|
|Auto|Labels are placed to the right of the nodes, except in the last column, where they are placed to the left so they stay inside the control. This is the default.|
|Left|The label is on the left of the node.|
|Right|The label is on the right of the node.|
|Center|The label is drawn on top of the node.|
|Outside|Labels of the first column are placed to the left, and all other labels to the right.|

### SankeyPalettePreset

|Name|Remark|
|-|-|
|Default|A balanced set of 10 colors. This is the default.|
|Soft|A softer set of 10 colors.|
|Vivid|A brighter set of 10 colors.|
|Dark|A set of 10 colors meant for dark themes.|

### SankeySelectionMode

|Name|Remark|
|-|-|
|Single|One item is selected at a time. Clicking the selected item again clears the selection. This is the default.|
|Multiple|Clicking an item adds it to the selection, or removes it when it is already selected.|
|Extended|A normal click selects one item. Holding `Ctrl` while clicking adds or removes an item, like in a file list.|

### SankeySelectionHighlight

|Name|Remark|
|-|-|
|Union|Everything that belongs to any of the selected items is highlighted. This is the default.|
|Intersection|Only what all the selected items have in common is highlighted. For example, selecting two nodes shows only the flows that pass through both.|

## Selection and highlight

Nodes, flows and legend entries can all be selected. Selecting an item highlights its whole path, which means everything that leads into it and out of it, and dims the rest of the diagram. Hovering does the same, until something is selected (see `LockHighlightOnSelection`).

- Clicking the empty background clears the selection, unless `Ctrl` is held.
- `Esc` clears the selection.
- Use `GetSelectionTotal()` to show the sum of what is selected.

## Legend

Set `ShowLegend` to show a legend with one entry per group. The name of an entry is the `Group` of its nodes. A node without a `Group` gets its own entry, named after its `Label` (or `Id`). Hovering an entry highlights its nodes, and clicking it selects it, in the same way as clicking a node.

## Keyboard

The control is a tab stop. Tab to it or click it to give it focus. A focus rectangle shows the current node. The first arrow key press focuses the first node (the top node of the first column).

| Key | Result |
| --- | --- |
| Arrow `Up` / `Down` | Moves to the node above or below in the same column. |
| Arrow `Right` | Moves to the target of the largest outgoing flow. |
| Arrow `Left` | Moves to the source of the largest incoming flow. |
| `Enter` / `Space` | Selects the focused node (following `SelectionMode`) and raises `NodeInvoked`. |
| `Esc` | Clears the selection. |

## Accessibility

- The control is exposed as a group. Its name is `AutomationProperties.Name`, or `Title` when that is not set.
- Nodes can be reached and invoked with the keyboard, as described above.
- Set `Title` (or `AutomationProperties.Name`) so screen readers can announce what the diagram shows.

## Customization

The default colors can be overridden by redefining these theme resources. The control style is `DefaultSankeyDiagramStyle`.

|Resource|Remark|
|-|-|
|SankeyDiagramSelectionBrush|The outline of selected items (transparent).|
|SankeyDiagramFocusBrush|The keyboard focus rectangle (the accent color).|
|SankeyDiagramNodeStrokeBrush|The outline of the nodes (transparent).|
|SankeyDiagramFlowShimmerBrush|The moving highlight on the flows (`#96FFFFFF`).|
|SankeyDiagramLightForegroundBrush|Text color used on dark colors (white).|
|SankeyDiagramDarkForegroundBrush|Text color used on light colors (black).|
|SankeyDiagram{Preset}Palette0 ... SankeyDiagram{Preset}Palette9|The 10 colors (`Color` resources) of the `Default`, `Soft`, `Vivid` and `Dark` presets, for example `SankeyDiagramVividPalette3`.|

To change the colors for the whole app, redefine the palette `Color` resources. For a single diagram, set `Palette`.

## Example

```xml
<dev:SankeyDiagram x:Name="Diagram"
                   Height="520"
                   LinkHovered="OnLinkHovered"
                   NodeHovered="OnNodeHovered"
                   NodePadding="14"
                   NodeWidth="16"
                   SelectionChanged="OnDiagramSelectionChanged"
                   SelectionMode="Multiple"
                   ValueFormat="N0" />
```

```csharp
Diagram.Nodes.Add(new SankeyNode { Id = "salary", Label = "Salary" });
Diagram.Nodes.Add(new SankeyNode { Id = "freelance", Label = "Freelance" });
Diagram.Nodes.Add(new SankeyNode { Id = "income", Label = "Income" });
Diagram.Nodes.Add(new SankeyNode { Id = "housing", Label = "Housing" });
Diagram.Nodes.Add(new SankeyNode { Id = "savings", Label = "Savings" });

Diagram.Links.Add(new SankeyLink("salary", "income", 5000));
Diagram.Links.Add(new SankeyLink("freelance", "income", 1200));
Diagram.Links.Add(new SankeyLink("income", "housing", 2200));
Diagram.Links.Add(new SankeyLink("income", "savings", 1800));

private void OnDiagramSelectionChanged(object? sender, SankeySelectionChangedEventArgs e)
{
    int count = Diagram.SelectedNodes.Count + Diagram.SelectedLinks.Count + Diagram.SelectedLegendEntries.Count;
    StatusText.Text = count == 0
        ? "Nothing selected"
        : $"{count} selected, {Diagram.GetSelectionTotal():N0} total";
}

private void OnNodeHovered(object? sender, SankeyNode? node)
{
    HoverText.Text = node is null ? string.Empty : $"{node.Label ?? node.Id}: {Diagram.GetNodeTotal(node):N0}";
}

private void OnLinkHovered(object? sender, SankeyLink? link)
{
    HoverText.Text = link is null ? string.Empty : $"Flow: {link.Source} -> {link.Target} ({link.Value:N0})";
}
```

### Bind your own data

Use `NodesSource` and `LinksSource` when the data comes from a view model. With an `ObservableCollection`, the diagram follows every change.

```xml
<dev:SankeyDiagram LinksSource="{x:Bind ViewModel.Flows, Mode=OneWay}"
                   NodesSource="{x:Bind ViewModel.Items, Mode=OneWay}"
                   Title="Monthly budget"
                   ValueFormat="C0" />
```

### Groups, colors and legend

```csharp
Diagram.Nodes.Add(new SankeyNode { Id = "salary", Label = "Salary", Group = "Income" });
Diagram.Nodes.Add(new SankeyNode { Id = "freelance", Label = "Freelance", Group = "Income" });
Diagram.Nodes.Add(new SankeyNode { Id = "rent", Label = "Rent", Group = "Needs", Color = Colors.SteelBlue });

Diagram.ShowLegend = true;
Diagram.PalettePreset = SankeyPalettePreset.Vivid;

// Or use your own colors
Diagram.Palette = new List<Color> { Colors.Teal, Colors.Orange, Colors.Crimson };
```

### Columns, labels and values

```csharp
// Put a node in a specific column
Diagram.Nodes.Add(new SankeyNode { Id = "tax", Label = "Tax", Column = 3 });

Diagram.ColumnAlignment = SankeyColumnAlignment.Left;
Diagram.NodeArrangement = SankeyNodeArrangement.Relaxed;
Diagram.LabelPlacement = SankeyLabelPlacement.Outside;
Diagram.ValueFormat = "N0";
Diagram.LabelFormat = "{0} ({2:P0})";
Diagram.ShowLinkLabels = true;
Diagram.LinkLabelPosition = 0.5;
```

### Select from code

```csharp
Diagram.SelectionMode = SankeySelectionMode.Extended;
Diagram.SelectionHighlight = SankeySelectionHighlight.Intersection;

Diagram.Select(Diagram.Nodes[0]);
Diagram.SelectLegendEntry("Income");
double total = Diagram.GetSelectionTotal();

Diagram.ClearSelection();
```

### Drag, refresh and replay

```csharp
Diagram.AllowNodeDragging = true;
Diagram.ResetLayout();          // put dragged nodes back

Diagram.Nodes[0].Color = Colors.Red;
Diagram.Refresh();              // in-place edits are not noticed, so redraw

Diagram.PlayEntrance();         // play the reveal again
```

### Show a context menu

```csharp
Diagram.NodeRightTapped += (s, e) =>
{
    var flyout = new MenuFlyout();
    flyout.Items.Add(new MenuFlyoutItem { Text = $"Details for {e.Node.Label ?? e.Node.Id}" });
    flyout.ShowAt(Diagram, new FlyoutShowOptions { Position = e.Position });
};
```

![SankeyDiagram](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/SankeyDiagram.gif)

# Demo
you can run [demo](https://github.com/Ghost1372/DevWinUI) and see this feature.
