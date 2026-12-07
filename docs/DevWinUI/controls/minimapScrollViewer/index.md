---
title: MinimapScrollViewer
---

`MinimapScrollViewer` is a `ContentControl` that puts its content in a `ScrollViewer` and draws a code-editor style minimap next to it. The minimap is a small copy of the content with a slider that shows the visible part. You can click or drag it to scroll, and in Visual Studio mode a hover preview shows the content under the pointer.

It has two modes, `VisualStudio` and `VSCode`, and it can mark places in the minimap with markers (for example errors or search results).

## Content

The minimap is built from the content in one of two ways:

| Content | Minimap |
| --- | --- |
| A `TextBlock` with `TextWrapping="NoWrap"` and some text | The text is drawn as a bitmap in the foreground color of the `TextBlock`, like an editor minimap. `UseSyntaxColors` and line markers (`SetLineMarkers`) work only in this case. |
| Anything else | A live, scaled-down copy of the content. It follows the content when it changes. |

> [!NOTE]
> The text minimap follows changes of `Text`, `TextWrapping` and `Foreground` of the `TextBlock`. For a good result, use a monospaced font so the lines of the minimap match the lines of the text.

## Property

The following are dependency properties and can be set in XAML or through bindings. Defaults are shown where useful.

### Minimap

