# RegistrationLifetimeAttribute Properties

- Package: [Specular](/Specular/pr-preview/pr-587/api/specular.md)
- Type: [RegistrationLifetimeAttribute](/Specular/pr-preview/pr-587/api/specular/registrationlifetimeattribute.md)
- Kind: `Properties`
- Members: `1`

Defines the lifetime that should be used service registrations created using the [ISpecularProvider](/Specular/pr-preview/pr-587/api/specular/ispecularprovider.md)

<a id="lifetime"></a>

## Lifetime

- Name: `Lifetime`
- Modifiers: `get`
- Returns: `ServiceLifetime`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.pull-587-merge.Sha.3778ff521066d72102e4773d94ea17cc777743b3/src/Specular/RegistrationLifetimeAttribute.cs#L20)

The lifetime

```csharp
public ServiceLifetime Lifetime { get; }
```
