# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-504/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-504/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-504/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-504-merge.Sha.32ee6f8bb71db5a8d6d106f9c765a22a03055d3d/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
