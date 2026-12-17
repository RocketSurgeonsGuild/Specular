# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-540/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-540/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-540/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-540-merge.Sha.4595204a870a56cba92b861df1a1a1d209266b7a/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
