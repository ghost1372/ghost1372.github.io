---
title: SplitFlapDisplay
---

`SplitFlapDisplay` is a row of mechanical split-flap cells, like the departure boards of old airports and train stations. When `Text` changes, every cell flips through the character set until it shows its new character, one cell after the other. The flip can be a flat 2D fold or a 3D tilt, the cells can be split into groups, and an event tells you when the whole board has stopped moving.

## Property

The following are dependency properties and can be set in XAML or through bindings. Defaults are shown where useful.

### Content

| Property | Default | Description |
| --- | --- | --- |
| `Text` | `""` | The text to show. It is converted to upper case, and anything longer than `CharacterCount` is cut off. Changing it starts the flip animation. |
| `CharacterCount` | `10` | The number of cells. Values below `1` are treated as `1`. Changing it rebuilds the cells, so they start blank and the text flips in again. |
| `TextAlign` | `Left` | How `Text` is placed when it is shorter than `CharacterCount`. `Left`, `Center` and `Right` are supported, any other value behaves like `Left`. The remaining cells show a blank. |

### Layout

| Property | Default | Description |
| --- | --- | --- |
| `CellSpacing` | `6` | Space between two neighboring cells. |
| `GroupBreaks` | `""` | A comma-separated list of positions where a group ends, for example `5,14,17`. A gap of `GroupGap` is added after the cell at each position. Positions are counted from `1`, and entries that are not a positive number are ignored. |
| `GroupGap` | `0` | The extra space added after each position of `GroupBreaks`, on top of `CellSpacing`. Negative values are treated as `0`. |

### Animation

| Property | Default | Description |
| --- | --- | --- |
| `FlipDuration` | `45` | Duration in milliseconds of one half of a flip: the top flap falling and the bottom flap landing each take this long. Values below `5` are treated as `5`. |
| `StaggerMs` | `35` | Delay in milliseconds between the start of one cell and the start of the next one, from left to right. Set it to `0` to start all cells at once. |
| `Use3DFlip` | `false` | `false` folds the flap flat by scaling it. `true` tilts it with a 3D projection. |

### Appearance

| Property | Default | Description |
| --- | --- | --- |
| `FlapBrush` | `null` | The background of the cells. When it is `null`, the theme resource `SplitFlapDisplayFlapBrush` is used. |
| `CharacterBrush` | `null` | The color of the characters. When it is `null`, the theme resource `SplitFlapDisplayCharacterBrush` is used. |

### Read-only members

| Property | Description |
| --- | --- |
| `IsFlipping` | `true` while a cell has not started yet or is still flipping, and `false` when the board has stopped. This is a plain property, not a dependency property. |

## Character set

Only the following characters can be shown. Lower case letters are converted to upper case, and any other character is shown as a blank.

```text
 ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789-./:
```

The first character of the set is a space. The same set is available as the constant `SplitFlapDisplayCharacter.CharacterSet`.

> [!NOTE]
> Like a real split-flap board, a cell cannot jump to a character. It flips through the set one step at a time, in the order above, and wraps from `:` back to the space. A cell that has to travel far flips many times, so the cells of one board do not all finish together.

## Events

| Event | Event data | When it is raised |
| --- | --- | --- |
| `Settled` | `EventArgs` | After a change of `Text`, once every cell has reached its character and nothing is flipping anymore. |

## SplitFlapDisplayCharacter

`SplitFlapDisplay` builds its cells from `SplitFlapDisplayCharacter`, which is a public control. You can also use a single cell on its own, for example as a counter digit.

