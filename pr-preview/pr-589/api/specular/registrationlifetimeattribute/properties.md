# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-589/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-589/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-589/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-589-merge.Sha.48134aed708b88cb1d98527470d2dea37e52a964/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
