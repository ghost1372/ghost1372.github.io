---
title: StringsPropertyGenerator
---

This generator reads the `Resources\en-US\resources.resw` file and extracts each key.

# How To Use it?

Just add an `AdditionalFiles` entry to your .csproj.

```xml
<ItemGroup>
  <AdditionalFiles Include="Strings\en-US\Resources.resw" Link="%(RecursiveDir)%(Filename)%(Extension)" Visible="false"/>
</ItemGroup>
```

# Namespace

You can define your own namespace by adding a property to a `PropertyGroup`.

```xml
<PropertyGroup>
    <StringsNamespace>myStringsNamespace</StringsNamespace>
</PropertyGroup>
```

# Result

```cs
public sealed partial class Strings
{

    /// <summary>
    /// </summary>
    /// <remarks>
    /// e.g.: <b>Al-Anwar is an open-source software for reading and reciting the Holy Quran.</b>
    /// </remarks>
    public const string AboutUsSettingPage_About_Description = "AboutUsSettingPage_About/Description";

    /// <summary>
    /// </summary>
    /// <remarks>
    /// e.g.: <b>AlAnvar</b>
    /// </remarks>
    public const string AboutUsSettingPage_About_Header = "AboutUsSettingPage_About/Header";

    /// <summary>
    /// </summary>
    /// <remarks>
    /// e.g.: <b>Related Links</b>
    /// </remarks>
    public const string AboutUsSettingPage_RelatedLink_Text = "AboutUsSettingPage_RelatedLink/Text";

    /// <summary>
    /// </summary>
    /// <remarks>
    /// e.g.: <b>Release notes</b>
    /// </remarks>
    public const string AboutUsSettingPage_ReleaseNote_Content = "AboutUsSettingPage_ReleaseNote/Content";
}
```

## Multiple resource files

`StringsPropertyGenerator` supports any number of default-language (`en-US`) `.resw` files, with any file name. All keys are merged into one `Strings` class:

```xml
<ItemGroup>
  <AdditionalFiles Include="MyControl\Strings\en-US\Resources.resw" Link="%(RecursiveDir)%(Filename)%(Extension)" Visible="false"/>
  <AdditionalFiles Include="MyControl2\Strings\en-US\Resources.resw" Link="%(RecursiveDir)%(Filename)%(Extension)" Visible="false"/>
  <AdditionalFiles Include="MyControl3\Strings\en-US\Error.resw" Link="%(RecursiveDir)%(Filename)%(Extension)" Visible="false"/>
  <AdditionalFiles Include="MyControl3\Strings\en-US\Resources.resw" Link="%(RecursiveDir)%(Filename)%(Extension)" Visible="false"/>
</ItemGroup>
```

| Id | Severity | Meaning |
|----|----------|---------|
| `DEVGEN1003` | Error | The same key is defined more than once in the same class. The duplicate is skipped. |
| `DEVGEN1004` | Warning | The same file (same path, only the language folder differs, e.g. `en-US` and `fa-IR`) is listed in `AdditionalFiles`. Only `en-US` is used, translations do not need to be listed. |

| `DEVGEN1005` | Warning | `StringsClassName` is not a valid C# identifier. `Strings` is used instead. |

### Multiple classes

By default every file generates into `Strings`. Add `StringsClassName` metadata to generate a file into its own class. Files that share a class name are merged into it, and duplicate keys are only checked per class:

```xml
<ItemGroup>
  <AdditionalFiles Include="MyControl\Strings\en-US\Resources.resw" StringsClassName="MyControlStrings" Link="%(RecursiveDir)%(Filename)%(Extension)" Visible="false"/>
  <AdditionalFiles Include="MyControl2\Strings\en-US\Resources.resw" StringsClassName="MyControl2Strings" Link="%(RecursiveDir)%(Filename)%(Extension)" Visible="false"/>
  <AdditionalFiles Include="MyControl3\Strings\en-US\Error.resw" StringsClassName="ErrorStrings" Link="%(RecursiveDir)%(Filename)%(Extension)" Visible="false"/>
  <AdditionalFiles Include="MyControl3\Strings\en-US\Resources.resw" Link="%(RecursiveDir)%(Filename)%(Extension)" Visible="false"/> <!-- Strings -->
</ItemGroup>
```

Severities can be changed in `.editorconfig`, e.g. `dotnet_diagnostic.DEVGEN1004.severity = error`.
