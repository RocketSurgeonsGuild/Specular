# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-547/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-547/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-547/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-547-merge.Sha.20401d3969e1bf6d25568b5ddaf3a16b3818d204/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
