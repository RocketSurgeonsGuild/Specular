# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-531/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-531/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-531/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-531-merge.Sha.5221636135e9b0270db4cbf936c75e65f0b6c6cd/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
