# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-566/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-566/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-566/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-566-merge.Sha.49c45c23f0da052a3acf8c784afd3d6d97e7166c/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
