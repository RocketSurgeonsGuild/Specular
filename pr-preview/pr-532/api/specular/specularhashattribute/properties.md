# SpecularHashAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-532/api/specular.md)
- Type: [SpecularHashAttribute](/Specular/pr-preview/pr-532/api/specular/specularhashattribute.md)
- Kind: `Properties`
- Members: `1`

Attribute used to define the compiled type provider for a given assembly

<a id="generatedhash"></a>

## GeneratedHash

- Name: `GeneratedHash`
- Modifiers: `get`
- Returns: `string`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-532-merge.Sha.e6e512fa47543aea6886b90e1ca5f199e54e2ecc/src/Specular/Abstractions/SpecularHashAttribute.cs#L13)

The generated hash to be used for cache busting

```csharp
public string GeneratedHash { get; }
```
