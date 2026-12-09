# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-501/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-501/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-501/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-501-merge.Sha.eafa7b1b319b6babcf8cfcb919d7c568218c3591/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
