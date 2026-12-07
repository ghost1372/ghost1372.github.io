---
title: SpeedDial
---

`SpeedDial` is a floating action button that opens to show a set of quick actions. The actions can fan out along an arc or stack in a vertical column, and an action can also contain more actions, so the button can open a small menu with several levels. The open and close animation, the icons, the optional text labels and the open and close events can all be changed.

By default the control is aligned to the bottom right of its parent, and the actions open upwards and to the left.

## Property

The following are dependency properties and can be set in XAML or through bindings. Defaults are shown where useful.

### Items

| Property | Default | Description |
| --- | --- | --- |
| `Items` | empty | The actions, as a collection of [SpeedDialItem](#speeddialitem). This is the content property, so items can be written directly inside the control in XAML. This is a plain property, not a dependency property. |

### State

| Property | Default | Description |
| --- | --- | --- |
| `IsOpen` | `false` | Opens or closes the dial. Setting it to `false` also returns to the top level. |
| `MainLabel` | `Speed dial` | The tooltip and the automation name of the main button. |
| `CloseOnItemInvoked` | `true` | Closes the dial after the user picks an action that has no sub-items. |

### Layout

| Property | Default | Description |
| --- | --- | --- |
| `Mode` | `Arc` | How the actions are placed. See [SpeedDialMode](#speeddialmode). |
| `ItemSize` | `44` | Width and height of an action button. Values below `16` are treated as `16`. |
| `MainButtonSize` | `56` | Width and height of the main button. Values below `24` are treated as `24`. |
| `ItemSpacing` | `8` | Space between two neighboring actions. Negative values are treated as `0`. |
| `MainSpacing` | `NaN` | Space between the main button and the nearest action. `NaN` uses `12`. |
| `Radius` | `NaN` | Radius of the arc, used by `Arc` mode only. `NaN` places the actions as close to the main button as possible. A value smaller than that distance is ignored, and the radius is increased when needed so that actions do not overlap. |
| `ShowLabels` | `false` | Shows a text label next to each action. Labels are only shown in `Vertical` mode. |
| `LabelBackground` | `SpeedDialLabelBackgroundBrush` | Background of the labels. |
| `LabelBorderBrush` | `SpeedDialLabelBorderBrush` | Border of the labels. |

### Icons

| Property | Default | Description |
| --- | --- | --- |
| `Glyph` | `\uE710` (Add) | The glyph of the main button while the dial is closed. |
| `OpenGlyph` | `null` | The glyph of the main button while the dial is open. When it is empty, `Glyph` is kept and rotated by `OpenIconRotation`. |
| `OpenIconRotation` | `45` | Rotation in degrees of `Glyph` while the dial is open, when `OpenGlyph` is not set. With the default `+` icon this turns it into an `×`. |
| `BackGlyph` | `\uE72B` (Back) | The glyph of the main button while a sub-menu is shown. |

### Animation

| Property | Default | Description |
| --- | --- | --- |
| `IsAnimated` | `true` | Plays the open, close and sub-menu animations. When it is `false`, the actions appear and disappear at once. |
| `AnimationStyle` | `Fan` | The animation of the actions. See [SpeedDialAnimation](#speeddialanimation). |
| `AnimationDuration` | `240` | Duration in milliseconds of the movement of one action. |
| `StaggerDelay` | `40` | Delay in milliseconds between the start of one action and the start of the next. |

### Read-only members

| Property | Description |
| --- | --- |
| `CurrentGroup` | The [SpeedDialItem](#speeddialitem) whose sub-items are shown now, or `null` at the top level. |
| `Depth` | How many levels deep the dial is: `0` at the top level, `1` inside a first-level group, and so on. |

> [!NOTE]
> The control reserves enough space for all of its actions, including the ones of sub-menus, even while it is closed. Give it a parent that is large enough (for example a `Grid` with a height) and keep it in a corner, because the actions open upwards and to the left.

## SpeedDialItem

`SpeedDialItem` is one action. It is not a control. Its `Glyph`, `Label` and `IsEnabled` can be changed at any time and the dial updates itself.

| Property | Default | Description |
| --- | --- | --- |
| `Glyph` | `""` | The icon of the action, as a glyph character of the icon font (for example `&#xE715;` in XAML). |
| `Label` | `""` | The text of the action. It is used as the tooltip and the automation name, and it is shown next to the button when `ShowLabels` is `true`. |
| `IsEnabled` | `true` | Set it to `false` to show the action disabled. |
| `Tag` | `null` | Any object you want to attach to the action. |
| `Children` | empty | Sub-items. An item with children opens a sub-menu instead of being invoked. This is the content property. |

> [!WARNING]
> Use a different `SpeedDialItem` instance for every action. If the same instance is added twice, the second one is ignored.

## Methods

|Name|Remark|
|-|-|
|Open()|Sets `IsOpen` to `true`.|
|Close()|Sets `IsOpen` to `false`.|
|Toggle()|Opens the dial when it is closed, and closes it when it is open.|
|GoBack()|Goes one level up from a sub-menu. Returns `true` if it did, and `false` when the dial is closed or already at the top level.|

## Events

| Event | Event data | When it is raised |
| --- | --- | --- |
| `ItemInvoked` | `SpeedDialItem` | The user picked an action that has no sub-items. When `CloseOnItemInvoked` is `true`, the dial is already closing. |
| `Opening` | `SpeedDialOpenCloseEventArgs` | `IsOpen` is about to become `true`. Set `Cancel` to `true` to keep the dial closed. |
| `Closing` | `SpeedDialOpenCloseEventArgs` | `IsOpen` is about to become `false`. Set `Cancel` to `true` to keep the dial open. |
| `Opened` | `object?` | The dial is open and the animation has finished. |
| `Closed` | `object?` | The dial is closed and the animation has finished. |
| `NavigationChanged` | `SpeedDialNavigationChangedEventArgs` | The user entered a sub-menu, went back, or the dial closed while inside a sub-menu. |

`SpeedDialNavigationChangedEventArgs` has these properties:

|Name|Remark|
|-|-|
|OldGroup|The group that was shown before, or `null` for the top level.|
|NewGroup|The group that is shown now, or `null` for the top level.|
|Depth|The new depth. `0` means the top level.|

> [!NOTE]
> `Opening` and `Closing` are only raised while the control is loaded. Changing `IsOpen` before that does not raise them and cannot be cancelled.

> [!NOTE]
> Picking an action that has sub-items does not raise `ItemInvoked`. It raises `NavigationChanged` instead.

## Enums

### SpeedDialMode

|Name|Remark|
|-|-|
|Arc|The actions are placed on a quarter circle around the main button, from the left of it to the top of it. A single action is placed on the diagonal. This is the default.|
|Vertical|The actions are stacked in a column above the main button. This is the only mode that can show labels.|

### SpeedDialAnimation

|Name|Remark|
|-|-|
|Fan|The actions start on the main button, small, and move out to their places while growing, with a small overshoot. This is the default.|
|Slide|The actions start on the main button and slide out to their places, without changing size.|
|Pop|The actions stay in their places and grow from a small size, with a small overshoot.|
|Fade|The actions stay in their places and only fade in and out.|

## Behavior

- **Main button:** when the dial is closed it opens it. When it is open inside a sub-menu it goes back one level, and the icon changes to `BackGlyph`. When it is open at the top level it closes the dial.
- **Sub-menus:** picking an action with `Children` replaces the visible actions by its children. Closing the dial always returns to the top level.
- **Keyboard:** pressing `Esc` goes back one level, or closes the dial at the top level.
- **Disabled actions:** an action with `IsEnabled` set to `false` is shown but cannot be picked.

## Accessibility

- The control is exposed as a group that supports the expand/collapse pattern, so assistive technology can open and close it and is told when its state changes.
- Its name is `MainLabel`, unless you set `AutomationProperties.Name`.
- The main button uses `MainLabel` as its name and tooltip, and every action uses its `Label`. Set a `Label` on every item, even when `ShowLabels` is `false`.
- Actions that are not visible are removed from the tab order.

## Customization

The colors of the labels can be overridden by redefining these theme resources. The control style is `DefaultSpeedDialStyle`.

|Resource|Remark|
|-|-|
|SpeedDialLabelBackgroundBrush|Background of the labels (`CardBackgroundFillColorDefaultBrush`).|
|SpeedDialLabelBorderBrush|Border of the labels (`CardStrokeColorDefaultBrush`). In high contrast, the labels use the window colors.|

The template needs these parts: `PART_Root` (`Grid`), `PART_ItemsCanvas` (`Canvas`), `PART_MainButton` (`Button`) and `PART_MainIcon` (`FontIcon`). The main button uses `AccentButtonStyle` by default.

## Example

```xml
<Grid Height="440">
    <dev:SpeedDial x:Name="Dial"
                   Closed="Dial_Closed"
                   Closing="Dial_Closing"
                   ItemInvoked="Dial_ItemInvoked"
                   NavigationChanged="Dial_NavigationChanged"
                   Opened="Dial_Opened"
                   Opening="Dial_Opening">
        <dev:SpeedDial.Items>
            <dev:SpeedDialItem Glyph="&#xE715;" Label="Mail" />
            <dev:SpeedDialItem Glyph="&#xE722;" Label="Camera" />
            <dev:SpeedDialItem Glyph="&#xE72D;" Label="Share">
                <dev:SpeedDialItem Glyph="&#xE71B;" Label="Copy link" />
                <dev:SpeedDialItem Glyph="&#xE715;" Label="Email" />
                <dev:SpeedDialItem Glyph="&#xE8BD;" Label="Message" />
            </dev:SpeedDialItem>
            <dev:SpeedDialItem x:Name="EditItem" Glyph="&#xE70F;" Label="Edit" />
            <dev:SpeedDialItem Glyph="&#xE74D;" IsEnabled="False" Label="Delete (disabled)" />
        </dev:SpeedDial.Items>
    </dev:SpeedDial>
</Grid>
```

```csharp
private bool _blockOpening;

private void Dial_ItemInvoked(SpeedDial sender, SpeedDialItem item)
{
    StatusText.Text = $"You picked: {item.Label}";
}

private void Dial_Opening(SpeedDial sender, SpeedDialOpenCloseEventArgs e)
{
    // Set Cancel to true to prevent the dial from opening.
    if (_blockOpening)
    {
        e.Cancel = true;
    }
}

private void Dial_NavigationChanged(SpeedDial sender, SpeedDialNavigationChangedEventArgs e)
{
    // OldGroup / NewGroup are null when at the top level.
    var from = e.OldGroup?.Label ?? "top";
    var to = e.NewGroup?.Label ?? "top";
}
```

### Vertical mode with labels

```xml
<dev:SpeedDial Mode="Vertical" ShowLabels="True">
    <dev:SpeedDialItem Glyph="&#xE715;" Label="Mail" />
    <dev:SpeedDialItem Glyph="&#xE722;" Label="Camera" />
    <dev:SpeedDialItem Glyph="&#xE70F;" Label="Edit" />
</dev:SpeedDial>
```

### Animation and icons

```xml
<!-- AnimationStyle: Fan, Slide, Pop or Fade -->
<dev:SpeedDial AnimationDuration="300"
               AnimationStyle="Slide"
               Glyph="&#xE712;"
               OpenGlyph="&#xE711;"
               StaggerDelay="60">
    <dev:SpeedDialItem Glyph="&#xE715;" Label="Mail" />
    <dev:SpeedDialItem Glyph="&#xE722;" Label="Camera" />
</dev:SpeedDial>
```

### Set everything from code

```csharp
// Layout and animation
Dial.Mode = SpeedDialMode.Vertical;
Dial.ShowLabels = true;
Dial.ItemSize = 44;
Dial.ItemSpacing = 8;
Dial.MainSpacing = 12;
Dial.AnimationStyle = SpeedDialAnimation.Fan;
Dial.AnimationDuration = 240;
Dial.StaggerDelay = 40;
Dial.OpenGlyph = "\uE711";

// Add and remove items at runtime
Dial.Items.Add(new SpeedDialItem { Glyph = "\uE734", Label = "Extra" });
Dial.Items.RemoveAt(Dial.Items.Count - 1);

// Open, close and toggle from code
Dial.Open();
Dial.Close();
Dial.Toggle();
```

![SpeedDial](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/SpeedDial.gif)

# Demo
you can run [demo](https://github.com/Ghost1372/DevWinUI) and see this feature.
