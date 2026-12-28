# SpecularHashAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-570/api/specular.md)
- Type: [SpecularHashAttribute](/Specular/pr-preview/pr-570/api/specular/specularhashattribute.md)
- Kind: `Properties`
- Members: `1`

Attribute used to define the compiled type provider for a given assembly

<a id="generatedhash"></a>

## GeneratedHash

- Name: `GeneratedHash`
- Modifiers: `get`
- Returns: `string`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-570-merge.Sha.658aa1253d14b6b8bed05c93846e6938166de32a/src/Specular/Abstractions/SpecularHashAttribute.cs#L13)

The generated hash to be used for cache busting

```csharp
public string GeneratedHash { get; }
```
