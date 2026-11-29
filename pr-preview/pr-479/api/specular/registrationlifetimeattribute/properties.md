# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-479/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-479/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-479/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-479-merge.Sha.8dd1b917a4c6b6ac35f297200f98e78702dc0fad/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
