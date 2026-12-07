---
title: RadialMenu
---

`RadialMenu` is a circular context menu. The user right-clicks (or presses and holds with touch, or presses the Menu key) anywhere on the control and the menu opens around that point. The items are drawn as slices of a pie or as round buttons on a circle. An item can contain more items, which open as a new ring or replace the current one, and the menu can be kept open all the time and used as a tool palette or a selector.

The control is a `ContentControl`. Its content is the normal content of your page, and the menu is drawn over it.

## Property

The following are dependency properties and can be set in XAML or through bindings. Defaults are shown where useful. All angles are in degrees, and an angle of `0` points to the right and grows clockwise, so `-90` points up.

### Items

| Property | Default | Description |
| --- | --- | --- |
| `Items` | empty | The top-level items, as a collection of [RadialMenuItem](#radialmenuitem). The control creates the collection, and setting it to `null` gives an empty one. The menu does not open while it is empty. |
| `OuterItems` | empty | Items of an extra ring around the menu. It is only used in the `Pie` layout. Items of this ring are invoked like the others, but their `Children` are not opened. |

### State

| Property | Default | Description |
| --- | --- | --- |
| `IsOpen` | `false` | Opens or closes the menu. Setting it to `true` opens the menu in the middle of the control. It also changes when the user opens or closes the menu. |
| `IsPersistent` | `false` | Keeps the menu open. A persistent menu opens as soon as the control is loaded, and it does not close when an item is invoked, when the user clicks outside, when the control loses the focus, or when the center is pressed. |
| `CollapseOnInvoke` | `false` | For a persistent menu: after an item of a submenu is invoked, goes back to the top level. |
| `IsAnimationEnabled` | `true` | Turns the opening, closing and hover animations on or off. |
| `SelectedIndex` | `-1` | The index of the selected top-level item, or `-1` for none. The selected item is drawn with `SelectionBrush`. |
| `SelectOnInvoke` | `false` | Selects a top-level item when it is invoked, and raises `SelectionChanged`. |

### Layout

| Property | Default | Description |
| --- | --- | --- |
| `Layout` | `Pie` | How the items are drawn. See [RadialMenuLayout](#radialmenulayout). |
| `SubmenuMode` | `Replace` | How the items of a submenu are shown. See [RadialMenuSubmenuMode](#radialmenusubmenumode). The `Nodes` layout always replaces. |
| `StartAngle` | `-90` | The angle of the middle of the first slice. |
| `SweepAngle` | `360` | The angle that all the top-level slices share, from `1` to `360`. Use a smaller value for a half or quarter menu. |

### Size and spacing

| Property | Default | Description |
| --- | --- | --- |
| `InnerRadius` | `36` | The radius of the center circle. It is never larger than 60% of `OuterRadius`. |
| `OuterRadius` | `120` | The outer radius of the top-level slices, and the radius of the circle of the `Nodes` layout. It is reduced when the control is too small, and it is never below `24`. |
| `SliceSpacing` | `2` | The gap between two slices. |
| `SubmenuSliceAngle` | `40` | With `SubmenuMode` set to `Rings`: the angle of one submenu slice with a `Weight` of `1`. It is never larger than the slice of the parent, and never below `5`. |
| `RingThickness` | `72` | With `Rings`: the thickness of each submenu ring. |
| `RingSpacing` | `4` | With `Rings`: the gap between two rings. |
| `OuterThickness` | `28` | The thickness of the ring of `OuterItems`. |
| `OuterSpacing` | `2` | The gap between the top-level ring and the ring of `OuterItems`. |
| `OuterStartAngle` | `-90` | The angle where the first item of `OuterItems` begins. The outer ring always covers the full circle. |
| `RimThickness` | `0` | The thickness of a rim at the outer edge of each slice. The rim is filled with `RimFill` of the item, or `RimBrush`. It cannot be more than 80% of the ring. |
| `ShowRimArrows` | `false` | Draws the arrow that tells there is a submenu on the rim, instead of in the slice. It needs a `RimThickness` above `0`. |

### Labels and icons

| Property | Default | Description |
| --- | --- | --- |
| `ShowLabels` | `false` | Shows the label of an item next to its icon. When it is `false`, an item that has an icon (a `Glyph` or an `ImageSource`) only shows the icon, and the label is shown in the center while the item is hovered. An item without an icon always shows its label. |
| `LabelAboveIcon` | `false` | Puts the label above the icon instead of below it. |
| `LabelPlacement` | `Inside` | In the `Nodes` layout: draws the label inside the node or outside of it. See [RadialMenuLabelPlacement](#radialmenulabelplacement). |

### Center

| Property | Default | Description |
| --- | --- | --- |
| `CenterText` | `""` | The text in the center when nothing else is shown there. |
| `CenterGlyph` | `""` | The icon in the center when there is no text. |
| `CenterContent` | `null` | Any element to show in the center. It is hidden while the center shows a label. |
| `CenterCaption` | `""` | A small text that is always shown in the center, above the label. |
| `CenterTitleSize` | `0` | The font size of the label in the center. `0` uses the font size of the control minus `2`, and not less than `8`. |
| `CenterShowsLabels` | `true` | Shows the `Label` and the `Description` of the hovered item in the center. When nothing is hovered, the selected item is shown. |
| `ShowCenterNav` | `false` | Shows a previous and a next button in the center, which move `SelectedIndex` and skip disabled items. It needs an `InnerRadius` of at least `44`. |
| `CenterStrokeThickness` | `2` | The thickness of the outline of the center circle. It is only drawn when `CenterStroke` is set. |

The center shows the first thing that applies: the label of the hovered item, an arrow back while a submenu is open, the label of the selected item, `CenterText`, `CenterGlyph`. Pressing the center goes one level back, or raises `CenterInvoked` at the top level.

### Nodes

These properties are only used by the `Nodes` layout.

| Property | Default | Description |
| --- | --- | --- |
| `NodeShape` | `Circle` | The shape of the nodes. See [RadialMenuNodeShape](#radialmenunodeshape). |
| `NodeSize` | `44` | The size of a node. A `Pill` is at least this wide, and wider when its content needs it. |
| `NodeCornerRadius` | `12` | The corner radius of a `RoundedSquare`. |
| `NodeStrokeThickness` | `1` | The thickness of the outline of a node. It is only drawn when `NodeStroke` is set. |
| `GlowBrush` | `null` | When it is set, a soft halo of this brush is drawn around the hovered or selected node. |
| `GlowRadius` | `14` | How far the halo reaches. |
| `TrackThickness` | `1` | The thickness of the circle the nodes are placed on. `0` hides it. |
| `TrackDashArray` | `null` | A dash pattern for the track, for example `1 4`. |
| `SecondaryTrackRadius` | `0` | The radius of a second, decorative circle. `0` hides it, and it is also hidden while `TrackThickness` is `0`. |
| `IndicatorStyle` | `None` | A marker behind the hovered node, or behind the selected node while nothing is hovered. See [RadialMenuIndicator](#radialmenuindicator). |
| `IndicatorAngle` | `36` | The width of the marker, from `1` to `359`. |
| `IndicatorThickness` | `28` | The thickness of the `Arc` marker. |
| `ShowNodeNotch` | `false` | Not used by the control at the moment and has no visible effect. |

### Brushes

When a brush is `null`, the value in the second column is used. The default style fills most of them from [theme resources](#customization).

| Property | Used when it is `null` | Description |
| --- | --- | --- |
| `SliceBrush` | theme resource | The fill of the slices of the top-level ring and the outer ring. |
| `SubmenuBrush` | `SliceBrush` | The fill of the slices of submenus. |
| `RimBrush` | the brush of the ring | The fill of the rim, when `RimThickness` is above `0`. |
| `HoverBrush` | theme resource | The highlight of the hovered slice. It is drawn with `HoverOpacity`. |
| `SelectionBrush` | `HoverBrush` | The color of the selected item. |
| `SliceStroke` | transparent | The outline of the slices. |
| `CenterBrush` | theme resource | The fill of the center circle. |
| `CenterStroke` | transparent | The outline of the center circle. |
| `CenterForeground` | automatic | The color of the text and the icon in the center. When it is `null`, a light or dark color is picked to fit `CenterBrush`. |
| `BackdropBrush` | `null` | Fills the whole control behind the menu while it is open, for example to dim the page. |
| `NodeBrush` | `SliceBrush` | The fill of the nodes. |
| `NodeSelectedBrush` | `SelectionBrush`, then `HoverBrush` | The fill of the selected or hovered node. |
| `NodeSelectedForeground` | automatic | The icon color of the selected or hovered node. |
| `NodeStroke` | theme resource | The outline of the nodes. |
| `TrackBrush` | `Foreground` | The color of the track. When it is `null` the track is drawn faint, at 20% opacity. |
| `IndicatorBrush` | `HoverBrush` | The color of the marker. |
| `LabelPillBrush` | theme resource | The background of the label that is drawn outside of a node. |
| `LabelPillForeground` | theme resource | The text color of that label. |
| `BadgeBrush` | theme resource | The background of the shortcut badge next to the label of an item. |
| `ContrastLightBrush` | white | The text color that is used on a dark fill. |
| `ContrastDarkBrush` | black | The text color that is used on a light fill. |
| `HoverOpacity` | `0.45` | The opacity of the hover highlight. This is a number, not a brush. |

> [!NOTE]
> Items use the `Foreground` of the control for their text and icon. An item that has its own `Fill` gets a light or a dark color instead, picked from `ContrastLightBrush` and `ContrastDarkBrush` by the brightness of that fill. The same happens for the center (with `CenterBrush`) and for the selected node. Set `Foreground` or `GlyphForeground` of an [item](#radialmenuitem) to use your own color.

## RadialMenuItem

`RadialMenuItem` is one entry of the menu. It is not a control. Its properties can be changed at any time and the open menu updates itself.

| Property | Default | Description |
| --- | --- | --- |
| `Label` | `""` | The text of the item. |
| `Glyph` | `""` | The icon as a glyph character of an icon font (for example ``). |
| `GlyphFontFamily` | `null` | The font of the glyph. When it is `null`, `Segoe Fluent Icons` with `Segoe MDL2 Assets` as the fallback is used. |
| `ImageSource` | `null` | An image used as the icon, instead of the glyph. It can be any `ImageSource`, such as `BitmapImage` or `SvgImageSource`. |
| `Fill` | `null` | The fill of this item, instead of the brush of the menu. |
| `RimFill` | `null` | The fill of the rim of this item. |
| `Foreground` | `null` | The text color of this item. |
| `GlyphForeground` | `null` | The icon color of this item. When it is `null`, `Foreground` is used. |
| `Weight` | `1` | The size of the slice compared to the others. An item with a `Weight` of `2` gets twice the angle of one with `1`. Values below `0.01` are treated as `0.01`. |
| `IsSpacer` | `false` | Makes the item an empty gap. It can not be hovered or invoked. |
| `IsEnabled` | `true` | Set it to `false` to show the item faded and not invokable. An item whose `Command` cannot execute is treated as disabled too. |
| `IsCheckable` | `false` | Toggles `IsChecked` every time the item is invoked. |
| `IsChecked` | `false` | The checked state. It can also be set from code to mark an item as the current one. |
| `ShowNode` | `true` | In the `Nodes` layout: set it to `false` to draw only the label, without a node. |
| `Shortcut` | `""` | A letter or a digit. While the menu is open, pressing that key invokes the item. In the `Nodes` layout, a shortcut is shown as a badge next to an outside label. |
| `Description` | `""` | A second line that is shown under the label in the center while the item is hovered. |
| `Command` | `null` | An `ICommand` that is executed with the item as parameter, after `ItemInvoked`. |
| `Tag` | `null` | Any object you want to attach to the item. |
| `Children` | empty | Sub-items. An item with children opens a submenu instead of being invoked. This is a read-only collection, so add items to it. |

The properties of `RadialMenuItem` (except `Tag` and `Children`) raise `PropertyChanged`, so it can be bound.

## Methods

|Name|Remark|
|-|-|
|Open(Point position)|Opens the menu around `position`, relative to the control. The menu is moved when needed to stay inside the control. If the control has no size yet, the menu opens as soon as it has one. Nothing happens when the control is disabled or `Items` is empty.|
|Close()|Closes the menu. It raises `Closed`.|
|Expand(params RadialMenuItem[] path)|While the menu is open, opens the submenus along the path. Pass the parent item first and its sub-items after it, for example `Expand(menu1, menu2)`. The path stops at the first item that is not in the previous level or has no children. Nothing happens when the menu is closed.|

## Events

| Event | Event data | When it is raised |
| --- | --- | --- |
| `ItemInvoked` | `RadialMenuItem` | The user picked an item that has no children, with the mouse, touch or the keyboard. For a checkable item, `IsChecked` is already changed. |
| `CenterInvoked` | `EventArgs` | The center was pressed (or `Esc` or `Backspace` was pressed) at the top level. In a submenu it goes back instead. |
| `Opened` | `EventArgs` | The menu opened. |
| `Closed` | `EventArgs` | The menu closed. |
| `SelectionChanged` | `RadialMenuItem` | The selected top-level item changed, because of `SelectOnInvoke` or the center buttons. It is not raised when you set `SelectedIndex` from code. |

> [!NOTE]
> Picking an item that has children does not raise `ItemInvoked`. It opens its submenu.

## Enums

### RadialMenuLayout

|Name|Remark|
|-|-|
|Pie|The items are slices of a ring around the center. This is the default.|
|Nodes|The items are round buttons placed on a circle, with a track behind them.|

### RadialMenuSubmenuMode

|Name|Remark|
|-|-|
|Replace|The submenu takes the place of the current items, and the center turns into a back button. This is the default.|
|Rings|The submenu is drawn as a new ring around the current one, next to its parent slice. Only the `Pie` layout can do this.|

### RadialMenuNodeShape

|Name|Remark|
|-|-|
|Circle|A round node. This is the default.|
|RoundedSquare|A square with rounded corners, set by `NodeCornerRadius`.|
|Pill|A wide node that holds the icon and the label next to each other.|

### RadialMenuLabelPlacement

|Name|Remark|
|-|-|
|Inside|The label is drawn in the node. This is the default.|
|Outside|The label is drawn next to the node, in a pill. A `Pill` node always draws it inside.|

### RadialMenuIndicator

|Name|Remark|
|-|-|
|None|No marker. This is the default.|
|Wedge|A wedge that reaches from the center circle to the track, `IndicatorAngle` wide.|
|Arc|A short arc on the track, `IndicatorAngle` wide and `IndicatorThickness` thick.|

The marker uses `IndicatorBrush`, or `HoverBrush` with `HoverOpacity` when `IndicatorBrush` is `null`.

## Behavior

- **Opening:** press the right mouse button on the control, press and hold with touch, press the `Menu` key or `Shift` + `F10` while the control has the focus. The menu opens around the pointer. With the keyboard it opens in the middle.
- **Gesture:** keep the right mouse button down, move the pointer onto an item, and release the button. If the pointer moved more than a few pixels, the item is invoked.
- **Closing:** the menu closes after an item is invoked, when the user clicks outside the items, when the control loses the focus, or when `Esc` is pressed at the top level. A persistent menu does none of this.
- **Keyboard:** the arrow keys move the highlight, `Home` and `End` jump to the first and the last item, `Enter` and `Space` invoke the highlighted item, `Esc` and `Backspace` go one level back (or close the menu at the top level), and a letter or a digit invokes the item whose `Shortcut` is that key.
- **Disabled items:** an item with `IsEnabled` set to `false`, an item that is a spacer, and an item whose command cannot execute are skipped by the keyboard and cannot be invoked.
- **Order of events when invoking:** the item is checked or selected, the menu closes (when it is not persistent), `ItemInvoked` is raised, and then `Command` is executed.
- **Unloading:** the menu closes without animation when the control is unloaded or disabled.

## Accessibility

- The control can take the focus, and shows a focus border while it has the keyboard focus.
- The whole menu works with the keyboard, as described above.
- The menu is drawn on a canvas from shapes and text, and the control has no custom automation support for its items. Set `AutomationProperties.Name` on the control, and offer the same actions somewhere else in your UI when the menu is the only way to reach them.

## Customization

The colors can be overridden by redefining these theme resources. The control style is `DefaultRadialMenuStyle`. Setting a property on the control always wins over the resource.

|Resource|Remark|
|-|-|
|RadialMenuForegroundBrush|The `Foreground` of the control (`TextFillColorPrimaryBrush`).|
|RadialMenuSliceBrush|The `SliceBrush` (`SolidBackgroundFillColorSecondaryBrush`).|
|RadialMenuSubmenuBrush|The `SubmenuBrush` (`SolidBackgroundFillColorTertiaryBrush`).|
|RadialMenuHoverBrush|The `HoverBrush` (`AccentFillColorDefaultBrush`).|
|RadialMenuSelectionBrush|The `SelectionBrush` (`AccentFillColorDefaultBrush`).|
|RadialMenuCenterBrush|The `CenterBrush` (`SolidBackgroundFillColorBaseBrush`).|
|RadialMenuSliceStrokeBrush|The `SliceStroke` (transparent).|
|RadialMenuCenterStrokeBrush|The `CenterStroke` (transparent).|
|RadialMenuNodeStrokeBrush|The `NodeStroke` (`ControlStrokeColorDefaultBrush`).|
|RadialMenuLabelPillBrush|The `LabelPillBrush` (`SolidBackgroundFillColorTertiaryBrush`).|
|RadialMenuLabelPillForegroundBrush|The `LabelPillForeground` (`TextFillColorPrimaryBrush`).|
|RadialMenuBadgeBrush|The `BadgeBrush` (`ControlAltFillColorQuarternaryBrush`).|
|RadialMenuContrastLightBrush|The `ContrastLightBrush` (white).|
|RadialMenuContrastDarkBrush|The `ContrastDarkBrush` (black).|
|RadialMenuFocusBrush|The color of the focus border (`FocusStrokeColorOuterBrush`). In high contrast it is the system highlight color.|

The default style sets the `Background` of the control to `Transparent`, so the whole control area receives the right-click. The template needs the part `PART_Canvas` (`Canvas`), where the menu is drawn, and it also uses a `ContentPresenter` for the content and a `FocusVisual` border. The visual state groups are `CommonStates` (`Normal`, `Disabled`), the focus states (`Unfocused`, `PointerFocused`, `Focused`) and `MenuStates` (`Closed`, `Open`).

## Example

The menu is drawn over the whole control, so give the control the area where the right-click should work. Anything inside it is the normal content.

```xml
<dev:RadialMenu x:Name="Menu"
                Padding="16"
                CenterText="Actions"
                InnerRadius="40"
                OuterRadius="130"
                SliceSpacing="2"
                StartAngle="-90"
                SubmenuMode="Replace"
                SweepAngle="360">
    <TextBlock HorizontalAlignment="Center"
               VerticalAlignment="Top"
               Text="Right-click or press and hold anywhere."
               TextAlignment="Center"
               TextWrapping="Wrap" />
</dev:RadialMenu>
```

```csharp
Menu.Items.Add(new RadialMenuItem { Label = "Copy", Glyph = "" });
Menu.Items.Add(new RadialMenuItem { Label = "Paste", Glyph = "" });

// Items with Children open a submenu (nested as deep as you like).
Menu.Items.Add(new RadialMenuItem
{
    Label = "Edit",
    Glyph = "",
    Children =
    {
        new RadialMenuItem { Label = "Undo", Glyph = "" },
        new RadialMenuItem { Label = "Redo", Glyph = "" }
    }
});

// Checkable, disabled and custom-filled items.
Menu.Items.Add(new RadialMenuItem { Label = "Favorite", Glyph = "", IsCheckable = true, IsChecked = true });
Menu.Items.Add(new RadialMenuItem { Label = "Share", Glyph = "", IsEnabled = false });
Menu.Items.Add(new RadialMenuItem { Label = "Delete", Glyph = "", Fill = new SolidColorBrush(Colors.IndianRed) });

// Events
Menu.ItemInvoked += (s, item) => StatusText.Text = "Invoked: " + item.Label;
Menu.Opened += (s, e) => StatusText.Text = "Opened";
Menu.Closed += (s, e) => StatusText.Text = "Closed";

// Open / close from code.
Menu.IsOpen = true;
Menu.Close();
```

### Submenus as rings

```csharp
Menu.SubmenuMode = RadialMenuSubmenuMode.Rings;
Menu.SubmenuSliceAngle = 40;
Menu.RingThickness = 72;

var menu2 = new RadialMenuItem
{
    Label = "Menu 2",
    Children =
    {
        // ImageSource accepts any ImageSource (BitmapImage, SvgImageSource ...).
        new RadialMenuItem { Label = "Logo", ImageSource = new SvgImageSource(new Uri("ms-appx:///Assets/logo.svg")) },
        new RadialMenuItem { Label = "Report", ImageSource = new BitmapImage(new Uri("ms-appx:///Assets/report.png")) }
    }
};

var menu1 = new RadialMenuItem
{
    Label = "Menu 1",
    Children =
    {
        new RadialMenuItem { Label = "Paste Email", Glyph = "" },
        menu2
    }
};

Menu.Items.Add(menu1);

// Any element can be placed in the middle.
Menu.CenterContent = new TextBlock { Text = "Hub", HorizontalAlignment = HorizontalAlignment.Center };

// Open the rings automatically when the menu opens.
Menu.Opened += (s, e) => Menu.Expand(menu1, menu2);
```

### A persistent selector

```xml
<Grid Height="440"
      Background="#FF111214"
      RequestedTheme="Dark">
    <dev:RadialMenu x:Name="RingMenu"
                    CenterBrush="Transparent"
                    CollapseOnInvoke="True"
                    HoverBrush="White"
                    HoverOpacity="0.14"
                    InnerRadius="96"
                    IsPersistent="True"
                    OuterRadius="178"
                    SelectionBrush="#FF8AB4F8"
                    SliceBrush="#FF202124"
                    SliceSpacing="2" />
</Grid>
```

```csharp
string[] glyphs = ["", "", "", "", "", "", ""];
string[] labels = ["Code", "Text", "Draw", "Sound", "Web", "Calendar", "Search"];

for (int i = 0; i < glyphs.Length; i++)
{
    // IsChecked marks the first item as the current one.
    RingMenu.Items.Add(new RadialMenuItem { Label = labels[i], Glyph = glyphs[i], IsChecked = i == 0 });
}

RingMenu.Items[0].Children.Add(new RadialMenuItem { Label = "Run", Glyph = "" });
RingMenu.Items[0].Children.Add(new RadialMenuItem { Label = "Stop", Glyph = "" });
```

### Round buttons

```csharp
Menu.Layout = RadialMenuLayout.Nodes;
Menu.NodeShape = RadialMenuNodeShape.Circle;
Menu.NodeSize = 48;
Menu.LabelPlacement = RadialMenuLabelPlacement.Outside;
Menu.GlowBrush = new SolidColorBrush(Colors.DeepSkyBlue);
Menu.IndicatorStyle = RadialMenuIndicator.Arc;
Menu.SelectOnInvoke = true;

Menu.SelectionChanged += (s, item) => StatusText.Text = "Selected: " + item.Label;
```

### Keyboard shortcuts and commands

```csharp
Menu.Items.Add(new RadialMenuItem
{
    Label = "Save",
    Glyph = "",
    Shortcut = "S",             // press S while the menu is open
    Description = "Save the file",
    Command = SaveCommand
});
```

![RadialMenu](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/RadialMenu.gif)
![RadialMenu](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/RadialMenu2.gif)

# Demo
you can run [demo](https://github.com/Ghost1372/DevWinUI) and see this feature.
