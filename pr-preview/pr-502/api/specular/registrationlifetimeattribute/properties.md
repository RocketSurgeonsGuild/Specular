# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-502/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-502/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-502/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-502-merge.Sha.097804fc2ec49758b90d9d8f604f2a3a722eaddc/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
