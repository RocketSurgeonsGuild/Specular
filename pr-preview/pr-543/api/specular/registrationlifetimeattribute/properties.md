# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-543/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-543/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-543/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-543-merge.Sha.5723dac8167b8d54dc5f2c5c0e095b4ddf61873a/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
