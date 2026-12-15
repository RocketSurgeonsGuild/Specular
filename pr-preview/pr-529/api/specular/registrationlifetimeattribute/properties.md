# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-529/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-529/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-529/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-529-merge.Sha.9300a939c36e1ef0f72ef8479854bb9c8d58a968/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
