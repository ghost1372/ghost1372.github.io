---
title: FontPicker
---

`FontPicker` is a drop-down button that lets the user pick a font. The drop-down contains a search box and a scrollable list of fonts, and it can show a sample of each font next to its name. By default it lists the fonts installed on the system, or you can give it your own list.

## Property

The following are dependency properties and can be set in XAML or through bindings. Defaults are shown where useful.

| Property | Default | Description |
| --- | --- | --- |
| `SelectedFontFamily` | `Segoe UI` | The selected font, stored as the font's [Source](#fontitem). The value is matched case-insensitively, first against the `Source` and then against the `Name` of the available fonts. `SelectedFontChanged` is raised whenever the value changes. |
| `Fonts` | `null` | A custom list of [FontItem](#fontitem). When `null`, the fonts installed on the system are used. |
| `IncludeSystemFonts` | `false` | When `Fonts` is set, also adds the system fonts to the list. It has no effect while `Fonts` is `null`, because system fonts are used in that case anyway. |
| `PlaceholderText` | `Select a font` | Text shown on the button when no font is selected. |
| `ShowFontPreview` | `false` | Shows a sample text, drawn in the font itself, next to each font name in the list. |
| `PreviewText` | `AaBb 123` | The sample text used by `ShowFontPreview`. |
| `FontItemTemplate` | Built-in template | `DataTemplate` used for each item in the list. The data context of the template is a [FontItem](#fontitem). |

### Read-only members

These are plain properties, not dependency properties.

| Property | Description |
| --- | --- |
| `SelectedItem` | The `FontItem` that matches `SelectedFontFamily`, or `null` if there is no match (or the fonts are not loaded yet). |
| `SelectedFont` | A `FontFamily` created for the selected font, ready to assign to `FontFamily` of any element. `null` when nothing is selected. |
| `AvailableFonts` | The current, sorted list of fonts. It is empty until the fonts have been loaded; wait for `FontsLoaded`. |

> [!NOTE]
> The list is sorted by name and does not contain duplicates: if two fonts share the same name, only one is kept. Fonts you add with `AddFont`, then the ones from `Fonts`, win over system fonts.

> [!WARNING]
> Once the fonts are loaded, the button shows the `Name` of the selected font. If `SelectedFontFamily` does not match any font in the list, the button shows `PlaceholderText` instead.

## Events

| Event | Event data | When it is raised |
| --- | --- | --- |
| `SelectedFontChanged` | `string?` | `SelectedFontFamily` has changed. The event data is the new value (`null` after `ClearSelection`). |
| `FontsLoaded` | `EventArgs` | The list of fonts has been built or rebuilt, for example after the first load, `AddFont`, `RemoveFont` or a change of `Fonts`. |
| `DropDownOpened` | `EventArgs` | The drop-down has opened. |
| `DropDownClosed` | `EventArgs` | The drop-down has closed. |
| `SearchTextChanged` | `string` | The text in the search box has changed. The event data is the new text. |

## Methods

|Name|Remark|
|-|-|
|AddFont(FontItem font)|Adds a font to the list. A font with the same name that was added before (or removed with `RemoveFont`) is replaced.|
|AddFonts(IEnumerable\<FontItem\> fonts)|Adds several fonts and rebuilds the list once.|
|RemoveFont(string name)|Removes the font with the given name from the list. This also hides it when it comes from `Fonts` or from the system fonts. Adding it again with `AddFont` brings it back.|
|ResetFonts()|Undoes `AddFont` and `RemoveFont`, sets `Fonts` to `null`, sets `IncludeSystemFonts` to `false` and reloads the system fonts.|
|ReloadAsync()|Reads the system fonts again and rebuilds the list. Use it if fonts were installed while your app was running.|
|SelectFont(string nameOrSource)|Selects a font by `Source` or `Name`. Returns `false` when there is no such font.|
|SelectNext() / SelectPrevious()|Selects the next or previous font in the list. Returns `false` at the end of the list (the selection does not wrap around). When nothing is selected, both select the first font.|
|ClearSelection()|Clears the selection, so the button shows `PlaceholderText`.|
|OpenDropDown() / CloseDropDown()|Opens or closes the drop-down from code.|

## FontItem

`FontItem` describes one entry of the list.

| Member | Description |
| --- | --- |
| `FontItem(string familyName)` | Creates an item whose `Name` and `Source` are both `familyName`. |
| `FontItem(string name, string source)` | Creates an item that shows `name` in the list and uses `source` to create the `FontFamily`. |
| `Name` | The text shown in the list and on the button. |
| `Source` | The value passed to `new FontFamily(...)`, for example a font family name. This is the value stored in `SelectedFontFamily`. |
| `Family` | The `FontFamily` created from `Source`. |

> [!NOTE]
> Both constructors throw when `name` or `source` is empty or whitespace.

## Search and keyboard

- Opening the drop-down clears the search box, moves focus to it and scrolls the list to the selected font.
- Typing in the search box filters the list by name (case-insensitive, matches anywhere in the name). The selected font stays highlighted if it matches the search, otherwise the first match is highlighted. When nothing matches, **No fonts found** is shown.
- <kbd>Down</kbd> and <kbd>Up</kbd> move the highlight in the list while focus stays in the search box, and <kbd>Enter</kbd> selects the highlighted font.
- Clicking a font selects it and closes the drop-down.

## System fonts

When `Fonts` is `null` (or `IncludeSystemFonts` is `true`), the system fonts are read with Win2D on a background thread the first time the control is loaded. The result is kept by that picker until you call `ReloadAsync`. Fonts whose name starts with `@` (vertical writing variants) are skipped. If the fonts cannot be read, a small fallback list is used: Segoe UI, Arial, Calibri, Consolas, Georgia, Times New Roman and Verdana.

## Customization

|Resource|Remark|
|-|-|
|FontPickerSecondaryForeground|Color of the placeholder text, of the "No fonts found" message and of the sample text in the list (`TextFillColorSecondaryBrush`).|

The control uses these styles, which you can base your own styles on: `DefaultFontPickerStyle`, `DefaultFontPickerFlyoutPresenterStyle` and `DefaultFontPickerItemStyle`.

### Custom item template

The default template shows the font name and, if `ShowFontPreview` is `true`, the sample text on the right. To keep `ShowFontPreview` and `PreviewText` working in your own `FontItemTemplate`, the root of the template must be a `Grid` whose second child is a `TextBlock`. The picker fills that `TextBlock` with `PreviewText` and shows or hides it.

```xml
<dev:FontPicker>
    <dev:FontPicker.FontItemTemplate>
        <DataTemplate x:DataType="dev:FontItem">
            <Grid ColumnSpacing="12">
                <Grid.ColumnDefinitions>
                    <ColumnDefinition Width="*" />
                    <ColumnDefinition Width="Auto" />
                </Grid.ColumnDefinitions>

                <TextBlock VerticalAlignment="Center" FontFamily="{x:Bind Family}" Text="{x:Bind Name}" />
                <TextBlock Grid.Column="1" VerticalAlignment="Center" FontFamily="{x:Bind Family}" />
            </Grid>
        </DataTemplate>
    </dev:FontPicker.FontItemTemplate>
</dev:FontPicker>
```

## Example

```xml
<dev:FontPicker x:Name="Picker"
                Width="320"
                PlaceholderText="Select a font"
                PreviewText="AaBb 123"
                SelectedFontChanged="Picker_SelectedFontChanged"
                SelectedFontFamily="Segoe UI"
                ShowFontPreview="True" />

<TextBlock x:Name="Sample"
           FontSize="20"
           Text="The quick brown fox jumps over the lazy dog" />
```

```csharp
private void Picker_SelectedFontChanged(object? sender, string? fontFamily)
{
    if (Picker.SelectedFont is { } font)
    {
        Sample.FontFamily = font;
    }
}
```

### Custom font list

`Fonts` replaces the system fonts. Set `IncludeSystemFonts="True"` to show your fonts together with the system fonts.

```xml
<dev:FontPicker Width="320"
                Fonts="{x:Bind CustomFonts}"
                IncludeSystemFonts="False"
                SelectedFontFamily="Georgia"
                ShowFontPreview="True" />
```

```csharp
public List<FontItem> CustomFonts { get; } =
[
    new("Segoe UI"),
    new("Consolas"),
    new("Georgia"),
    new("Cambria"),
    new("Code", "Cascadia Code") // shown as "Code", uses the Cascadia Code font
];
```

> [!NOTE]
> `SelectedFontFamily` holds the `Source` of the selected item. For the `Code` item above it is `Cascadia Code`, while the button shows `Code`.

### Change the list and the selection from code

```csharp
Picker.AddFont(new FontItem("Bahnschrift"));
Picker.RemoveFont("Georgia");

if (!Picker.SelectFont("Consolas"))
{
    // the font is not in the list
}

Picker.SelectNext();
Picker.OpenDropDown();
```

![FontPicker](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/Win2d/FontPicker.gif)

# Demo
you can run [demo](https://github.com/Ghost1372/DevWinUI) and see this feature.
