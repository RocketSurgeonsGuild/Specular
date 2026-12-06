# SpecularHashAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-498/api/specular.md)
- Type: [SpecularHashAttribute](/Specular/pr-preview/pr-498/api/specular/specularhashattribute.md)
- Kind: `Properties`
- Members: `1`

Attribute used to define the compiled type provider for a given assembly

<a id="generatedhash"></a>

## GeneratedHash

- Name: `GeneratedHash`
- Modifiers: `get`
- Returns: `string`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-498-merge.Sha.57b71513d74c20c82d4e3fa9e9189ecc4aa7c46c/src/Specular/Abstractions/SpecularHashAttribute.cs#L13)

The generated hash to be used for cache busting

```csharp
public string GeneratedHash { get; }
```
