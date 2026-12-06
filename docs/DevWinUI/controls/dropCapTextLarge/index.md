---
title: DropCapTextLarge
---

`DropCapTextLarge` shows a block of text that begins with a large decorative initial (a drop cap). The first character is enlarged so that it spans several lines, the text wraps beside it, and the remaining lines continue at full width underneath. Line breaks in `Text` start new paragraphs.

## Property

The following are dependency properties and can be set in XAML or through bindings. Defaults are shown where useful.

| Property | Default | Description |
| --- | --- | --- |
| `Text` | `""` | The text to display. Leading and trailing whitespace is trimmed. The first character becomes the drop cap and the rest flows next to and below it. A new line (`\n`) starts a new paragraph. |
| `DropCapLines` | `3` | Number of text lines the drop cap spans. Values below `1` are treated as `1`. |
| `DropCapForeground` | `DropCapTextLargeCapForeground` | Brush used for the drop cap. By default the control style sets it to the accent text color. |
| `DropCapFontFamily` | `null` | Font used for the drop cap. When `null`, the control's `FontFamily` is used. |
| `DropCapFontWeight` | `Bold` | Font weight of the drop cap. |
| `DropCapSpacing` | `8` | Horizontal gap between the drop cap and the text. Negative values are treated as `0`. |
| `DropCapHeightRatio` | `0.72` | Height of the cap font's capital letters relative to its font size. It is used to size the cap so that it starts at the top of the first line and ends on the baseline of the last line it spans. Values of `0.1` or less fall back to `0.72`. |
| `DropCapOffsetY` | `0` | Extra vertical offset applied to the drop cap. Use a positive value to move it down. |
| `IncludeLeadingPunctuation` | `true` | When the text starts with an opening bracket or quotation mark followed by a non-whitespace character, both characters are used as the drop cap. |
| `LineHeightFactor` | `1.5` | Line height as a multiple of `FontSize`. Values below `1` are treated as `1`. |
| `ParagraphIndent` | `0` | First-line indent, in pixels, for every paragraph after the first one. |
| `TextAlignment` | `Left` | Alignment of the text. Use `Justify` for justified text. |
| `IsTextSelectionEnabled` | `false` | Allows the user to select the text. |

> [!NOTE]
> The usual control properties are also supported. `FontSize`, `FontFamily` and `Foreground` style the body text, and `Padding`, `Background`, `BorderBrush`, `BorderThickness` and `CornerRadius` style the surrounding border.

> [!TIP]
> Give the control a bounded width (`Width`, `MaxWidth`, or a column of a `Grid`) so the text has a width to wrap to. The gallery sample uses `MaxWidth="720"`.

## Cap alignment

The drop cap is sized from `FontSize`, `LineHeightFactor`, `DropCapLines` and `DropCapHeightRatio`, so that it lines up with the text lines next to it. Different fonts have different capital letter heights, so when you change `DropCapFontFamily` you may want to change `DropCapHeightRatio` as well. For example, the gallery uses `0.69` for Georgia and `0.67` for Cambria. If the cap still looks a little high or low, use `DropCapOffsetY` to nudge it.

## Accessibility

- The control is exposed to UI Automation as a text element. Its name is the value of `Text` unless you set `AutomationProperties.Name`.
- The drop cap itself is hidden from the content view of the automation tree, so screen readers do not announce the first letter twice.
- The control is not a tab stop.

## Customization

The colors can be overridden by redefining these theme resources. The control style is `DefaultDropCapTextLargeStyle`.

|Resource|Remark|
|-|-|
|DropCapTextLargeCapForeground|Default color of the drop cap (`AccentTextFillColorPrimaryBrush`).|
|DropCapTextLargeDisabledForeground|Color of the drop cap and the text when the control is disabled (`TextFillColorDisabledBrush`).|

## Example

```xml
<dev:DropCapTextLarge MaxWidth="720"
                      HorizontalAlignment="Left"
                      DropCapLines="3"
                      FontSize="18"
                      Text="Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat." />
```

### Custom cap font, justified text and paragraphs

Use `&#10;` in XAML attribute text (or `\n` in code) to start a new paragraph. A quotation mark at the start is kept together with the first letter because `IncludeLeadingPunctuation` is `true`.

```xml
<dev:DropCapTextLarge MaxWidth="720"
                      HorizontalAlignment="Left"
                      DropCapFontFamily="Georgia"
                      DropCapFontWeight="SemiBold"
                      DropCapHeightRatio="0.69"
                      DropCapLines="4"
                      DropCapSpacing="12"
                      FontSize="18"
                      LineHeightFactor="1.6"
                      ParagraphIndent="24"
                      TextAlignment="Justify"
                      Text="“Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.&#10;Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.”" />
```

### Set the text from code

```csharp
Article.DropCapForeground = new SolidColorBrush(Colors.OrangeRed);
Article.Text = "Once upon a time there was a very small village.\nIt had one road and one bakery.";
```

![DropCapTextLarge](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/DropCapTextLarge.gif)

# Demo
you can run [demo](https://github.com/Ghost1372/DevWinUI) and see this feature.
