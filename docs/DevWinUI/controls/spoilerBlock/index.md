---
title: SpoilerBlock
---

`SpoilerBlock` hides any content behind an animated particle cover until the user reveals it. Use it for spoilers, quiz answers, content warnings and sensitive values such as recovery codes. It is a `ContentControl`, so the content can be anything.

To hide only part of a sentence, see [SpoilerTextBlock](../spoilerTextBlock/index.md).

# Attributes

## Behavior

| Name | Type | Default | Description |
|-|-|-|-|
|IsRevealed|bool|false|Whether the content is visible.|
|RevealMode|SpoilerBlockRevealMode|Click|How the user reveals the content.|
|CanUserHide|bool|true|Allow the user to hide the content again.|
|AutoHideDelay|TimeSpan|Zero|Hide again after this delay. `TimeSpan.Zero` disables it.|
|HideWhenWindowDeactivated|bool|false|Hide when the window loses activation.|
|ResetOnDataContextChanged|bool|true|Hide again when the `DataContext` changes (useful in recycled lists).|
|GroupName|string|Empty|Blocks with the same name are linked.|
|GroupMode|SpoilerBlockGroupMode|Shared|How linked blocks behave.|

## Appearance

| Name | Type | Default | Description |
|-|-|-|-|
|CoverStyle|SpoilerBlockCoverStyle|Particles|Look of the cover.|
|HintText|string|Reveal spoiler|Text on the cover. Set it to an empty string to show only particles.|
|HiddenAutomationName|string|Spoiler|Accessible name while the content is hidden.|
|IsAnimated|bool|true|Animate the particles.|
|ParticleDensity|double|1|Particle amount multiplier.|
|ParticleMinSize|double|1|Smallest particle size.|
|ParticleMaxSize|double|2.4|Largest particle size.|
|AccentParticleRatio|double|0.12|Share of particles drawn with the accent brush.|
|ParticleBrush|Brush|null|Particle color. Theme color when unset.|
|ParticleAccentBrush|Brush|null|Accent particle color. Theme color when unset.|

## Enums

| Enum | Values | Notes |
|-|-|-|
|SpoilerBlockRevealMode|Click, PressAndHold, Hover|`PressAndHold` shows the content only while the pointer or Enter/Space is held. Touch input falls back to press and hold in `Hover` mode.|
|SpoilerBlockCoverStyle|Particles, Solid, Acrylic||
|SpoilerBlockGroupMode|Shared, Exclusive|`Shared`: revealing one reveals all blocks of the group. `Exclusive`: only one block of the group is revealed at a time.|
|SpoilerBlockRevealSource|Pointer, Keyboard, Automation, Programmatic|Reported by `Revealing`.|

# Methods and commands

| Name | Description |
|-|-|
|Reveal()|Reveals the content (raises `Revealing`, so it can still be cancelled).|
|Hide()|Hides the content.|
|RevealCommand|`ICommand` for `Reveal()`, bindable from buttons.|
|HideCommand|`ICommand` for `Hide()`.|

# Events

| Name | Event args | Description |
|-|-|-|
|IsRevealedChanged|bool|The revealed state changed.|
|Revealing|SpoilerBlockRevealingEventArgs (`Source`, `Cancel`, `GetDeferral()`)|A reveal was requested. Set `Cancel` to block it. Take a deferral to wait for async work, such as a dialog.|

# Example

```xml
<dev:SpoilerBlock x:Name="Main"
                  Padding="18,16"
                  IsRevealedChanged="Main_IsRevealedChanged">
    <TextBlock Text="The butler did it." />
</dev:SpoilerBlock>

<!-- Reveal and hide from buttons -->
<Button Command="{x:Bind Main.RevealCommand}" Content="Reveal" />
<Button Command="{x:Bind Main.HideCommand}" Content="Hide" />

<!-- Appearance and behavior -->
<dev:SpoilerBlock CanUserHide="True"
                  CoverStyle="Particles"
                  HintText="Reveal spoiler"
                  RevealMode="Click">
    <TextBlock Text="The butler did it." />
</dev:SpoilerBlock>
```

```cs
private void Main_IsRevealedChanged(object? sender, bool e)
{
    StatusText.Text = e ? "Revealed" : "Hidden";
}

// Reveal or hide from code
Main.Reveal();
Main.Hide();

// Or set the state directly
Main.IsRevealed = true;
```

## Any content

```xml
<dev:SpoilerBlock HintText="Tap to see the ending" ParticleDensity="1.5">
    <Border Padding="16"
            Background="{ThemeResource CardBackgroundFillColorDefaultBrush}"
            BorderBrush="{ThemeResource CardStrokeColorDefaultBrush}"
            BorderThickness="1"
            CornerRadius="{ThemeResource OverlayCornerRadius}">
        <StackPanel Spacing="6">
            <TextBlock Style="{ThemeResource SubtitleTextBlockStyle}" Text="Season finale" />
            <TextBlock Text="The two rival crews join forces." TextWrapping="Wrap" />
            <Button Content="Rate this episode" />
        </StackPanel>
    </Border>
</dev:SpoilerBlock>
```

