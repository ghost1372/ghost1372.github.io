---
title: SpoilerTextBlock
---

`SpoilerTextBlock` is a text block that hides parts of its text behind particles, like spoilers in chat apps. Wrap the secret part of `Text` in `||` markers. Everything outside the markers is shown normally.

To hide a whole block of arbitrary content, see [SpoilerBlock](../spoilerBlock/index.md).

# Attributes

| Name | Type | Default | Description |
|-|-|-|-|
|Text|string|Empty|The text. Use `\|\|secret\|\|` to hide a part, and `[label](url)` for a link.|
|TextWrapping|TextWrapping|Wrap||
|IsTextSelectionEnabled|bool|false|Allow selecting revealed text.|
|RevealTogether|bool|false|Revealing one spoiler reveals all spoilers in the text.|
|IsHoverEnabled|bool|true|Highlight a spoiler on hover.|
|ResetOnDataContextChanged|bool|true|Hide spoilers again when the `DataContext` changes.|
|HiddenAutomationName|string|spoiler|Accessible name of a hidden spoiler.|
|IsAnimated|bool|true|Animate the particles.|
|PatchPadding|Thickness|0|Extra padding around each hidden patch.|
|ParticleDensity|double|1|Particle amount multiplier.|
|ParticleMinSize|double|1|Smallest particle size.|
|ParticleMaxSize|double|2.4|Largest particle size.|
|AccentParticleRatio|double|0.12|Share of particles drawn with the accent brush.|
|ParticleBrush|Brush|null|Particle color. Theme color when unset.|
|ParticleAccentBrush|Brush|null|Accent particle color. Theme color when unset.|

# Methods and commands

| Name | Description |
|-|-|
|Reveal()|Reveals every spoiler in the text.|
|Hide()|Hides every spoiler in the text.|
|RevealCommand|`ICommand` for `Reveal()`, bindable from buttons.|
|HideCommand|`ICommand` for `Hide()`.|

# Events

| Name | Event args | Description |
|-|-|-|
|Revealing|SpoilerBlockRevealingEventArgs (`Source`, `Cancel`, `GetDeferral()`)|A reveal was requested. Set `Cancel` to block it.|
|LinkClicked|SpoilerBlockLinkClickedEventArgs (`Uri`, `Handled`)|A link inside a revealed spoiler was clicked. Set `Handled` to stop the default browser launch.|

# Example

```xml
<!-- Wrap the secret part in || || -->
<dev:SpoilerTextBlock x:Name="InlineSpoiler"
                      Text="The killer was ||the gardener|| all along, and the missing letter was ||burned before anyone arrived||." />

<Button Command="{x:Bind InlineSpoiler.RevealCommand}" Content="Reveal" />
<Button Command="{x:Bind InlineSpoiler.HideCommand}" Content="Hide" />
```

```cs
// Reveal or hide every spoiler in the text
InlineSpoiler.Reveal();
InlineSpoiler.Hide();

// Change the text from code
InlineSpoiler.Text = "The answer is ||42||.";
```

## Reveal together

```xml
<!-- Revealing one spoiler reveals all of them -->
<dev:SpoilerTextBlock RevealTogether="True"
                      Text="Reveal one and the rest follow: ||Jupiter||, ||Au|| and ||the Sun||." />
```

## Links

```xml
<!-- Use [label](url) inside a spoiler to add a link -->
<dev:SpoilerTextBlock x:Name="LinkSpoiler"
                      IsTextSelectionEnabled="True"
                      Text="Read the ||[full recap](https://learn.microsoft.com)|| before the finale." />
```

```cs
// Open links yourself instead of launching the default browser
LinkSpoiler.LinkClicked += (s, e) =>
{
    // e.Uri is the clicked link
    e.Handled = true;
};
```

![SpoilerTextBlock](https://raw.githubusercontent.com/ghost1372/DevWinUI-Resources/refs/heads/main/DevWinUI-Docs/Win2d/SpoilerTextBlock.gif)

# Demo
you can run [demo](https://github.com/Ghost1372/DevWinUI) and see this feature.
