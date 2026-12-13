# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-516/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-516/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-516/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-516-merge.Sha.3d7938c01c20ff5df7d504dd07053cbf8323b138/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
