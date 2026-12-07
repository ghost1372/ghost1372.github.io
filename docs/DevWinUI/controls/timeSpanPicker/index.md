---
title: TimeSpanPicker
---

`TimeSpanPicker` lets the user choose a duration (a `TimeSpan`) in a flyout. Each part, from days to milliseconds, has its own column that can be changed with the buttons, the arrow keys or the mouse wheel. Choose which parts are shown, set the step of each part, and limit the range.

The value is only set when the user presses the accept button, so cancelling the flyout keeps the old value.

## Property

### Value

| Property | Default | Description |
| --- | --- | --- |
| `Value` | `null` | The chosen duration. It is a `TimeSpan?`, and `null` shows `PlaceholderText`. |
| `Minimum` | `00:00:00` | The shortest duration. |
| `Maximum` | `23:59:59.9999999` | The longest duration, one tick less than a day. Raise it when you show days. |
| `PlaceholderText` | `Select a duration` | Text shown when `Value` is `null`. |
| `DisplayText` | | Read-only. The text shown on the button. |

`Value` is clamped to `Minimum` and `Maximum`. A value outside the range is moved to the nearest limit, and the same happens when you change the range.

### Parts

| Property | Default | Description |
| --- | --- | --- |
| `IsDaysVisible` | `false` | Shows the days column. |
| `IsHoursVisible` | `true` | Shows the hours column. |
| `IsMinutesVisible` | `true` | Shows the minutes column. |
| `IsSecondsVisible` | `true` | Shows the seconds column. |
| `IsMillisecondsVisible` | `false` | Shows the milliseconds column. |
| `HourIncrement` | `1` | Step of the hours. |
| `MinuteIncrement` | `1` | Step of the minutes. |
| `SecondIncrement` | `1` | Step of the seconds. |
| `MillisecondIncrement` | `1` | Step of the milliseconds. |
| `DaysHeader` | `days` | Title of the days column. |
| `HoursHeader` | `hours` | Title of the hours column. |
| `MinutesHeader` | `min` | Title of the minutes column. |
| `SecondsHeader` | `sec` | Title of the seconds column. |
| `MillisecondsHeader` | `ms` | Title of the milliseconds column. |

The headers can be changed for localization.

### Appearance

