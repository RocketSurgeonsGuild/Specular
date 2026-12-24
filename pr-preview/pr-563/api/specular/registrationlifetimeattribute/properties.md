# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-563/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-563/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-563/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-563-merge.Sha.6abb023e95cb16d410c36bc02c05a331b4ddf704/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
