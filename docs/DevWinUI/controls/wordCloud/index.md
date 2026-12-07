---
title: WordCloud
---

`WordCloud` shows a list of words as a cloud: the more weight a word has, the bigger it is drawn. The biggest word is placed in the middle and the other words are packed around it without overlapping. The words can be horizontal, mixed with vertical words, or tilted at random angles, and the cloud can fill a rectangle or an ellipse. Words can have colors from a palette or a gradient fill, can be hovered, selected and invoked with the mouse and the keyboard, and fade in when the cloud is built.

The layout is deterministic. The same words, the same size and the same `Seed` always give the same picture.

## Property

The following are dependency properties and can be set in XAML or through bindings. Defaults are shown where useful.

### Data

| Property | Default | Description |
| --- | --- | --- |
| `Items` | `null` | The words, as an `IEnumerable<WordCloudItem>`. See [WordCloudItem](#wordclouditem). |
| `MaxWords` | `300` | The most words that are drawn. When there are more, the words with the largest weight are kept. |

If `Items` implements `INotifyCollectionChanged` (for example `ObservableCollection<T>`), the cloud is built again when words are added or removed. Changing a property of a word that is already in the collection is not noticed, so call `Refresh()` after that.

Words with an empty `Text`, or a `Weight` that is not a number greater than `0`, are skipped.

### Size and layout

| Property | Default | Description |
| --- | --- | --- |
| `MinFontSize` | `12` | The font size of the word with the smallest weight. Values below `8` are treated as `8`. |
| `MaxFontSize` | `56` | The font size of the word with the largest weight. |
| `WeightScale` | `Sqrt` | How the weight is turned into a font size. See [WordCloudWeightScale](#wordcloudweightscale). |
| `Shape` | `Rectangle` | The area the words fill. See [WordCloudShape](#wordcloudshape). |
| `Orientation` | `Mixed` | The direction of the words. See [WordCloudOrientation](#wordcloudorientation). |
| `VerticalRatio` | `0.2` | With `Mixed`, the chance that a word is vertical, from `0` to `1`. |
| `MaxAngle` | `45` | With `Angled`, the largest tilt in degrees, from `0` to `90`. Each word gets a random angle between `-MaxAngle` and `MaxAngle`. |
| `WordPadding` | `3` | The space kept free around each word. |
| `Seed` | `1` | The starting value of the random numbers used for the layout. Change it to get a different arrangement of the same words. |

The heaviest word is always horizontal and in the center. A word that cannot be placed is made smaller (up to 8 times, by 12 % each time). If it still does not fit, it is left out. This can happen when the control is small or `MaxWords` is large.

The cloud is built again when the control is resized, a short moment after the size stops changing. The font and the font weight of the control (default `SemiBold`) are used for the words.

### Color

| Property | Default | Description |
| --- | --- | --- |
| `Palette` | `null` | A list of brushes. Words take the colors in order of weight, and start again at the first color after the last. |
| `FillMode` | `Gradient` | `Gradient` fills each word with a gradient. `Solid` uses a single color. See [WordCloudFillMode](#wordcloudfillmode). |
| `FillOpacity` | `0.85` | The opacity of the word colors, from `0` to `1`. |
| `GradientHueShift` | `45` | With `Gradient`, how many degrees the hue changes between the start and the end of the gradient. |

The color of a word is, in this order: the `Fill` of the word, the next color of `Palette`, the next color of the default palette (8 colors from the theme resources `WordCloudWordsPalette1Brush` to `WordCloudWordsPalette8Brush`), or the `Foreground` of the control.

> [!NOTE]
> `FillOpacity` and the gradient are only applied to `SolidColorBrush` colors. Any other brush, for example one you set as `Fill`, is used as it is. In high contrast mode, words are drawn solid with full opacity.

### Selection and interaction

| Property | Default | Description |
| --- | --- | --- |
| `SelectionMode` | `Single` | How many words can be selected. See [WordCloudSelectionMode](#wordcloudselectionmode). |
| `SelectionVisual` | `Underline` | How selected words are shown. See [WordCloudSelectionVisual](#wordcloudselectionvisual). |
| `SelectedItem` | `null` | The selected word. With `Multiple`, it is the word that was selected last. Setting it replaces the selection, and `null` clears it. |
| `DimOnHover` | `true` | Dims all other words while the pointer is on a word. |
| `AnimateOnBuild` | `true` | Fades the words in when the cloud is built for the first time, and again when `Items` or a layout property (for example `Seed`, `Shape` or `MaxFontSize`) changes. A new layout caused by a resize or by `Refresh()` is not animated. |
| `FocusBrush` | `WordCloudWordsFocusBrush` | The color of the focus rectangle that is shown around a word during keyboard navigation. |

### Read-only members

| Property | Description |
| --- | --- |
| `SelectedItems` | The selected words, as an `ObservableCollection<WordCloudItem>`. You can also add and remove words in it to change the selection, as long as `SelectionMode` allows it. This is a plain property, not a dependency property. |

> [!NOTE]
> The control has a minimum size of `240 × 200`. Give it a `Height`, because the words are placed inside the control. The control is also a tab stop.

## WordCloudItem

`WordCloudItem` is one word. It is not a control. It has two constructors: `WordCloudItem()` and `WordCloudItem(string text, double weight)`.

| Property | Default | Description |
| --- | --- | --- |
| `Text` | `""` | The word or the short text. |
| `Weight` | `1` | How important the word is. It decides the size. |
| `Fill` | `null` | A brush that replaces the palette color of this word. |
| `Tag` | `null` | Any object you want to attach to the word. |

### FromText

`WordCloudItem.FromText` counts the words in a text and returns the most frequent ones as items, with the number of times as the weight.

```csharp
public static IList<WordCloudItem> FromText(
    string text,
    int maxItems = 100,
    int minLength = 3,
    IEnumerable<string>? stopWords = null)
```

| Parameter | Remark |
| --- | --- |
| `text` | The text. Words are made of letters and digits, and can contain an apostrophe or a hyphen inside (like `don't` or `well-known`). Letters of any language are supported. |
| `maxItems` | The most items to return. The words with the highest counts are kept. |
| `minLength` | Words shorter than this are skipped. |
| `stopWords` | Words to skip. When it is `null`, a built-in list of common English words (like `the`, `and`, `with`) is used. Pass your own list for other languages, or an empty list to count everything. |

Words are counted without regard to upper and lower case. The first spelling that is found is the one that is shown.

## Methods

|Name|Remark|
|-|-|
|SelectAll()|Selects every word that is drawn. It only works with `Multiple` mode.|
|ClearSelection()|Clears the selection.|
|Refresh()|Builds the cloud again. Use it after you change a word in place.|

## Events

| Event | Event data | When it is raised |
| --- | --- | --- |
| `ItemInvoked` | `WordCloudItem` | The user clicked a word, or pressed `Enter` on the focused word. |
| `ItemHovered` | `WordCloudItem?` | The pointer moved onto a word, or off it. The event data is `null` when the pointer left. |
| `SelectionChanged` | `EventArgs` | The selection has changed. Read `SelectedItems` or `SelectedItem` to get the new selection. |

> [!NOTE]
> A click first changes the selection, and then raises `ItemInvoked`. `ItemInvoked` is also raised when `SelectionMode` is `None`.

## Enums

### WordCloudWeightScale

|Name|Remark|
|-|-|
|Sqrt|The font size grows with the square root of the weight, so small differences between small weights are easier to see. This is the default.|
|Linear|The font size grows in direct proportion to the weight. A word that is twice as important is clearly bigger.|
|Log|The font size follows the logarithm of the weight. Use it when a few weights are much larger than all the others.|

The size is always calculated between the smallest and the largest weight in the cloud, so the smallest word gets `MinFontSize` and the largest word gets `MaxFontSize`. When all words have the same weight, they all get `MaxFontSize`.

### WordCloudShape

|Name|Remark|
|-|-|
|Rectangle|The words fill the whole control. This is the default.|
|Ellipse|The words stay inside an ellipse that fits the control.|

### WordCloudOrientation

|Name|Remark|
|-|-|
|Horizontal|All words are horizontal.|
|Mixed|Some words are turned by 90 degrees. `VerticalRatio` sets how many. This is the default.|
|Angled|Each word is tilted by a random angle, up to `MaxAngle`.|

### WordCloudFillMode

|Name|Remark|
|-|-|
|Solid|Each word has one color.|
|Gradient|Each word blends from its color to a color with a shifted hue (see `GradientHueShift`). This is the default.|

### WordCloudSelectionMode

|Name|Remark|
|-|-|
|None|Words cannot be selected.|
|Single|One word can be selected. Clicking it again clears the selection. Clicking another word moves the selection. This is the default.|
|Multiple|Any number of words can be selected. Clicking a word toggles it.|

### WordCloudSelectionVisual

|Name|Remark|
|-|-|
|Underline|Selected words are underlined. This is the default.|
|DimOthers|Words that are not selected are dimmed.|
|Both|Selected words are underlined and the others are dimmed.|

## Keyboard

Tab to the control to focus it. A focus rectangle shows the current word, and words are visited from the largest to the smallest.

| Key | Result |
| --- | --- |
| `Right` / `Down` | Moves to the next word. |
| `Left` / `Up` | Moves to the previous word. |
| `Home` / `End` | Moves to the first or the last word. |
| `Space` | Selects or deselects the focused word, following `SelectionMode`. |
| `Enter` | Raises `ItemInvoked` for the focused word. |
| `Esc` | Clears the selection. |
| `Ctrl` + `A` | Selects all words, with `Multiple` mode. |

## Accessibility

- Each word has its text and weight as its tooltip and automation name, for example `WinUI: 100`.
- The control can be used with the keyboard only, as described above.
- In high contrast mode, words are drawn in the system text color. Selection is shown by the underline, so use `Underline` or `Both` and not only `DimOthers`.
- Word size and color are not the only carriers of the information. Use the tooltip or `ItemHovered` to show the exact values.

## Customization

The default colors can be overridden by redefining these theme resources. The control style is `DefaultWordCloudWordsStyle`.

|Resource|Remark|
|-|-|
|WordCloudWordsPalette1Brush ... WordCloudWordsPalette8Brush|The 8 colors of the default palette. They have different values in the dark theme, the light theme and high contrast.|
|WordCloudWordsFocusBrush|The focus rectangle (`AccentFillColorDefaultBrush`).|

The template needs a `PART_Canvas` (`Canvas`) for the words, and can have a `PART_Palette` (`Panel`). The default palette is read from the `Fill` of the `Rectangle` children of `PART_Palette`. The panel itself is collapsed and not shown. To change the default colors in a custom template, change those rectangles.

## Example

```xml
<dev:WordCloud x:Name="Cloud"
               Height="480"
               BorderBrush="{ThemeResource CardStrokeColorDefaultBrush}"
               BorderThickness="1"
               CornerRadius="8"
               FillMode="Gradient"
               FillOpacity="0.85"
               GradientHueShift="45"
               Orientation="Mixed"
               SelectionMode="Single"
               SelectionVisual="Underline"
               Shape="Rectangle"
               WeightScale="Sqrt" />
```

```csharp
List<WordCloudItem> items =
[
    new("WinUI", 100),
    new("XAML", 85),
    new("C#", 80),
    new("Controls", 70),
    new("Fluent", 65),
    new("Windows", 60)
];

Cloud.Items = items;
Cloud.ItemInvoked += Cloud_ItemInvoked;
Cloud.SelectionChanged += Cloud_SelectionChanged;

private void Cloud_ItemInvoked(object? sender, WordCloudItem item)
{
    ResultText.Text = $"{item.Text} ({item.Weight})";
}

private void Cloud_SelectionChanged(object? sender, EventArgs e)
{
    SelectionText.Text = Cloud.SelectedItems.Count == 0
        ? string.Empty
        : $"Selected: {string.Join(", ", Cloud.SelectedItems.Select(i => i.Text))}";
}
```

### Build the cloud from text

```csharp
// The 80 most frequent words, without the common English words
Cloud.Items = WordCloudItem.FromText(SourceText.Text, 80);

// Your own stop words, and shorter words allowed
Cloud.Items = WordCloudItem.FromText(SourceText.Text, maxItems: 60, minLength: 2, stopWords: ["der", "die", "und"]);
```

### A different layout

```csharp
// The same words, arranged in a new way
Cloud.Seed = Random.Shared.Next();
```

```xml
<!-- A round cloud with tilted words -->
<dev:WordCloud Height="400"
               MaxAngle="30"
               Orientation="Angled"
               Shape="Ellipse"
               WeightScale="Log" />
```

### Colors

```csharp
// Your own palette
Cloud.Palette =
[
    new SolidColorBrush(Colors.SteelBlue),
    new SolidColorBrush(Colors.Orange),
    new SolidColorBrush(Colors.SeaGreen)
];
Cloud.FillMode = WordCloudFillMode.Solid;

// One word with its own color
items.Add(new WordCloudItem("Important", 90) { Fill = new SolidColorBrush(Colors.Crimson) });
```

### Selection

```csharp
Cloud.SelectionMode = WordCloudSelectionMode.Multiple;
Cloud.SelectionVisual = WordCloudSelectionVisual.Both;

Cloud.SelectAll();
Cloud.ClearSelection();

// Select from code
Cloud.SelectedItem = items[0];
```

### Update the words at runtime

```csharp
var items = new ObservableCollection<WordCloudItem>(...);
Cloud.Items = items;

// The cloud is built again
items.Add(new WordCloudItem("Docs", 55));

// Changing a word in place is not noticed, so ask for a new layout
items[0].Weight = 40;
Cloud.Refresh();
```

![WordCloud](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/WordCloud.gif)

# Demo
you can run [demo](https://github.com/Ghost1372/DevWinUI) and see this feature.
