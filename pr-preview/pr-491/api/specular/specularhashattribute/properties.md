# SpecularHashAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-491/api/specular.md)
- Type: [SpecularHashAttribute](/Specular/pr-preview/pr-491/api/specular/specularhashattribute.md)
- Kind: `Properties`
- Members: `1`

Attribute used to define the compiled type provider for a given assembly

<a id="generatedhash"></a>

## GeneratedHash

- Name: `GeneratedHash`
- Modifiers: `get`
- Returns: `string`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-491-merge.Sha.1279e18483187175cb94d0dbf0a50579f98f5729/src/Specular/Abstractions/SpecularHashAttribute.cs#L13)

The generated hash to be used for cache busting

```csharp
public string GeneratedHash { get; }
```
