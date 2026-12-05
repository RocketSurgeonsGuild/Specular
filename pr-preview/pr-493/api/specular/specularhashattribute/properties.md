# SpecularHashAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-493/api/specular.md)
- Type: [SpecularHashAttribute](/Specular/pr-preview/pr-493/api/specular/specularhashattribute.md)
- Kind: `Properties`
- Members: `1`

Attribute used to define the compiled type provider for a given assembly

<a id="generatedhash"></a>

## GeneratedHash

- Name: `GeneratedHash`
- Modifiers: `get`
- Returns: `string`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-493-merge.Sha.801cf2491287a26cf0307aa9f1c3c102f05e42da/src/Specular/Abstractions/SpecularHashAttribute.cs#L13)

The generated hash to be used for cache busting

```csharp
public string GeneratedHash { get; }
```
