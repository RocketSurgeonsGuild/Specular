# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-503/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-503/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-503/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-503-merge.Sha.f70880a99325ef8f539ca5e94790ebc8d3501204/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
