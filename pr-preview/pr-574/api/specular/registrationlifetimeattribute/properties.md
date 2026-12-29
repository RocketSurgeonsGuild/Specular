# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-574/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-574/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-574/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-574-merge.Sha.e84dae09872fc32852828137b4a1a2eb75ce9483/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
