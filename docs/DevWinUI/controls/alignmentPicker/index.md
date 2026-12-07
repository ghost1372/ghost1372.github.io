---
title: AlignmentPicker
---

`AlignmentPicker` is a small grid of round-cornered cells where you pick one position, like the alignment picker in Windows settings. By default it is a `3 × 3` grid with nine anchors (top left to bottom right), and exactly one cell is always selected.

It gives you the selected anchor as an enum (`SelectedAnchor`), as a pair of `HorizontalAlignment` and `VerticalAlignment` values, and as a row and column. You can use it to let the user choose where to place something, for example a watermark or a window.

You can click a cell, drag over the cells, or use the keyboard. The grid size can be from `1 × 1` to `10 × 10`, and the shape can be a full grid or a cross.

## Property

The following are dependency properties and can be set in XAML or through bindings. Defaults are shown where useful.

### Grid

| Property | Default | Description |
| --- | --- | --- |
| `Rows` | `3` | Number of rows. A value outside `1` to `10` is limited to that range. |
| `Columns` | `3` | Number of columns. A value outside `1` to `10` is limited to that range. |
| `Shape` | `Full` | Which cells are shown. See [AlignmentPickerAnchorShape](#alignmentpickeranchorshape). |
| `ShowCenter` | `true` | Only used with the `Cross` shape. When it is `false`, the cells inside the grid (not on the outer rows or columns) are hidden. |
| `AllowedAxes` | `Both` | Limits the selection to one axis. See [AlignmentPickerAnchorAxes](#alignmentpickeranchoraxes). |

> [!NOTE]
> The `Cross` shape hides the four corner cells, and it only has an effect when the grid has at least `3` rows and `3` columns. A hidden cell cannot be selected. If the selected cell is hidden, the nearest visible cell is selected.

> [!NOTE]
> With `AllowedAxes` set to `Horizontal`, only the cells in the selected row are enabled. With `Vertical`, only the cells in the selected column are enabled. The other cells are disabled until the selection moves.

### Selection

| Property | Default | Description |
| --- | --- | --- |
| `SelectedRow` | `1` | Zero-based row of the selected cell. |
| `SelectedColumn` | `1` | Zero-based column of the selected cell. |
| `SelectedAnchor` | `Center` | The selected anchor. See [AlignmentPickerAnchorPosition](#alignmentpickeranchorposition). Setting an undefined enum value is ignored. |
| `AllowDragSelection` | `true` | Selects the cell under the pointer while you hold the left mouse button, or touch or pen contact, and move over the grid. When it is `false`, you have to click a cell. |
| `Command` | `null` | An `ICommand` that is executed with the new `AlignmentPickerAnchorPosition` as the parameter when the selected anchor changes. It runs only if `CanExecute` returns `true`. |

A row or column outside the grid is limited to the grid. The three selection properties stay in sync: when you set one of them, the other two are updated to match.

The row and column are turned into an anchor like this: the first row or column is `Top` or `Left`, the last one is `Bottom` or `Right`, and everything in between (and a grid with only one row or column) is the center. So the anchor is also valid for grids that are not `3 × 3`.

### Read-only members

| Property | Description |
| --- | --- |
| `HorizontalAnchor` | The selected anchor as a `HorizontalAlignment` (`Left`, `Center` or `Right`). It is a dependency property with a private setter, so you can bind to it. The default is `Center`. |
| `VerticalAnchor` | The selected anchor as a `VerticalAlignment` (`Top`, `Center` or `Bottom`). It is a dependency property with a private setter, so you can bind to it. The default is `Center`. |
| `SelectedIndex` | The index of the selected cell, counted by row first (`row * Columns + column`). This is a plain property, not a dependency property. |

### Cell appearance

| Property | Default | Description |
| --- | --- | --- |
| `CellSize` | `32` | Width and height of a cell. A value that is not above `0` or is infinite is rejected and the old value is kept. |
| `CellSpacing` | `4` | The gap between cells, in both directions. A negative or infinite value is rejected and the old value is kept. |
| `CellCornerRadius` | `6` | Corner radius of a cell. |
| `Glyph` | `●` | The text shown in each cell. Its font size is `30%` of `CellSize`, and never below `6`. |
| `IndicatorStyle` | `Centered` | Where the glyph is placed inside a cell. See [AlignmentPickerAnchorIndicatorStyle](#alignmentpickeranchorindicatorstyle). |
| `CellStyle` | `null` | A `Style` for the cells, with the target type `AlignmentPickerCell`. When it is `null`, the default cell style is used. |

The usual `Background`, `BorderBrush`, `BorderThickness`, `Padding` and `CornerRadius` are used for the frame around the grid. The default style sets them to a transparent background, no border, no padding, and `HorizontalAlignment` and `VerticalAlignment` to `Left` and `Top`.

### Accessibility names

Each cell has an automation name, which is also its tooltip. In a `3 × 3` grid the name is one of the nine names below. If a name is empty, the anchor name from the enum is used (for example `TopLeft`).

| Property | Default | Description |
| --- | --- | --- |
| `TopLeftName` | `""` | Name of the top left cell. |
| `TopCenterName` | `""` | Name of the top center cell. |
| `TopRightName` | `""` | Name of the top right cell. |
| `MiddleLeftName` | `""` | Name of the middle left cell. |
| `CenterName` | `""` | Name of the center cell. |
| `MiddleRightName` | `""` | Name of the middle right cell. |
| `BottomLeftName` | `""` | Name of the bottom left cell. |
| `BottomCenterName` | `""` | Name of the bottom center cell. |
| `BottomRightName` | `""` | Name of the bottom right cell. |
| `RowNameFormat` | `""` | Format of the name when the grid has only one column. `{0}` is the row number (starting from `1`). |
| `ColumnNameFormat` | `""` | Format of the name when the grid has only one row. `{0}` is the column number (starting from `1`). |
| `CellNameFormat` | `""` | Format of the name for any other grid size. `{0}` is the row number and `{1}` is the column number (both starting from `1`). |

When a format is empty, the numbers are joined with a comma (for example `2, 3`). A format that is not valid is used as it is. The default style sets all these properties to English texts from theme resources, so you can translate them. See [Customization](#customization).

## Methods

|Name|Remark|
|-|-|
|SelectAnchor(AlignmentPickerAnchorPosition anchor)|Selects the cell of an anchor. It throws `ArgumentOutOfRangeException` when the value is not a defined enum member.|
|SetAnchor(HorizontalAlignment horizontal, VerticalAlignment vertical)|Selects the anchor that matches the alignments. `Stretch` is treated as the center.|
|SelectCell(int row, int column)|Selects a cell by its zero-based row and column. A value outside the grid is limited to the grid.|
|static FromAlignment(HorizontalAlignment horizontal, VerticalAlignment vertical)|Returns the `AlignmentPickerAnchorPosition` that matches the alignments. `Stretch` is treated as the center.|

On a grid that is not `3 × 3`, `SelectAnchor` selects the first, the middle or the last row and column. The middle is the cell at index `(count - 1) / 2`.

## Events

| Event | Event data | When it is raised |
| --- | --- | --- |
| `SelectionChanged` | `AlignmentPickerAnchorCellChangedEventArgs` (`OldCell`, `NewCell`) | The selected cell has changed. `OldCell` and `NewCell` are `AnchorCell` values with `Row` and `Column`. |
| `AnchorChanged` | `AlignmentPickerAnchorPositionChangedEventArgs` (`OldAnchor`, `NewAnchor`) | The selected anchor has changed. |

Both events use `TypedEventHandler<AlignmentPicker, TArgs>`. They are not raised when you select the cell that is already selected.

On a grid bigger than `3 × 3`, several cells have the same anchor. Moving between them raises `SelectionChanged`, but not `AnchorChanged`, and `Command` is not executed.

## Enums

### AlignmentPickerAnchorPosition

|Name|Remark|
|-|-|
|TopLeft|The top left anchor.|
|TopCenter|The top center anchor.|
|TopRight|The top right anchor.|
|MiddleLeft|The middle left anchor.|
|Center|The center anchor. This is the default.|
|MiddleRight|The middle right anchor.|
|BottomLeft|The bottom left anchor.|
|BottomCenter|The bottom center anchor.|
|BottomRight|The bottom right anchor.|

### AlignmentPickerAnchorAxes

|Name|Remark|
|-|-|
|Both|All visible cells can be selected. This is the default.|
|Horizontal|Only the cells in the selected row are enabled, so the anchor can only move left and right.|
|Vertical|Only the cells in the selected column are enabled, so the anchor can only move up and down.|

### AlignmentPickerAnchorIndicatorStyle

|Name|Remark|
|-|-|
|Centered|The glyph is in the middle of every cell. This is the default.|
|Positioned|The glyph is placed in the cell like the anchor of that cell, for example in the top left corner of the top left cell.|

### AlignmentPickerAnchorShape

|Name|Remark|
|-|-|
|Full|All cells are shown. This is the default.|
|Cross|The corner cells are hidden. With `ShowCenter` set to `false`, the inner cells are hidden too.|

## Keyboard

- The grid is one tab stop. Only the selected cell can get the focus with the `Tab` key.
- `Left`, `Right`, `Up` and `Down` move the focus to the next enabled cell in that direction. Hidden and disabled cells are skipped. `Left` and `Right` are swapped when `FlowDirection` is `RightToLeft`.
- `Home` and `End` move the focus to the first and the last enabled cell of the current row. With `Ctrl`, they move to the first and the last enabled cell of the whole grid.
- `Space` or `Enter` selects the focused cell, like a click.

Moving the focus with the arrow keys does not change the selection.

## Accessibility

- The control is exposed as a group with the selection pattern. A selection is required and only one cell can be selected.
- Each cell is exposed as a radio button with the selection item pattern. It reports its position in the set and the size of the set, and hidden cells are not counted.
- The names of the cells are described in [Accessibility names](#accessibility-names).
- Set `AutomationProperties.Name` on the control to say what the picker is for, for example `Anchor`.

## Customization

The control style is `DefaultAlignmentPickerStyle` and the cell style is `DefaultAlignmentPickerCellStyle`. Both are also used as implicit styles. The colors can be changed with `CellStyle`, or for the whole app by redefining these theme resources.

|Resource|Remark|
|-|-|
|AlignmentPickerBackground|Background of the frame around the grid (transparent).|
|AlignmentPickerBorderBrush|Border of the frame around the grid (transparent).|
|AlignmentPickerCellBackground|Cell background in the normal state.|
|AlignmentPickerCellBackgroundPointerOver|Cell background when the pointer is over it.|
|AlignmentPickerCellBackgroundPressed|Cell background when pressed.|
|AlignmentPickerCellBackgroundDisabled|Cell background when disabled.|
|AlignmentPickerCellBackgroundChecked|Background of the selected cell (accent color).|
|AlignmentPickerCellBackgroundCheckedPointerOver|Background of the selected cell when the pointer is over it.|
|AlignmentPickerCellBackgroundCheckedPressed|Background of the selected cell when pressed.|
|AlignmentPickerCellBackgroundCheckedDisabled|Background of the selected cell when disabled.|
|AlignmentPickerCellForeground|Glyph color in the normal state.|
|AlignmentPickerCellForegroundPointerOver|Glyph color when the pointer is over the cell.|
|AlignmentPickerCellForegroundPressed|Glyph color when pressed.|
|AlignmentPickerCellForegroundDisabled|Glyph color when disabled.|
|AlignmentPickerCellForegroundChecked|Glyph color of the selected cell.|
|AlignmentPickerCellForegroundCheckedPointerOver|Glyph color of the selected cell when the pointer is over it.|
|AlignmentPickerCellForegroundCheckedPressed|Glyph color of the selected cell when pressed.|
|AlignmentPickerCellForegroundCheckedDisabled|Glyph color of the selected cell when disabled.|
|AlignmentPickerCellBorderBrush|Cell border in the normal state.|
|AlignmentPickerCellBorderBrushPointerOver|Cell border when the pointer is over it.|
|AlignmentPickerCellBorderBrushPressed|Cell border when pressed.|
|AlignmentPickerCellBorderBrushDisabled|Cell border when disabled.|
|AlignmentPickerCellBorderBrushChecked|Border of the selected cell.|
|AlignmentPickerCellBorderBrushCheckedPointerOver|Border of the selected cell when the pointer is over it.|
|AlignmentPickerCellBorderBrushCheckedPressed|Border of the selected cell when pressed.|
|AlignmentPickerCellBorderBrushCheckedDisabled|Border of the selected cell when disabled.|
|AlignmentPickerCellBorderThemeThickness|Border thickness of a cell (`1`). This is a `Thickness` and not a theme specific resource.|

The color resources are defined for the `Default`, `Light` and `HighContrast` themes. High contrast uses system colors.

The default names are also resources (`x:String`), so you can change or translate them for the whole app.

|Resource|Default|
|-|-|
|AlignmentPickerTopLeftName|`Top left`|
|AlignmentPickerTopCenterName|`Top center`|
|AlignmentPickerTopRightName|`Top right`|
|AlignmentPickerMiddleLeftName|`Middle left`|
|AlignmentPickerCenterName|`Center`|
|AlignmentPickerMiddleRightName|`Middle right`|
|AlignmentPickerBottomLeftName|`Bottom left`|
|AlignmentPickerBottomCenterName|`Bottom center`|
|AlignmentPickerBottomRightName|`Bottom right`|
|AlignmentPickerRowNameFormat|`Row {0}`|
|AlignmentPickerColumnNameFormat|`Column {0}`|
|AlignmentPickerCellNameFormat|`Row {0}, column {1}`|

### Cell control

The cells are `AlignmentPickerCell` controls. It is a `ToggleButton` that cannot be toggled by itself, only the picker changes which cell is checked. It has two read-only properties, `Row` and `Column` (zero-based). `CellStyle` is applied to every cell.

### Template parts

If you replace the control template, keep this part so the control keeps working.

|Name|Type|Remark|
|-|-|-|
|PART_CellGrid|Grid|The grid that holds the cells. The picker adds the rows, the columns and the cells to it, and `CellSpacing` is used as its row and column spacing.|

The default cell template has one `ContentPresenter` named `ContentPresenter` and the visual state group `CommonStates` with the states `Normal`, `PointerOver`, `Pressed`, `Disabled`, `Checked`, `CheckedPointerOver`, `CheckedPressed` and `CheckedDisabled`.

## Example

```xml
<dev:AlignmentPicker x:Name="Picker"
                     AllowDragSelection="True"
                     AllowedAxes="Both"
                     AnchorChanged="Picker_AnchorChanged"
                     AutomationProperties.Name="Anchor"
                     CellCornerRadius="6"
                     CellSize="36"
                     CellSpacing="4"
                     Columns="3"
                     Glyph="●"
                     IndicatorStyle="Centered"
                     Rows="3"
                     SelectionChanged="Picker_SelectionChanged"
                     Shape="Full"
                     ShowCenter="True" />
```

```csharp
private void Picker_AnchorChanged(AlignmentPicker sender, AlignmentPickerAnchorPositionChangedEventArgs args)
{
    // args.OldAnchor / args.NewAnchor
    ResultText.Text = $"{Picker.SelectedAnchor} (Horizontal: {Picker.HorizontalAnchor}, Vertical: {Picker.VerticalAnchor})";
}

private void Picker_SelectionChanged(AlignmentPicker sender, AlignmentPickerAnchorCellChangedEventArgs args)
{
    // args.OldCell / args.NewCell are (Row, Column) pairs
    ResultText.Text = $"Row {args.NewCell.Row + 1}, column {args.NewCell.Column + 1} of {Picker.Rows}×{Picker.Columns}";
}
```

### Preview the anchor

`HorizontalAnchor` and `VerticalAnchor` can be bound to the alignment of another element.

```xml
<Border MinWidth="96"
        MinHeight="64"
        BorderBrush="{ThemeResource ControlStrokeColorDefaultBrush}"
        BorderThickness="1"
        CornerRadius="8">
    <Border Width="48"
            Height="32"
            Margin="8"
            HorizontalAlignment="{x:Bind Picker.HorizontalAnchor, Mode=OneWay}"
            VerticalAlignment="{x:Bind Picker.VerticalAnchor, Mode=OneWay}"
            Background="{ThemeResource AccentFillColorDefaultBrush}"
            CornerRadius="4" />
</Border>
```

### Choose an anchor from code

```csharp
Picker.SelectAnchor(AlignmentPickerAnchorPosition.BottomRight);
Picker.SetAnchor(HorizontalAlignment.Left, VerticalAlignment.Top);
Picker.SelectCell(row: 0, column: 2);

// Convert between alignments and anchors
AlignmentPickerAnchorPosition anchor = AlignmentPicker.FromAlignment(HorizontalAlignment.Center, VerticalAlignment.Bottom);
```

### Grid size and look

```csharp
Picker.Rows = 4;
Picker.Columns = 4;
Picker.AllowedAxes = AlignmentPickerAnchorAxes.Horizontal;   // lock to one axis
Picker.IndicatorStyle = AlignmentPickerAnchorIndicatorStyle.Positioned;
Picker.Shape = AlignmentPickerAnchorShape.Cross;
Picker.Glyph = "●";
Picker.CellCornerRadius = new CornerRadius(8);
```

![AlignmentPicker](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/AlignmentPicker.gif)

# Demo
you can run [demo](https://github.com/Ghost1372/DevWinUI) and see this feature.
