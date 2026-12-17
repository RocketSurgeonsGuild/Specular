# SpecularHashAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-541/api/specular.md)
- Type: [SpecularHashAttribute](/Specular/pr-preview/pr-541/api/specular/specularhashattribute.md)
- Kind: `Properties`
- Members: `1`

Attribute used to define the compiled type provider for a given assembly

<a id="generatedhash"></a>

## GeneratedHash

- Name: `GeneratedHash`
- Modifiers: `get`
- Returns: `string`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-541-merge.Sha.8b4c029e19c5fd0ef7a3bdf6b3ae529b8d870237/src/Specular/Abstractions/SpecularHashAttribute.cs#L13)

The generated hash to be used for cache busting

```csharp
public string GeneratedHash { get; }
```
