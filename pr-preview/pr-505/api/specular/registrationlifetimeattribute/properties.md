# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-505/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-505/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-505/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-505-merge.Sha.b27b1dbcbcea91bced27bbd3b959b063ba3e85d2/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
