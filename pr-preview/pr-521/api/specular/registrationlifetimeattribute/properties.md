# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-521/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-521/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-521/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-521-merge.Sha.e274db67a40dbe4e805b192f672f92d709d39d1d/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
