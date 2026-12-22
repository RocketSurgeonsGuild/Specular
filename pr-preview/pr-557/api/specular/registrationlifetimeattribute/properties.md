# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-557/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-557/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-557/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-557-merge.Sha.a7013d7f7b7e4eca8d092a1c6065be6207d3c349/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
