---
title: MdiHost
---

`MdiHost` is a multiple document interface (MDI) area for real `Window` objects. The child windows are owned by the window that contains the host, follow it when it moves, and can be kept inside the host. Minimized windows go to a taskbar or are docked as small title bars, and the windows can be cascaded or tiled.

## Property

| Property | Default | Description |
| --- | --- | --- |
| `ConfineToHost` | `true` | Keeps child windows inside the host area while they are moved or resized. |
| `ShowTaskbar` | `true` | Shows the taskbar with one item for each child window. |
| `MinimizeStyle` | `Taskbar` | Where a minimized window goes. See [MdiMinimizeStyle](#mdiminimizestyle). |
| `EmptyText` | `No windows open` | Text shown when there are no child windows. |
| `CloseWindowsOnUnload` | `false` | Closes the child windows when the host is unloaded. When it is `false`, they are hidden and shown again when the host is loaded. |

### Read-only members

These are plain properties, not dependency properties.

| Property | Description |
| --- | --- |
| `ActiveWindow` | The active child window, or `null`. |
| `Windows` | A snapshot of the child windows, in the order they were opened. |

## Methods

|Name|Remark|
|-|-|
|Open(Window, double? width, double? height)|Adds and activates a window. The default size is 480 x 320. If the window is already open, it is activated.|
|Close(Window)|Closes a child window.|
|CloseAll()|Closes all child windows.|
|Activate(Window)|Activates a window, restoring it first when it is minimized.|
|Minimize(Window)|Minimizes a window.|
|Restore(Window)|Restores a minimized window and activates it.|
|ToggleMaximize(Window)|Fills the host with the window, or restores its previous bounds.|
|IsMaximized(Window)|Returns `true` when the window is maximized.|
|IsMinimized(Window)|Returns `true` when the window is minimized.|
|Cascade()|Cascades the windows that are not minimized.|
|Tile()|Arranges the windows that are not minimized in a grid.|

> [!IMPORTANT]
> Call `Open` only after the host is loaded, with a window created on the same thread as the host. Otherwise an `InvalidOperationException` is thrown.

## Events

| Event | Event data | When it is raised |
| --- | --- | --- |
| `WindowOpened` | `Window` | A window was added. |
| `WindowClosed` | `Window` | A child window was closed. |
| `ActiveWindowChanged` | `Window?` | The active child changed. It is `null` when no child is active, for example when the host window is activated. |

## Enums

### MdiMinimizeStyle

|Name|Remark|
|-|-|
|Taskbar|The window is hidden and restored from the taskbar. This is the default.|
|Docked|The window is shown as a small title bar inside the host, with restore, maximize and close buttons. This is also used when `ShowTaskbar` is `false`.|

## Behavior

- Clicking a taskbar item restores a minimized window, minimizes the active window, or activates any other window.
- The minimize and maximize buttons of a child window work inside the host.
- Changing a window's `Title` updates its taskbar item.
- Child windows are not shown in Alt+Tab or the Windows taskbar.

## Customization

The control styles are `DefaultMdiHostStyle`, `DefaultMdiTaskbarItemStyle` and `DefaultMdiDockedItemStyle`. The theme resources start with `MdiHost`, `MdiTaskbarItem` and `MdiDockedItem`, for example `MdiHostBackground`, `MdiTaskbarItemActiveBackground` and `MdiDockedItemBorderBrush`.

The template parts are `PART_Desktop`, `PART_TaskbarPanel` and `PART_DockedPanel`.

## Example

```xml
<dev:MdiHost x:Name="Mdi"
             Height="360"
             ActiveWindowChanged="Mdi_ActiveWindowChanged"
             MinimizeStyle="Docked" />
```

```csharp
private int _count;

private void NewButton_Click(object sender, RoutedEventArgs e)
{
    var window = new Window
    {
        Title = $"Window {++_count}",
        SystemBackdrop = new MicaBackdrop { Kind = MicaKind.BaseAlt },
        Content = new TextBlock { Text = "Hello from a child window", Margin = new Thickness(20) }
    };

    Mdi.Open(window, 420, 300);
}

private void CascadeButton_Click(object sender, RoutedEventArgs e) => Mdi.Cascade();

private void TileButton_Click(object sender, RoutedEventArgs e) => Mdi.Tile();

private void Mdi_ActiveWindowChanged(MdiHost sender, Window? window)
{
    ActiveText.Text = window is null ? "No child window active" : $"Active: {window.Title}";
}
```

![MdiHost](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/MdiHost.gif)

# Demo
you can run [demo](https://github.com/Ghost1372/DevWinUI) and see this feature.
