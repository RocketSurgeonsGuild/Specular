# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-489/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-489/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-489/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-489-merge.Sha.d2b25c7abb7055c7f140f95b041fdb32ff2d8fe1/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
