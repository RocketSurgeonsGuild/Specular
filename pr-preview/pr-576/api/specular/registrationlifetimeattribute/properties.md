# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-576/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-576/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-576/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-576-merge.Sha.03d1eda53d80bbaea8c0c8e1a3986c25845ee59d/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