| Property | Default | Description |
| --- | --- | --- |
| `Header` | `null` | Content shown above the picker. |
| `HeaderTemplate` | `null` | Template of `Header`. |
| `Icon` | `null` | An `IconSource` that replaces the default icon. |
| `IsIconVisible` | `true` | Shows the icon. |
| `IconPlacement` | `Right` | See [TimeSpanPickerIconPlacement](#timespanpickericonplacement). |
| `TextAlignment` | `Left` | Alignment of the text on the button. |

## Using the picker

- Click the button to open the flyout. Press the accept button to set the value, or the dismiss button to close the flyout without a change.
- Each column can be changed with the up and down buttons, the mouse wheel or the keyboard:

| Key | Action |
| --- | --- |
| <kbd>Up</kbd> / <kbd>Down</kbd> | Changes the part by one step. At the end it wraps around. |
| <kbd>Page Up</kbd> / <kbd>Page Down</kbd> | Changes the part by ten steps. It does not wrap around. |
| <kbd>Home</kbd> / <kbd>End</kbd> | Goes to the lowest or the highest value of the part. |
| <kbd>Enter</kbd> | Accepts the value, like the accept button. |

## Methods

|Name|Remark|
|-|-|
|ShowFlyout()|Opens the flyout.|
|HideFlyout()|Closes the flyout.|

## Events

| Event | Event data | When it is raised |
| --- | --- | --- |
| `ValueChanged` | `TimeSpanPickerValueChangedEventArgs` (`OldValue`, `NewValue`) | `Value` changed, from the flyout or from code. Both values are `TimeSpan?`. |

## Enums

### TimeSpanPickerIconPlacement

|Name|Remark|
|-|-|
|Left|The icon is before the text.|
|Right|The icon is after the text. This is the default.|

## Customization

The control style is `DefaultTimeSpanPickerStyle`, and the columns use `DefaultTimeSpanPickerSegmentStyle`. These theme resources can be overridden:

`TimeSpanPickerHeaderForeground`, `TimeSpanPickerHeaderForegroundDisabled`, `TimeSpanPickerPlaceholderForeground`, `TimeSpanPickerGlyphForeground`, `TimeSpanPickerFlyoutBackground`, `TimeSpanPickerFlyoutBorderBrush`, `TimeSpanPickerFlyoutDividerBrush`, `TimeSpanPickerSegmentBackground`, `TimeSpanPickerSegmentBackgroundPointerOver`, `TimeSpanPickerSegmentForeground`, `TimeSpanPickerSegmentForegroundPointerOver`, `TimeSpanPickerSegmentForegroundDisabled`, `TimeSpanPickerSegmentHeaderForeground` and the `TimeSpanPickerSubtleButton...` brushes of the up and down buttons.

## Example

```xml
<dev:TimeSpanPicker x:Name="DurationPicker"
                    Header="Duration"
                    Maximum="30.00:00:00"
                    ValueChanged="DurationPicker_ValueChanged" />
<TextBlock x:Name="DurationText" Text="No value" />
<Button Click="ClearButton_Click" Content="Clear" />
```

```csharp
private void DurationPicker_ValueChanged(TimeSpanPicker sender, TimeSpanPickerValueChangedEventArgs args)
{
    // args.OldValue and args.NewValue are TimeSpan? values
    DurationText.Text = args.NewValue is TimeSpan value ? $"Selected: {value}" : "No value";
}

private void ClearButton_Click(object sender, RoutedEventArgs e)
{
    // null shows the placeholder text
    DurationPicker.Value = null;
}

// Set the value from code
DurationPicker.Value = TimeSpan.FromMinutes(5);

// Limit the range
DurationPicker.Minimum = TimeSpan.FromMinutes(15);
DurationPicker.Maximum = TimeSpan.FromHours(8);
```

### Choose the parts

```xml
<dev:TimeSpanPicker Header="Duration"
                    IsDaysVisible="True"
                    IsHoursVisible="True"
                    IsMillisecondsVisible="True"
                    IsMinutesVisible="True"
                    IsSecondsVisible="True" />
```

### Range and step

```xml
<dev:TimeSpanPicker Header="Meeting length"
                    IsSecondsVisible="False"
                    Maximum="08:00:00"
                    Minimum="00:15:00"
                    MinuteIncrement="15"
                    PlaceholderText="Pick a length" />
```

### Timer

```xml
<dev:TimeSpanPicker Header="Timer (minutes and seconds)"
                    IsHoursVisible="False"
                    Maximum="00:59:59"
                    SecondIncrement="5"
                    Value="00:05:00" />
```

### Days and milliseconds

```xml
<dev:TimeSpanPicker x:Name="PrecisePicker"
                    Header="Retention with days and milliseconds"
                    IsDaysVisible="True"
                    IsMillisecondsVisible="True"
                    Maximum="30.00:00:00" />
```

```csharp
// 2 days, 6 hours, 30 minutes, 0 seconds and 250 milliseconds
PrecisePicker.Value = new TimeSpan(2, 6, 30, 0, 250);
```

### Icon and text

```xml
<dev:TimeSpanPicker Width="220"
                    Header="Custom icon on the left, centered text"
                    IconPlacement="Left"
                    TextAlignment="Center"
                    Value="00:45:00">
    <dev:TimeSpanPicker.Icon>
        <FontIconSource FontSize="14" Glyph="&#xE823;" />
    </dev:TimeSpanPicker.Icon>
</dev:TimeSpanPicker>

<dev:TimeSpanPicker Width="220"
                    Header="No icon, right-aligned text"
                    IsIconVisible="False"
                    TextAlignment="Right"
                    Value="01:30:00" />
```

![TimeSpanPicker](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/TimeSpanPicker.gif)

# Demo
you can run [demo](https://github.com/Ghost1372/DevWinUI) and see this feature.
