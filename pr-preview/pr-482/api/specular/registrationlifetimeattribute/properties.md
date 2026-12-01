# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-482/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-482/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-482/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-482-merge.Sha.748fa265413e8546464cfb9c1b3647af93f1f559/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
