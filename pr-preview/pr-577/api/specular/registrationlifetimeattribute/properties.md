# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-577/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-577/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-577/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-577-merge.Sha.881558814724a5fb73b26058cc44c474f7ea54b0/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
