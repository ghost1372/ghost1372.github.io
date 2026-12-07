---
title: HotkeyBox
---

`HotkeyBox` is a box that records a keyboard shortcut. The user focuses the box and presses a combination, for example `Ctrl + Shift + K`, and the control stores it. The shortcut is shown as keycaps (small key shapes) or as plain text. While the box has focus, the modifiers that are held down are shown as a live preview, like `Ctrl + …`.

A clear button is shown when there is a shortcut. `Backspace` or `Delete` without a modifier also clears it. `Tab` and `Esc` are not recorded, so the user can still leave the box.

> [!NOTE]
> `HotkeyBox` only records and shows a shortcut. It does not register a global hotkey. Use `Key`, `Modifiers` or `Hotkey` to register it yourself.

## How it records

- The box records while it has focus. Clicking it gives it focus.
- Pressing only modifier keys (`Ctrl`, `Alt`, `Shift`, `Win`) records nothing. The held modifiers are shown as a preview.
- A shortcut is recorded when a key that is not a modifier is pressed. The modifiers that are held at that moment are stored with it.
- `Tab` (with no modifier, or with `Shift` only) and `Esc` (with no modifier) are passed on and not recorded.
- `Backspace` and `Delete` with no modifier clear the shortcut.
- When `RequireModifier` is `true`, a key needs `Ctrl`, `Alt` or `Win` to be accepted. `Shift` alone is not enough. Function keys (`F1` to `F24`) are always accepted. A rejected key flashes the invalid border for `600 ms`.

## Property

The following are dependency properties and can be set in XAML or through bindings. Defaults are shown where useful.

### Shortcut

| Property | Default | Description |
| --- | --- | --- |
| `Key` | `VirtualKey.None` | The key of the shortcut. |
| `Modifiers` | `VirtualKeyModifiers.None` | The modifiers of the shortcut (`Control`, `Menu` for `Alt`, `Shift` and `Windows`). |

