# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-575/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-575/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-575/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-575-merge.Sha.0fb0a9b44fde3ef9dedbe257ee538faebc765224/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
