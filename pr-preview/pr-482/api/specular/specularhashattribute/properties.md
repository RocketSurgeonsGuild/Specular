# SpecularHashAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-482/api/specular.md)
- Type: [SpecularHashAttribute](/Specular/pr-preview/pr-482/api/specular/specularhashattribute.md)
- Kind: `Properties`
- Members: `1`

Attribute used to define the compiled type provider for a given assembly

<a id="generatedhash"></a>

## GeneratedHash

- Name: `GeneratedHash`
- Modifiers: `get`
- Returns: `string`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-482-merge.Sha.748fa265413e8546464cfb9c1b3647af93f1f559/src/Specular/Abstractions/SpecularHashAttribute.cs#L13)

The generated hash to be used for cache busting

```csharp
public string GeneratedHash { get; }
```
