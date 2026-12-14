# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-526/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-526/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-526/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-526-merge.Sha.33d9a2ce665aa25f13b5159ccffaf67ac0543228/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
