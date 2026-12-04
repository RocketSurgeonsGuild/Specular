# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-492/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-492/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-492/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-492-merge.Sha.178971ca063725eac3cc51cac4cdf2002786e42e/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
