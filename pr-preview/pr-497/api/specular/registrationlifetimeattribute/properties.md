# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-497/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-497/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-497/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-497-merge.Sha.0018bd4c4c933073dd1798a48cf7d1bff6b71c21/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
