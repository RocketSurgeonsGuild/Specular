# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-488/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-488/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-488/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-488-merge.Sha.3d1351fb7ba806e9564f9dfa5b423f4896fdba5c/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
