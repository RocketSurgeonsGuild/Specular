# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-580/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-580/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-580/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-580-merge.Sha.17ac6524cd6bb6e865a709383168cf775eb8d04b/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
