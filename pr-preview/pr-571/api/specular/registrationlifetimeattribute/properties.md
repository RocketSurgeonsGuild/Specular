# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-571/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-571/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-571/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-571-merge.Sha.13bd56cfad6757e47dba740a77ee66bf33bc6e21/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
