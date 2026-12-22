# SpecularHashAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-557/api/specular.md)
- Type: [SpecularHashAttribute](/Specular/pr-preview/pr-557/api/specular/specularhashattribute.md)
- Kind: `Properties`
- Members: `1`

Attribute used to define the compiled type provider for a given assembly

<a id="generatedhash"></a>

## GeneratedHash

- Name: `GeneratedHash`
- Modifiers: `get`
- Returns: `string`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-557-merge.Sha.a7013d7f7b7e4eca8d092a1c6065be6207d3c349/src/Specular/Abstractions/SpecularHashAttribute.cs#L13)

The generated hash to be used for cache busting

```csharp
public string GeneratedHash { get; }
```
