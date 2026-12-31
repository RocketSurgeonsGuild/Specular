# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-588/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-588/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-588/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-588-merge.Sha.d2e7e83e9a26a5fb4a9302470555bf0f49d5eb00/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
