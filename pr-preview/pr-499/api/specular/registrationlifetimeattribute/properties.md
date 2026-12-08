# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-499/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-499/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-499/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-499-merge.Sha.afd88113ee6373e39d2c67b324010f8b025420b5/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
