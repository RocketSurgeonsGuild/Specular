# SpecularHashAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-487/api/specular.md)
- Type: [SpecularHashAttribute](/Specular/pr-preview/pr-487/api/specular/specularhashattribute.md)
- Kind: `Properties`
- Members: `1`

Attribute used to define the compiled type provider for a given assembly

<a id="generatedhash"></a>

## GeneratedHash

- Name: `GeneratedHash`
- Modifiers: `get`
- Returns: `string`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-487-merge.Sha.c058a291708e4dfcd79f96427c8bfe1fc2887d8d/src/Specular/Abstractions/SpecularHashAttribute.cs#L13)

The generated hash to be used for cache busting

```csharp
public string GeneratedHash { get; }
```
