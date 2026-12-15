# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-522/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-522/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-522/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-522-merge.Sha.2dc94ca43978e6e073c11ae250614d1005aa8d51/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
