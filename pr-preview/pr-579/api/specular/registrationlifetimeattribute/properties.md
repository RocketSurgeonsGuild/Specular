# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-579/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-579/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-579/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-579-merge.Sha.a6698a95100082d5761c3b32ae647f44f18ccb76/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
