# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-527/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-527/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-527/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-527-merge.Sha.d196d28209661afdc0b15e06729fd819506d2017/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
