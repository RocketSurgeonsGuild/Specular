# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-580/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-580/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-580/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-580-merge.Sha.e2760266469e4984f602427ab5b830e0e12e4797/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
