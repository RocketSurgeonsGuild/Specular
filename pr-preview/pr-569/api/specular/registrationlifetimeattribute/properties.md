# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-569/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-569/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-569/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-569-merge.Sha.4d40afb367ce4e63bd46ffe0b6f7c2cf13ef8b51/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
