# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-539/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-539/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-539/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-539-merge.Sha.e12a1e6e3558db46399d5e46a7dc0402fb9a2261/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
