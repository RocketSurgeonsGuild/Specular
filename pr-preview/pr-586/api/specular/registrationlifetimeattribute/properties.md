# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-586/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-586/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-586/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-586-merge.Sha.05e18e76f7d5bb991bcf36de17121c283ef3f3de/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
