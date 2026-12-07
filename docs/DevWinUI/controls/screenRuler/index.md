---
title: ScreenRuler
---

`ScreenRuler` measures things on screen. It captures the screen, shows it full screen, and measures edge-to-edge distances or a dragged region, similar to the PowerToys Screen Ruler.

> [!IMPORTANT]
> `ScreenRuler` is not placed in XAML. Create it in code, set its properties and call `Start()`.

# Attributes

| Name | Type | Default | Description |
|-|-|-|-|
|Mode|ScreenRulerMode|Spacing|What to measure.|
|Unit|ScreenRulerUnit|Pixel|Unit used for the result.|
|Tolerance|int|10|How different two pixels may be and still count as the same edge.|
|LineBrush|Brush|null|Color of the measuring lines. When unset, the theme color is used.|
|BoundsFillBrush|Brush|null|Fill of the measured region in `Bounds` mode.|
|IsContinuousCapture|bool|true|Keep capturing while the ruler is open.|
|LiveCaptureInterval|TimeSpan|Zero|How often the live value refreshes. `TimeSpan.Zero` turns live updates off.|
|CopyToClipboard|bool|true|Copy the result to the clipboard when a measurement is captured.|
|CopyPosition|bool|false|Also copy the X, Y position.|
|IsToolbarVisible|bool|true|Show the mode toolbar.|

## Read-only results

| Name | Type | Description |
|-|-|-|
|IsRunning|bool|Whether the ruler is open.|
|MeasuredMode|ScreenRulerMode|Mode of the last measurement.|
|MeasuredBounds|RectInt32|Position and size of the last measurement, in pixels.|
|MeasuredWidth|double|Width of the last measurement, in `Unit`.|
|MeasuredHeight|double|Height of the last measurement, in `Unit`.|
|MeasuredText|string|The formatted text, such as the one copied to the clipboard.|

## Enums

| Enum | Values |
|-|-|
|ScreenRulerMode|None, Bounds, Spacing, HorizontalSpacing, VerticalSpacing|
|ScreenRulerUnit|Pixel, Dip, Inch, Millimeter, Centimeter|

# Methods

| Name | Description |
|-|-|
|Start()|Opens the ruler. Does nothing if it is already running.|
|Stop()|Closes the ruler.|

# Events

| Name | Event args | Description |
|-|-|-|
|Started||The ruler opened.|
|Stopped||The ruler closed.|
|MeasurementChanged||Raised while the pointer moves.|
|MeasurementCompleted||Raised when a measurement is captured.|
|Copied|string|Raised after the result was copied. The argument is the clipboard text.|

# Keyboard

| Key | Action |
|-|-|
|Esc|Close the ruler.|
|T|Show or hide the toolbar.|

# Example

```xml
<StackPanel Spacing="12">
    <StackPanel Orientation="Horizontal" Spacing="8">
        <Button Click="OnStartClick"
                Content="Start Screen Ruler"
                Style="{StaticResource AccentButtonStyle}" />
        <Button Click="OnStopClick" Content="Stop" />
    </StackPanel>

    <TextBlock x:Name="LiveTextBlock" Text="Live: -" />
    <TextBlock x:Name="ResultTextBlock" Text="No measurement yet" />
    <TextBlock x:Name="CopiedTextBlock" Text="Clipboard: -" />
</StackPanel>
```

```cs
// ScreenRuler is not placed in XAML. Create it in code and call Start().
private readonly ScreenRuler _ruler = new();

public MainPage()
{
    InitializeComponent();

    _ruler.MeasurementChanged += OnMeasurementChanged;
    _ruler.MeasurementCompleted += OnMeasurementCompleted;
    _ruler.Copied += OnCopied;

    // Stop the ruler when the page goes away.
    Unloaded += (_, _) => _ruler.Stop();
}

private void OnStartClick(object sender, RoutedEventArgs e)
{
    // What to measure: Bounds, Spacing, HorizontalSpacing or VerticalSpacing
    _ruler.Mode = ScreenRulerMode.Spacing;

    // Pixel, Dip, Inch, Millimeter or Centimeter
    _ruler.Unit = ScreenRulerUnit.Pixel;

    // Leave LineBrush unset to use the theme color
    _ruler.LineBrush = new SolidColorBrush(Colors.OrangeRed);

    // How different two pixels may be and still count as the same edge
    _ruler.Tolerance = 10;

    // Keep capturing while the ruler is open, and refresh the live value
    // every 100 ms (TimeSpan.Zero turns live updates off)
    _ruler.IsContinuousCapture = true;
    _ruler.LiveCaptureInterval = TimeSpan.FromMilliseconds(100);

    // Copy the result (and optionally the X, Y position) to the clipboard
    _ruler.CopyToClipboard = true;
    _ruler.CopyPosition = false;

    // The toolbar can also be toggled with the T key while measuring
    _ruler.IsToolbarVisible = true;

    // Press Esc or right-click to exit
    _ruler.Start();
}

private void OnStopClick(object sender, RoutedEventArgs e)
{
    _ruler.Stop();
}

private void OnMeasurementChanged(object? sender, EventArgs e)
{
    // Raised while the pointer moves
    LiveTextBlock.Text = $"Live: {_ruler.MeasuredText} at {_ruler.MeasuredBounds.X}, {_ruler.MeasuredBounds.Y}";
}

private void OnMeasurementCompleted(object? sender, EventArgs e)
{
    // Raised when a measurement is captured
    ResultTextBlock.Text = $"{_ruler.MeasuredMode}: {_ruler.MeasuredText} at {_ruler.MeasuredBounds.X}, {_ruler.MeasuredBounds.Y}";
}

private void OnCopied(object? sender, string text)
{
    CopiedTextBlock.Text = $"Clipboard: {text}";
}
```

![ScreenRuler](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/ScreenRuler.gif)

# Demo
you can run [demo](https://github.com/Ghost1372/DevWinUI) and see this feature.
