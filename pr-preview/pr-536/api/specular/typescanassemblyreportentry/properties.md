# TypeScanAssemblyReportEntry Properties

- Package: [Specular](/Specular/pr-preview/pr-536/api/specular.md)
- Type: [TypeScanAssemblyReportEntry](/Specular/pr-preview/pr-536/api/specular/typescanassemblyreportentry.md)
- Kind: `Properties`
- Members: `2`

Contains the types selected from one assembly by a type scan expression.

<a id="assemblyname"></a>

## AssemblyName

- Name: `AssemblyName`
- Modifiers: `get; init`
- Returns: `string`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-536-merge.Sha.88e7d3be35f30fdac8e793c1dc1cb11d4f901aeb/src/Specular/Diagnostics/ScanDiagnostics.cs)

```csharp
public string AssemblyName { get; init; }
```

<a id="entries"></a>

## Entries

- Name: `Entries`
- Modifiers: `get; init`
- Returns: `ImmutableList<TypeScanReportEntry>`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-536-merge.Sha.88e7d3be35f30fdac8e793c1dc1cb11d4f901aeb/src/Specular/Diagnostics/ScanDiagnostics.cs)

```csharp
public ImmutableList<TypeScanReportEntry> Entries { get; init; }
```
