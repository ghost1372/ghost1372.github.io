---
title: WeekStrip
---

`WeekStrip` shows one week as a row of seven day buttons, with a month header, previous and next week buttons and an optional Today button. It supports other calendar systems (for example Persian or Hijri), and the language and digits of the dates can be chosen.

## Property

The following are dependency properties and can be set in XAML or through bindings.

| Property | Default | Description |
| --- | --- | --- |
| `SelectedDate` | `null` | The selected day, as `DateTimeOffset?`. Setting a date also shows its week. |
| `FirstDayOfWeek` | current culture | The day in the first column, as `Windows.Globalization.DayOfWeek`. |
| `IsTodayButtonVisible` | `true` | Shows the Today button. |
| `CalendarIdentifier` | `""` | A `Windows.Globalization.CalendarIdentifiers` value, for example `PersianCalendar`. Empty, or a value that is rejected, uses the calendar of the current culture. |
| `LanguageMode` | `Auto` | The language of day and month names. See [WeekStripLanguageMode](#weekstriplanguagemode). |
| `CustomLanguage` | `en-US` | The language tag used when `LanguageMode` is `Custom`. An invalid tag falls back to the current culture. |
| `NumeralMode` | `Auto` | The digits used in dates. See [WeekStripNumeralMode](#weekstripnumeralmode). |
| `TodayText` | `Today` | Text of the Today button. |
| `PreviousWeekText` | `Previous week` | Tooltip and automation name of the previous button. |
| `NextWeekText` | `Next week` | Tooltip and automation name of the next button. |

## Methods

|Name|Remark|
|-|-|
|GoToToday()|Selects today and shows its week.|
|PreviousWeek()|Shows the previous week. The selection does not change.|
|NextWeek()|Shows the next week. The selection does not change.|
|FormatLongDate(DateTimeOffset)|Returns the long date text, using the calendar, language and digits of the control.|

## Events

| Event | Event data | When it is raised |
| --- | --- | --- |
| `SelectedDateChanged` | `WeekStripSelectedDateChangedEventArgs` | `SelectedDate` changed. `OldDate` and `NewDate` are `null` when there is no selection. |

## Enums

### WeekStripLanguageMode

|Name|Remark|
|-|-|
|Auto|The current culture when the calendar is the culture's own calendar, otherwise English.|
|Culture|Always the current culture.|
|English|Always `en-US`.|
|Custom|The language in `CustomLanguage`.|

### WeekStripNumeralMode

|Name|Remark|
|-|-|
|Auto|Persian digits for the Persian calendar, Arabic-Indic digits for Hijri and Um al-Qura, otherwise Latin digits.|
|Latin|0123456789|
|Arabic|Arabic-Indic digits.|
|Persian|Persian digits.|

## Behavior

- Clicking a day selects it. Clicking the selected day again keeps it selected.
- When a week spans two months or two years, the header shows both.
- The control sets its own `Language` property to match the digits.

## Customization

The control styles are `DefaultWeekStripStyle` and `DefaultWeekStripItemStyle`. These theme resources can be overridden:

- `WeekStripItemBackground` (also `PointerOver`, `Pressed`, `Checked`, `CheckedPointerOver`, `CheckedPressed`, `CheckedDisabled`)
- `WeekStripItemForeground` (also `PointerOver`, `Disabled`, `Checked`, `CheckedDisabled`)
- `WeekStripItemBorderBrush`, `WeekStripItemTodayBorderBrush`

## Example

```xml
<dev:WeekStrip x:Name="Strip"
               MaxWidth="560"
               SelectedDateChanged="Strip_SelectedDateChanged" />
```

```csharp
Strip.SelectedDate = DateTimeOffset.Now;

private void Strip_SelectedDateChanged(WeekStrip sender, WeekStripSelectedDateChangedEventArgs args)
{
    SelectedText.Text = args.NewDate.HasValue
        ? sender.FormatLongDate(args.NewDate.Value)
        : "None";
}
```

### Persian calendar

```xml
<dev:WeekStrip CalendarIdentifier="PersianCalendar"
               FirstDayOfWeek="Saturday"
               LanguageMode="Custom"
               CustomLanguage="fa-IR"
               FlowDirection="RightToLeft" />
```

![WeekStrip](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/WeekStrip.gif)

# Demo
you can run [demo](https://github.com/Ghost1372/DevWinUI) and see this feature.
