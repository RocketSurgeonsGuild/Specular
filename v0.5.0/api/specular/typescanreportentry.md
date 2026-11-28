# TypeScanReportEntry

- Kind: `record`
- Package: [Specular](/Specular/v0.5.0/api/specular.md)
- Version: `0.5.0`
- Namespace: `Specular.Diagnostics`
- Target framework: `net10.0`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.main.Sha.8e9c8a13eb9ee9e6d631c0b0dbef5e14bdf4089d/src/Specular/Diagnostics/ScanDiagnostics.cs)
- Implements: `IEquatable<TypeScanReportEntry>`

Identifies a type selected by a type scan expression.

## Definition

```csharp
namespace Specular.Diagnostics;

public sealed record TypeScanReportEntry
    : System.IEquatable<Specular.Diagnostics.TypeScanReportEntry>
{
    // ...
}
```

## Constructors

- [TypeScanReportEntry(string)](/Specular/v0.5.0/api/specular/typescanreportentry/constructors.md#constructor-string) -- Identifies a type selected by a type scan expression.

## Properties

- [TypeName](/Specular/v0.5.0/api/specular/typescanreportentry/properties.md#typename) : `string` `get; init`

## Methods

- [<Clone>$](/Specular/v0.5.0/api/specular/typescanreportentry/methods.md#clone) : [TypeScanReportEntry](/Specular/v0.5.0/api/specular/typescanreportentry.md)
- [Deconstruct(string)](/Specular/v0.5.0/api/specular/typescanreportentry/methods.md#deconstruct-string)
- [Equals(object?)](/Specular/v0.5.0/api/specular/typescanreportentry/methods.md#equals-object) : `bool` -- Determines whether the specified object is equal to the current object.
- [Equals(TypeScanReportEntry?)](/Specular/v0.5.0/api/specular/typescanreportentry/methods.md#equals-typescanreportentry) : `bool` -- Indicates whether the current object is equal to another object of the same type.
- [GetHashCode](/Specular/v0.5.0/api/specular/typescanreportentry/methods.md#gethashcode) : `int` -- Serves as the default hash function.
- [op_Equality(TypeScanReportEntry?, TypeScanReportEntry?)](/Specular/v0.5.0/api/specular/typescanreportentry/methods.md#op-equality-typescanreportentry-typescanreportentry) : `bool` `static`
- [op_Inequality(TypeScanReportEntry?, TypeScanReportEntry?)](/Specular/v0.5.0/api/specular/typescanreportentry/methods.md#op-inequality-typescanreportentry-typescanreportentry) : `bool` `static`
- [ToString](/Specular/v0.5.0/api/specular/typescanreportentry/methods.md#tostring) : `string` -- Returns a string that represents the current object.
