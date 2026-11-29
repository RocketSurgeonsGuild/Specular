# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-477/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-477/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-477/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-477-merge.Sha.684e4747651d8716c24475476ab9acbac6810875/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
