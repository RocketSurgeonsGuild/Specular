# TypeScanReportEntry Constructors

- Package: [Specular](/Specular/pr-preview/pr-504/api/specular.md)
- Type: [TypeScanReportEntry](/Specular/pr-preview/pr-504/api/specular/typescanreportentry.md)
- Kind: `Constructors`
- Members: `1`

Identifies a type selected by a type scan expression.

<a id="constructor"></a>
<a id="constructor-string"></a>

## TypeScanReportEntry(string)

- Name: `Constructor(string)`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-504-merge.Sha.32ee6f8bb71db5a8d6d106f9c765a22a03055d3d/src/Specular/Diagnostics/ScanDiagnostics.cs#L28)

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
