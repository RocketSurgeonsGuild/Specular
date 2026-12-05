# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-493/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-493/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-493/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-493-merge.Sha.801cf2491287a26cf0307aa9f1c3c102f05e42da/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
