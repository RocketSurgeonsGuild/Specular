# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-552/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-552/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-552/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-552-merge.Sha.2e8f27c4d5386aeed8fae291ad779771c4c806e3/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
