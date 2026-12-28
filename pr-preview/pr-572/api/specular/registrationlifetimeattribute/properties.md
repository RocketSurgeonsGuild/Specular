# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-572/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-572/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-572/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-572-merge.Sha.c90c6d3e68ad994659f51cfa2588e4e6d265b28e/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
