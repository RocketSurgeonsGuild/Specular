# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-505/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-505/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-505/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-505-merge.Sha.76b0fae7a4ecf8ff8cb65ab483caa02dd115fe7f/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
