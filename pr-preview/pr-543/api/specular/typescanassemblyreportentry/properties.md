# TypeScanAssemblyReportEntry Properties

- Package: [Specular](/Specular/pr-preview/pr-543/api/specular.md)
- Type: [TypeScanAssemblyReportEntry](/Specular/pr-preview/pr-543/api/specular/typescanassemblyreportentry.md)
- Kind: `Properties`
- Members: `2`

Contains the types selected from one assembly by a type scan expression.

<a id="assemblyname"></a>

## AssemblyName

- Name: `AssemblyName`
- Modifiers: `get; init`
- Returns: `string`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-543-merge.Sha.5723dac8167b8d54dc5f2c5c0e095b4ddf61873a/src/Specular/Diagnostics/ScanDiagnostics.cs)

```csharp
public string AssemblyName { get; init; }
```

<a id="entries"></a>

## Entries

- Name: `Entries`
- Modifiers: `get; init`
- Returns: `ImmutableList<TypeScanReportEntry>`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-543-merge.Sha.5723dac8167b8d54dc5f2c5c0e095b4ddf61873a/src/Specular/Diagnostics/ScanDiagnostics.cs)

```csharp
public ImmutableList<TypeScanReportEntry> Entries { get; init; }
```
