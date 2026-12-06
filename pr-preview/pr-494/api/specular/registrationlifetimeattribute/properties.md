# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-494/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-494/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-494/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-494-merge.Sha.9db56e66c1e6c24f86e3769c6ce57a3d6bdcd7c1/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
