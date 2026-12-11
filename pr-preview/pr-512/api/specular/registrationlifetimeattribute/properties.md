# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-512/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-512/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-512/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-512-merge.Sha.5bcb8bc3b6a7f0890c326de2838c69682844b3fb/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
