# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-538/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-538/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-538/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-538-merge.Sha.27853319275aca4ec9881016d4cb586892d7f846/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
