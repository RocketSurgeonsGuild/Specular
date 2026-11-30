# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-480/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-480/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-480/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-480-merge.Sha.0e34e576e54a15eec89e5e70f1d2d78baab39a97/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
