# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-495/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-495/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-495/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-495-merge.Sha.5281dc9b1fc0debae30f13bc550d11c536af9c96/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
