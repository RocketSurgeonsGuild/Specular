# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-476/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-476/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-476/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-476-merge.Sha.381921bb657f5de68f11c61fbe527f6c294da0a3/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
