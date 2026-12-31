# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-583/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-583/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-583/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-583-merge.Sha.22e923e152fd84d52ec9b53183aa77720cf4931f/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
