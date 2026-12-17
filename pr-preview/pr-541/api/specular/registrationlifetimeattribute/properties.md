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
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-541-merge.Sha.8b4c029e19c5fd0ef7a3bdf6b3ae529b8d870237/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
