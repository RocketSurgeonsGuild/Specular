# SpecularHashAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-526/api/specular.md)
- Type: [SpecularHashAttribute](/Specular/pr-preview/pr-526/api/specular/specularhashattribute.md)
- Kind: `Properties`
- Members: `1`

Attribute used to define the compiled type provider for a given assembly

<a id="generatedhash"></a>

## GeneratedHash

- Name: `GeneratedHash`
- Modifiers: `get`
- Returns: `string`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-526-merge.Sha.33d9a2ce665aa25f13b5159ccffaf67ac0543228/src/Specular/Abstractions/SpecularHashAttribute.cs#L13)

The generated hash to be used for cache busting

```csharp
public string GeneratedHash { get; }
```
