# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-545/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-545/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-545/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-545-merge.Sha.62eec09facd1c73a6be317c0746ea6218efc9f62/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
