# SpecularHashAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-538/api/specular.md)
- Type: [SpecularHashAttribute](/Specular/pr-preview/pr-538/api/specular/specularhashattribute.md)
- Kind: `Properties`
- Members: `1`

Attribute used to define the compiled type provider for a given assembly

<a id="generatedhash"></a>

## GeneratedHash

- Name: `GeneratedHash`
- Modifiers: `get`
- Returns: `string`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-538-merge.Sha.ee11baf91404db12b952c97767b5c0d4ce98b276/src/Specular/Abstractions/SpecularHashAttribute.cs#L13)

The generated hash to be used for cache busting

```csharp
public string GeneratedHash { get; }
```
