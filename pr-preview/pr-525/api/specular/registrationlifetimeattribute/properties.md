# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-525/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-525/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-525/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-525-merge.Sha.5073b00967af144982d7661ee454c89c5eb57236/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
