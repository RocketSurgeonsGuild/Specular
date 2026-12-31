# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-585/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-585/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-585/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-585-merge.Sha.4f4ae8e66a0b49e34c7de92e7eefa0f0912341b8/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
