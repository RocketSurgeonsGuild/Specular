# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-514/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-514/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-514/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-514-merge.Sha.cf54a200df116c0e615f6b275b70e5ea0cc1c964/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
