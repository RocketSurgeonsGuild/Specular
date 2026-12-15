# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-530/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-530/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-530/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-530-merge.Sha.a67b0035697d849ca77265036a33bfe95b5341aa/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
