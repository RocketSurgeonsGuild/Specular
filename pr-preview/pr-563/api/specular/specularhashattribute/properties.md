# SpecularHashAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-563/api/specular.md)
- Type: [SpecularHashAttribute](/Specular/pr-preview/pr-563/api/specular/specularhashattribute.md)
- Kind: `Properties`
- Members: `1`

Attribute used to define the compiled type provider for a given assembly

<a id="generatedhash"></a>

## GeneratedHash

- Name: `GeneratedHash`
- Modifiers: `get`
- Returns: `string`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-563-merge.Sha.6abb023e95cb16d410c36bc02c05a331b4ddf704/src/Specular/Abstractions/SpecularHashAttribute.cs#L13)

The generated hash to be used for cache busting

```csharp
public string GeneratedHash { get; }
```
