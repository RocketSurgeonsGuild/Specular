# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-541/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-541/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-541/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-541-merge.Sha.b9193ce2d27a6cd14c3290e61bbd770b0bdcbcbc/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