| Property | Default | Description |
| --- | --- | --- |
| `Character` | `" "` | The character to show. Only the first character of the string is used, and it follows the rules of the [character set](#character-set). |
| `FlipDuration` | `45` | Duration in milliseconds of one half of a flip. |
| `Use3DFlip` | `false` | Uses the 3D tilt instead of the flat fold. |
| `FlapBrush` | `null` | The background of the cell. |
| `CharacterBrush` | `null` | The color of the character. |
| `IsFlipping` | | `true` while the cell has not reached its character yet. This is a plain property, not a dependency property. |

> [!NOTE]
> `SplitFlapDisplay` sets `FlipDuration`, `Use3DFlip`, `FlapBrush` and `CharacterBrush` on all of its cells. Setting them on a cell of the board by hand is overwritten the next time one of them changes on the board.

## Behavior

- **Changing text:** the new `Text` is converted to upper case, cut to `CharacterCount`, aligned with `TextAlign` and padded with blanks. Cell `n` starts `n × StaggerMs` milliseconds after the first one.
- **Interrupting:** setting `Text` while the board is still flipping simply gives every cell a new target. Cells continue from where they are.
- **Unloading:** when the control is removed from the tree, the animation stops and every cell jumps to its final character, so it never shows an old text when it comes back.
- **Size:** the size of a cell comes from the template (`60 × 88`). The width of the board is `CharacterCount` cells plus `CellSpacing` and `GroupGap`.

## Accessibility

- The control is exposed as a text element. Its name is the current `Text`, unless you set `AutomationProperties.Name`.
- When `Text` changes, the name changes too and assistive technology is notified. The announcement does not wait for the flip animation, so screen readers read the new text at once.

## Customization

The colors can be overridden by redefining these theme resources, or per control with `FlapBrush` and `CharacterBrush`. The control styles are `DefaultSplitFlapDisplayStyle` and `DefaultSplitFlapDisplayCharacterStyle`.

|Resource|Remark|
|-|-|
|SplitFlapDisplayFlapBrush|Background of the cells (`#FF1C1C1C`).|
|SplitFlapDisplayCharacterBrush|Color of the characters (`#FFF5EBC8`).|
|SplitFlapDisplayFlapShadeBrush|The shade that darkens a flap while it moves.|
|SplitFlapDisplayHingeBrush|The line in the middle of a cell.|
|SplitFlapDisplayHingeHighlightBrush|The thin highlight below the hinge line.|
|SplitFlapDisplayPinBrush|The two pins at the sides of the hinge.|
|SplitFlapDisplayPinStrokeBrush|The outline of the pins.|
|SplitFlapDisplayTopFaceShadeBrush|Gradient over the top half of a cell.|
|SplitFlapDisplayBottomFaceShadeBrush|Gradient over the bottom half of a cell.|

In high contrast mode the cells use the window and window text colors and the shades are removed.

The template of `SplitFlapDisplay` needs the part `PART_Panel` (`StackPanel`), which holds the cells. The template of `SplitFlapDisplayCharacter` needs `PART_TopBackText`, `PART_BottomBackText`, `PART_TopFlapText` and `PART_BottomFlapText` (`TextBlock`), `PART_TopScale` and `PART_BottomScale` (`ScaleTransform`), `PART_TopProjection` and `PART_BottomProjection` (`PlaneProjection`), and `PART_TopShade` and `PART_BottomShade`. It also has two visual states in the group `FlipModeStates`: `Flip2D` and `Flip3D`.

## Example

A departure board with four columns. Each column is padded to a fixed width, so `GroupBreaks` lines up with the columns.

```xml
<StackPanel Spacing="10">
    <dev:SplitFlapDisplay x:Name="HeaderRow"
                          CharacterCount="24"
                          GroupBreaks="5,14,17"
                          GroupGap="30" />

    <dev:SplitFlapDisplay x:Name="Row0"
                          CharacterBrush="#FFFFB000"
                          CharacterCount="24"
                          FlipDuration="45"
                          GroupBreaks="5,14,17"
                          GroupGap="30"
                          Settled="Row0_Settled"
                          StaggerMs="35"
                          Use3DFlip="True" />
</StackPanel>
```

```csharp
private static string FormatRow(string flight, string destination, string gate, string status)
{
    // Pad every column to a fixed width so the groups line up with GroupBreaks.
    return $"{flight,-5}{destination,-9}{gate,-3}{status,-7}";
}

private void ShowFlights()
{
    HeaderRow.Text = FormatRow("FLT", "DEST", "GT", "STATUS");
    Row0.Text = FormatRow("SQ321", "TOKYO", "B12", "ON TIME");
}

private void Row0_Settled(object? sender, EventArgs e)
{
    // Every cell has stopped. IsFlipping is false here.
}
```

### Centered text

```xml
<dev:SplitFlapDisplay CharacterCount="12"
                      Text="GATE B12"
                      TextAlign="Center" />
```

### Set everything from code

```csharp
Board.CharacterCount = 16;
Board.CellSpacing = 4;
Board.GroupBreaks = "4,8,12";
Board.GroupGap = 16;

Board.Use3DFlip = true;
Board.FlipDuration = 60;
Board.StaggerMs = 0;          // all cells start together

Board.FlapBrush = new SolidColorBrush(Colors.Black);
Board.CharacterBrush = new SolidColorBrush(Colors.Orange);

Board.Text = "Hello 2027";    // shown as HELLO 2027
```

### A single cell

```xml
<dev:SplitFlapDisplayCharacter x:Name="Digit"
                               Character="0"
                               Use3DFlip="True" />
```

```csharp
Digit.Character = "7";
```

![SplitFlapDisplay](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/SplitFlapDisplay.gif)


# Demo
you can run [demo](https://github.com/Ghost1372/DevWinUI) and see this feature.
