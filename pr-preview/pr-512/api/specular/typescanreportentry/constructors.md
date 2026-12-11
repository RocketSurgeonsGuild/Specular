# TypeScanReportEntry Constructors

- Package: [Specular](/Specular/pr-preview/pr-512/api/specular.md)
- Type: [TypeScanReportEntry](/Specular/pr-preview/pr-512/api/specular/typescanreportentry.md)
- Kind: `Constructors`
- Members: `1`

Identifies a type selected by a type scan expression.

<a id="constructor"></a>
<a id="constructor-string"></a>

## TypeScanReportEntry(string)

- Name: `Constructor(string)`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-512-merge.Sha.b3e7603e9fd8b4cf9da6f781d59cd1744547cfe9/src/Specular/Diagnostics/ScanDiagnostics.cs#L28)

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