| Property | Default | Description |
| --- | --- | --- |
| `Mode` | `VisualStudio` | The behavior of the minimap. See [MinimapScrollViewerMinimapMode](#minimapscrollviewerminimapmode). |
| `MapWidth` | `110` | Width of the minimap. |
| `MaxScale` | `0.2` | The largest scale of the minimap. The scale is `MapWidth` divided by the width of the content, but never more than this value, so narrow content is not enlarged too much. |

### Preview

| Property | Default | Description |
| --- | --- | --- |
| `PreviewWidth` | `640` | Width of the hover preview. It is limited to the width of the content. Only used in `VisualStudio` mode. |
| `PreviewHeight` | `240` | Height of the hover preview. It is limited to the height of the content. Only used in `VisualStudio` mode. |

### Colors

| Property | Default | Description |
| --- | --- | --- |
| `UseSyntaxColors` | `false` | Colors the text of the minimap by token type (tags, attributes, strings, punctuation, numbers and comments) instead of using one color. Only for a `NoWrap` `TextBlock` content. |
| `MarkerBrush` | `SystemFillColorCriticalBrush` | Fill of a marker that has no brush of its own. |
| `SyntaxTagBrush` | `MinimapScrollViewerSyntaxTagBrush` | Color of tag names. |
| `SyntaxAttributeBrush` | `MinimapScrollViewerSyntaxAttributeBrush` | Color of attribute names. |
| `SyntaxStringBrush` | `MinimapScrollViewerSyntaxStringBrush` | Color of quoted text. |
| `SyntaxPunctuationBrush` | `MinimapScrollViewerSyntaxPunctuationBrush` | Color of `<`, `>`, `/`, `=`, `?` and `!`. |
| `SyntaxNumberBrush` | `MinimapScrollViewerSyntaxNumberBrush` | Color of numbers outside of tags. |
| `SyntaxCommentBrush` | `MinimapScrollViewerSyntaxCommentBrush` | Color of `//` comments, up to the end of the line. |

> [!NOTE]
> The syntax brushes must be a `SolidColorBrush`. Any other kind of brush is ignored and the text color is used for that token type.

> [!NOTE]
> The syntax coloring is a simple tokenizer made for XAML and XML like text, and it also knows `//` comments. It does not parse a language, so use it for a quick overview and not for exact highlighting.

### Read-only members

| Property | Description |
| --- | --- |
| `ScrollViewer` | The `ScrollViewer` inside the template that hosts the content. It is `null` until the template is applied. Use it to scroll from code or to read the offsets. This is a plain property, not a dependency property. |

## Methods

|Name|Remark|
|-|-|
|SetMarkers(IEnumerable&lt;MinimapScrollViewerMinimapMarker&gt;)|Replaces all markers with markers placed by a pixel offset and length in the content. Works with any content.|
|SetLineMarkers(IEnumerable&lt;MinimapScrollViewerMinimapLineMarker&gt;)|Replaces all markers with markers placed by line. Works only with a `NoWrap` `TextBlock` content, other content hides these markers.|

Both methods clear the markers that were set before. To remove all markers, pass an empty collection.

A marker is a small bar on the right edge of the minimap. Its height follows the minimap scale and is never smaller than `2`.

### MinimapScrollViewerMinimapMarker

`MinimapScrollViewerMinimapMarker(double Offset, double Length, Brush? Brush = null)`

|Name|Remark|
|-|-|
|Offset|Distance from the top of the content, in pixels.|
|Length|Height of the marked area, in pixels.|
|Brush|Fill of the marker. When it is `null`, `MarkerBrush` is used.|

### MinimapScrollViewerMinimapLineMarker

`MinimapScrollViewerMinimapLineMarker(int Line, int LineCount = 1, Brush? Brush = null)`

|Name|Remark|
|-|-|
|Line|Zero-based index of the first marked line. Negative values are treated as `0`.|
|LineCount|Number of lines to mark. Values below `1` are treated as `1`.|
|Brush|Fill of the marker. When it is `null`, `MarkerBrush` is used.|

## Enums

### MinimapScrollViewerMinimapMode

|Name|Remark|
|-|-|
|VisualStudio|The whole content is scaled down to fit the height of the minimap, so the minimap always shows everything. The slider is always visible with an outline. When the pointer moves over the minimap, a preview of the content under it is shown beside the minimap, with a line range badge (for example `Ln 120–150`) when the content is a text.|
|VSCode|The scale depends only on the width, so a long content is taller than the minimap and the minimap scrolls together with the content. The slider is only visible while the pointer is over the minimap or while dragging. There is no preview.|

## Interaction

- Click on the minimap to scroll so that the clicked place is in the middle of the view.
- Drag on the minimap to scroll. The preview is hidden while dragging.
- Use the mouse wheel over the minimap to scroll the content.
- With a mouse, only the left button starts a click or drag. Touch and pen are always accepted.

## Accessibility

- The control is not a tab stop. The minimap is made for the pointer and has no keyboard interaction of its own.
- Scrolling with the keyboard or from code is done through the `ScrollViewer` property.

## Customization

The control style is `DefaultMinimapScrollViewerStyle`. The colors can be changed with the properties above, or for the whole app by redefining these theme resources.

|Resource|Remark|
|-|-|
|MinimapScrollViewerSliderBrush|Fill of the slider in `VisualStudio` mode.|
|MinimapScrollViewerSliderActiveBrush|Fill of the slider while dragging, and in `VisualStudio` mode also while the pointer is over the minimap.|
|MinimapScrollViewerSliderIdleBrush|Fill of the slider in `VSCode` mode while the pointer is over the minimap.|
|MinimapScrollViewerSliderStrokeBrush|Outline of the slider in `VisualStudio` mode.|
|MinimapScrollViewerHoverBandBrush|The band on the minimap that shows the area of the hover preview.|
|MinimapScrollViewerSyntaxTagBrush|Default of `SyntaxTagBrush`.|
|MinimapScrollViewerSyntaxAttributeBrush|Default of `SyntaxAttributeBrush`.|
|MinimapScrollViewerSyntaxStringBrush|Default of `SyntaxStringBrush`.|
|MinimapScrollViewerSyntaxPunctuationBrush|Default of `SyntaxPunctuationBrush`.|
|MinimapScrollViewerSyntaxNumberBrush|Default of `SyntaxNumberBrush`.|
|MinimapScrollViewerSyntaxCommentBrush|Default of `SyntaxCommentBrush`.|

The dark and light themes have their own syntax colors, and high contrast uses system colors.

### Template parts

If you replace the control template, keep these parts so the control keeps working.

|Name|Type|Remark|
|-|-|-|
|PART_Root|Grid|Root of the template.|
|PART_ScrollViewer|ScrollViewer|Hosts the content. This is the `ScrollViewer` property.|
|PART_Content|ContentPresenter|Presents the content. The minimap is made from this element.|
|PART_MapHost|Grid|The minimap area that receives the pointer input.|
|PART_MapSurface|Border|Shows the scaled copy of the content.|
|PART_MapImage|Image|Shows the text bitmap.|
|PART_MarkerCanvas|Canvas|Holds the markers.|
|PART_HoverBand|Rectangle|The band that shows the area of the preview.|
|PART_Slider|Rectangle|The slider that shows the visible area.|
|PART_Popup|Border|The preview popup.|
|PART_PreviewSurface|Border|Shows the content in the preview popup.|
|PART_BadgeText|TextBlock|The line range text of the preview.|

The visual state groups are `SliderStates` (`VisualStudioNormal`, `VisualStudioPointerOver`, `VisualStudioDragging`, `VSCodeNormal`, `VSCodePointerOver`, `VSCodeDragging`), `PreviewStates`, `BadgeStates` and `MapStates` (`ComposedMap`, `RenderedMap`).

## Example

```xml
<dev:MinimapScrollViewer x:Name="Viewer"
                         Height="420"
                         MapWidth="110"
                         MaxScale="0.2"
                         Mode="VisualStudio"
                         PreviewHeight="240"
                         PreviewWidth="640"
                         UseSyntaxColors="False">
    <TextBlock Padding="16"
               FontFamily="Cascadia Mono"
               FontSize="13"
               IsTextSelectionEnabled="True"
               Text="{x:Bind Code}" />
</dev:MinimapScrollViewer>
```

```csharp
public MainPage()
{
    InitializeComponent();

    Viewer.SetLineMarkers(new[] { 40, 180, 330, 520 }.Select(line => new MinimapScrollViewerMinimapLineMarker(line)));
}
```

### VS Code mode with syntax colors

```xml
<dev:MinimapScrollViewer Height="420"
                         Mode="VSCode"
                         UseSyntaxColors="True">
    <TextBlock Padding="16"
               FontFamily="Cascadia Mono"
               Text="{x:Bind Code}" />
</dev:MinimapScrollViewer>
```

### Markers with a custom brush

```csharp
Viewer.SetLineMarkers(
[
    new MinimapScrollViewerMinimapLineMarker(12),
    new MinimapScrollViewerMinimapLineMarker(48, 5, new SolidColorBrush(Colors.Orange)),
    new MinimapScrollViewerMinimapLineMarker(130, 1, new SolidColorBrush(Colors.DodgerBlue))
]);
```

### Markers for any content

For content that is not a text, place the markers by pixel offset.

```xml
<dev:MinimapScrollViewer Height="400">
    <StackPanel x:Name="Items" Spacing="8" Padding="12">
        <Border Height="120" Background="SteelBlue" />
        <Border Height="120" Background="SeaGreen" />
        <Border Height="120" Background="Goldenrod" />
    </StackPanel>
</dev:MinimapScrollViewer>
```

```csharp
Viewer.SetMarkers(
[
    new MinimapScrollViewerMinimapMarker(Offset: 140, Length: 120),
    new MinimapScrollViewerMinimapMarker(Offset: 280, Length: 40, Brush: new SolidColorBrush(Colors.OrangeRed))
]);
```

### Scroll from code

```csharp
Viewer.ScrollViewer?.ChangeView(null, 1200, null);
```

### Remove the markers

```csharp
Viewer.SetLineMarkers([]);
```

![MinimapScrollViewer](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/MinimapScrollViewer.gif)

# Demo
you can run [demo](https://github.com/Ghost1372/DevWinUI) and see this feature.
