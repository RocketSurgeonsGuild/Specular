# SpecularHashAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-494/api/specular.md)
- Type: [SpecularHashAttribute](/Specular/pr-preview/pr-494/api/specular/specularhashattribute.md)
- Kind: `Properties`
- Members: `1`

Attribute used to define the compiled type provider for a given assembly

<a id="generatedhash"></a>

## GeneratedHash

- Name: `GeneratedHash`
- Modifiers: `get`
- Returns: `string`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-494-merge.Sha.9db56e66c1e6c24f86e3769c6ce57a3d6bdcd7c1/src/Specular/Abstractions/SpecularHashAttribute.cs#L13)

The generated hash to be used for cache busting

```csharp
public string GeneratedHash { get; }
```
