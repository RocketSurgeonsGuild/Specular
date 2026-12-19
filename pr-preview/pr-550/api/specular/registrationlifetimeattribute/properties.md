# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-550/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-550/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-550/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-550-merge.Sha.b5c3e3f8d7d372c824d739c7ce6c93e2181b726e/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
