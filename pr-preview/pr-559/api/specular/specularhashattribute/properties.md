# SpecularHashAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-559/api/specular.md)
- Type: [SpecularHashAttribute](/Specular/pr-preview/pr-559/api/specular/specularhashattribute.md)
- Kind: `Properties`
- Members: `1`

Attribute used to define the compiled type provider for a given assembly

<a id="generatedhash"></a>

## GeneratedHash

- Name: `GeneratedHash`
- Modifiers: `get`
- Returns: `string`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-559-merge.Sha.0cece8cbfc5e8e1112b8982a901848ba7af200d7/src/Specular/Abstractions/SpecularHashAttribute.cs#L13)

The generated hash to be used for cache busting

```csharp
public string GeneratedHash { get; }
```
