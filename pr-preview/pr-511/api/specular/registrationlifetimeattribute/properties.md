# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-511/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-511/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-511/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-511-merge.Sha.afcf3f5d93bcf06f22f47f159cd868f03119e72c/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
