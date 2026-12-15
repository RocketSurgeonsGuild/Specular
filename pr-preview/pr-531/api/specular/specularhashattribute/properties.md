# SpecularHashAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-531/api/specular.md)
- Type: [SpecularHashAttribute](/Specular/pr-preview/pr-531/api/specular/specularhashattribute.md)
- Kind: `Properties`
- Members: `1`

Attribute used to define the compiled type provider for a given assembly

<a id="generatedhash"></a>

## GeneratedHash

- Name: `GeneratedHash`
- Modifiers: `get`
- Returns: `string`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-531-merge.Sha.5221636135e9b0270db4cbf936c75e65f0b6c6cd/src/Specular/Abstractions/SpecularHashAttribute.cs#L13)

The generated hash to be used for cache busting

```csharp
public string GeneratedHash { get; }
```