## Reveal modes and cover styles

```xml
<!-- Content is visible only while the pointer or Enter/Space is held -->
<dev:SpoilerBlock Padding="18,16"
                  CoverStyle="Acrylic"
                  HiddenAutomationName="Wi-Fi password"
                  HintText="Hold to peek"
                  RevealMode="PressAndHold">
    <TextBlock FontFamily="Consolas" Text="correct-horse-battery-staple" />
</dev:SpoilerBlock>

<!-- Touch input falls back to press and hold -->
<dev:SpoilerBlock Padding="18,16"
                  CoverStyle="Solid"
                  HintText="Hover to reveal"
                  RevealMode="Hover">
    <TextBlock Text="Tomorrow's surprise." />
</dev:SpoilerBlock>
```

## Sensitive content

A one-way reveal that hides again after 10 seconds or when the window is deactivated.

```xml
<dev:SpoilerBlock Padding="18,16"
                  AutoHideDelay="0:0:10"
                  CanUserHide="False"
                  HiddenAutomationName="Recovery code"
                  HideWhenWindowDeactivated="True"
                  HintText="Reveal code">
    <TextBlock FontFamily="Consolas" IsTextSelectionEnabled="True" Text="7KQ2-M9XD-44PL-ZT8V" />
</dev:SpoilerBlock>
```

## Content warning

Use `Revealing` with a deferral to ask for confirmation first.

```xml
<dev:SpoilerBlock Padding="18,16"
                  HintText="Contains intense scenes"
                  Revealing="WarningSpoiler_Revealing">
    <TextBlock Text="The storm sequence in chapter nine is long and frightening." TextWrapping="Wrap" />
</dev:SpoilerBlock>
```

```cs
private async void WarningSpoiler_Revealing(object? sender, SpoilerBlockRevealingEventArgs e)
{
    // Take a deferral so the reveal waits for the dialog
    var deferral = e.GetDeferral();

    try
    {
        var dialog = new ContentDialog
        {
            XamlRoot = XamlRoot,
            Title = "Content warning",
            Content = "This spoiler describes intense scenes. Show it anyway?",
            PrimaryButtonText = "Show",
            CloseButtonText = "Cancel",
            DefaultButton = ContentDialogButton.Close
        };

        // e.Source tells you how the reveal started: Pointer, Keyboard, Automation or Programmatic
        e.Cancel = await dialog.ShowAsync() != ContentDialogResult.Primary;
    }
    finally
    {
        deferral.Complete();
    }
}
```

## Groups

```xml
<!-- Shared: revealing one block reveals every block with the same GroupName -->
<dev:SpoilerBlock Padding="12,8"
                  GroupName="Episode4"
                  HintText="Reveal all spoilers for episode 4">
    <TextBlock Text="The mentor was the villain all along." />
</dev:SpoilerBlock>
<dev:SpoilerBlock Padding="12,8"
                  GroupName="Episode4"
                  HintText="Reveal all spoilers for episode 4">
    <TextBlock Text="The final shot is a flashback to the opening scene." />
</dev:SpoilerBlock>

<!-- Exclusive: only one block of the group is revealed at a time -->
<dev:SpoilerBlock MinHeight="40" Padding="12,8"
                  GroupMode="Exclusive" GroupName="Quiz" HintText="Answer">
    <TextBlock Text="Jupiter" />
</dev:SpoilerBlock>
<dev:SpoilerBlock MinHeight="40" Padding="12,8"
                  GroupMode="Exclusive" GroupName="Quiz" HintText="Answer">
    <TextBlock Text="Au" />
</dev:SpoilerBlock>
```

```cs
// Hide every block of a group from code
foreach (var spoiler in new[] { Episode1, Episode2 })
{
    spoiler.Hide();
}

// Set the group from code
spoiler.GroupName = "Quiz";
spoiler.GroupMode = SpoilerBlockGroupMode.Exclusive;
```

## Custom particles

```xml
<dev:SpoilerBlock Padding="18,16"
                  AccentParticleRatio="0.2"
                  HintText="Branded particles"
                  ParticleAccentBrush="#FFFFB300"
                  ParticleBrush="#FFE91E63"
                  ParticleDensity="1.4"
                  ParticleMaxSize="4"
                  ParticleMinSize="2">
    <TextBlock Text="Particle colors and sizes can be set without retemplating." TextWrapping="Wrap" />
</dev:SpoilerBlock>

<!-- An empty HintText shows only the particles -->
<dev:SpoilerBlock Padding="18,16" HintText="">
    <TextBlock Text="Only particles are visible." />
</dev:SpoilerBlock>
```

![SpoilerBlock](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/Win2d/SpoilerBlock.gif)

# Demo
you can run [demo](https://github.com/Ghost1372/DevWinUI) and see this feature.
