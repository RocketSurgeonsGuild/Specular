# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-475/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-475/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-475/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-475-merge.Sha.3ecb640fbbcdeb2ff52849e9218ade818d87055d/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
