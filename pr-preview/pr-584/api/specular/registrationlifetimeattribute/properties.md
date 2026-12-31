# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-584/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-584/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-584/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-584-merge.Sha.678a90c1622cc18c2fb6889faa006315ca63c93b/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
