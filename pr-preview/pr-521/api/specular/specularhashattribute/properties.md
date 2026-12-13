# SpecularHashAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-521/api/specular.md)
- Type: [SpecularHashAttribute](/Specular/pr-preview/pr-521/api/specular/specularhashattribute.md)
- Kind: `Properties`
- Members: `1`

Attribute used to define the compiled type provider for a given assembly

<a id="generatedhash"></a>

## GeneratedHash

- Name: `GeneratedHash`
- Modifiers: `get`
- Returns: `string`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-521-merge.Sha.e274db67a40dbe4e805b192f672f92d709d39d1d/src/Specular/Abstractions/SpecularHashAttribute.cs#L13)

The generated hash to be used for cache busting

```csharp
public string GeneratedHash { get; }
```
