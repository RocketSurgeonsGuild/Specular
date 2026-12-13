# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-517/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-517/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-517/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-517-merge.Sha.bb0d661175f7b8b98b9f25f8325412fdf082783d/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
