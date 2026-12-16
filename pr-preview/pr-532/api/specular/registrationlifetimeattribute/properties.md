# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-532/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-532/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-532/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-532-merge.Sha.3bb7ccd0984d9d068d2d99d1324f762fb44e57c6/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
