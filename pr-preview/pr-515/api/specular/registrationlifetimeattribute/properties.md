# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-515/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-515/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-515/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-515-merge.Sha.456afcecdd668961dd3d31b269c267a3f4aeda06/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
