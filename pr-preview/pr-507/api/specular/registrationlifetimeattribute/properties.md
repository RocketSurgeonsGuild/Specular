# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-507/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-507/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-507/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-507-merge.Sha.20855cd62d64c3a7b02e3ec45aa64c6bf545f944/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
