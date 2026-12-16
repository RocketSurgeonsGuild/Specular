# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-535/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-535/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-535/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-535-merge.Sha.f5e8d9b6cfe01561dac6a0ab3f9983462559a008/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
