# TypeScanReportEntry Constructors

- Package: [Specular](/Specular/pr-preview/pr-498/api/specular.md)
- Type: [TypeScanReportEntry](/Specular/pr-preview/pr-498/api/specular/typescanreportentry.md)
- Kind: `Constructors`
- Members: `1`

Identifies a type selected by a type scan expression.

<a id="constructor"></a>
<a id="constructor-string"></a>

## TypeScanReportEntry(string)

- Name: `Constructor(string)`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-498-merge.Sha.57b71513d74c20c82d4e3fa9e9189ecc4aa7c46c/src/Specular/Diagnostics/ScanDiagnostics.cs#L28)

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
