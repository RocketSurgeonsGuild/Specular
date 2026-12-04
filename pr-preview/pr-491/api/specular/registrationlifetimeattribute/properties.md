# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-491/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-491/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-491/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-491-merge.Sha.1279e18483187175cb94d0dbf0a50579f98f5729/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
