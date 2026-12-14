# SpecularHashAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-524/api/specular.md)
- Type: [SpecularHashAttribute](/Specular/pr-preview/pr-524/api/specular/specularhashattribute.md)
- Kind: `Properties`
- Members: `1`

Attribute used to define the compiled type provider for a given assembly

<a id="generatedhash"></a>

## GeneratedHash

- Name: `GeneratedHash`
- Modifiers: `get`
- Returns: `string`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-524-merge.Sha.5d28896406bdd55c0f96dc93123d597ebd675665/src/Specular/Abstractions/SpecularHashAttribute.cs#L13)

The generated hash to be used for cache busting

```csharp
public string GeneratedHash { get; }
```
