---
title: EasingPicker
---

`EasingPicker` lets the user look at and choose an easing function for an animation. It shows a list of easing presets (with a search box) and a graph of the selected one. A dot runs along the curve, and a ball moves along a track, so you can see and feel how the animation will behave. Your code can then ask the picker for the chosen `EasingFunctionBase`, or for a ready `DoubleAnimation` that uses it.

It is useful in tools that let users style animations, in settings pages, and for choosing the right easing while you build your own app.

The control comes with 31 built-in presets: `Linear`, and `EaseIn`, `EaseOut` and `EaseInOut` of 10 families (`Sine`, `Quad`, `Cubic`, `Quart`, `Quint`, `Expo`, `Circle`, `Back`, `Elastic` and `Bounce`). You can use your own presets instead of these, or in addition to them.

## Property

The following are dependency properties and can be set in XAML or through bindings. Defaults are shown where useful.

### Selection

| Property | Default | Description |
| --- | --- | --- |
| `SelectedPreset` | `Cubic · EaseOut` | The preset that is selected, as an [EasingPickerPreset](#easingpickerpreset). If you set it to `null`, the first preset of the list is selected instead. |
| `SelectedEasingFunction` | a `CubicEase` | The easing function of the selected preset, as an `EasingFunctionBase`. It is `null` for `Linear`. It is made by the control when the selection changes, so treat it as read-only. |
| `Presets` | `null` | The presets to show, as an `IList<EasingPickerPreset>`. When it is `null`, the 31 built-in presets are used. See [Your own presets](#your-own-presets). |

If `Presets` implements `INotifyCollectionChanged` (for example `ObservableCollection<T>`), the list follows added and removed presets.

### Preview

| Property | Default | Description |
| --- | --- | --- |
| `DurationSeconds` | `1` | How long one run of the preview takes, in seconds. Values below `0.1` are treated as `0.1`. It is also the duration of the animations made by `CreateAnimation`. |
| `ShowTicks` | `false` | Shows tick marks at the start and at the end of the ball's track. |
| `IsValueTextVisible` | `true` | Shows the text `t = 0.00   value = 0.00`, which follows the preview. `t` is the time from `0` to `1`, and `value` is the output of the easing function. |
| `IsXamlSnippetVisible` | `false` | Shows the XAML of the selected easing function, ready to copy. |

### List and search

| Property | Default | Description |
| --- | --- | --- |
| `IsPresetListVisible` | `true` | Shows the list of presets. |
| `IsSearchBoxVisible` | `true` | Shows the search box above the list. |
| `SearchText` | `""` | The text of the search. You can set it from code, for example to start with a filter. |
| `SearchPlaceholderText` | `Search` | The hint in the search box. Use it for translation. |
| `NoResultsText` | `No matching easings` | The text that is shown when the search finds nothing. Use it for translation. |

The search is not case sensitive. Words are separated by spaces, and a preset is shown only when its name contains all of the words, in any order. For example, `out bounce` finds `Bounce · EaseOut`.

### Size

| Property | Default | Description |
| --- | --- | --- |
| `GraphWidth` | `NaN` | The width of the graph. `NaN` (or `0`, or less) means it takes the space that is available. |
| `GraphHeight` | `NaN` | The height of the graph. `NaN` (or `0`, or less) means it takes the space that is available. |

### Read-only members

| Property | Description |
| --- | --- |
| `IsPreviewPaused` | `true` after `Pause()` was called. This is a plain property, not a dependency property. |

## EasingPickerPreset

`EasingPickerPreset` is one entry of the list. It has a name, and it knows how to create its easing function.

### Constructors

| Constructor | Remark |
| --- | --- |
| `EasingPickerPreset(string name, Func<EasingFunctionBase>? factory)` | The name must not be empty. The factory makes a new easing function. Use `null` for linear. |
| `EasingPickerPreset(string name, string? xamlSnippet, Func<EasingFunctionBase>? factory)` | The same, with your own XAML text for `XamlSnippet`. |

### Members

| Member | Description |
| --- | --- |
| `Name` | The name that is shown in the list and used by the search. |
| `XamlSnippet` | The XAML of the easing function, for example `<CubicEase EasingMode="EaseOut" />`. When you do not give one, it is made from the function. It includes the parameters of `BackEase` (`Amplitude`), `ElasticEase` (`Oscillations`, `Springiness`), `BounceEase` (`Bounces`, `Bounciness`), `ExponentialEase` (`Exponent`) and `PowerEase` (`Power`). The other kinds of function have no extra parameters, so only `EasingMode` is written. For `Linear` it is `<!-- no EasingFunction -->`. |
| `IsLinear` | `true` when the preset has no easing function. |
| `CreateFunction()` | Returns a new `EasingFunctionBase`, or `null` for a linear preset. |
| `Evaluate(double t)` | Returns the output of the easing for a time `t` from `0` to `1`. A linear preset returns `t`. |
| `GetRange()` | Returns the smallest and the largest output (`Min`, `Max`) over 200 samples, and never less than `0` to `1`. Presets such as `Back` and `Elastic` go outside `0` to `1`, and the graph uses this range to stay in view. |
| `ToString()` | Returns the name. |
| `All` (static) | The 31 built-in presets, `Linear` first. |
| `Linear` (static) | The linear preset. |
| `FindByName(string name)` (static) | Finds a built-in preset by its name, not case sensitive. Returns `null` when it is not found. |
| `FindByName(IEnumerable<EasingPickerPreset> source, string name)` (static) | The same, in a list you give. |

The names of the built-in presets are the family and the mode, separated by a dot with spaces around it, for example `Sine · EaseIn`, `Cubic · EaseOut` or `Bounce · EaseInOut`. The `Quad`, `Quart`, `Quint` and `Expo` families use `QuadraticEase`, `QuarticEase`, `QuinticEase` and `ExponentialEase`. The dot is the character `·` (U+00B7), so copy the name from the list or use `FindByName` and `SelectByName` when you look for one.

## Methods

|Name|Remark|
|-|-|
|CreateSelectedEasing()|Returns a new easing function for the selected preset, or `null` for `Linear`.|
|CreateAnimation(double from, double to)|Returns a `DoubleAnimation` from `from` to `to`, with the duration `DurationSeconds` and the selected easing function.|
|SelectByName(string name)|Selects the preset with that name (not case sensitive) from the list the picker uses. Returns `false` when there is no such preset.|
|Play()|Starts or continues the preview, after `Pause()`.|
|Pause()|Stops the preview where it is.|
|Restart()|Starts the preview again from the beginning.|
|CopyXamlToClipboard()|Copies the `XamlSnippet` of the selected preset to the clipboard. Returns `false` when the clipboard is not available.|

## Events

| Event | Event data | When it is raised |
| --- | --- | --- |
| `SelectionChanged` | `EasingPickerPreset` | The selected preset has changed, by the user or from code. |
| `DurationChanged` | `double` | `DurationSeconds` has changed. The event data is the new value. |
| `PreviewCompleted` | `EventArgs` | The preview has reached the end of one run. |
| `XamlCopied` | `string` | `CopyXamlToClipboard()` has copied the snippet. The event data is the text that was copied. |

## Preview

The preview runs all the time while the picker is loaded. Each run takes `DurationSeconds`, then it waits for `0.6` seconds at the end, and starts again. It starts from the beginning when the selection or `DurationSeconds` changes. The dot on the curve and the ball on the track both use the output of the easing function, so overshoot (as with `Back` and `Elastic`) and bounces are easy to see. The preview stops when the picker is unloaded, and runs again when it is loaded.

## Accessibility

- The list of presets is a normal list, so it works with the keyboard and with assistive technology. The picker itself is not a tab stop, and the focus goes to the search box and the list.
- The graph and the preview are only a picture. The name of the selected preset, and the optional value text and XAML snippet, give the same information as text.
- Animations run all the time. If your app has a setting to reduce motion, call `Pause()` when it is on.

## Customization

The colors can be overridden by redefining these theme resources. The control style is `DefaultEasingPickerStyle`.

|Resource|Remark|
|-|-|
|EasingPickerBorderBrush|The border of the list and the graph.|
|EasingPickerGraphBackground|The background of the graph.|
|EasingPickerReferenceLineStroke|The lines at `0` and `1` in the graph.|
|EasingPickerCurveStroke|The curve.|
|EasingPickerIndicatorFill|The dot on the curve and the ball.|
|EasingPickerTrackFill|The track of the ball.|
|EasingPickerTickFill|The tick marks.|
|EasingPickerSecondaryForeground|The value text and other secondary text.|
|EasingPickerCodeFontFamily|The font of the value text and the XAML snippet (`Cascadia Mono, Consolas`).|

The template needs these parts: `PART_PresetList` (a `ListViewBase`), `PART_GraphCanvas` (`Canvas`), `PART_CurveLine` (`Polyline`), `PART_ZeroLine` and `PART_OneLine` (`Line`), `PART_CurveDot`, `PART_Ball`, `PART_StartTick` and `PART_EndTick` (`FrameworkElement`), and `PART_ValueText` and `PART_SnippetText` (`TextBlock`).

## Example

```xml
<StackPanel Spacing="16">
    <dev:EasingPicker x:Name="Picker"
                      VerticalAlignment="Top"
                      DurationSeconds="1.2"
                      IsPresetListVisible="True"
                      IsSearchBoxVisible="True"
                      IsValueTextVisible="True"
                      IsXamlSnippetVisible="False"
                      SelectionChanged="Picker_SelectionChanged"
                      ShowTicks="False" />

    <TextBlock x:Name="ResultText" />

    <Button Click="Run_Click" Content="Run on a real element" />

    <Border x:Name="RunTrack"
            Width="320"
            Height="56"
            HorizontalAlignment="Left"
            BorderBrush="{ThemeResource ControlStrokeColorDefaultBrush}"
            BorderThickness="1"
            CornerRadius="{ThemeResource OverlayCornerRadius}">
        <Rectangle x:Name="Box"
                   Width="40"
                   Height="40"
                   Margin="8,0"
                   HorizontalAlignment="Left"
                   Fill="{ThemeResource AccentFillColorDefaultBrush}"
                   RadiusX="6"
                   RadiusY="6">
            <Rectangle.RenderTransform>
                <TranslateTransform x:Name="BoxMove" />
            </Rectangle.RenderTransform>
        </Rectangle>
    </Border>
</StackPanel>
```

```csharp
private Storyboard? _storyboard;

private void Picker_SelectionChanged(object? sender, EasingPickerPreset e)
{
    ResultText.Text = $"Selected: {e.Name}";
}

// Run the selected easing on a real element.
// CreateAnimation uses the picker's duration and selected easing function.
private void Run_Click(object sender, RoutedEventArgs e)
{
    var animation = Picker.CreateAnimation(0, 240);

    Storyboard.SetTarget(animation, BoxMove);
    Storyboard.SetTargetProperty(animation, "X");

    _storyboard = new Storyboard();
    _storyboard.Children.Add(animation);
    _storyboard.Begin();
}
```

### Your own presets

Give a name, and a function that makes the easing. The function is called each time a new instance is needed.

```csharp
List<EasingPickerPreset> customPresets =
[
    new("Soft Spring", () => new ElasticEase { EasingMode = EasingMode.EaseOut, Oscillations = 2, Springiness = 6 }),
    new("Big Overshoot", () => new BackEase { EasingMode = EasingMode.EaseOut, Amplitude = 0.8 }),
    new("Power 6 · EaseInOut", () => new PowerEase { EasingMode = EasingMode.EaseInOut, Power = 6 })
];

Picker.Presets = customPresets;                                   // custom only
Picker.Presets = [.. EasingPickerPreset.All, .. customPresets];   // built-in + custom
Picker.Presets = null!;                                           // back to built-in
```

The XAML snippet of a preset is made from its function. If you want other text, for example with an `x:Key` so it can be pasted into a resource dictionary, give it as the second argument:

```csharp
new EasingPickerPreset(
    "Soft Spring",
    "<ElasticEase x:Key=\"SoftSpring\" EasingMode=\"EaseOut\" Oscillations=\"2\" Springiness=\"6\" />",
    () => new ElasticEase { EasingMode = EasingMode.EaseOut, Oscillations = 2, Springiness = 6 });
```

### Select, play, pause and copy

```csharp
Picker.SelectByName("Linear");
Picker.SelectByName("Bounce · EaseOut");

Picker.Pause();
Picker.Play();
Picker.Restart();

Picker.CopyXamlToClipboard();
Picker.XamlCopied += (s, xaml) => Status.Text = "Copied: " + xaml;
```

### Use the selected easing in your own animations

```csharp
// The function only
EasingFunctionBase? easing = Picker.CreateSelectedEasing();

var animation = new DoubleAnimation
{
    From = 0,
    To = 1,
    Duration = TimeSpan.FromMilliseconds(400),
    EasingFunction = easing   // null means linear
};
```

### Show the XAML and set the size

```xml
<dev:EasingPicker GraphHeight="220"
                  GraphWidth="360"
                  IsPresetListVisible="False"
                  IsSearchBoxVisible="False"
                  IsXamlSnippetVisible="True"
                  ShowTicks="True" />
```

![EasingPicker](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/EasingPicker.gif)

# Demo
you can run [demo](https://github.com/Ghost1372/DevWinUI) and see this feature.
