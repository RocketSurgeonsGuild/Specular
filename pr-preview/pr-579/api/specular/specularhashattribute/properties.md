# SpecularHashAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-579/api/specular.md)
- Type: [SpecularHashAttribute](/Specular/pr-preview/pr-579/api/specular/specularhashattribute.md)
- Kind: `Properties`
- Members: `1`

Attribute used to define the compiled type provider for a given assembly

<a id="generatedhash"></a>

## GeneratedHash

- Name: `GeneratedHash`
- Modifiers: `get`
- Returns: `string`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-579-merge.Sha.a6698a95100082d5761c3b32ae647f44f18ccb76/src/Specular/Abstractions/SpecularHashAttribute.cs#L13)

The generated hash to be used for cache busting

```csharp
public string GeneratedHash { get; }
```
