# TypeScanReportEntry Constructors

- Package: [Specular](/Specular/pr-preview/pr-543/api/specular.md)
- Type: [TypeScanReportEntry](/Specular/pr-preview/pr-543/api/specular/typescanreportentry.md)
- Kind: `Constructors`
- Members: `1`

Identifies a type selected by a type scan expression.

<a id="constructor"></a>
<a id="constructor-string"></a>

## TypeScanReportEntry(string)

- Name: `Constructor(string)`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-543-merge.Sha.5723dac8167b8d54dc5f2c5c0e095b4ddf61873a/src/Specular/Diagnostics/ScanDiagnostics.cs#L28)

Identifies a type selected by a type scan expression.

```csharp
public record TypeScanReportEntry
{
    public TypeScanReportEntry(
        string TypeName)
    {
        // ...
    }
}
```

## Parameters

- `TypeName` (`string`)
