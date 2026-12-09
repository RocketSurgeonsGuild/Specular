# SpecularHashAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-501/api/specular.md)
- Type: [SpecularHashAttribute](/Specular/pr-preview/pr-501/api/specular/specularhashattribute.md)
- Kind: `Properties`
- Members: `1`

Attribute used to define the compiled type provider for a given assembly

<a id="generatedhash"></a>

## GeneratedHash

- Name: `GeneratedHash`
- Modifiers: `get`
- Returns: `string`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-501-merge.Sha.eafa7b1b319b6babcf8cfcb919d7c568218c3591/src/Specular/Abstractions/SpecularHashAttribute.cs#L13)

The generated hash to be used for cache busting

```csharp
public string GeneratedHash { get; }
```
