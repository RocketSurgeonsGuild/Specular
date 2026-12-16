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
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-532-merge.Sha.3bb7ccd0984d9d068d2d99d1324f762fb44e57c6/src/Specular/Abstractions/SpecularHashAttribute.cs#L13)

The generated hash to be used for cache busting

```csharp
public string GeneratedHash { get; }
```
