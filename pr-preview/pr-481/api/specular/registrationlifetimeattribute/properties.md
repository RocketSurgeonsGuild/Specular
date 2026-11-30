# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-481/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-481/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-481/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-481-merge.Sha.1d563daac7d8bb4838e6dfbbe0112072391782f2/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
