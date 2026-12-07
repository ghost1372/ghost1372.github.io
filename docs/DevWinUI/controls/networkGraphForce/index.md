---
title: NetworkGraphForce
---

`NetworkGraphForce` draws a network of nodes and connections as a force-directed graph. A physics simulation pushes the nodes apart, pulls connected nodes together and keeps the graph near the center, until the layout settles. The user can drag nodes, pan and zoom the view, and select nodes. Hovering or selecting a node highlights it and its neighbors and dims the rest.

You give the control a list of nodes and a list of edges. Nodes are connected by their `Id`.

## Property

The following are dependency properties and can be set in XAML or through bindings. Defaults are shown where useful.

### Data

| Property | Default | Description |
| --- | --- | --- |
| `Nodes` | `null` | The nodes of the graph, as an `IEnumerable<NetworkGraphNode>`. See [NetworkGraphNode](#networkgraphnode). |
| `Edges` | `null` | The connections between the nodes, as an `IEnumerable<NetworkGraphEdge>`. See [NetworkGraphEdge](#networkgraphedge). |

If `Nodes` or `Edges` implements `INotifyCollectionChanged` (for example `ObservableCollection<T>`), the graph is rebuilt when items are added or removed. With a plain `List<T>`, assign a new list to update the graph.

### Forces

Changing any of these properties heats the simulation up again, so the graph moves to its new layout.

| Property | Default | Description |
| --- | --- | --- |
| `LinkDistance` | `80` | The length an edge tries to have, in pixels. |
| `Repulsion` | `4000` | How strongly nodes push each other away. A larger value spreads the graph out. |
| `CenterGravity` | `0.03` | How strongly nodes are pulled toward the center. |
| `SpringStrength` | `0.08` | How strongly an edge pulls its two nodes toward `LinkDistance`. Values are limited to `0` to `0.5`. |
| `Damping` | `0.6` | How quickly the movement slows down. Values are limited to `0` to `0.95`. |

### Appearance

| Property | Default | Description |
| --- | --- | --- |
| `NodeRadius` | `8` | The base radius of a node. Each node grows by `1.5` for every connection it has, up to 8 connections. |
| `ShowLabels` | `true` | Shows the `Label` of each node under it. |
| `SelectionBrush` | `AccentFillColorDefaultBrush` | The color of the ring drawn around selected nodes. |

> [!NOTE]
> The usual control properties are used by the template: `Background`, `BorderBrush`, `BorderThickness` and `CornerRadius` style the frame around the graph, and `Foreground` colors the edges, the labels and the ring of pinned nodes. The control has a minimum size of `240 × 240`. Give it a `Height` (and a `Width` if it is not stretched), because the graph is drawn inside the control.

### Interaction

| Property | Default | Description |
| --- | --- | --- |
| `PinOnDrag` | `false` | Keeps a node where the user dropped it. The node stays pinned, which means the simulation does not move it, until it is unpinned. |
| `SelectionMode` | `Single` | How many nodes can be selected. See [NetworkGraphSelectionMode](#networkgraphselectionmode). |
| `SelectedNode` | `null` | The selected node. With multiple selection, it is the node that was selected last. Setting it replaces the selection, and setting it to `null` clears the selection. |

### Read-only members

| Property | Description |
| --- | --- |
| `SelectedNodes` | All selected nodes, in the order they were selected. This is a plain property, not a dependency property. |

## NetworkGraphNode

| Property | Default | Description |
| --- | --- | --- |
| `Id` | `""` | A unique name for the node. Edges refer to it. |
| `Label` | `""` | The text shown under the node and used as its tooltip and automation name. When it is empty, `Id` is used for the tooltip and automation name, and no label is drawn. |
| `Group` | `0` | The group of the node, which decides its color. There are 8 group colors, so the group number repeats after `7`. |
| `Fill` | `null` | A brush that replaces the color of the group. |
| `X`, `Y` | `0` | The position of the node, measured from the center of the graph. They are updated while the simulation runs. See the note below. |

> [!NOTE]
> A node with both `X` and `Y` equal to `0` is placed automatically: next to a neighbor that already has a position, or around the center. Nodes with a position keep it when the graph is rebuilt, so you can save `X` and `Y` and restore them later to bring back the same layout.

## NetworkGraphEdge

| Property | Default | Description |
| --- | --- | --- |
| `Source` | `""` | The `Id` of the first node. |
| `Target` | `""` | The `Id` of the second node. |
| `Weight` | `1` | The strength of the connection. A larger weight pulls the nodes together harder and draws a thicker line (the thickness is the weight limited to `1` to `4`). |

> [!NOTE]
> Edges have no direction. An edge is ignored if either `Id` is not found in `Nodes`, or if it connects a node to itself. If two edges connect the same two nodes, even in opposite directions, they are merged into one edge with the larger `Weight`.

## Methods

|Name|Remark|
|-|-|
|Reheat(double alpha = 1)|Wakes the simulation up so the nodes move again. `alpha` is the energy, from `0` to `1`. Use a small value for a gentle nudge.|
|ResetLayout()|Clears the positions and the pins of all nodes and lays the graph out again from the start.|
|SetPinned(NetworkGraphNode node, bool pinned)|Pins or unpins one node. A pinned node is not moved by the simulation.|
|UnpinAll()|Unpins every node.|
|ZoomToFit()|Resets the pan and zoom so the whole graph is visible.|
|Select(NetworkGraphNode node)|Selects a node. With `Single` mode it replaces the selection, with `Multiple` mode it is added.|
|Deselect(NetworkGraphNode node)|Removes a node from the selection.|
|ToggleSelection(NetworkGraphNode node)|Selects the node if it is not selected, otherwise deselects it.|
|SelectAll()|Selects every node. It only works with `Multiple` mode.|
|ClearSelection()|Clears the selection.|
|IsSelected(NetworkGraphNode node)|Returns `true` if the node is selected.|

## Events

| Event | Event data | When it is raised |
| --- | --- | --- |
| `NodeInvoked` | `NetworkGraphNode` | The user clicked a node (a press and release without dragging). |
| `NodeHovered` | `NetworkGraphNode?` | The pointer entered a node, or left it. The event data is `null` when the pointer left. |
| `SelectedNodeChanged` | `NetworkGraphNode?` | `SelectedNode` has changed. |
| `SelectionChanged` | `NetworkGraphSelectionChangedEventArgs` | The set of selected nodes has changed. |

`NetworkGraphSelectionChangedEventArgs` has these properties:

|Name|Remark|
|-|-|
|AddedNodes|The nodes that were added to the selection.|
|RemovedNodes|The nodes that were removed from the selection.|

> [!NOTE]
> A click raises `NodeInvoked` and also changes the selection, so `SelectionChanged` is raised as well. A click on a node always raises `NodeInvoked`, even when `SelectionMode` is `None`.

## Enums

### NetworkGraphSelectionMode

|Name|Remark|
|-|-|
|None|Nodes cannot be selected. Any existing selection is cleared.|
|Single|At most one node is selected. Selecting another node replaces the selection. If several nodes are selected when the mode is changed to `Single`, only the last one is kept. This is the default.|
|Multiple|Any number of nodes can be selected. Clicking a node toggles it. No modifier key is needed.|

## Interaction

| Action | Result |
| --- | --- |
| Click a node | Toggles its selection and raises `NodeInvoked`. |
| Drag a node | Moves the node. It is held in place while dragged, and the rest of the graph reacts. It stays pinned afterwards when `PinOnDrag` is `true`. |
| Double-click a node | Unpins it. A double-click is two clicks on the same node within 400 ms. |
| Drag the background | Pans the view. |
| Mouse wheel | Zooms in and out around the pointer, from `0.1` to `8` times. |
| Click the background | Clears the selection. |
| Double-click the background | Calls `ZoomToFit`. |
| Hover a node | Highlights the node and its neighbors, and dims everything else. |

When nothing is hovered, the selected nodes and their neighbors stay highlighted. Pinned nodes are drawn with a ring in the `Foreground` color.

> [!NOTE]
> The view fits itself to the graph while it moves and when the control is resized. Once the user pans or zooms, the view is left alone until `ZoomToFit` is called, the background is double-clicked, or the graph is rebuilt with all new nodes.

## Performance

The simulation runs with the rendering loop and stops by itself when the graph has settled. It starts again when the user drags a node, when a force property changes, or when the graph is changed. Graphs with more than 150 nodes use a faster approximation to calculate how nodes push each other away.

## Accessibility

- Each node has its `Label` (or its `Id`) as tooltip and automation name.
- Nodes are not tab stops, so selecting and dragging work with the pointer only. For keyboard scenarios, show your own list of the nodes and call `Select`, `Deselect` or `ToggleSelection` from it.

## Customization

The colors of the groups and the node outline can be overridden by redefining these theme resources. The control style is `DefaultNetworkGraphForceStyle`. Nodes and edges use their own styles, `DefaultNetworkGraphNodeItemStyle` and `DefaultNetworkGraphEdgeItemStyle`.

|Resource|Remark|
|-|-|
|NetworkGraphForceGroup0Brush ... NetworkGraphForceGroup7Brush|Fill colors of the 8 groups. They have different values for the dark theme, the light theme and high contrast.|
|NetworkGraphForceNodeStrokeBrush|The thin outline around every node (the app background color).|

## Example

```xml
<StackPanel Spacing="12">
    <dev:NetworkGraphForce x:Name="Graph"
                           Height="480"
                           BorderBrush="{ThemeResource CardStrokeColorDefaultBrush}"
                           BorderThickness="1"
                           CornerRadius="8"
                           PinOnDrag="True"
                           SelectionChanged="Graph_SelectionChanged"
                           SelectionMode="Single" />
    <TextBlock x:Name="SelectionText"
               HorizontalAlignment="Center"
               Text="Selected: none" />
</StackPanel>
```

```csharp
List<NetworkGraphNode> nodes =
[
    new() { Id = "core", Label = "Core", Group = 0 },
    new() { Id = "ui", Label = "UI", Group = 1 },
    new() { Id = "data", Label = "Data", Group = 2 },
    new() { Id = "net", Label = "Network", Group = 3 },
    new() { Id = "button", Label = "Button", Group = 1 },
    new() { Id = "sql", Label = "SQL", Group = 2 },
    new() { Id = "http", Label = "HTTP", Group = 3 }
];

List<NetworkGraphEdge> edges =
[
    new() { Source = "core", Target = "ui", Weight = 2 },
    new() { Source = "core", Target = "data", Weight = 2 },
    new() { Source = "core", Target = "net", Weight = 2 },
    new() { Source = "ui", Target = "button" },
    new() { Source = "data", Target = "sql" },
    new() { Source = "net", Target = "http" }
];

Graph.Nodes = nodes;
Graph.Edges = edges;

private void Graph_SelectionChanged(object? sender, NetworkGraphSelectionChangedEventArgs e)
{
    SelectionText.Text = Graph.SelectedNodes.Count == 0
        ? "Selected: none"
        : "Selected: " + string.Join(", ", Graph.SelectedNodes.Select(n => n.Label));
}
```

### Multiple selection

```xml
<dev:NetworkGraphForce x:Name="Graph" Height="480" SelectionMode="Multiple" />
```

```csharp
Graph.SelectAll();
Graph.ClearSelection();

// Select from code
Graph.Select(nodes[0]);
Graph.ToggleSelection(nodes[1]);
```

### Custom node colors

`Group` picks one of the 8 theme colors. To use any other color, set `Fill`.

```csharp
new NetworkGraphNode
{
    Id = "alert",
    Label = "Alert",
    Fill = new SolidColorBrush(Colors.Crimson)
}
```

### Update the graph at runtime

```csharp
var nodes = new ObservableCollection<NetworkGraphNode>(...);
var edges = new ObservableCollection<NetworkGraphEdge>(...);

Graph.Nodes = nodes;
Graph.Edges = edges;

// The graph is rebuilt, and existing nodes keep their positions
nodes.Add(new NetworkGraphNode { Id = "cache", Label = "Cache", Group = 2 });
edges.Add(new NetworkGraphEdge { Source = "data", Target = "cache" });
```

### Tune the layout and use the helpers

```csharp
Graph.LinkDistance = 120;
Graph.Repulsion = 6000;
Graph.CenterGravity = 0.05;
Graph.NodeRadius = 10;
Graph.ShowLabels = false;
Graph.PinOnDrag = true;

Graph.Reheat();
Graph.ResetLayout();
Graph.UnpinAll();
Graph.ZoomToFit();
```

![NetworkGraphForce](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/NetworkGraphForce.gif)

# Demo
you can run [demo](https://github.com/Ghost1372/DevWinUI) and see this feature.
