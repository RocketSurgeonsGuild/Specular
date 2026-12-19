# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-546/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-546/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-546/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-546-merge.Sha.42ca5f0213f3fcfa647e2df00198c7ba56dfdbdc/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
