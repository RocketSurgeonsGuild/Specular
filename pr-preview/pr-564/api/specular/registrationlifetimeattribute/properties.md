# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-564/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-564/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-564/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-564-merge.Sha.5bd3666c02d18f1905e9c484ff1d9e0633bfafaa/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
