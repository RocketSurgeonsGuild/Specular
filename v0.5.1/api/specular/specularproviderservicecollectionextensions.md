# SpecularProviderServiceCollectionExtensions

- Kind: `class`
- Package: [Specular](/Specular/v0.5.1/api/specular.md)
- Version: `0.5.1`
- Namespace: `Specular`
- Target framework: `net10.0`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.main.Sha.af4ea489fc224788a0906cabde69c76c5b99409b/src/Specular/SpecularProviderServiceCollectionExtensions.cs)

Extension methods for the service collection using the compiled type provider

## Definition

```csharp
namespace Specular;

public static class SpecularProviderServiceCollectionExtensions
{
    // ...
}
```

## Methods

- [AddSpecularServiceRegistrations(IServiceCollection, ISpecularProvider)](/Specular/v0.5.1/api/specular/specularproviderservicecollectionextensions/methods.md#addspecularserviceregistrations-iservicecollection-ispecularprovider) : `IServiceCollection` `extension` -- Adds all the services with the [ServiceRegistrationAttribute](/Specular/v0.5.1/api/specular/serviceregistrationattribute.md) or [KeyedServiceRegistrationAttribute](/Specular/v0.5.1/api/specular/keyedserviceregistrationattribute.md) to the service collection
