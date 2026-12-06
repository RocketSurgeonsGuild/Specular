# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-498/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-498/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-498/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-498-merge.Sha.57b71513d74c20c82d4e3fa9e9189ecc4aa7c46c/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
