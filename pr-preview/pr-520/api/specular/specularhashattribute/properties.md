# SpecularHashAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-520/api/specular.md)
- Type: [SpecularHashAttribute](/Specular/pr-preview/pr-520/api/specular/specularhashattribute.md)
- Kind: `Properties`
- Members: `1`

Attribute used to define the compiled type provider for a given assembly

<a id="generatedhash"></a>

## GeneratedHash

- Name: `GeneratedHash`
- Modifiers: `get`
- Returns: `string`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-520-merge.Sha.7e87376a5a8bd51127064bcebb4828be5e7ccdeb/src/Specular/Abstractions/SpecularHashAttribute.cs#L13)

The generated hash to be used for cache busting

```csharp
public string GeneratedHash { get; }
```
