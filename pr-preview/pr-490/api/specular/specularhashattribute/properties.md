# SpecularHashAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-490/api/specular.md)
- Type: [SpecularHashAttribute](/Specular/pr-preview/pr-490/api/specular/specularhashattribute.md)
- Kind: `Properties`
- Members: `1`

Attribute used to define the compiled type provider for a given assembly

<a id="generatedhash"></a>

## GeneratedHash

- Name: `GeneratedHash`
- Modifiers: `get`
- Returns: `string`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-490-merge.Sha.5fd344259c9e6ebb3ffdf484ba4838330d4742f2/src/Specular/Abstractions/SpecularHashAttribute.cs#L13)

The generated hash to be used for cache busting

```csharp
public string GeneratedHash { get; }
```
