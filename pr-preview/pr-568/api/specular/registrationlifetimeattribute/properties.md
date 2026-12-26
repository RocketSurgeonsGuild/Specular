# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-568/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-568/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-568/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-568-merge.Sha.b54f491045e8433de78a48f99db63309cfb6244b/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
