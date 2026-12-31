# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-581/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-581/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-581/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-581-merge.Sha.76bb6b5ff205c56af5bc5c796910685bb1dd7949/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
