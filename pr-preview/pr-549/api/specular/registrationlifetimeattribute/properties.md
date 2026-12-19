# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-549/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-549/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-549/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-549-merge.Sha.0b6feab0609913b70b02c19f7b71481e148ca270/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