> [!NOTE]
> Setting `Key` or `Modifiers` from code or a binding raises `HotkeyChanged`, but not `HotkeyChanging`. If you set both, `HotkeyChanged` is raised once. To set both at the same time, use [SetHotkey](#methods).

### Appearance and behavior

| Property | Default | Description |
| --- | --- | --- |
| `DisplayMode` | `Keycaps` | How the shortcut is shown. See [HotkeyBoxDisplayMode](#hotkeyboxdisplaymode). |
| `PlaceholderText` | `Press a shortcut` | Text shown when there is no shortcut. It is also the default automation name. |
| `RequireModifier` | `true` | A key must be pressed with `Ctrl`, `Alt` or `Win` to be accepted. Function keys are always accepted. Set it to `false` to allow single keys. |
| `ItemsDataTemplateSelector` | `HotkeyBoxKeyPartTemplateSelector` | Selects the template of each keycap. Only used in `Keycaps` mode. See [Supporting types](#supporting-types). |

### Read-only members

These are dependency properties with a private setter. You can read and bind them, but not set them.

| Property | Default | Description |
| --- | --- | --- |
| `IsRecording` | `false` | `true` while the box has focus and listens for a shortcut. |
| `Hotkey` | `""` | The shortcut as text, for example `Ctrl + Alt + P`. It is empty when there is no shortcut. |
| `DisplayText` | `""` | The text shown in `Text` mode. While recording with modifiers held, it is the preview, for example `Ctrl + …`. Otherwise it is the same as `Hotkey`. |

The usual `Background`, `BorderBrush`, `BorderThickness`, `Foreground`, `CornerRadius` and `Padding` are used by the default template.

## Methods

|Name|Remark|
|-|-|
|SetHotkey(VirtualKey key, VirtualKeyModifiers modifiers)|Sets the shortcut. It raises `HotkeyChanged`, but not `HotkeyChanging`. Nothing happens when the shortcut is the same as the current one.|
|ClearHotkey()|Removes the shortcut. It is the same as `SetHotkey(VirtualKey.None, VirtualKeyModifiers.None)`.|
|static Format(VirtualKeyModifiers modifiers, VirtualKey key)|Returns the shortcut as text, for example `Ctrl + Shift + K`. Modifiers come first, in the order `Ctrl`, `Alt`, `Shift`, `Win`. The parts are joined with ` + `.|
|static TryParse(string? text, out VirtualKey key, out VirtualKeyModifiers modifiers)|Reads text made by `Format`. Returns `true` on success. Empty or white space text succeeds and gives no shortcut. Returns `false` for text that cannot be read, and `key` and `modifiers` are then `None`. Names are not case sensitive. Modifiers must come before the key, and only one key is allowed.|

Names in the text are `Ctrl`, `Alt`, `Shift` and `Win` for the modifiers. For keys, digits are `0` to `9` and the number pad is `Num 0` to `Num 9`. Some keys have a short name, for example `Esc`, `Space`, `Enter`, `Backspace`, `Page Up`, `Page Down`, `Ins`, `Del`, `Caps Lock`, `Print Screen`, `Num Lock` and `Scroll Lock`. Punctuation keys use their character, like `;`, `=`, `,`, `-`, `.`, `/`, `` ` ``, `[`, `\`, `]` and `'`. Other keys use the name of the `VirtualKey` value, for example `K`, `F5` or `Left`.

## Events

| Event | Event data | When it is raised |
| --- | --- | --- |
| `HotkeyChanging` | `HotkeyBoxChangingEventArgs` | The user has pressed a new shortcut, before it is applied. Set `Cancel` to `true` to reject it. It is not raised when the shortcut is the same as the current one, when the user clears it, or when you call `SetHotkey`, `ClearHotkey` or set `Key` and `Modifiers`. |
| `HotkeyChanged` | `HotkeyBoxChangedEventArgs` | The shortcut has changed, from the user or from code. It is only raised while the control is loaded. |

Both events use `TypedEventHandler<HotkeyBox, TEventArgs>`.

When the shortcut is rejected with `Cancel`, the old shortcut is kept and the box flashes the invalid border for `600 ms`.

### HotkeyBoxChangedEventArgs

| Member | Description |
| --- | --- |
| `Key` | The new key. |
| `Modifiers` | The new modifiers. |
| `Hotkey` | The new shortcut as text, like `Ctrl + Alt + P`. It is empty when the shortcut was cleared. |

### HotkeyBoxChangingEventArgs

It inherits from `HotkeyBoxChangedEventArgs`, so `Key`, `Modifiers` and `Hotkey` describe the shortcut that is about to be applied.

| Member | Description |
| --- | --- |
| `Cancel` | Set it to `true` to reject the shortcut. The default is `false`. |

## Enums

### HotkeyBoxDisplayMode

|Name|Remark|
|-|-|
|Keycaps|Each key is drawn as a small key shape, with a `+` between them. Arrow keys are shown as arrows. This is the default.|
|Text|The shortcut is shown as plain text, like `Ctrl + Shift + K`.|

## Supporting types

These types are used by `Keycaps` mode. You only need them to change how the keycaps look.

### HotkeyBoxKeyPart

One item of the keycaps list.

| Member | Description |
| --- | --- |
| `Text` | The text of the key. |
| `Kind` | The kind of the key. See [HotkeyBoxKeyPartKind](#hotkeyboxkeypartkind). |
| `SeparatorVisibility` | `Visible` when the `+` after the key is shown. It is `Collapsed` for the last key. |

### HotkeyBoxKeyPartKind

|Name|Remark|
|-|-|
|Normal|A key of the current shortcut.|
|Pressed|A modifier that is held down now, while recording. Drawn with the accent color.|
|Ghost|The `…` after the held modifiers. It shows that a key is still needed.|

### HotkeyBoxKeyPartTemplateSelector

A `DataTemplateSelector` that picks the template by `HotkeyBoxKeyPart.Kind`. It is the default value of `ItemsDataTemplateSelector`.

| Property | Description |
| --- | --- |
| `Normal` | The template for `Normal` keys. |
| `Pressed` | The template for `Pressed` keys. |
| `Ghost` | The template for `Ghost` keys. |

The default templates are in `HotkeyBoxTemplate` (see [Customization](#customization)).

## Accessibility

- The control is exposed as an edit control (`AutomationControlType.Edit`) with the value pattern. The value is the `Hotkey` text, and changes of the shortcut are reported to assistive technology.
- Its name is `AutomationProperties.Name`, and when that is empty, the `PlaceholderText`.
- The control is read-only for automation when it is disabled.
- Setting the value through automation accepts text like `Ctrl + Shift + K` and calls `SetHotkey`. Empty text clears the shortcut. It throws `ElementNotEnabledException` when the control is disabled, and `ArgumentException` when the text is not a valid shortcut.
- The texts and keycaps inside the box are hidden from assistive technology. The clear button has the name `Clear shortcut`.
- The control is a tab stop. `Tab` is not recorded, so the keyboard focus can move on.

## Customization

The control style is `DefaultHotkeyBoxStyle`. It is also the implicit style of `HotkeyBox`. The colors can be changed for the whole app by redefining these theme resources.

### Box

|Resource|Remark|
|-|-|
|HotkeyBoxBackground, HotkeyBoxBackgroundPointerOver, HotkeyBoxBackgroundFocused, HotkeyBoxBackgroundDisabled|Background in each state. They use the `TextControlBackground` resources.|
|HotkeyBoxBorderBrush, HotkeyBoxBorderBrushPointerOver, HotkeyBoxBorderBrushFocused, HotkeyBoxBorderBrushDisabled|Border in each state. They use the `TextControlBorderBrush` resources.|
|HotkeyBoxBorderBrushInvalid|Border shown for `600 ms` when a shortcut is rejected. It uses `SystemFillColorCriticalBrush`.|
|HotkeyBoxForeground, HotkeyBoxForegroundDisabled|Text color in `Text` mode.|
|HotkeyBoxPlaceholderForeground, HotkeyBoxPlaceholderForegroundDisabled|Color of the placeholder text.|

### Keycaps

|Resource|Remark|
|-|-|
|HotkeyBoxKeycapBackground, HotkeyBoxKeycapBorderBrush, HotkeyBoxKeycapForeground|Colors of a `Normal` keycap.|
|HotkeyBoxKeycapPressedBackground, HotkeyBoxKeycapPressedBorderBrush, HotkeyBoxKeycapPressedForeground|Colors of a `Pressed` keycap. They use the accent colors.|
|HotkeyBoxKeycapGhostBorderBrush, HotkeyBoxKeycapGhostForeground|Colors of the `Ghost` keycap.|
|HotkeyBoxKeycapSeparatorForeground|Color of the `+` between the keycaps.|
|HotkeyBoxKeycapDisabledOpacity|Opacity of the keycaps when the control is disabled (`0.45`).|

All brushes are defined for the `Default`, `Light` and `HighContrast` themes. The high contrast values use system colors.

The default style also sets `Padding` to `12,0,4,0`, `MinWidth` to `TextControlThemeMinWidth`, `MinHeight` to `TextControlThemeMinHeight`, `CornerRadius` to `ControlCornerRadius` and `IsTabStop` to `True`.

### Keycap templates

The keycaps are drawn by the templates in `Themes/ItemTemplate/HotkeyBoxTemplate.xaml` (`DevWinUI.HotkeyBoxTemplate`). Each one has `x:DataType="local:HotkeyBoxKeyPart"`.

|Key|Remark|
|-|-|
|HotkeyBoxNormalKeycapTemplate|A `Normal` keycap and the `+` after it.|
|HotkeyBoxPressedKeycapTemplate|A `Pressed` keycap and the `+` after it.|
|HotkeyBoxGhostKeycapTemplate|The `Ghost` keycap.|
|HotkeyBoxKeyPartTemplateSelector|A `HotkeyBoxKeyPartTemplateSelector` that uses the three templates above.|

To use your own keycaps, make a `HotkeyBoxKeyPartTemplateSelector` with your templates and set it to `ItemsDataTemplateSelector`.

```xml
<dev:HotkeyBox>
    <dev:HotkeyBox.ItemsDataTemplateSelector>
        <dev:HotkeyBoxKeyPartTemplateSelector Ghost="{StaticResource MyGhostTemplate}"
                                              Normal="{StaticResource MyNormalTemplate}"
                                              Pressed="{StaticResource MyPressedTemplate}" />
    </dev:HotkeyBox.ItemsDataTemplateSelector>
</dev:HotkeyBox>
```

### Template parts

If you replace the control template, keep these parts so the control keeps working.

|Name|Type|Remark|
|-|-|-|
|PART_ClearButton|Button|Clears the shortcut and puts the focus back on the box.|
|PART_Keys|ItemsControl|Shows the keycaps. The control sets its `ItemsSource` to a list of `HotkeyBoxKeyPart`.|

The default template also has `RootBorder`, `InvalidBorder`, `PART_Text` and `PART_Placeholder`. The visual states use them by name, so keep them if you keep the states.

### Visual states

|Group|States|
|-|-|
|CommonStates|`Normal`, `PointerOver`, `Focused` (while recording), `Disabled`|
|ValueStates|`HasValue` (shows the clear button), `Empty` (shows the placeholder)|
|DisplayModeStates|`KeycapMode`, `TextMode`|
|ValidationStates|`Valid`, `Invalid` (shows the invalid border)|

## Example

```xml
<dev:HotkeyBox x:Name="DefaultBox"
               Width="280"
               HorizontalAlignment="Left"
               DisplayMode="Keycaps"
               HotkeyChanged="DefaultBox_HotkeyChanged"
               PlaceholderText="Press a shortcut"
               RequireModifier="True" />
```

```csharp
private void DefaultBox_HotkeyChanged(HotkeyBox sender, HotkeyBoxChangedEventArgs e)
{
    // e.Hotkey is text like "Ctrl + Alt + P" (empty when cleared)
    // e.Key and e.Modifiers hold the same shortcut as values
    var text = string.IsNullOrEmpty(e.Hotkey) ? "none" : e.Hotkey;
    StatusText.Text = $"Hotkey: {text}";
}

// Set or clear from code (raises HotkeyChanged, not HotkeyChanging)
DefaultBox.SetHotkey(VirtualKey.P, VirtualKeyModifiers.Control | VirtualKeyModifiers.Menu);
DefaultBox.ClearHotkey();

// Read the current value
VirtualKey key = DefaultBox.Key;
VirtualKeyModifiers modifiers = DefaultBox.Modifiers;
string text = DefaultBox.Hotkey;           // "Ctrl + Alt + P"

// Convert to and from text, for example to save a setting
string saved = HotkeyBox.Format(VirtualKeyModifiers.Control | VirtualKeyModifiers.Shift, VirtualKey.K);
if (HotkeyBox.TryParse(saved, out var parsedKey, out var parsedModifiers))
{
    DefaultBox.SetHotkey(parsedKey, parsedModifiers);
}
```

### Display modes

Use `Keycaps` (the default) or `Text`. Hold modifiers while the box has focus to see the live preview.

```xml
<StackPanel Spacing="12">
    <dev:HotkeyBox Width="280"
                   HorizontalAlignment="Left"
                   DisplayMode="Keycaps" />

    <dev:HotkeyBox Width="280"
                   HorizontalAlignment="Left"
                   DisplayMode="Text" />
</StackPanel>
```

### Preset and disabled

Set `Key` and `Modifiers` to show a shortcut from the start. A disabled box shows its value and cannot be changed by the user.

```xml
<StackPanel Spacing="12">
    <dev:HotkeyBox x:Name="PresetBox"
                   Width="280"
                   HorizontalAlignment="Left" />

    <dev:HotkeyBox x:Name="DisabledBox"
                   Width="280"
                   HorizontalAlignment="Left"
                   IsEnabled="False" />
</StackPanel>
```

```csharp
using Windows.System;

PresetBox.Key = VirtualKey.K;
PresetBox.Modifiers = VirtualKeyModifiers.Control | VirtualKeyModifiers.Shift;

DisabledBox.Key = VirtualKey.S;
DisabledBox.Modifiers = VirtualKeyModifiers.Control;
```

### Single key

Set `RequireModifier` to `false` to accept a key without a modifier.

```xml
<dev:HotkeyBox Width="280"
               HorizontalAlignment="Left"
               PlaceholderText="Press any key"
               RequireModifier="False" />
```

### Validation

`HotkeyChanging` is raised before a new shortcut is applied. Set `Cancel` to `true` to reject it. `HotkeyChanged` is raised after the shortcut is applied.

```xml
<StackPanel Spacing="12">
    <dev:HotkeyBox x:Name="ValidationBox"
                   Width="280"
                   HorizontalAlignment="Left"
                   HotkeyChanged="ValidationBox_HotkeyChanged"
                   HotkeyChanging="ValidationBox_HotkeyChanging"
                   PlaceholderText="Try Ctrl + C" />

    <TextBlock x:Name="ValidationText"
               Text="Ctrl + C, Ctrl + V and Ctrl + X are reserved." />
</StackPanel>
```

```csharp
// HotkeyChanging is raised before a new shortcut is applied.
// Set Cancel to true to reject it.
private void ValidationBox_HotkeyChanging(HotkeyBox sender, HotkeyBoxChangingEventArgs e)
{
    var reserved = e.Modifiers == VirtualKeyModifiers.Control
        && e.Key is VirtualKey.C or VirtualKey.V or VirtualKey.X;

    if (reserved)
    {
        e.Cancel = true;
        ValidationText.Text = $"{e.Hotkey} is reserved, pick another shortcut.";
    }
}

private void ValidationBox_HotkeyChanged(HotkeyBox sender, HotkeyBoxChangedEventArgs e)
{
    ValidationText.Text = string.IsNullOrEmpty(e.Hotkey)
        ? "Ctrl + C, Ctrl + V and Ctrl + X are reserved."
        : $"Accepted: {e.Hotkey}";
}
```

![HotkeyBox](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/HotkeyBox.gif)

# Demo
you can run [demo](https://github.com/Ghost1372/DevWinUI) and see this feature.
