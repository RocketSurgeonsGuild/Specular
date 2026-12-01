# TypeScanAssemblyReportEntry Properties

- Package: [Specular](/Specular/pr-preview/pr-488/api/specular.md)
- Type: [TypeScanAssemblyReportEntry](/Specular/pr-preview/pr-488/api/specular/typescanassemblyreportentry.md)
- Kind: `Properties`
- Members: `2`

Contains the types selected from one assembly by a type scan expression.

<a id="assemblyname"></a>

## AssemblyName

- Name: `AssemblyName`
- Modifiers: `get; init`
- Returns: `string`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-488-merge.Sha.3d1351fb7ba806e9564f9dfa5b423f4896fdba5c/src/Specular/Diagnostics/ScanDiagnostics.cs)

```csharp
public string AssemblyName { get; init; }
```

<a id="entries"></a>

## Entries

- Name: `Entries`
- Modifiers: `get; init`
- Returns: `ImmutableList<TypeScanReportEntry>`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-488-merge.Sha.3d1351fb7ba806e9564f9dfa5b423f4896fdba5c/src/Specular/Diagnostics/ScanDiagnostics.cs)

```csharp
public ImmutableList<TypeScanReportEntry> Entries { get; init; }
```
